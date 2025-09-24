# Phase 3: SVG Canvas System
*Complete Implementation Guide*

## Phase 3 Overview
**What We're Building:**
- SVG-based drawing canvas with stroke recording
- Drawing tools (pen, eraser, colors) with restrictions
- Timestamp-based history recording for every stroke
- Basic playback functionality for teachers
- IndexedDB offline storage with Supabase sync
- Canvas integration into lesson structure

**Time Estimate:** 6-8 hours for full implementation

**End Result:** Students can draw on canvases during lessons, with every stroke timestamped and recorded for teacher playback review.

---

## Part 1: Database Schema Setup

### Step 1.1: Create Canvas Storage Tables
Go to Supabase SQL Editor and run this schema:

```sql
-- Create canvas_sessions table for individual student canvases
CREATE TABLE canvas_sessions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    lesson_id UUID REFERENCES lessons(id) ON DELETE CASCADE,
    user_id UUID REFERENCES auth.users(id) ON DELETE CASCADE,
    title VARCHAR(255) NOT NULL,
    canvas_width INTEGER DEFAULT 800,
    canvas_height INTEGER DEFAULT 600,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW(),
    UNIQUE(lesson_id, user_id)
);

-- Create canvas_strokes table for stroke history with timestamps
CREATE TABLE canvas_strokes (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    session_id UUID REFERENCES canvas_sessions(id) ON DELETE CASCADE,
    stroke_data JSONB NOT NULL, -- SVG path data
    stroke_color VARCHAR(7) NOT NULL, -- Hex color
    stroke_width INTEGER DEFAULT 2,
    tool_type VARCHAR(20) NOT NULL, -- 'pen' or 'eraser'
    timestamp_ms BIGINT NOT NULL, -- Milliseconds from session start
    created_at TIMESTAMPTZ DEFAULT NOW(),
    stroke_order INTEGER NOT NULL -- Order within session
);

-- Create indexes for performance
CREATE INDEX idx_canvas_sessions_lesson_user ON canvas_sessions(lesson_id, user_id);
CREATE INDEX idx_canvas_sessions_user ON canvas_sessions(user_id);
CREATE INDEX idx_canvas_strokes_session ON canvas_strokes(session_id);
CREATE INDEX idx_canvas_strokes_session_order ON canvas_strokes(session_id, stroke_order);

-- Enable RLS
ALTER TABLE canvas_sessions ENABLE ROW LEVEL SECURITY;
ALTER TABLE canvas_strokes ENABLE ROW LEVEL SECURITY;

-- Canvas sessions policies
CREATE POLICY "Users can view their own canvas sessions" ON canvas_sessions
    FOR SELECT USING (user_id = auth.uid());

CREATE POLICY "Users can create their own canvas sessions" ON canvas_sessions
    FOR INSERT WITH CHECK (user_id = auth.uid());

CREATE POLICY "Users can update their own canvas sessions" ON canvas_sessions
    FOR UPDATE USING (user_id = auth.uid());

CREATE POLICY "Teachers can view all canvas sessions" ON canvas_sessions
    FOR SELECT USING (
        EXISTS (
            SELECT 1 FROM user_profiles
            WHERE id = auth.uid()
            AND role IN ('teacher', 'admin', 'super_admin')
        )
    );

-- Canvas strokes policies
CREATE POLICY "Users can view strokes for their sessions" ON canvas_strokes
    FOR SELECT USING (
        EXISTS (
            SELECT 1 FROM canvas_sessions
            WHERE canvas_sessions.id = canvas_strokes.session_id
            AND canvas_sessions.user_id = auth.uid()
        )
    );

CREATE POLICY "Users can add strokes to their sessions" ON canvas_strokes
    FOR INSERT WITH CHECK (
        EXISTS (
            SELECT 1 FROM canvas_sessions
            WHERE canvas_sessions.id = canvas_strokes.session_id
            AND canvas_sessions.user_id = auth.uid()
        )
    );

CREATE POLICY "Teachers can view all canvas strokes" ON canvas_strokes
    FOR SELECT USING (
        EXISTS (
            SELECT 1 FROM user_profiles
            WHERE id = auth.uid()
            AND role IN ('teacher', 'admin', 'super_admin')
        )
    );
```

### Step 1.2: Update Lessons Table for Canvas Support
```sql
-- Add canvas support flag to lessons
ALTER TABLE lessons ADD COLUMN has_canvas BOOLEAN DEFAULT false;
ALTER TABLE lessons ADD COLUMN canvas_instructions TEXT;

-- Update some existing lessons to have canvas
UPDATE lessons 
SET has_canvas = true, 
    canvas_instructions = 'Use the canvas below to show your work step by step.'
WHERE title ILIKE '%solving%' OR title ILIKE '%calculation%' OR title ILIKE '%work%';
```

---

## Part 2: Create Canvas TypeScript Types

### Step 2.1: Create Canvas Types
Create `src/types/canvas.types.ts`:

```typescript
export interface CanvasSession {
  id: string;
  lesson_id: string;
  user_id: string;
  title: string;
  canvas_width: number;
  canvas_height: number;
  created_at: string;
  updated_at: string;
}

export interface CanvasStroke {
  id: string;
  session_id: string;
  stroke_data: SVGPath;
  stroke_color: string;
  stroke_width: number;
  tool_type: 'pen' | 'eraser';
  timestamp_ms: number;
  stroke_order: number;
  created_at: string;
}

export interface SVGPath {
  d: string; // SVG path data
  points: Point[];
}

export interface Point {
  x: number;
  y: number;
  pressure?: number; // For stylus support
  timestamp?: number;
}

export interface CanvasState {
  currentTool: 'pen' | 'eraser';
  currentColor: string;
  currentWidth: number;
  isDrawing: boolean;
  startTime: number; // Session start timestamp
  strokes: CanvasStroke[];
  undoStack: CanvasStroke[];
}

export interface PlaybackState {
  isPlaying: boolean;
  currentTime: number;
  totalDuration: number;
  playbackSpeed: number;
  visibleStrokes: CanvasStroke[];
}

// Restricted colors for students (no red/green reserved for teachers)
export const STUDENT_COLORS = [
  '#000000', // Black
  '#0066CC', // Sigma Blue
  '#6B73FF', // Purple
  '#9D4EDD', // Violet
  '#F72585', // Pink
  '#4361EE', // Blue
  '#4CC9F0', // Light Blue
  '#7209B7', // Purple
  '#560BAD', // Dark Purple
];

export const TEACHER_COLORS = [
  '#DC2626', // Red (corrections)
  '#16A34A', // Green (approval)
];

export const STROKE_WIDTHS = [1, 2, 3, 5, 8];
```

---

## Part 3: Create Canvas Service Layer

### Step 3.1: Create Canvas Service
Create `src/services/canvasService.ts`:

```typescript
import { supabase } from '../utils/supabase';
import { CanvasSession, CanvasStroke } from '../types/canvas.types';

export const canvasService = {
  // Session Management
  async createCanvasSession(lessonId: string, userId: string): Promise<CanvasSession> {
    const { data, error } = await supabase
      .from('canvas_sessions')
      .insert({
        lesson_id: lessonId,
        user_id: userId,
        title: `Canvas for Lesson ${lessonId.slice(0, 8)}`
      })
      .select()
      .single();

    if (error) {
      if (error.code === '23505') { // Unique violation
        // Session already exists, return it
        return this.getCanvasSession(lessonId, userId);
      }
      throw error;
    }
    return data;
  },

  async getCanvasSession(lessonId: string, userId: string): Promise<CanvasSession> {
    const { data, error } = await supabase
      .from('canvas_sessions')
      .select('*')
      .eq('lesson_id', lessonId)
      .eq('user_id', userId)
      .single();

    if (error) {
      if (error.code === 'PGRST116') { // No rows
        // Create new session
        return this.createCanvasSession(lessonId, userId);
      }
      throw error;
    }
    return data;
  },

  async getCanvasSessionById(sessionId: string): Promise<CanvasSession> {
    const { data, error } = await supabase
      .from('canvas_sessions')
      .select('*')
      .eq('id', sessionId)
      .single();

    if (error) throw error;
    return data;
  },

  // Stroke Management
  async saveStroke(stroke: Omit<CanvasStroke, 'id' | 'created_at'>): Promise<CanvasStroke> {
    const { data, error } = await supabase
      .from('canvas_strokes')
      .insert(stroke)
      .select()
      .single();

    if (error) throw error;
    return data;
  },

  async getSessionStrokes(sessionId: string): Promise<CanvasStroke[]> {
    const { data, error } = await supabase
      .from('canvas_strokes')
      .select('*')
      .eq('session_id', sessionId)
      .order('stroke_order');

    if (error) throw error;
    return data || [];
  },

  async deleteStroke(strokeId: string): Promise<void> {
    const { error } = await supabase
      .from('canvas_strokes')
      .delete()
      .eq('id', strokeId);

    if (error) throw error;
  },

  async clearCanvas(sessionId: string): Promise<void> {
    const { error } = await supabase
      .from('canvas_strokes')
      .delete()
      .eq('session_id', sessionId);

    if (error) throw error;
  },

  // Batch operations for better performance
  async saveStrokesBatch(strokes: Omit<CanvasStroke, 'id' | 'created_at'>[]): Promise<CanvasStroke[]> {
    if (strokes.length === 0) return [];

    const { data, error } = await supabase
      .from('canvas_strokes')
      .insert(strokes)
      .select();

    if (error) throw error;
    return data || [];
  },

  // Teacher features
  async getStudentSessions(lessonId: string): Promise<(CanvasSession & { user_name: string })[]> {
    const { data, error } = await supabase
      .from('canvas_sessions')
      .select(`
        *,
        user_profiles!inner(full_name)
      `)
      .eq('lesson_id', lessonId);

    if (error) throw error;
    
    return (data || []).map(session => ({
      ...session,
      user_name: session.user_profiles?.full_name || 'Unknown'
    }));
  }
};

// IndexedDB for offline storage
export const offlineCanvasService = {
  dbName: 'SigmaCanvas',
  version: 1,
  
  async openDB(): Promise<IDBDatabase> {
    return new Promise((resolve, reject) => {
      const request = indexedDB.open(this.dbName, this.version);
      
      request.onerror = () => reject(request.error);
      request.onsuccess = () => resolve(request.result);
      
      request.onupgradeneeded = (event) => {
        const db = (event.target as IDBOpenDBRequest).result;
        
        // Store canvas sessions
        if (!db.objectStoreNames.contains('sessions')) {
          const sessionStore = db.createObjectStore('sessions', { keyPath: 'id' });
          sessionStore.createIndex('lesson_user', ['lesson_id', 'user_id'], { unique: true });
        }
        
        // Store strokes with local pending sync status
        if (!db.objectStoreNames.contains('strokes')) {
          const strokeStore = db.createObjectStore('strokes', { keyPath: 'localId' });
          strokeStore.createIndex('session_id', 'session_id');
          strokeStore.createIndex('needs_sync', 'needs_sync');
        }
      };
    });
  },

  async saveSessionOffline(session: CanvasSession): Promise<void> {
    const db = await this.openDB();
    const tx = db.transaction(['sessions'], 'readwrite');
    const store = tx.objectStore('sessions');
    
    await new Promise<void>((resolve, reject) => {
      const request = store.put({ ...session, needs_sync: true });
      request.onerror = () => reject(request.error);
      request.onsuccess = () => resolve();
    });
  },

  async saveStrokeOffline(stroke: CanvasStroke & { needs_sync: boolean }): Promise<void> {
    const db = await this.openDB();
    const tx = db.transaction(['strokes'], 'readwrite');
    const store = tx.objectStore('strokes');
    
    const localStroke = {
      ...stroke,
      localId: `local_${Date.now()}_${Math.random()}`,
      needs_sync: true
    };
    
    await new Promise<void>((resolve, reject) => {
      const request = store.put(localStroke);
      request.onerror = () => reject(request.error);
      request.onsuccess = () => resolve();
    });
  },

  async getOfflineStrokes(sessionId: string): Promise<CanvasStroke[]> {
    const db = await this.openDB();
    const tx = db.transaction(['strokes'], 'readonly');
    const store = tx.objectStore('strokes');
    const index = store.index('session_id');
    
    return new Promise((resolve, reject) => {
      const request = index.getAll(sessionId);
      request.onerror = () => reject(request.error);
      request.onsuccess = () => resolve(request.result || []);
    });
  },

  async syncPendingData(): Promise<void> {
    const db = await this.openDB();
    
    // Sync pending strokes
    const tx = db.transaction(['strokes'], 'readwrite');
    const store = tx.objectStore('strokes');
    const index = store.index('needs_sync');
    
    const pendingStrokes: any[] = await new Promise((resolve, reject) => {
      const request = index.getAll(true);
      request.onerror = () => reject(request.error);
      request.onsuccess = () => resolve(request.result || []);
    });

    for (const stroke of pendingStrokes) {
      try {
        // Remove local fields before syncing
        const { localId, needs_sync, ...cleanStroke } = stroke;
        await canvasService.saveStroke(cleanStroke);
        
        // Remove from IndexedDB after successful sync
        await new Promise<void>((resolve, reject) => {
          const deleteRequest = store.delete(localId);
          deleteRequest.onerror = () => reject(deleteRequest.error);
          deleteRequest.onsuccess = () => resolve();
        });
      } catch (error) {
        console.error('Failed to sync stroke:', error);
      }
    }
  }
};
```

---

## Part 4: Create SVG Canvas Component

### Step 4.1: Create Canvas Workspace Component
Create `src/components/canvas/CanvasWorkspace.tsx`:

```typescript
import React, { useRef, useEffect, useState, useCallback } from 'react';
import { CanvasState, CanvasStroke, Point, STUDENT_COLORS, STROKE_WIDTHS } from '../../types/canvas.types';
import { canvasService, offlineCanvasService } from '../../services/canvasService';
import CanvasToolbar from './CanvasToolbar';
import { useAuth } from '../../contexts/AuthContext';

interface CanvasWorkspaceProps {
  lessonId: string;
  sessionId?: string;
  isReadOnly?: boolean;
  className?: string;
}

const CanvasWorkspace: React.FC<CanvasWorkspaceProps> = ({ 
  lessonId, 
  sessionId, 
  isReadOnly = false,
  className = '' 
}) => {
  const { user } = useAuth();
  const svgRef = useRef<SVGSVGElement>(null);
  const [canvasState, setCanvasState] = useState<CanvasState>({
    currentTool: 'pen',
    currentColor: STUDENT_COLORS[0],
    currentWidth: STROKE_WIDTHS[1], // Default to width 2
    isDrawing: false,
    startTime: Date.now(),
    strokes: [],
    undoStack: []
  });

  const [currentSessionId, setCurrentSessionId] = useState<string | null>(sessionId || null);
  const [currentPath, setCurrentPath] = useState<Point[]>([]);
  const [isOnline, setIsOnline] = useState(navigator.onLine);
  const [autoSaveTimeout, setAutoSaveTimeout] = useState<NodeJS.Timeout | null>(null);

  // Initialize canvas session
  useEffect(() => {
    if (!user) return;
    
    const initCanvas = async () => {
      try {
        let session;
        if (sessionId) {
          session = await canvasService.getCanvasSessionById(sessionId);
        } else {
          session = await canvasService.getCanvasSession(lessonId, user.id);
        }
        
        setCurrentSessionId(session.id);
        setCanvasState(prev => ({
          ...prev,
          startTime: new Date(session.created_at).getTime()
        }));
        
        // Load existing strokes
        loadStrokes(session.id);
      } catch (error) {
        console.error('Failed to initialize canvas:', error);
      }
    };

    initCanvas();
  }, [lessonId, sessionId, user]);

  // Load strokes from server or offline storage
  const loadStrokes = useCallback(async (sessionId: string) => {
    try {
      let strokes: CanvasStroke[] = [];
      
      if (isOnline) {
        strokes = await canvasService.getSessionStrokes(sessionId);
      } else {
        strokes = await offlineCanvasService.getOfflineStrokes(sessionId);
      }
      
      setCanvasState(prev => ({ ...prev, strokes }));
    } catch (error) {
      console.error('Failed to load strokes:', error);
      // Try offline fallback
      try {
        const offlineStrokes = await offlineCanvasService.getOfflineStrokes(sessionId);
        setCanvasState(prev => ({ ...prev, strokes: offlineStrokes }));
      } catch (offlineError) {
        console.error('Failed to load offline strokes:', offlineError);
      }
    }
  }, [isOnline]);

  // Handle online/offline status
  useEffect(() => {
    const handleOnline = () => {
      setIsOnline(true);
      // Sync pending offline data
      offlineCanvasService.syncPendingData().catch(console.error);
    };
    
    const handleOffline = () => setIsOnline(false);
    
    window.addEventListener('online', handleOnline);
    window.addEventListener('offline', handleOffline);
    
    return () => {
      window.removeEventListener('online', handleOnline);
      window.removeEventListener('offline', handleOffline);
    };
  }, []);

  // Convert points to SVG path
  const pointsToPath = useCallback((points: Point[]): string => {
    if (points.length < 2) return '';
    
    let path = `M ${points[0].x} ${points[0].y}`;
    
    // Use quadratic curves for smoother lines
    for (let i = 1; i < points.length; i++) {
      const prevPoint = points[i - 1];
      const currentPoint = points[i];
      
      const midX = (prevPoint.x + currentPoint.x) / 2;
      const midY = (prevPoint.y + currentPoint.y) / 2;
      
      if (i === 1) {
        path += ` L ${midX} ${midY}`;
      } else {
        path += ` Q ${prevPoint.x} ${prevPoint.y} ${midX} ${midY}`;
      }
    }
    
    // Add final point
    if (points.length > 1) {
      const lastPoint = points[points.length - 1];
      path += ` L ${lastPoint.x} ${lastPoint.y}`;
    }
    
    return path;
  }, []);

  // Get point from mouse/touch event
  const getPointFromEvent = useCallback((event: React.MouseEvent | React.TouchEvent): Point | null => {
    if (!svgRef.current) return null;
    
    const rect = svgRef.current.getBoundingClientRect();
    let clientX: number, clientY: number;
    
    if ('touches' in event) {
      if (event.touches.length === 0) return null;
      clientX = event.touches[0].clientX;
      clientY = event.touches[0].clientY;
    } else {
      clientX = event.clientX;
      clientY = event.clientY;
    }
    
    return {
      x: clientX - rect.left,
      y: clientY - rect.top,
      timestamp: Date.now()
    };
  }, []);

  // Start drawing
  const handlePointerDown = useCallback((event: React.MouseEvent | React.TouchEvent) => {
    if (isReadOnly) return;
    
    const point = getPointFromEvent(event);
    if (!point) return;
    
    setCanvasState(prev => ({ ...prev, isDrawing: true }));
    setCurrentPath([point]);
    
    event.preventDefault();
  }, [isReadOnly, getPointFromEvent]);

  // Continue drawing
  const handlePointerMove = useCallback((event: React.MouseEvent | React.TouchEvent) => {
    if (isReadOnly || !canvasState.isDrawing) return;
    
    const point = getPointFromEvent(event);
    if (!point) return;
    
    setCurrentPath(prev => [...prev, point]);
    
    event.preventDefault();
  }, [isReadOnly, canvasState.isDrawing, getPointFromEvent]);

  // Finish drawing
  const handlePointerUp = useCallback(async () => {
    if (isReadOnly || !canvasState.isDrawing || currentPath.length < 2) {
      setCanvasState(prev => ({ ...prev, isDrawing: false }));
      setCurrentPath([]);
      return;
    }
    
    if (!currentSessionId) {
      console.error('No session ID available');
      return;
    }
    
    // Create stroke
    const strokeData = {
      d: pointsToPath(currentPath),
      points: currentPath
    };
    
    const stroke: Omit<CanvasStroke, 'id' | 'created_at'> = {
      session_id: currentSessionId,
      stroke_data: strokeData,
      stroke_color: canvasState.currentColor,
      stroke_width: canvasState.currentWidth,
      tool_type: canvasState.currentTool,
      timestamp_ms: Date.now() - canvasState.startTime,
      stroke_order: canvasState.strokes.length
    };
    
    // Save stroke (online or offline)
    try {
      if (isOnline) {
        const savedStroke = await canvasService.saveStroke(stroke);
        setCanvasState(prev => ({ 
          ...prev, 
          strokes: [...prev.strokes, savedStroke],
          isDrawing: false,
          undoStack: [] // Clear undo stack on new stroke
        }));
      } else {
        // Save offline with local ID
        const localStroke = { ...stroke, id: `local_${Date.now()}`, created_at: new Date().toISOString() } as CanvasStroke;
        await offlineCanvasService.saveStrokeOffline({ ...localStroke, needs_sync: true });
        setCanvasState(prev => ({ 
          ...prev, 
          strokes: [...prev.strokes, localStroke],
          isDrawing: false,
          undoStack: []
        }));
      }
    } catch (error) {
      console.error('Failed to save stroke:', error);
    }
    
    setCurrentPath([]);
    
    // Auto-save session periodically
    if (autoSaveTimeout) clearTimeout(autoSaveTimeout);
    const timeout = setTimeout(() => {
      // Could implement session metadata updates here
    }, 30000); // Auto-save every 30 seconds
    setAutoSaveTimeout(timeout);
    
  }, [isReadOnly, canvasState, currentPath, currentSessionId, pointsToPath, isOnline, autoSaveTimeout]);

  // Undo functionality
  const handleUndo = useCallback(async () => {
    if (canvasState.strokes.length === 0) return;
    
    const lastStroke = canvasState.strokes[canvasState.strokes.length - 1];
    
    try {
      // Delete from server/offline storage
      if (isOnline && !lastStroke.id.startsWith('local_')) {
        await canvasService.deleteStroke(lastStroke.id);
      }
      
      // Update state
      setCanvasState(prev => ({
        ...prev,
        strokes: prev.strokes.slice(0, -1),
        undoStack: [...prev.undoStack, lastStroke]
      }));
    } catch (error) {
      console.error('Failed to undo stroke:', error);
    }
  }, [canvasState.strokes, isOnline]);

  // Clear canvas
  const handleClear = useCallback(async () => {
    if (!currentSessionId) return;
    
    try {
      if (isOnline) {
        await canvasService.clearCanvas(currentSessionId);
      }
      
      setCanvasState(prev => ({ 
        ...prev, 
        strokes: [], 
        undoStack: [],
        startTime: Date.now() // Reset timer
      }));
    } catch (error) {
      console.error('Failed to clear canvas:', error);
    }
  }, [currentSessionId, isOnline]);

  // Cleanup timeout on unmount
  useEffect(() => {
    return () => {
      if (autoSaveTimeout) clearTimeout(autoSaveTimeout);
    };
  }, [autoSaveTimeout]);

  return (
    <div className={`canvas-workspace bg-white border border-gray-300 rounded-lg ${className}`}>
      {/* Toolbar */}
      {!isReadOnly && (
        <CanvasToolbar
          canvasState={canvasState}
          onToolChange={(tool) => setCanvasState(prev => ({ ...prev, currentTool: tool }))}
          onColorChange={(color) => setCanvasState(prev => ({ ...prev, currentColor: color }))}
          onWidthChange={(width) => setCanvasState(prev => ({ ...prev, currentWidth: width }))}
          onUndo={handleUndo}
          onClear={handleClear}
          canUndo={canvasState.strokes.length > 0}
          isOnline={isOnline}
        />
      )}
      
      {/* Canvas */}
      <div className="canvas-container bg-white" style={{ minHeight: '400px' }}>
        <svg
          ref={svgRef}
          width="100%"
          height="400"
          className="border border-gray-200 cursor-crosshair"
          onMouseDown={handlePointerDown}
          onMouseMove={handlePointerMove}
          onMouseUp={handlePointerUp}
          onMouseLeave={handlePointerUp}
          onTouchStart={handlePointerDown}
          onTouchMove={handlePointerMove}
          onTouchEnd={handlePointerUp}
          style={{ touchAction: 'none' }} // Prevent scrolling on touch
        >
          {/* Grid pattern for worksheets */}
          <defs>
            <pattern id="grid" width="20" height="20" patternUnits="userSpaceOnUse">
              <path d="M 20 0 L 0 0 0 20" fill="none" stroke="#f0f0f0" strokeWidth="1"/>
            </pattern>
          </defs>
          <rect width="100%" height="100%" fill="url(#grid)" />
          
          {/* Saved strokes */}
          {canvasState.strokes.map((stroke, index) => (
            <path
              key={stroke.id}
              d={stroke.stroke_data.d}
              stroke={stroke.tool_type === 'eraser' ? '#ffffff' : stroke.stroke_color}
              strokeWidth={stroke.stroke_width}
              fill="none"
              strokeLinecap="round"
              strokeLinejoin="round"
              style={{
                mixBlendMode: stroke.tool_type === 'eraser' ? 'difference' : 'normal'
              }}
            />
          ))}
          
          {/* Current drawing stroke */}
          {canvasState.isDrawing && currentPath.length > 1 && (
            <path
              d={pointsToPath(currentPath)}
              stroke={canvasState.currentTool === 'eraser' ? '#ffffff' : canvasState.currentColor}
              strokeWidth={canvasState.currentWidth}
              fill="none"
              strokeLinecap="round"
              strokeLinejoin="round"
              style={{
                mixBlendMode: canvasState.currentTool === 'eraser' ? 'difference' : 'normal'
              }}
            />
          )}
        </svg>
      </div>
      
      {/* Status bar */}
      <div className="flex justify-between items-center p-2 bg-gray-50 text-xs text-gray-600 rounded-b-lg">
        <span>Strokes: {canvasState.strokes.length}</span>
        <span className={`flex items-center ${isOnline ? 'text-green-600' : 'text-orange-600'}`}>
          <div className={`w-2 h-2 rounded-full mr-1 ${isOnline ? 'bg-green-500' : 'bg-orange-500'}`} />
          {isOnline ? 'Online' : 'Offline'}
        </span>
      </div>
    </div>
  );
};

export default CanvasWorkspace;
```

### Step 4.2: Create Canvas Toolbar
Create `src/components/canvas/CanvasToolbar.tsx`:

```typescript
import React from 'react';
import { Pen, Eraser, Undo, RotateCcw, Palette } from 'lucide-react';
import { CanvasState, STUDENT_COLORS, STROKE_WIDTHS } from '../../types/canvas.types';

interface CanvasToolbarProps {
  canvasState: CanvasState;
  onToolChange: (tool: 'pen' | 'eraser') => void;
  onColorChange: (color: string) => void;
  onWidthChange: (width: number) => void;
  onUndo: () => void;
  onClear: () => void;
  canUndo: boolean;
  isOnline: boolean;
}

const CanvasToolbar: React.FC<CanvasToolbarProps> = ({
  canvasState,
  onToolChange,
  onColorChange,
  onWidthChange,
  onUndo,
  onClear,
  canUndo,
  isOnline
}) => {
  return (
    <div className="canvas-toolbar flex items-center space-x-4 p-3 bg-gray-50 border-b border-gray-200 rounded-t-lg">
      {/* Tool Selection */}
      <div className="flex items-center space-x-2">
        <button
          onClick={() => onToolChange('pen')}
          className={`p-2 rounded-md transition-colors ${
            canvasState.currentTool === 'pen'
              ? 'bg-sigma-blue text-white'
              : 'bg-white text-gray-600 hover:bg-gray-100'
          }`}
          title="Pen Tool"
        >
          <Pen className="w-5 h-5" />
        </button>
        
        <button
          onClick={() => onToolChange('eraser')}
          className={`p-2 rounded-md transition-colors ${
            canvasState.currentTool === 'eraser'
              ? 'bg-sigma-blue text-white'
              : 'bg-white text-gray-600 hover:bg-gray-100'
          }`}
          title="Eraser Tool"
        >
          <Eraser className="w-5 h-5" />
        </button>
      </div>

      {/* Color Picker (only for pen tool) */}
      {canvasState.currentTool === 'pen' && (
        <div className="flex items-center space-x-2">
          <Palette className="w-4 h-4 text-gray-600" />
          <div className="flex space-x-1">
            {STUDENT_COLORS.map((color) => (
              <button
                key={color}
                onClick={() => onColorChange(color)}
                className={`w-6 h-6 rounded-full border-2 transition-all ${
                  canvasState.currentColor === color
                    ? 'border-gray-800 scale-110'
                    : 'border-gray-300 hover:scale-105'
                }`}
                style={{ backgroundColor: color }}
                title={`Color: ${color}`}
              />
            ))}
          </div>
        </div>
      )}

      {/* Stroke Width */}
      <div className="flex items-center space-x-2">
        <span className="text-sm text-gray-600">Size:</span>
        <div className="flex space-x-1">
          {STROKE_WIDTHS.map((width) => (
            <button
              key={width}
              onClick={() => onWidthChange(width)}
              className={`w-8 h-8 rounded-md flex items-center justify-center transition-colors ${
                canvasState.currentWidth === width
                  ? 'bg-sigma-blue text-white'
                  : 'bg-white text-gray-600 hover:bg-gray-100'
              }`}
              title={`Stroke width: ${width}px`}
            >
              <div
                className="rounded-full bg-current"
                style={{
                  width: `${Math.min(width * 2, 16)}px`,
                  height: `${Math.min(width * 2, 16)}px`
                }}
              />
            </button>
          ))}
        </div>
      </div>

      {/* Actions */}
      <div className="flex items-center space-x-2 ml-auto">
        <button
          onClick={onUndo}
          disabled={!canUndo}
          className="p-2 rounded-md transition-colors disabled:opacity-50 disabled:cursor-not-allowed bg-white text-gray-600 hover:bg-gray-100 disabled:hover:bg-white"
          title="Undo Last Stroke"
        >
          <Undo className="w-5 h-5" />
        </button>
        
        <button
          onClick={onClear}
          className="p-2 rounded-md transition-colors bg-white text-red-600 hover:bg-red-50"
          title="Clear Canvas"
        >
          <RotateCcw className="w-5 h-5" />
        </button>
        
        {/* Online Status Indicator */}
        <div className={`flex items-center text-xs px-2 py-1 rounded ${
          isOnline ? 'bg-green-100 text-green-700' : 'bg-orange-100 text-orange-700'
        }`}>
          <div className={`w-2 h-2 rounded-full mr-1 ${
            isOnline ? 'bg-green-500' : 'bg-orange-500'
          }`} />
          {isOnline ? 'Synced' : 'Offline'}
        </div>
      </div>
    </div>
  );
};

export default CanvasToolbar;
```

---

## Part 5: Create Canvas Playback System

### Step 5.1: Create Playback Component
Create `src/components/canvas/CanvasPlayback.tsx`:

```typescript
import React, { useState, useEffect, useRef, useCallback } from 'react';
import { Play, Pause, RotateCcw, SkipBack, SkipForward } from 'lucide-react';
import { CanvasStroke, PlaybackState } from '../../types/canvas.types';

interface CanvasPlaybackProps {
  strokes: CanvasStroke[];
  width?: number;
  height?: number;
  className?: string;
}

const CanvasPlayback: React.FC<CanvasPlaybackProps> = ({ 
  strokes, 
  width = 800, 
  height = 400,
  className = '' 
}) => {
  const [playbackState, setPlaybackState] = useState<PlaybackState>({
    isPlaying: false,
    currentTime: 0,
    totalDuration: 0,
    playbackSpeed: 1,
    visibleStrokes: []
  });

  const animationRef = useRef<number>();
  const lastTimeRef = useRef<number>();

  // Calculate total duration and set up playback
  useEffect(() => {
    if (strokes.length === 0) return;

    const totalDuration = Math.max(...strokes.map(s => s.timestamp_ms));
    setPlaybackState(prev => ({ 
      ...prev, 
      totalDuration,
      currentTime: 0,
      visibleStrokes: []
    }));
  }, [strokes]);

  // Update visible strokes based on current time
  const updateVisibleStrokes = useCallback((currentTime: number) => {
    const visibleStrokes = strokes.filter(stroke => stroke.timestamp_ms <= currentTime);
    setPlaybackState(prev => ({ ...prev, currentTime, visibleStrokes }));
  }, [strokes]);

  // Animation loop
  const animate = useCallback((timestamp: number) => {
    if (!playbackState.isPlaying) return;

    if (lastTimeRef.current === undefined) {
      lastTimeRef.current = timestamp;
    }

    const deltaTime = (timestamp - lastTimeRef.current) * playbackState.playbackSpeed;
    const newTime = Math.min(playbackState.currentTime + deltaTime, playbackState.totalDuration);

    updateVisibleStrokes(newTime);

    if (newTime >= playbackState.totalDuration) {
      // Playback finished
      setPlaybackState(prev => ({ ...prev, isPlaying: false }));
      lastTimeRef.current = undefined;
    } else {
      lastTimeRef.current = timestamp;
      animationRef.current = requestAnimationFrame(animate);
    }
  }, [playbackState.isPlaying, playbackState.currentTime, playbackState.totalDuration, playbackState.playbackSpeed, updateVisibleStrokes]);

  // Start animation loop
  useEffect(() => {
    if (playbackState.isPlaying) {
      lastTimeRef.current = undefined;
      animationRef.current = requestAnimationFrame(animate);
    } else {
      if (animationRef.current) {
        cancelAnimationFrame(animationRef.current);
      }
    }

    return () => {
      if (animationRef.current) {
        cancelAnimationFrame(animationRef.current);
      }
    };
  }, [playbackState.isPlaying, animate]);

  // Play/Pause
  const togglePlayback = () => {
    setPlaybackState(prev => ({ ...prev, isPlaying: !prev.isPlaying }));
  };

  // Reset to beginning
  const resetPlayback = () => {
    setPlaybackState(prev => ({ 
      ...prev, 
      isPlaying: false, 
      currentTime: 0, 
      visibleStrokes: [] 
    }));
  };

  // Jump to time
  const jumpToTime = (time: number) => {
    const clampedTime = Math.max(0, Math.min(time, playbackState.totalDuration));
    updateVisibleStrokes(clampedTime);
  };

  // Speed control
  const changeSpeed = (speed: number) => {
    setPlaybackState(prev => ({ ...prev, playbackSpeed: speed }));
  };

  // Skip forward/backward
  const skip = (seconds: number) => {
    const newTime = playbackState.currentTime + (seconds * 1000);
    jumpToTime(newTime);
  };

  // Format time for display
  const formatTime = (ms: number) => {
    const seconds = Math.floor(ms / 1000);
    const minutes = Math.floor(seconds / 60);
    const remainingSeconds = seconds % 60;
    return `${minutes}:${remainingSeconds.toString().padStart(2, '0')}`;
  };

  if (strokes.length === 0) {
    return (
      <div className={`canvas-playback bg-gray-50 p-4 rounded-lg ${className}`}>
        <p className="text-gray-500 text-center">No drawing to replay</p>
      </div>
    );
  }

  return (
    <div className={`canvas-playback bg-white border border-gray-300 rounded-lg ${className}`}>
      {/* Canvas Display */}
      <div className="playback-canvas">
        <svg
          width={width}
          height={height}
          className="border border-gray-200"
          viewBox={`0 0 ${width} ${height}`}
        >
          {/* Grid background */}
          <defs>
            <pattern id="playback-grid" width="20" height="20" patternUnits="userSpaceOnUse">
              <path d="M 20 0 L 0 0 0 20" fill="none" stroke="#f0f0f0" strokeWidth="1"/>
            </pattern>
          </defs>
          <rect width="100%" height="100%" fill="url(#playback-grid)" />
          
          {/* Visible strokes */}
          {playbackState.visibleStrokes.map((stroke) => (
            <path
              key={stroke.id}
              d={stroke.stroke_data.d}
              stroke={stroke.tool_type === 'eraser' ? '#ffffff' : stroke.stroke_color}
              strokeWidth={stroke.stroke_width}
              fill="none"
              strokeLinecap="round"
              strokeLinejoin="round"
              style={{
                mixBlendMode: stroke.tool_type === 'eraser' ? 'difference' : 'normal'
              }}
            />
          ))}
        </svg>
      </div>

      {/* Controls */}
      <div className="playback-controls p-4 bg-gray-50">
        {/* Transport Controls */}
        <div className="flex items-center justify-center space-x-4 mb-4">
          <button
            onClick={() => skip(-10)}
            className="p-2 rounded-md bg-white text-gray-600 hover:bg-gray-100"
            title="Skip back 10s"
          >
            <SkipBack className="w-5 h-5" />
          </button>
          
          <button
            onClick={togglePlayback}
            className="p-3 rounded-full bg-sigma-blue text-white hover:bg-blue-700"
            title={playbackState.isPlaying ? 'Pause' : 'Play'}
          >
            {playbackState.isPlaying ? (
              <Pause className="w-6 h-6" />
            ) : (
              <Play className="w-6 h-6" />
            )}
          </button>
          
          <button
            onClick={() => skip(10)}
            className="p-2 rounded-md bg-white text-gray-600 hover:bg-gray-100"
            title="Skip forward 10s"
          >
            <SkipForward className="w-5 h-5" />
          </button>
          
          <button
            onClick={resetPlayback}
            className="p-2 rounded-md bg-white text-gray-600 hover:bg-gray-100"
            title="Reset to beginning"
          >
            <RotateCcw className="w-5 h-5" />
          </button>
        </div>

        {/* Timeline */}
        <div className="mb-4">
          <div className="flex items-center space-x-4">
            <span className="text-sm text-gray-600">
              {formatTime(playbackState.currentTime)}
            </span>
            
            <div className="flex-1">
              <input
                type="range"
                min={0}
                max={playbackState.totalDuration}
                value={playbackState.currentTime}
                onChange={(e) => jumpToTime(Number(e.target.value))}
                className="w-full h-2 bg-gray-200 rounded-lg appearance-none cursor-pointer"
                style={{
                  background: `linear-gradient(to right, #0066CC 0%, #0066CC ${(playbackState.currentTime / playbackState.totalDuration) * 100}%, #e5e7eb ${(playbackState.currentTime / playbackState.totalDuration) * 100}%, #e5e7eb 100%)`
                }}
              />
            </div>
            
            <span className="text-sm text-gray-600">
              {formatTime(playbackState.totalDuration)}
            </span>
          </div>
        </div>

        {/* Speed Control */}
        <div className="flex items-center justify-center space-x-2">
          <span className="text-sm text-gray-600">Speed:</span>
          {[0.5, 1, 1.5, 2].map(speed => (
            <button
              key={speed}
              onClick={() => changeSpeed(speed)}
              className={`px-3 py-1 rounded text-sm transition-colors ${
                playbackState.playbackSpeed === speed
                  ? 'bg-sigma-blue text-white'
                  : 'bg-white text-gray-600 hover:bg-gray-100'
              }`}
            >
              {speed}x
            </button>
          ))}
        </div>

        {/* Stats */}
        <div className="mt-4 pt-4 border-t border-gray-200">
          <div className="flex justify-center space-x-6 text-sm text-gray-600">
            <span>Strokes: {strokes.length}</span>
            <span>Visible: {playbackState.visibleStrokes.length}</span>
            <span>Duration: {formatTime(playbackState.totalDuration)}</span>
          </div>
        </div>
      </div>
    </div>
  );
};

export default CanvasPlayback;
```

---

## Part 6: Integrate Canvas into Lessons

### Step 6.1: Update LessonPage Component
Update `src/pages/LessonPage.tsx`:

```typescript
// Add these imports at the top
import CanvasWorkspace from '../components/canvas/CanvasWorkspace';

// Replace the lesson content section with:
{/* Lesson Content */}
<div className="p-6">
  {lesson.video_url && (
    <div className="mb-6">
      <h2 className="text-lg font-semibold mb-3">Video</h2>
      <div className="bg-gray-100 rounded-lg p-4 text-center">
        <p className="text-gray-600">
          Video player will be implemented in Phase 4
        </p>
        <p className="text-sm text-gray-500 mt-2">
          URL: {lesson.video_url}
        </p>
      </div>
    </div>
  )}

  {lesson.content_latex && (
    <div className="prose max-w-none mb-6">
      <h2 className="text-lg font-semibold mb-3">Instructions</h2>
      <div className="bg-gray-50 rounded-lg p-6">
        <div dangerouslySetInnerHTML={{ 
          __html: lesson.content_latex.replace(/\n/g, '<br/>') 
        }} />
      </div>
    </div>
  )}

  {/* Canvas Section */}
  {lesson.has_canvas && (
    <div className="mb-6">
      <div className="flex justify-between items-center mb-3">
        <h2 className="text-lg font-semibold">Your Canvas</h2>
        <span className="text-sm text-gray-500">
          {lesson.canvas_instructions || 'Show your work step by step'}
        </span>
      </div>
      <CanvasWorkspace 
        lessonId={lesson.id}
        className="w-full"
      />
    </div>
  )}

  {!lesson.content_latex && !lesson.video_url && !lesson.has_canvas && (
    <div className="text-center py-12 text-gray-500">
      <p>This lesson is under construction.</p>
    </div>
  )}
</div>
```

---

## Part 7: Create Teacher Canvas Review Page

### Step 7.1: Create Teacher Canvas Review Page
Create `src/pages/TeacherCanvasReview.tsx`:

```typescript
import React, { useEffect, useState } from 'react';
import { useParams } from 'react-router-dom';
import { canvasService } from '../services/canvasService';
import { CanvasSession, CanvasStroke } from '../types/canvas.types';
import CanvasPlayback from '../components/canvas/CanvasPlayback';
import Breadcrumb from '../components/Breadcrumb';
import { User, Clock, Calendar } from 'lucide-react';

interface StudentCanvasSession extends CanvasSession {
  user_name: string;
  strokes: CanvasStroke[];
}

const TeacherCanvasReview: React.FC = () => {
  const { lessonId } = useParams<{ lessonId: string }>();
  const [sessions, setSessions] = useState<StudentCanvasSession[]>([]);
  const [selectedSession, setSelectedSession] = useState<StudentCanvasSession | null>(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    if (lessonId) {
      loadStudentSessions();
    }
  }, [lessonId]);

  const loadStudentSessions = async () => {
    if (!lessonId) return;

    try {
      const studentSessions = await canvasService.getStudentSessions(lessonId);
      
      // Load strokes for each session
      const sessionsWithStrokes = await Promise.all(
        studentSessions.map(async (session) => {
          const strokes = await canvasService.getSessionStrokes(session.id);
          return { ...session, strokes };
        })
      );

      setSessions(sessionsWithStrokes);
      if (sessionsWithStrokes.length > 0) {
        setSelectedSession(sessionsWithStrokes[0]);
      }
    } catch (error) {
      console.error('Error loading student sessions:', error);
    } finally {
      setLoading(false);
    }
  };

  if (loading) {
    return (
      <div className="flex justify-center items-center min-h-screen">
        <div className="animate-spin rounded-full h-12 w-12 border-b-2 border-sigma-blue"></div>
      </div>
    );
  }

  return (
    <div className="max-w-7xl mx-auto px-4 py-8">
      <Breadcrumb items={[
        { label: 'Dashboard', path: '/dashboard' },
        { label: 'Student Canvas Review' }
      ]} />

      <div className="mb-8">
        <h1 className="text-3xl font-bold text-gray-800 mb-4">Student Canvas Review</h1>
        <p className="text-gray-600">
          Review and replay student work to understand their problem-solving process
        </p>
      </div>

      {sessions.length === 0 ? (
        <div className="text-center py-12 bg-white rounded-lg">
          <p className="text-gray-500">No student canvases found for this lesson.</p>
        </div>
      ) : (
        <div className="grid grid-cols-1 lg:grid-cols-4 gap-6">
          {/* Student List */}
          <div className="lg:col-span-1">
            <div className="bg-white rounded-lg shadow p-4">
              <h2 className="text-lg font-semibold text-gray-800 mb-4">
                Students ({sessions.length})
              </h2>
              <div className="space-y-2">
                {sessions.map((session) => (
                  <button
                    key={session.id}
                    onClick={() => setSelectedSession(session)}
                    className={`w-full p-3 text-left rounded-lg transition-colors ${
                      selectedSession?.id === session.id
                        ? 'bg-sigma-blue text-white'
                        : 'hover:bg-gray-50 text-gray-700'
                    }`}
                  >
                    <div className="flex items-center space-x-2">
                      <User className="w-4 h-4" />
                      <span className="font-medium">{session.user_name}</span>
                    </div>
                    <div className="mt-1 text-sm opacity-75">
                      <div className="flex items-center space-x-2">
                        <Calendar className="w-3 h-3" />
                        <span>{new Date(session.updated_at).toLocaleDateString()}</span>
                      </div>
                      <div className="flex items-center space-x-2 mt-1">
                        <Clock className="w-3 h-3" />
                        <span>{session.strokes.length} strokes</span>
                      </div>
                    </div>
                  </button>
                ))}
              </div>
            </div>
          </div>

          {/* Canvas Playback */}
          <div className="lg:col-span-3">
            {selectedSession ? (
              <div className="bg-white rounded-lg shadow">
                <div className="p-6 border-b">
                  <h2 className="text-xl font-semibold text-gray-800">
                    {selectedSession.user_name}'s Work
                  </h2>
                  <p className="text-gray-600 mt-1">
                    Canvas created: {new Date(selectedSession.created_at).toLocaleString()}
                  </p>
                  <p className="text-gray-600">
                    Last updated: {new Date(selectedSession.updated_at).toLocaleString()}
                  </p>
                </div>
                
                <div className="p-6">
                  <CanvasPlayback
                    strokes={selectedSession.strokes}
                    width={800}
                    height={400}
                    className="w-full"
                  />
                </div>

                {/* Analysis */}
                <div className="p-6 border-t bg-gray-50">
                  <h3 className="text-lg font-semibold text-gray-800 mb-4">Analysis</h3>
                  <div className="grid grid-cols-2 md:grid-cols-4 gap-4 text-sm">
                    <div className="bg-white p-3 rounded">
                      <div className="text-gray-600">Total Strokes</div>
                      <div className="text-2xl font-bold text-gray-800">
                        {selectedSession.strokes.length}
                      </div>
                    </div>
                    <div className="bg-white p-3 rounded">
                      <div className="text-gray-600">Time Spent</div>
                      <div className="text-2xl font-bold text-gray-800">
                        {Math.floor((selectedSession.strokes.length > 0 
                          ? Math.max(...selectedSession.strokes.map(s => s.timestamp_ms))
                          : 0) / 60000)}m
                      </div>
                    </div>
                    <div className="bg-white p-3 rounded">
                      <div className="text-gray-600">Erasures</div>
                      <div className="text-2xl font-bold text-gray-800">
                        {selectedSession.strokes.filter(s => s.tool_type === 'eraser').length}
                      </div>
                    </div>
                    <div className="bg-white p-3 rounded">
                      <div className="text-gray-600">Colors Used</div>
                      <div className="text-2xl font-bold text-gray-800">
                        {new Set(selectedSession.strokes.map(s => s.stroke_color)).size}
                      </div>
                    </div>
                  </div>
                </div>
              </div>
            ) : (
              <div className="bg-white rounded-lg shadow p-6 text-center">
                <p className="text-gray-500">Select a student to view their canvas</p>
              </div>
            )}
          </div>
        </div>
      )}
    </div>
  );
};

export default TeacherCanvasReview;
```

---

## Part 8: Update Routes and Dependencies

### Step 8.1: Install Required Dependencies
```bash
npm install lucide-react
```

### Step 8.2: Update App.tsx with New Routes
Add the teacher canvas review route to `src/App.tsx`:

```typescript
// Add import
import TeacherCanvasReview from './pages/TeacherCanvasReview';

// Add route inside the Routes component
<Route
  path="/lessons/:lessonId/canvas-review"
  element={
    <ProtectedRoute allowedRoles={['teacher', 'admin', 'super_admin']}>
      <Layout><TeacherCanvasReview /></Layout>
    </ProtectedRoute>
  }
/>
```

---

## Part 9: Test Your Implementation

### Step 9.1: Test Canvas Drawing
1. Start your development server: `npm start`
2. Navigate to a lesson with `has_canvas = true`
3. Test drawing with different tools and colors
4. Verify strokes are saved (check Supabase canvas_strokes table)
5. Test offline functionality (disconnect network, draw, reconnect)

### Step 9.2: Test Playback
1. As a teacher, navigate to `/lessons/[lesson-id]/canvas-review`
2. Select a student who has drawn on canvas
3. Test playback controls (play, pause, speed, timeline)
4. Verify stroke timing is accurate

### Step 9.3: Verify Database
In Supabase:
- Check `canvas_sessions` table for created sessions
- Check `canvas_strokes` table for saved strokes with timestamps
- Verify RLS policies prevent cross-user access

---

## Part 10: Deploy and Commit

### Step 10.1: Commit Changes
```bash
git add .
git commit -m "feat: Add SVG canvas system with drawing tools and playback"
git push
```

### Step 10.2: Verify Production
Test on your live Vercel deployment to ensure:
- Canvas works on touch devices
- Offline storage functions correctly
- Teacher playback is smooth

---

## Troubleshooting

**Canvas not drawing?**
- Check browser console for errors
- Verify SVG event handlers are attached
- Test on different devices/browsers

**Strokes not saving?**
- Check network tab for API calls
- Verify Supabase RLS policies
- Test IndexedDB storage in offline mode

**Playback not working?**
- Ensure strokes have proper timestamps
- Check stroke ordering in database
- Verify animation frame loop

---

## What's Next?

**Phase 3 Complete!** ✅ You now have:
- SVG-based canvas with drawing tools
- Stroke recording with timestamps  
- Offline storage with sync
- Teacher playback and review
- Integration with lesson structure

**Phase 4 Preview:**
- Advanced canvas features (shapes, text)
- Group canvases and collaboration
- Export and sharing capabilities
- Mobile app optimization

This implementation provides the core "Where Every Step Counts" functionality - every stroke is recorded with timing for complete teacher insight into student problem-solving processes.