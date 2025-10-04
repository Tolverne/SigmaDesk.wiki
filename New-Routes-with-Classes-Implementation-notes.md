# Class-Aware URL Architecture - Complete Implementation Plan

## Executive Summary

**Problem**: Teachers viewing lessons don't have explicit class context in the URL, causing fragile auto-resolution logic that fails when teachers have multiple classes for the same course.

**Solution**: Add class selection step and include `classId` in URL structure for explicit context.

**Estimated Time**: 3-4 hours focused work

---

## Phase 1: Route Structure Changes

### Current Routes
```
/courses/:courseId/topics/:topicId/lessons/:lessonId
/courses/:courseId/lessons/:lessonId (direct lesson access)
```

### New Routes
```
# Teachers must select class first
/courses/:courseId/classes                           (NEW: class selector)
/courses/:courseId/classes/:classId/topics/:topicId  (class-aware topic view)
/courses/:courseId/classes/:classId/lessons/:lessonId (class-aware lesson)

# Students auto-redirect to their class
/courses/:courseId/lessons/:lessonId                 (redirects to class-aware URL)
```

### Files to Update

**`src/App.tsx` or your router config file**
```typescript
// Add new routes
<Route path="/courses/:courseId/classes" element={<ClassSelector />} />
<Route path="/courses/:courseId/classes/:classId/topics/:topicId" element={<TopicView />} />
<Route path="/courses/:courseId/classes/:classId/lessons/:lessonId" element={<LessonPage />} />

// Keep student auto-redirect route
<Route path="/courses/:courseId/lessons/:lessonId" element={<LessonRedirect />} />
```

---

## Phase 2: New Components

### 2.1 ClassSelector Component

**Purpose**: Shows teacher their classes for a course, allows selection

**File**: `src/pages/courses/ClassSelector.tsx`

```typescript
import { useParams, useNavigate } from 'react-router-dom';
import { useEffect, useState } from 'react';
import { useAuth } from '../../contexts/AuthContext';
import { supabase } from '../../utils/supabase';

interface ClassWithStats {
  id: string;
  name: string;
  display_name: string | null;
  student_count: number;
  is_primary: boolean;
}

export default function ClassSelector() {
  const { courseId } = useParams<{ courseId: string }>();
  const { user, profile } = useAuth();
  const navigate = useNavigate();
  
  const [classes, setClasses] = useState<ClassWithStats[]>([]);
  const [loading, setLoading] = useState(true);
  const [courseName, setCourseName] = useState('');

  useEffect(() => {
    loadClasses();
  }, [courseId, user?.id]);

  const loadClasses = async () => {
    if (!courseId || !user?.id) return;
    
    try {
      // Get course name
      const { data: course } = await supabase
        .from('courses')
        .select('title')
        .eq('id', courseId)
        .single();
      
      if (course) setCourseName(course.title);

      // Get teacher's classes for this course
      const { data: classTeachers, error } = await supabase
        .from('class_teachers')
        .select(`
          is_primary,
          classes (
            id,
            name,
            display_name,
            course_id
          )
        `)
        .eq('user_id', user.id)
        .eq('classes.course_id', courseId);

      if (error) throw error;

      // Get student counts for each class
      const classIds = (classTeachers || [])
        .map((ct: any) => ct.classes?.id)
        .filter(Boolean);

      const { data: enrollments } = await supabase
        .from('enrollments')
        .select('class_id')
        .in('class_id', classIds);

      const countMap = (enrollments || []).reduce((acc: any, e: any) => {
        acc[e.class_id] = (acc[e.class_id] || 0) + 1;
        return acc;
      }, {} as Record<string, number>);

      const classList = (classTeachers || [])
        .filter((ct: any) => ct.classes)
        .map((ct: any) => ({
          id: ct.classes.id,
          name: ct.classes.name,
          display_name: ct.classes.display_name,
          student_count: countMap[ct.classes.id] || 0,
          is_primary: ct.is_primary || false,
        }));

      setClasses(classList);
    } catch (err) {
      console.error('Failed to load classes:', err);
    } finally {
      setLoading(false);
    }
  };

  const handleSelectClass = (classId: string) => {
    // Navigate to course topics view with class context
    navigate(`/courses/${courseId}/classes/${classId}/topics`);
  };

  if (loading) {
    return <div className="flex justify-center py-12">Loading classes...</div>;
  }

  if (classes.length === 0) {
    return (
      <div className="max-w-2xl mx-auto py-12 px-4">
        <h1 className="text-2xl font-bold mb-4">No Classes Assigned</h1>
        <p className="text-gray-600">
          You are not assigned to any classes for this course. 
          Contact your administrator to be assigned to a class.
        </p>
      </div>
    );
  }

  return (
    <div className="max-w-4xl mx-auto py-8 px-4">
      <h1 className="text-3xl font-bold mb-2">{courseName}</h1>
      <p className="text-gray-600 mb-8">Select a class to continue</p>

      <div className="grid gap-4 md:grid-cols-2">
        {classes.map((cls) => (
          <button
            key={cls.id}
            onClick={() => handleSelectClass(cls.id)}
            className="text-left p-6 border border-gray-200 rounded-lg hover:border-sigma-blue hover:bg-blue-50 transition-all"
          >
            <div className="flex items-start justify-between">
              <div>
                <h3 className="text-xl font-semibold mb-1">
                  {cls.display_name || cls.name}
                </h3>
                {cls.display_name && (
                  <p className="text-sm text-gray-500 mb-2">{cls.name}</p>
                )}
                <p className="text-gray-600">
                  {cls.student_count} {cls.student_count === 1 ? 'student' : 'students'}
                </p>
              </div>
              {cls.is_primary && (
                <span className="text-xs bg-yellow-100 text-yellow-800 px-2 py-1 rounded">
                  Primary
                </span>
              )}
            </div>
          </button>
        ))}
      </div>
    </div>
  );
}
```

### 2.2 LessonRedirect Component

**Purpose**: Auto-redirects students to class-aware lesson URL

**File**: `src/pages/lessons/LessonRedirect.tsx`

```typescript
import { useEffect, useState } from 'react';
import { useParams, useNavigate } from 'react-router-dom';
import { useAuth } from '../../contexts/AuthContext';
import { supabase } from '../../utils/supabase';

export default function LessonRedirect() {
  const { courseId, lessonId } = useParams<{ courseId: string; lessonId: string }>();
  const { user, profile } = useAuth();
  const navigate = useNavigate();
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    redirectToClassAwareUrl();
  }, [courseId, lessonId, user?.id, profile?.role]);

  const redirectToClassAwareUrl = async () => {
    if (!user?.id || !lessonId) return;

    // Teachers should go through class selector
    if (profile?.role === 'teacher') {
      // Get course_id from lesson if not in URL
      let resolvedCourseId = courseId;
      if (!resolvedCourseId) {
        const { data } = await supabase
          .from('lessons')
          .select('topic_id, topics(course_id)')
          .eq('id', lessonId)
          .single();
        resolvedCourseId = (data as any)?.topics?.course_id;
      }
      
      if (resolvedCourseId) {
        navigate(`/courses/${resolvedCourseId}/classes`);
      } else {
        setError('Could not determine course for this lesson.');
      }
      return;
    }

    // Students: auto-resolve their class
    try {
      const { data, error } = await supabase.rpc('get_student_class_for_lesson', {
        student_user_id: user.id,
        lesson_id_param: lessonId,
      });

      if (error) throw error;

      if (!data) {
        setError('You are not enrolled in a class for this lesson.');
        return;
      }

      // Get course_id
      const { data: lesson } = await supabase
        .from('lessons')
        .select('topic_id, topics(course_id)')
        .eq('id', lessonId)
        .single();

      const resolvedCourseId = (lesson as any)?.topics?.course_id;
      
      if (resolvedCourseId) {
        navigate(`/courses/${resolvedCourseId}/classes/${data}/lessons/${lessonId}`, { replace: true });
      }
    } catch (err: any) {
      console.error('Redirect error:', err);
      setError('Failed to load lesson. Please try again.');
    }
  };

  if (error) {
    return (
      <div className="max-w-2xl mx-auto py-12 px-4">
        <h1 className="text-2xl font-bold text-red-600 mb-4">Error</h1>
        <p className="text-gray-700">{error}</p>
      </div>
    );
  }

  return (
    <div className="flex items-center justify-center py-12">
      <div className="text-center">
        <div className="animate-spin rounded-full h-12 w-12 border-b-2 border-sigma-blue mx-auto mb-4"></div>
        <p className="text-gray-600">Loading lesson...</p>
      </div>
    </div>
  );
}
```

---

## Phase 3: Update Existing Components

### 3.1 LessonPage Component

**File**: `src/pages/lessons/LessonPage.tsx`

**Changes**:
- Extract `classId` from URL params
- Pass `classId` to CanvasSlot components
- Update breadcrumbs to show class context

```typescript
// At the top of the component
const { courseId, classId, lessonId } = useParams<{ 
  courseId: string; 
  classId: string; 
  lessonId: string; 
}>();

// Pass classId down to SectionRenderer or CanvasSlot
<SectionRenderer
  lessonId={lessonId}
  classId={classId}  // NEW
  bodyHtml={section.bodyHtml}
  slotStart={slotStart}
/>
```

### 3.2 SectionRenderer Component

**File**: `src/components/lesson/SectionRenderer.tsx`

**Changes**:
- Accept `classId` prop
- Pass it to CanvasSlot

```typescript
type Props = {
  lessonId: string;
  classId?: string;  // NEW
  bodyHtml: string;
  slotStart?: number;
};

export function SectionRenderer({ bodyHtml, lessonId, classId, slotStart = 0 }: Props) {
  // ... existing code ...

  return (
    <div className="section">
      {tokens.map((t, i) => {
        if (t.html !== undefined) return <MathBlock key={`h-${i}`} html={t.html} />;

        const slotIndex = slotStart + (slotOffset++);
        const canvasType = t.type === 'student' ? 'student' : 'class';
        
        return (
          <CanvasSlot
            key={`c-${i}`}
            lessonId={lessonId}
            slotIndex={slotIndex}
            canvasType={canvasType}
            classId={classId}  // NEW: pass through
            className="mb-2"
          />
        );
      })}
    </div>
  );
}
```

### 3.3 CanvasSlot Component

**File**: `src/components/canvas/CanvasSlot.tsx`

**Changes**:
- Remove auto-resolution logic
- Use `classId` prop directly
- Simplify the component significantly

```typescript
// REMOVE these effects and state:
// - classIdLoading state
// - resolvedClassId state  
// - The entire useEffect that calls getClassIdForLessonAndUser

// SIMPLIFY the resolveCanvasViewForUser call:
const v = await resolveCanvasViewForUser({
  lessonId,
  slotIndex,
  canvasType,
  viewerUserId: uid,
  viewerRole,
  classId: classId,  // Use prop directly, no resolution needed
});
```

### 3.4 Navigation Links

**Update all navigation links to include classId**

Common places:
- Course cards ("Continue Learning" buttons)
- Topic lists
- Lesson lists
- Breadcrumbs
- "Next Lesson" / "Previous Lesson" buttons

**Example - Course Card**:
```typescript
// OLD
<Link to={`/courses/${course.id}/lessons/${lastLessonId}`}>
  Continue Learning
</Link>

// NEW - For teachers, go to class selector
<Link to={`/courses/${course.id}/classes`}>
  Continue Learning
</Link>

// NEW - For students, use redirect (which will auto-add class)
<Link to={`/courses/${course.id}/lessons/${lastLessonId}`}>
  Continue Learning
</Link>
```

---

## Phase 4: Code Cleanup

### Remove Unused Functions

**File**: `src/services/canvasService.ts`

**DELETE these functions** (no longer needed):
```typescript
- getTeacherClassForLesson
- getClassIdForLessonAndUser
```

**SIMPLIFY `resolveCanvasViewForUser`**:
```typescript
// For teachers viewing class canvas without classId, just return null immediately
if (canvasType === 'class' && viewerRole === 'teacher' && !classId) {
  console.warn('[resolver] Teacher viewing class canvas without classId in URL');
  return null;
}
```

---

## Phase 5: UI Enhancements (Optional but Recommended)

### 5.1 Class Context Indicator

Add a visual indicator showing which class the teacher is currently viewing.

**File**: Create `src/components/layout/ClassContextBanner.tsx`

```typescript
import { useParams } from 'react-router-dom';
import { useEffect, useState } from 'react';
import { supabase } from '../../utils/supabase';

export default function ClassContextBanner() {
  const { classId } = useParams<{ classId: string }>();
  const [className, setClassName] = useState('');

  useEffect(() => {
    if (!classId) return;
    
    supabase
      .from('classes')
      .select('name, display_name')
      .eq('id', classId)
      .single()
      .then(({ data }) => {
        if (data) {
          setClassName(data.display_name || data.name);
        }
      });
  }, [classId]);

  if (!classId || !className) return null;

  return (
    <div className="bg-sigma-blue text-white py-2 px-4 text-sm">
      Teaching: <span className="font-semibold">{className}</span>
    </div>
  );
}
```

### 5.2 Class Switcher Dropdown

Allow teachers to quickly switch classes without going back to selector.

Add to the top navigation bar - a dropdown showing current class with quick switch options.

---

## Phase 6: Testing Checklist

### Teacher Flow
- [ ] Teacher clicks course → sees class selector
- [ ] Class selector shows all assigned classes with student counts
- [ ] Clicking a class navigates to class-aware topics/lessons
- [ ] URL contains `/classes/:classId/`
- [ ] Class canvas slots display correctly
- [ ] Teacher can create/edit class canvases
- [ ] Breadcrumbs show class context
- [ ] Teacher with multiple classes can access all of them

### Student Flow
- [ ] Student clicks lesson → auto-redirects to class-aware URL
- [ ] URL contains their class ID
- [ ] Student canvases work (read/write)
- [ ] Class canvases work (read-only)
- [ ] No errors in console

### Edge Cases
- [ ] Teacher not assigned to any class → clear error message
- [ ] Student not enrolled → clear error message
- [ ] Direct link to old URL format → redirects appropriately
- [ ] Switching between classes → state resets correctly

---

## Phase 7: Migration Considerations

### Bookmarks and Saved Links

Users may have old URLs bookmarked. Add a catch-all redirect:

```typescript
// In router config
<Route 
  path="/courses/:courseId/lessons/:lessonId" 
  element={<LessonRedirect />} 
/>

// This handles both old bookmarks and new student access
```

### Existing User Sessions

No special migration needed - users will naturally flow through the new routes on next visit.

---

## Implementation Order (Recommended)

1. **Phase 2.1**: Create ClassSelector component
2. **Phase 1**: Update routes in App.tsx
3. **Phase 2.2**: Create LessonRedirect component  
4. **Phase 3.1-3.3**: Update LessonPage → SectionRenderer → CanvasSlot chain
5. **Phase 3.4**: Update navigation links throughout app
6. **Phase 4**: Remove old auto-resolution code
7. **Phase 5**: Add UI enhancements (optional)
8. **Phase 6**: Test thoroughly

---

## Files Summary

### New Files
- `src/pages/courses/ClassSelector.tsx`
- `src/pages/lessons/LessonRedirect.tsx`
- `src/components/layout/ClassContextBanner.tsx` (optional)

### Modified Files
- `src/App.tsx` (or router config)
- `src/pages/lessons/LessonPage.tsx`
- `src/components/lesson/SectionRenderer.tsx`
- `src/components/canvas/CanvasSlot.tsx`
- `src/services/canvasService.ts` (cleanup)
- Any files with navigation links to lessons

### Deleted Functions
- `getTeacherClassForLesson()` in canvasService.ts
- `getClassIdForLessonAndUser()` in canvasService.ts
- Auto-resolution logic in CanvasSlot

---

## Expected Benefits

1. **Clarity**: URL explicitly shows which class context you're in
2. **Reliability**: No more guessing which class to use
3. **Simplicity**: Less complex resolution logic
4. **UX**: Teachers can easily manage multiple classes
5. **Debuggability**: Issues are easier to trace with explicit context
6. **Shareability**: Teachers can share class-specific lesson links

---

## Notes for Implementation

- Keep the RPC functions (`is_teacher_for_class`, `get_student_class_for_lesson`) - they're still useful
- The `class_id` column in `canvas_sessions` table is already set up correctly
- All RLS policies should continue working as-is
- This change is mostly frontend routing - backend is already ready

---

## Quick Start Command for Next Session

"I need to implement class-aware URLs in my React app. I have a detailed implementation plan. Let's start with Phase 2.1: creating the ClassSelector component. Here's what I need..."