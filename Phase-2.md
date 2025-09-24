# SigmaDesk - Phase 2: Course Structure & Navigation
## Complete Implementation Guide

---

## Phase 2 Overview

**What We're Building:**
- Hierarchical course structure (Courses → Topics → Lessons)
- Course browsing interface
- Topic/lesson navigation
- Progress tracking
- Enrollment system

**Time Estimate:** 3-4 hours for full implementation

**End Result:** Users can browse courses, enroll, navigate through topics and lessons, with progress tracking

---

## Part 1: Database Schema Setup

### Step 1.1: Create Course Structure Tables

Go to Supabase SQL Editor and run this complete schema:

```sql
-- Create courses table
CREATE TABLE courses (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    title TEXT NOT NULL,
    description TEXT,
    thumbnail_url TEXT,
    organization_id UUID REFERENCES organizations(id),
    created_by UUID REFERENCES auth.users(id),
    is_published BOOLEAN DEFAULT false,
    display_order INTEGER DEFAULT 0,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Create topics table
CREATE TABLE topics (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    course_id UUID REFERENCES courses(id) ON DELETE CASCADE,
    title TEXT NOT NULL,
    description TEXT,
    display_order INTEGER DEFAULT 0,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Create lessons table
CREATE TABLE lessons (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    topic_id UUID REFERENCES topics(id) ON DELETE CASCADE,
    title TEXT NOT NULL,
    description TEXT,
    content_latex TEXT,
    video_url TEXT,
    estimated_minutes INTEGER DEFAULT 15,
    display_order INTEGER DEFAULT 0,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Create enrollments table
CREATE TABLE enrollments (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES auth.users(id) ON DELETE CASCADE,
    course_id UUID REFERENCES courses(id) ON DELETE CASCADE,
    enrolled_at TIMESTAMPTZ DEFAULT NOW(),
    completed_at TIMESTAMPTZ,
    UNIQUE(user_id, course_id)
);

-- Create progress tracking table
CREATE TABLE user_progress (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES auth.users(id) ON DELETE CASCADE,
    lesson_id UUID REFERENCES lessons(id) ON DELETE CASCADE,
    started_at TIMESTAMPTZ DEFAULT NOW(),
    completed_at TIMESTAMPTZ,
    time_spent_seconds INTEGER DEFAULT 0,
    is_completed BOOLEAN DEFAULT false,
    UNIQUE(user_id, lesson_id)
);

-- Create indexes for performance
CREATE INDEX idx_topics_course_id ON topics(course_id);
CREATE INDEX idx_lessons_topic_id ON lessons(topic_id);
CREATE INDEX idx_enrollments_user_id ON enrollments(user_id);
CREATE INDEX idx_enrollments_course_id ON enrollments(course_id);
CREATE INDEX idx_user_progress_user_id ON user_progress(user_id);
CREATE INDEX idx_user_progress_lesson_id ON user_progress(lesson_id);

-- Enable RLS
ALTER TABLE courses ENABLE ROW LEVEL SECURITY;
ALTER TABLE topics ENABLE ROW LEVEL SECURITY;
ALTER TABLE lessons ENABLE ROW LEVEL SECURITY;
ALTER TABLE enrollments ENABLE ROW LEVEL SECURITY;
ALTER TABLE user_progress ENABLE ROW LEVEL SECURITY;
```

### Step 1.2: Create RLS Policies

Run these policies to secure the data:

```sql
-- Courses policies
CREATE POLICY "Anyone can view published courses" ON courses
    FOR SELECT USING (is_published = true);

CREATE POLICY "Teachers and admins can manage courses" ON courses
    FOR ALL USING (
        EXISTS (
            SELECT 1 FROM user_profiles
            WHERE id = auth.uid()
            AND role IN ('teacher', 'admin', 'super_admin')
        )
    );

-- Topics policies
CREATE POLICY "View topics for accessible courses" ON topics
    FOR SELECT USING (
        EXISTS (
            SELECT 1 FROM courses
            WHERE courses.id = topics.course_id
            AND (
                courses.is_published = true
                OR EXISTS (
                    SELECT 1 FROM user_profiles
                    WHERE id = auth.uid()
                    AND role IN ('teacher', 'admin', 'super_admin')
                )
            )
        )
    );

-- Lessons policies  
CREATE POLICY "View lessons for accessible topics" ON lessons
    FOR SELECT USING (
        EXISTS (
            SELECT 1 FROM topics
            JOIN courses ON courses.id = topics.course_id
            WHERE topics.id = lessons.topic_id
            AND (
                courses.is_published = true
                OR EXISTS (
                    SELECT 1 FROM user_profiles
                    WHERE id = auth.uid()
                    AND role IN ('teacher', 'admin', 'super_admin')
                )
            )
        )
    );

-- Enrollments policies
CREATE POLICY "Users can view their own enrollments" ON enrollments
    FOR SELECT USING (user_id = auth.uid());

CREATE POLICY "Users can enroll themselves" ON enrollments
    FOR INSERT WITH CHECK (user_id = auth.uid());

CREATE POLICY "Teachers can view and manage all enrollments" ON enrollments
    FOR ALL USING (
        EXISTS (
            SELECT 1 FROM user_profiles
            WHERE id = auth.uid()
            AND role IN ('teacher', 'admin', 'super_admin')
        )
    );

-- Progress policies
CREATE POLICY "Users can view their own progress" ON user_progress
    FOR SELECT USING (user_id = auth.uid());

CREATE POLICY "Users can update their own progress" ON user_progress
    FOR ALL USING (user_id = auth.uid());

CREATE POLICY "Teachers can view all progress" ON user_progress
    FOR SELECT USING (
        EXISTS (
            SELECT 1 FROM user_profiles
            WHERE id = auth.uid()
            AND role IN ('teacher', 'admin', 'super_admin')
        )
    );
```

### Step 1.3: Create Sample Data

Run this to create demo courses:

```sql
-- Get the Demo School organization ID
DO $$
DECLARE
    org_id UUID;
    math_course_id UUID;
    science_course_id UUID;
    algebra_topic_id UUID;
    geometry_topic_id UUID;
    physics_topic_id UUID;
    chemistry_topic_id UUID;
BEGIN
    -- Get organization ID
    SELECT id INTO org_id FROM organizations WHERE name = 'Demo School' LIMIT 1;
    
    -- Create Mathematics Course
    INSERT INTO courses (id, title, description, organization_id, is_published, display_order)
    VALUES (
        gen_random_uuid(),
        'Mathematics Grade 10',
        'Comprehensive mathematics course covering algebra, geometry, and trigonometry',
        org_id,
        true,
        1
    ) RETURNING id INTO math_course_id;
    
    -- Create Science Course
    INSERT INTO courses (id, title, description, organization_id, is_published, display_order)
    VALUES (
        gen_random_uuid(),
        'Science Grade 10', 
        'Integrated science course covering physics, chemistry, and biology fundamentals',
        org_id,
        true,
        2
    ) RETURNING id INTO science_course_id;
    
    -- Create Topics for Mathematics
    INSERT INTO topics (id, course_id, title, description, display_order)
    VALUES 
        (gen_random_uuid(), math_course_id, 'Algebra Basics', 'Introduction to algebraic concepts and operations', 1)
        RETURNING id INTO algebra_topic_id;
    
    INSERT INTO topics (id, course_id, title, description, display_order)
    VALUES
        (gen_random_uuid(), math_course_id, 'Geometry Fundamentals', 'Basic geometric shapes and properties', 2)
        RETURNING id INTO geometry_topic_id;
    
    INSERT INTO topics (course_id, title, description, display_order)
    VALUES
        (math_course_id, 'Trigonometry', 'Introduction to trigonometric functions', 3);
    
    -- Create Topics for Science
    INSERT INTO topics (id, course_id, title, description, display_order)
    VALUES
        (gen_random_uuid(), science_course_id, 'Physics: Motion and Forces', 'Understanding motion, speed, and forces', 1)
        RETURNING id INTO physics_topic_id;
    
    INSERT INTO topics (id, course_id, title, description, display_order)
    VALUES
        (gen_random_uuid(), science_course_id, 'Chemistry: Matter and Atoms', 'Introduction to matter, atoms, and molecules', 2)
        RETURNING id INTO chemistry_topic_id;
    
    -- Create Lessons for Algebra
    INSERT INTO lessons (topic_id, title, description, content_latex, estimated_minutes, display_order)
    VALUES
        (algebra_topic_id, 'Introduction to Variables', 'Understanding what variables are and how to use them', 
         'A variable is a symbol that represents an unknown value. For example, in the expression $x + 5 = 10$, the variable $x$ represents the number 5.', 
         20, 1),
        (algebra_topic_id, 'Solving Linear Equations', 'Step-by-step methods for solving equations',
         'To solve $2x + 3 = 11$:\n1. Subtract 3 from both sides: $2x = 8$\n2. Divide by 2: $x = 4$',
         30, 2),
        (algebra_topic_id, 'Working with Expressions', 'Simplifying and evaluating algebraic expressions',
         'Simplify expressions by combining like terms: $3x + 2y + 5x - y = 8x + y$',
         25, 3);
    
    -- Create Lessons for Geometry
    INSERT INTO lessons (topic_id, title, description, content_latex, estimated_minutes, display_order)
    VALUES
        (geometry_topic_id, 'Points, Lines, and Angles', 'Basic geometric elements',
         'A point has no dimension, a line extends infinitely in both directions, and an angle is formed by two rays sharing a common endpoint.',
         15, 1),
        (geometry_topic_id, 'Triangles and Their Properties', 'Types of triangles and their characteristics',
         'The sum of angles in any triangle is always $180°$. A right triangle has one $90°$ angle.',
         25, 2);
    
    -- Create Lessons for Physics
    INSERT INTO lessons (topic_id, title, description, content_latex, estimated_minutes, display_order)
    VALUES
        (physics_topic_id, 'Speed and Velocity', 'Understanding motion measurements',
         'Speed is calculated as $v = \\frac{d}{t}$ where $d$ is distance and $t$ is time.',
         20, 1),
        (physics_topic_id, 'Newton''s Laws of Motion', 'The three fundamental laws of motion',
         'First Law: An object at rest stays at rest unless acted upon by a force.',
         30, 2);
    
    -- Create Lessons for Chemistry
    INSERT INTO lessons (topic_id, title, description, content_latex, estimated_minutes, display_order)
    VALUES
        (chemistry_topic_id, 'Atoms and Elements', 'Building blocks of matter',
         'An atom consists of protons, neutrons, and electrons. The number of protons defines the element.',
         25, 1),
        (chemistry_topic_id, 'The Periodic Table', 'Organization of elements',
         'Elements are arranged by atomic number and grouped by similar properties.',
         20, 2);
END $$;

-- Verify data was created
SELECT 
    c.title as course,
    COUNT(DISTINCT t.id) as topic_count,
    COUNT(DISTINCT l.id) as lesson_count
FROM courses c
LEFT JOIN topics t ON t.course_id = c.id
LEFT JOIN lessons l ON l.topic_id = t.id
GROUP BY c.id, c.title;
```

---

## Part 2: Create TypeScript Types

### Step 2.1: Create Type Definitions

Create `src/types/course.types.ts`:

```typescript
export interface Course {
  id: string;
  title: string;
  description: string | null;
  thumbnail_url: string | null;
  organization_id: string | null;
  is_published: boolean;
  display_order: number;
  created_at: string;
  updated_at: string;
  topic_count?: number;
  lesson_count?: number;
  is_enrolled?: boolean;
  progress_percentage?: number;
}

export interface Topic {
  id: string;
  course_id: string;
  title: string;
  description: string | null;
  display_order: number;
  created_at: string;
  updated_at: string;
  lessons?: Lesson[];
  lesson_count?: number;
  completed_lesson_count?: number;
}

export interface Lesson {
  id: string;
  topic_id: string;
  title: string;
  description: string | null;
  content_latex: string | null;
  video_url: string | null;
  estimated_minutes: number;
  display_order: number;
  created_at: string;
  updated_at: string;
  is_completed?: boolean;
  progress?: UserProgress;
}

export interface Enrollment {
  id: string;
  user_id: string;
  course_id: string;
  enrolled_at: string;
  completed_at: string | null;
}

export interface UserProgress {
  id: string;
  user_id: string;
  lesson_id: string;
  started_at: string;
  completed_at: string | null;
  time_spent_seconds: number;
  is_completed: boolean;
}
```

---

## Part 3: Create Course Service

### Step 3.1: Create Course Service

Create `src/services/courseService.ts`:

```typescript
import { supabase } from '../utils/supabase';
import { Course, Topic, Lesson, Enrollment, UserProgress } from '../types/course.types';

export const courseService = {
  // Fetch all published courses
  async getCourses(): Promise<Course[]> {
    const { data, error } = await supabase
      .from('courses')
      .select(`
        *,
        topics:topics(count),
        enrollments:enrollments!left(count)
      `)
      .eq('is_published', true)
      .order('display_order');

    if (error) throw error;
    return data || [];
  },

  // Get course details with topics and lessons
  async getCourseDetails(courseId: string) {
    const { data, error } = await supabase
      .from('courses')
      .select(`
        *,
        topics (
          *,
          lessons (
            *,
            user_progress!left (
              is_completed
            )
          )
        )
      `)
      .eq('id', courseId)
      .single();

    if (error) throw error;
    return data;
  },

  // Get user's enrolled courses
  async getEnrolledCourses(userId: string): Promise<Course[]> {
    const { data, error } = await supabase
      .from('enrollments')
      .select(`
        course:courses (
          *,
          topics:topics(count)
        )
      `)
      .eq('user_id', userId);

    if (error) throw error;
    return data?.map(enrollment => enrollment.course).filter(Boolean) || [];
  },

  // Enroll in a course
  async enrollInCourse(courseId: string, userId: string): Promise<Enrollment> {
    const { data, error } = await supabase
      .from('enrollments')
      .insert({
        course_id: courseId,
        user_id: userId
      })
      .select()
      .single();

    if (error) {
      if (error.code === '23505') { // Unique violation
        throw new Error('Already enrolled in this course');
      }
      throw error;
    }
    
    return data;
  },

  // Check enrollment status
  async checkEnrollment(courseId: string, userId: string): Promise<boolean> {
    const { data, error } = await supabase
      .from('enrollments')
      .select('id')
      .eq('course_id', courseId)
      .eq('user_id', userId)
      .single();

    if (error && error.code !== 'PGRST116') { // PGRST116 = no rows returned
      throw error;
    }
    
    return !!data;
  },

  // Get topics for a course
  async getCourseTopics(courseId: string): Promise<Topic[]> {
    const { data, error } = await supabase
      .from('topics')
      .select(`
        *,
        lessons (
          id,
          title,
          display_order,
          estimated_minutes
        )
      `)
      .eq('course_id', courseId)
      .order('display_order');

    if (error) throw error;
    return data || [];
  },

  // Get lessons for a topic
  async getTopicLessons(topicId: string): Promise<Lesson[]> {
    const { data, error } = await supabase
      .from('lessons')
      .select('*')
      .eq('topic_id', topicId)
      .order('display_order');

    if (error) throw error;
    return data || [];
  },

  // Get specific lesson
  async getLesson(lessonId: string): Promise<Lesson> {
    const { data, error } = await supabase
      .from('lessons')
      .select(`
        *,
        topic:topics (
          id,
          title,
          course_id,
          course:courses (
            id,
            title
          )
        )
      `)
      .eq('id', lessonId)
      .single();

    if (error) throw error;
    return data;
  },

  // Update progress
  async updateProgress(lessonId: string, userId: string, isCompleted: boolean): Promise<UserProgress> {
    const { data, error } = await supabase
      .from('user_progress')
      .upsert({
        lesson_id: lessonId,
        user_id: userId,
        is_completed: isCompleted,
        completed_at: isCompleted ? new Date().toISOString() : null
      }, {
        onConflict: 'user_id,lesson_id'
      })
      .select()
      .single();

    if (error) throw error;
    return data;
  },

  // Get user progress for a course
  async getCourseProgress(courseId: string, userId: string) {
    const { data, error } = await supabase
      .from('topics')
      .select(`
        lessons (
          id,
          user_progress!left (
            is_completed
          )
        )
      `)
      .eq('course_id', courseId);

    if (error) throw error;

    const totalLessons = data?.reduce((acc, topic) => acc + (topic.lessons?.length || 0), 0) || 0;
    const completedLessons = data?.reduce((acc, topic) => 
      acc + (topic.lessons?.filter(lesson => 
        lesson.user_progress?.[0]?.is_completed
      ).length || 0), 0) || 0;

    return {
      totalLessons,
      completedLessons,
      percentage: totalLessons > 0 ? Math.round((completedLessons / totalLessons) * 100) : 0
    };
  }
};
```

---

## Part 4: Create Course Components

### Step 4.1: Create Course Card Component

Create `src/components/CourseCard.tsx`:

```typescript
import React from 'react';
import { useNavigate } from 'react-router-dom';
import { Course } from '../types/course.types';

interface CourseCardProps {
  course: Course;
  isEnrolled?: boolean;
  onEnroll?: () => void;
}

const CourseCard: React.FC<CourseCardProps> = ({ course, isEnrolled, onEnroll }) => {
  const navigate = useNavigate();

  const handleClick = () => {
    if (isEnrolled) {
      navigate(`/courses/${course.id}`);
    }
  };

  return (
    <div className="bg-white rounded-lg shadow-md hover:shadow-lg transition-shadow cursor-pointer overflow-hidden">
      <div 
        className="p-6"
        onClick={handleClick}
      >
        {/* Course Header */}
        <div className="flex justify-between items-start mb-4">
          <h3 className="text-xl font-semibold text-gray-800">
            {course.title}
          </h3>
          {isEnrolled && (
            <span className="px-2 py-1 bg-green-100 text-green-800 text-xs font-semibold rounded-full">
              Enrolled
            </span>
          )}
        </div>

        {/* Course Description */}
        <p className="text-gray-600 mb-4 line-clamp-2">
          {course.description || 'No description available'}
        </p>

        {/* Course Stats */}
        <div className="flex items-center text-sm text-gray-500 mb-4">
          <span className="mr-4">
            📚 {course.topic_count || 0} topics
          </span>
          <span>
            📝 {course.lesson_count || 0} lessons
          </span>
        </div>

        {/* Progress Bar (if enrolled) */}
        {isEnrolled && course.progress_percentage !== undefined && (
          <div className="mb-4">
            <div className="flex justify-between text-sm text-gray-600 mb-1">
              <span>Progress</span>
              <span>{course.progress_percentage}%</span>
            </div>
            <div className="w-full bg-gray-200 rounded-full h-2">
              <div 
                className="bg-sigma-blue h-2 rounded-full transition-all"
                style={{ width: `${course.progress_percentage}%` }}
              />
            </div>
          </div>
        )}

        {/* Action Button */}
        <div className="mt-4">
          {isEnrolled ? (
            <button
              onClick={(e) => {
                e.stopPropagation();
                navigate(`/courses/${course.id}`);
              }}
              className="w-full px-4 py-2 bg-sigma-blue text-white rounded-md hover:bg-blue-700 transition-colors"
            >
              Continue Learning
            </button>
          ) : (
            <button
              onClick={(e) => {
                e.stopPropagation();
                onEnroll?.();
              }}
              className="w-full px-4 py-2 bg-green-600 text-white rounded-md hover:bg-green-700 transition-colors"
            >
              Enroll in Course
            </button>
          )}
        </div>
      </div>
    </div>
  );
};

export default CourseCard;
```

### Step 4.2: Create Course Navigation Component

Create `src/components/CourseNavigation.tsx`:

```typescript
import React, { useState } from 'react';
import { ChevronRight, ChevronDown, Circle, CheckCircle } from 'lucide-react';
import { Topic, Lesson } from '../types/course.types';
import { useNavigate } from 'react-router-dom';

interface CourseNavigationProps {
  topics: Topic[];
  currentLessonId?: string;
  courseId: string;
}

const CourseNavigation: React.FC<CourseNavigationProps> = ({ 
  topics, 
  currentLessonId,
  courseId 
}) => {
  const navigate = useNavigate();
  const [expandedTopics, setExpandedTopics] = useState<Set<string>>(new Set());

  const toggleTopic = (topicId: string) => {
    const newExpanded = new Set(expandedTopics);
    if (newExpanded.has(topicId)) {
      newExpanded.delete(topicId);
    } else {
      newExpanded.add(topicId);
    }
    setExpandedTopics(newExpanded);
  };

  const navigateToLesson = (lessonId: string) => {
    navigate(`/courses/${courseId}/lessons/${lessonId}`);
  };

  return (
    <div className="bg-white rounded-lg shadow p-4">
      <h2 className="text-lg font-semibold text-gray-800 mb-4">Course Content</h2>
      <div className="space-y-2">
        {topics.map((topic) => (
          <div key={topic.id}>
            <button
              onClick={() => toggleTopic(topic.id)}
              className="w-full flex items-center justify-between p-3 bg-gray-50 hover:bg-gray-100 rounded-lg transition-colors"
            >
              <div className="flex items-center">
                {expandedTopics.has(topic.id) ? (
                  <ChevronDown className="w-4 h-4 mr-2 text-gray-600" />
                ) : (
                  <ChevronRight className="w-4 h-4 mr-2 text-gray-600" />
                )}
                <span className="font-medium text-gray-800">{topic.title}</span>
              </div>
              <span className="text-sm text-gray-500">
                {topic.completed_lesson_count || 0}/{topic.lesson_count || 0}
              </span>
            </button>

            {expandedTopics.has(topic.id) && topic.lessons && (
              <div className="ml-6 mt-2 space-y-1">
                {topic.lessons.map((lesson) => (
                  <button
                    key={lesson.id}
                    onClick={() => navigateToLesson(lesson.id)}
                    className={`w-full flex items-center p-2 rounded-md transition-colors ${
                      currentLessonId === lesson.id
                        ? 'bg-sigma-blue text-white'
                        : 'hover:bg-gray-100 text-gray-700'
                    }`}
                  >
                    {lesson.is_completed ? (
                      <CheckCircle className="w-4 h-4 mr-2 text-green-500" />
                    ) : (
                      <Circle className="w-4 h-4 mr-2" />
                    )}
                    <span className="text-sm text-left flex-1">{lesson.title}</span>
                    <span className="text-xs opacity-75">
                      {lesson.estimated_minutes} min
                    </span>
                  </button>
                ))}
              </div>
            )}
          </div>
        ))}
      </div>
    </div>
  );
};

export default CourseNavigation;
```

### Step 4.3: Create Breadcrumb Component

Create `src/components/Breadcrumb.tsx`:

```typescript
import React from 'react';
import { Link } from 'react-router-dom';
import { ChevronRight, Home } from 'lucide-react';

interface BreadcrumbItem {
  label: string;
  path?: string;
}

interface BreadcrumbProps {
  items: BreadcrumbItem[];
}

const Breadcrumb: React.FC<BreadcrumbProps> = ({ items }) => {
  return (
    <nav className="flex items-center space-x-2 text-sm text-gray-600 mb-4">
      <Link to="/" className="hover:text-gray-800">
        <Home className="w-4 h-4" />
      </Link>
      
      {items.map((item, index) => (
        <React.Fragment key={index}>
          <ChevronRight className="w-4 h-4 text-gray-400" />
          {item.path ? (
            <Link to={item.path} className="hover:text-gray-800">
              {item.label}
            </Link>
          ) : (
            <span className="text-gray-800 font-medium">{item.label}</span>
          )}
        </React.Fragment>
      ))}
    </nav>
  );
};

export default Breadcrumb;
```

---

## Part 5: Create Course Pages

### Step 5.1: Create Courses Page (Browse All Courses)

Create `src/pages/CoursesPage.tsx`:

```typescript
import React, { useEffect, useState } from 'react';
import { useAuth } from '../contexts/AuthContext';
import { courseService } from '../services/courseService';
import { Course } from '../types/course.types';
import CourseCard from '../components/CourseCard';
import Breadcrumb from '../components/Breadcrumb';

const CoursesPage: React.FC = () => {
  const { user } = useAuth();
  const [courses, setCourses] = useState<Course[]>([]);
  const [enrolledCourseIds, setEnrolledCourseIds] = useState<Set<string>>(new Set());
  const [loading, setLoading] = useState(true);
  const [enrolling, setEnrolling] = useState<string | null>(null);

  useEffect(() => {
    loadCourses();
    if (user) {
      loadEnrolledCourses();
    }
  }, [user]);

  const loadCourses = async () => {
    try {
      const data = await courseService.getCourses();
      setCourses(data);
    } catch (error) {
      console.error('Error loading courses:', error);
    } finally {
      setLoading(false);
    }
  };

  const loadEnrolledCourses = async () => {
    if (!user) return;
    
    try {
      const enrolled = await courseService.getEnrolledCourses(user.id);
      setEnrolledCourseIds(new Set(enrolled.map(c => c.id)));
    } catch (error) {
      console.error('Error loading enrolled courses:', error);
    }
  };

  const handleEnroll = async (courseId: string) => {
    if (!user) {
      alert('Please sign in to enroll in courses');
      return;
    }

    setEnrolling(courseId);
    try {
      await courseService.enrollInCourse(courseId, user.id);
      setEnrolledCourseIds(new Set([...enrolledCourseIds, courseId]));
      alert('Successfully enrolled in course!');
    } catch (error: any) {
      alert(error.message || 'Failed to enroll in course');
    } finally {
      setEnrolling(null);
    }
  };

  if (loading) {
    return (
      <div className="flex justify-center items-center min-h-screen">
        <div className="text-center">
          <div className="animate-spin rounded-full h-12 w-12 border-b-2 border-sigma-blue mx-auto"></div>
          <p className="mt-4 text-gray-600">Loading courses...</p>
        </div>
      </div>
    );
  }

  return (
    <div className="max-w-7xl mx-auto px-4 py-8">
      <Breadcrumb items={[{ label: 'Courses' }]} />
      
      <div className="mb-8">
        <h1 className="text-3xl font-bold text-gray-800 mb-4">Available Courses</h1>
        <p className="text-gray-600">
          Browse and enroll in courses to start your learning journey
        </p>
      </div>

      {courses.length === 0 ? (
        <div className="text-center py-12 bg-white rounded-lg">
          <p className="text-gray-500">No courses available at the moment.</p>
        </div>
      ) : (
        <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
          {courses.map(course => (
            <CourseCard
              key={course.id}
              course={course}
              isEnrolled={enrolledCourseIds.has(course.id)}
              onEnroll={() => handleEnroll(course.id)}
            />
          ))}
        </div>
      )}
    </div>
  );
};

export default CoursesPage;
```

### Step 5.2: Create Course Detail Page

Create `src/pages/CourseDetailPage.tsx`:

```typescript
import React, { useEffect, useState } from 'react';
import { useParams, useNavigate } from 'react-router-dom';
import { useAuth } from '../contexts/AuthContext';
import { courseService } from '../services/courseService';
import { Course, Topic } from '../types/course.types';
import CourseNavigation from '../components/CourseNavigation';
import Breadcrumb from '../components/Breadcrumb';

const CourseDetailPage: React.FC = () => {
  const { courseId } = useParams<{ courseId: string }>();
  const { user } = useAuth();
  const navigate = useNavigate();
  const [course, setCourse] = useState<Course | null>(null);
  const [topics, setTopics] = useState<Topic[]>([]);
  const [isEnrolled, setIsEnrolled] = useState(false);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    if (courseId) {
      loadCourseData();
    }
  }, [courseId, user]);

  const loadCourseData = async () => {
    if (!courseId) return;
    
    try {
      setLoading(true);
      
      // Load course details
      const courseData = await courseService.getCourseDetails(courseId);
      setCourse(courseData);
      setTopics(courseData.topics || []);
      
      // Check enrollment
      if (user) {
        const enrolled = await courseService.checkEnrollment(courseId, user.id);
        setIsEnrolled(enrolled);
      }
    } catch (error) {
      console.error('Error loading course:', error);
    } finally {
      setLoading(false);
    }
  };

  const handleEnroll = async () => {
    if (!user || !courseId) {
      alert('Please sign in to enroll');
      navigate('/login');
      return;
    }

    try {
      await courseService.enrollInCourse(courseId, user.id);
      setIsEnrolled(true);
      alert('Successfully enrolled!');
    } catch (error: any) {
      alert(error.message || 'Failed to enroll');
    }
  };

  const startLearning = () => {
    if (topics.length > 0 && topics[0].lessons && topics[0].lessons.length > 0) {
      navigate(`/courses/${courseId}/lessons/${topics[0].lessons[0].id}`);
    }
  };

  if (loading) {
    return (
      <div className="flex justify-center items-center min-h-screen">
        <div className="animate-spin rounded-full h-12 w-12 border-b-2 border-sigma-blue"></div>
      </div>
    );
  }

  if (!course) {
    return <div>Course not found</div>;
  }

  return (
    <div className="max-w-7xl mx-auto px-4 py-8">
      <Breadcrumb items={[
        { label: 'Courses', path: '/courses' },
        { label: course.title }
      ]} />

      <div className="grid grid-cols-1 lg:grid-cols-3 gap-8">
        {/* Course Info */}
        <div className="lg:col-span-2">
          <div className="bg-white rounded-lg shadow p-6">
            <h1 className="text-3xl font-bold text-gray-800 mb-4">
              {course.title}
            </h1>
            <p className="text-gray-600 mb-6">
              {course.description}
            </p>

            {!isEnrolled ? (
              <div className="p-4 bg-yellow-50 border border-yellow-200 rounded-lg">
                <p className="text-yellow-800 mb-4">
                  You need to enroll in this course to access its content.
                </p>
                <button
                  onClick={handleEnroll}
                  className="px-6 py-2 bg-green-600 text-white rounded-md hover:bg-green-700"
                >
                  Enroll Now
                </button>
              </div>
            ) : (
              <div className="p-4 bg-green-50 border border-green-200 rounded-lg">
                <p className="text-green-800 mb-4">
                  ✓ You are enrolled in this course
                </p>
                <button
                  onClick={startLearning}
                  className="px-6 py-2 bg-sigma-blue text-white rounded-md hover:bg-blue-700"
                >
                  Start Learning
                </button>
              </div>
            )}
          </div>
        </div>

        {/* Course Navigation */}
        <div className="lg:col-span-1">
          <CourseNavigation
            topics={topics}
            courseId={courseId!}
          />
        </div>
      </div>
    </div>
  );
};

export default CourseDetailPage;
```

### Step 5.3: Create Lesson View Page

Create `src/pages/LessonPage.tsx`:

```typescript
import React, { useEffect, useState } from 'react';
import { useParams, useNavigate } from 'react-router-dom';
import { useAuth } from '../contexts/AuthContext';
import { courseService } from '../services/courseService';
import { Lesson } from '../types/course.types';
import Breadcrumb from '../components/Breadcrumb';
import { ChevronLeft, ChevronRight, CheckCircle } from 'lucide-react';

const LessonPage: React.FC = () => {
  const { courseId, lessonId } = useParams<{ courseId: string; lessonId: string }>();
  const { user } = useAuth();
  const navigate = useNavigate();
  const [lesson, setLesson] = useState<Lesson | null>(null);
  const [loading, setLoading] = useState(true);
  const [isCompleted, setIsCompleted] = useState(false);

  useEffect(() => {
    if (lessonId) {
      loadLesson();
    }
  }, [lessonId]);

  const loadLesson = async () => {
    if (!lessonId) return;

    try {
      const data = await courseService.getLesson(lessonId);
      setLesson(data);
      setIsCompleted(data.is_completed || false);
    } catch (error) {
      console.error('Error loading lesson:', error);
    } finally {
      setLoading(false);
    }
  };

  const handleMarkComplete = async () => {
    if (!lessonId || !user) return;

    try {
      await courseService.updateProgress(lessonId, user.id, !isCompleted);
      setIsCompleted(!isCompleted);
    } catch (error) {
      console.error('Error updating progress:', error);
    }
  };

  if (loading) {
    return (
      <div className="flex justify-center items-center min-h-screen">
        <div className="animate-spin rounded-full h-12 w-12 border-b-2 border-sigma-blue"></div>
      </div>
    );
  }

  if (!lesson) {
    return <div>Lesson not found</div>;
  }

  return (
    <div className="max-w-4xl mx-auto px-4 py-8">
      <Breadcrumb items={[
        { label: 'Courses', path: '/courses' },
        { label: 'Course', path: `/courses/${courseId}` },
        { label: lesson.title }
      ]} />

      <div className="bg-white rounded-lg shadow">
        {/* Lesson Header */}
        <div className="p-6 border-b">
          <div className="flex justify-between items-start">
            <div>
              <h1 className="text-2xl font-bold text-gray-800 mb-2">
                {lesson.title}
              </h1>
              <p className="text-gray-600">
                {lesson.description}
              </p>
              <p className="text-sm text-gray-500 mt-2">
                Estimated time: {lesson.estimated_minutes} minutes
              </p>
            </div>
            <button
              onClick={handleMarkComplete}
              className={`flex items-center px-4 py-2 rounded-md transition-colors ${
                isCompleted
                  ? 'bg-green-100 text-green-700 hover:bg-green-200'
                  : 'bg-gray-100 text-gray-700 hover:bg-gray-200'
              }`}
            >
              <CheckCircle className={`w-5 h-5 mr-2 ${
                isCompleted ? 'fill-current' : ''
              }`} />
              {isCompleted ? 'Completed' : 'Mark Complete'}
            </button>
          </div>
        </div>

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
            <div className="prose max-w-none">
              <h2 className="text-lg font-semibold mb-3">Content</h2>
              <div className="bg-gray-50 rounded-lg p-6">
                {/* Basic rendering - will be enhanced with LaTeX support */}
                <div dangerouslySetInnerHTML={{ 
                  __html: lesson.content_latex.replace(/\n/g, '<br/>') 
                }} />
              </div>
            </div>
          )}

          {!lesson.content_latex && !lesson.video_url && (
            <div className="text-center py-12 text-gray-500">
              <p>This lesson will have interactive canvas content.</p>
              <p className="text-sm mt-2">Canvas implementation coming in Phase 3!</p>
            </div>
          )}
        </div>

        {/* Navigation */}
        <div className="p-6 border-t bg-gray-50">
          <div className="flex justify-between">
            <button
              onClick={() => navigate(`/courses/${courseId}`)}
              className="flex items-center px-4 py-2 text-gray-600 hover:text-gray-800"
            >
              <ChevronLeft className="w-5 h-5 mr-1" />
              Back to Course
            </button>
            <button
              className="flex items-center px-4 py-2 bg-sigma-blue text-white rounded-md hover:bg-blue-700"
              disabled
            >
              Next Lesson
              <ChevronRight className="w-5 h-5 ml-1" />
            </button>
          </div>
        </div>
      </div>
    </div>
  );
};

export default LessonPage;
```

---

## Part 6: Update Routes and Navigation

### Step 6.1: Update App.tsx with New Routes

Update `src/App.tsx` to add the new routes:

```typescript
import React from 'react';
import { BrowserRouter as Router, Routes, Route, Navigate } from 'react-router-dom';
import { AuthProvider } from './contexts/AuthContext';
import Layout from './components/Layout';
import ProtectedRoute from './components/ProtectedRoute';
import HomePage from './pages/HomePage';
import LoginPage from './pages/LoginPage';
import DashboardPage from './pages/DashboardPage';
import UnauthorizedPage from './pages/UnauthorizedPage';
import CoursesPage from './pages/CoursesPage';
import CourseDetailPage from './pages/CourseDetailPage';
import LessonPage from './pages/LessonPage';

function App() {
  return (
    <Router>
      <AuthProvider>
        <Routes>
          {/* Public routes */}
          <Route path="/login" element={<LoginPage />} />
          <Route path="/" element={<Layout><HomePage /></Layout>} />
          <Route path="/unauthorized" element={<Layout><UnauthorizedPage /></Layout>} />
          
          {/* Course routes - viewable by all, enrollment required for lessons */}
          <Route path="/courses" element={<Layout><CoursesPage /></Layout>} />
          <Route path="/courses/:courseId" element={<Layout><CourseDetailPage /></Layout>} />
          
          {/* Protected routes */}
          <Route
            path="/dashboard"
            element={
              <ProtectedRoute>
                <Layout><DashboardPage /></Layout>
              </ProtectedRoute>
            }
          />
          
          <Route
            path="/courses/:courseId/lessons/:lessonId"
            element={
              <ProtectedRoute>
                <Layout><LessonPage /></Layout>
              </ProtectedRoute>
            }
          />
          
          {/* Catch all */}
          <Route path="*" element={<Navigate to="/" replace />} />
        </Routes>
      </AuthProvider>
    </Router>
  );
}

export default App;
```

### Step 6.2: Update Dashboard to Show Enrolled Courses

Update `src/pages/DashboardPage.tsx` to add enrolled courses section:

```typescript
// Add this import at the top
import { courseService } from '../services/courseService';
import { Course } from '../types/course.types';
import CourseCard from '../components/CourseCard';

// Add state in the component
const [enrolledCourses, setEnrolledCourses] = useState<Course[]>([]);

// Add useEffect to load enrolled courses
useEffect(() => {
  if (user) {
    loadEnrolledCourses();
  }
}, [user]);

const loadEnrolledCourses = async () => {
  if (!user) return;
  
  try {
    const courses = await courseService.getEnrolledCourses(user.id);
    setEnrolledCourses(courses);
  } catch (error) {
    console.error('Error loading enrolled courses:', error);
  }
};

// Add this section after the Quick Actions section
{profile?.role === 'student' && enrolledCourses.length > 0 && (
  <div className="mt-8">
    <h3 className="text-lg font-semibold text-gray-700 mb-3">My Courses</h3>
    <div className="grid grid-cols-1 md:grid-cols-2 gap-4">
      {enrolledCourses.slice(0, 2).map(course => (
        <CourseCard key={course.id} course={course} isEnrolled={true} />
      ))}
    </div>
    {enrolledCourses.length > 2 && (
      <div className="mt-4 text-center">
        <button 
          onClick={() => navigate('/courses')}
          className="text-sigma-blue hover:underline"
        >
          View all courses →
        </button>
      </div>
    )}
  </div>
)}
```

---

## Part 7: Install Required Dependencies

### Step 7.1: Install Lucide React for Icons

```bash
npm install lucide-react
```

---

## Part 8: Test Your Implementation

### Step 8.1: Test the Course Flow

1. Start your development server:
```bash
npm start
```

2. Test these user flows:
   - **Browse Courses**: Go to `/courses`
   - **Enroll**: Click "Enroll in Course" on any course
   - **View Details**: Click on an enrolled course
   - **Start Lesson**: Click "Start Learning" or select a lesson
   - **Mark Complete**: Toggle the completion status

### Step 8.2: Verify Database

In Supabase:
1. Check the `enrollments` table for your enrollments
2. Check the `user_progress` table for completed lessons
3. Verify RLS policies are working (you should only see your own data)

---

## Part 9: Commit and Deploy

### Step 9.1: Commit Your Changes

```bash
git add .
git commit -m "feat: Add course structure with enrollment and progress tracking"
git push
```

### Step 9.2: Verify on Vercel

Your changes should auto-deploy. Test the course functionality on your live site.

---

## Troubleshooting

### No Courses Showing?
- Check that the SQL seed data ran successfully
- Verify courses have `is_published = true`
- Check browser console for errors

### Can't Enroll?
- Make sure you're logged in
- Check that RLS policies were created
- Look for unique constraint violations (already enrolled)

### Lessons Not Loading?
- Verify the course → topic → lesson relationships in database
- Check that all foreign keys are correct
- Look at browser console for Supabase errors

---

## What's Next?

Congratulations! You now have:
✅ Course structure with topics and lessons  
✅ Enrollment system  
✅ Progress tracking  
✅ Course navigation  
✅ Breadcrumb navigation  

### Next: Phase 3 - Canvas System
The exciting part! We'll build:
- SVG drawing canvas
- Stroke recording with timestamps
- Playback functionality
- Local and cloud storage

---

## Summary

Phase 2 has created the educational structure of SigmaDesk:
- **Database**: Full course hierarchy with progress tracking
- **Services**: Abstracted data layer for all course operations  
- **Components**: Reusable UI components for course display
- **Pages**: Complete course browsing and learning experience
- **Navigation**: Intuitive movement through educational content

The platform now has a complete course management system ready for the innovative canvas features!