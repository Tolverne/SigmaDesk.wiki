# Class-Aware URL Testing Checklist

## Pre-Test Setup

### Database Prerequisites
- [ ] At least one course exists
- [ ] Course has topics with lessons
- [ ] At least 2 classes exist for the same course
- [ ] One teacher user assigned to multiple classes
- [ ] Multiple student users enrolled in different classes
- [ ] Some lessons have canvas slots (both student and class types)

### Test Accounts
- [ ] Teacher account with access to 2+ classes
- [ ] Student account enrolled in Class A
- [ ] Student account enrolled in Class B
- [ ] (Optional) Admin account for verification

---

## Part 1: Teacher Flow Tests

### 1.1 Class Selection
- [ ] Login as teacher
- [ ] Navigate to a course (from courses page)
- [ ] Click "Start Learning" → Should navigate to `/courses/{courseId}/classes`
- [ ] **Verify**: ClassSelector page loads
- [ ] **Verify**: All assigned classes are displayed
- [ ] **Verify**: Student counts shown for each class
- [ ] **Verify**: Primary class indicator (if applicable)

### 1.2 Class Selection to Lesson
- [ ] From ClassSelector, click on "Class A"
- [ ] **Verify**: URL becomes `/courses/{courseId}/classes/{classId}/topics`
- [ ] Click on a lesson from CourseNavigation
- [ ] **Verify**: URL becomes `/courses/{courseId}/classes/{classId}/lessons/{lessonId}`
- [ ] **Verify**: Lesson loads successfully
- [ ] **Verify**: Class context banner shows "Teaching: Class A"

### 1.3 Teacher Canvas Functionality
- [ ] On lesson page with class canvas slot:
- [ ] **Verify**: Canvas is editable (not read-only)
- [ ] Draw something on the canvas
- [ ] **Verify**: Drawing saves (check console for save logs)
- [ ] Refresh the page
- [ ] **Verify**: Drawing persists
- [ ] **Verify**: Canvas has correct `class_id` in database

### 1.4 Teacher Student Canvas View (Carousel)
- [ ] On lesson page with student canvas slot:
- [ ] **Verify**: StudentCanvasCarousel displays
- [ ] **Verify**: Shows all students in the class
- [ ] **Verify**: Can navigate between student canvases
- [ ] **Verify**: Student canvases are read-only

### 1.5 Teacher Multiple Class Switching
- [ ] Navigate back to course
- [ ] Click "Start Learning" again
- [ ] Select "Class B" (different class)
- [ ] **Verify**: URL contains new classId
- [ ] Navigate to same lesson as before
- [ ] **Verify**: Canvas is different (Class B's canvas, not Class A's)
- [ ] **Verify**: Banner shows "Teaching: Class B"

### 1.6 Teacher Navigation Flow
- [ ] On a lesson page with class context:
- [ ] Click "Next Lesson" button
- [ ] **Verify**: URL maintains `/courses/{courseId}/classes/{classId}/lessons/{nextLessonId}`
- [ ] Click "Previous" button
- [ ] **Verify**: URL maintains class context
- [ ] Click breadcrumb links
- [ ] **Verify**: All breadcrumb links maintain class context

---

## Part 2: Student Flow Tests

### 2.1 Student Auto-Redirect
- [ ] Login as student (enrolled in Class A)
- [ ] Navigate to course detail page
- [ ] Click "Start Learning"
- [ ] **Verify**: Initial navigation to `/courses/{courseId}/lessons/{lessonId}`
- [ ] **Wait**: Page should auto-redirect
- [ ] **Verify**: URL becomes `/courses/{courseId}/classes/{classId}/lessons/{lessonId}`
- [ ] **Verify**: `classId` in URL matches student's enrolled class

### 2.2 Student Direct Lesson Link
- [ ] Copy a lesson URL (without classId): `/courses/{courseId}/lessons/{lessonId}`
- [ ] Logout and login as student
- [ ] Paste URL in browser
- [ ] **Verify**: Auto-redirects to include their classId
- [ ] **Verify**: Lesson loads correctly

### 2.3 Student Canvas - Student Slot
- [ ] On lesson with student canvas slot:
- [ ] **Verify**: Canvas is editable
- [ ] Draw something
- [ ] **Verify**: Drawing saves
- [ ] Refresh page
- [ ] **Verify**: Drawing persists
- [ ] **Verify**: Only this student's canvas is visible (no carousel)

### 2.4 Student Canvas - Class Slot
- [ ] On lesson with class canvas slot:
- [ ] **Verify**: Canvas is read-only (pointer-events-none)
- [ ] **Verify**: Shows teacher's class canvas for their class
- [ ] Try to draw (should not be possible)
- [ ] **Verify**: No errors in console

### 2.5 Student Navigation
- [ ] Click "Next Lesson"
- [ ] **Verify**: URL maintains class context
- [ ] Click CourseNavigation links
- [ ] **Verify**: All links maintain class context
- [ ] Click breadcrumbs
- [ ] **Verify**: Navigation works correctly

---

## Part 3: Edge Cases & Error Handling

### 3.1 Teacher Without Classes
- [ ] Create teacher account NOT assigned to any classes
- [ ] Login as this teacher
- [ ] Navigate to course
- [ ] Click "Start Learning"
- [ ] **Verify**: ClassSelector shows "No Classes Assigned" message
- [ ] **Verify**: Clear instructions to contact administrator

### 3.2 Student Not Enrolled
- [ ] Create student account NOT enrolled in any class
- [ ] Login as this student
- [ ] Try to access a lesson (direct URL or via course)
- [ ] **Verify**: LessonRedirect shows error message
- [ ] **Verify**: "You are not enrolled" or similar message
- [ ] **Verify**: No infinite loops or crashes

### 3.3 Invalid Class ID in URL
- [ ] As teacher, manually edit URL to invalid classId
- [ ] Navigate to `/courses/{courseId}/classes/invalid-id/lessons/{lessonId}`
- [ ] **Verify**: Graceful error handling (not 500 error)
- [ ] **Verify**: User redirected or shown error message

### 3.4 Direct Lesson Access (Old URL)
- [ ] Bookmark an old-style URL: `/courses/{courseId}/lessons/{lessonId}`
- [ ] Login as teacher
- [ ] Navigate to bookmarked URL
- [ ] **Verify**: Redirects to class selector
- [ ] Login as student
- [ ] Navigate to bookmarked URL
- [ ] **Verify**: Auto-redirects to class-aware URL

### 3.5 Multiple Browser Tabs
- [ ] As teacher, open lesson in Class A in one tab
- [ ] Open same lesson in Class B in another tab
- [ ] **Verify**: Each tab maintains its own class context
- [ ] Draw on canvas in each tab
- [ ] **Verify**: Drawings save to different class canvases

---

## Part 4: Database Verification

### 4.1 Canvas Sessions Check
- [ ] Open database (Supabase dashboard)
- [ ] Query `canvas_sessions` table
- [ ] **Verify**: Teacher class canvases have correct `class_id`
- [ ] **Verify**: Student canvases have `canvas_type = 'student'`
- [ ] **Verify**: Class canvases have `canvas_type = 'class'`
- [ ] **Verify**: No orphaned or duplicate sessions

### 4.2 RPC Functions
- [ ] Test `get_student_class_for_lesson` RPC:
  ```sql
  SELECT get_student_class_for_lesson(
    'student_user_id_here',
    'lesson_id_here'
  );
  ```
- [ ] **Verify**: Returns correct class_id for enrolled student
- [ ] **Verify**: Returns null for non-enrolled student

- [ ] Test `is_teacher_for_class` RPC:
  ```sql
  SELECT is_teacher_for_class(
    'teacher_user_id_here',
    'class_id_here'
  );
  ```
- [ ] **Verify**: Returns true for assigned teacher
- [ ] **Verify**: Returns false for non-assigned teacher

---

## Part 5: UI/UX Verification

### 5.1 Class Context Banner
- [ ] As teacher on lesson page:
- [ ] **Verify**: Blue banner displays with "Teaching: {Class Name}"
- [ ] **Verify**: Banner uses display_name if available, falls back to name
- [ ] As student on lesson page:
- [ ] **Verify**: No class banner shown (students don't need it)

### 5.2 Breadcrumbs
- [ ] As teacher, navigate through: Courses > Course > Class > Lesson
- [ ] **Verify**: Full breadcrumb trail shows all levels
- [ ] **Verify**: Breadcrumb links maintain class context
- [ ] Click each breadcrumb link
- [ ] **Verify**: Navigation works correctly

### 5.3 Loading States
- [ ] Navigate to various pages
- [ ] **Verify**: Loading spinners show while fetching data
- [ ] **Verify**: "Preparing Canvas..." message during canvas load
- [ ] **Verify**: No blank screens or hanging states

### 5.4 Button Labels
- [ ] On course detail page as teacher:
- [ ] **Verify**: Button says "Select Class" (not "Start Learning")
- [ ] As student:
- [ ] **Verify**: Button says "Start Learning"

---

## Part 6: Console & Performance

### 6.1 Console Checks
- [ ] Open browser DevTools console
- [ ] Navigate through teacher flow
- [ ] **Verify**: No errors (red messages)
- [ ] **Verify**: No infinite loop warnings
- [ ] **Verify**: Reasonable number of API calls (not excessive)

### 6.2 Network Tab
- [ ] Open DevTools Network tab
- [ ] Navigate to lesson with canvas
- [ ] **Verify**: Canvas session created/fetched successfully
- [ ] **Verify**: Strokes save without 403/500 errors
- [ ] **Verify**: Reasonable response times (<2s for lesson load)

---

## Part 7: Cross-Browser Testing (Optional)

- [ ] Chrome: All teacher flows work
- [ ] Chrome: All student flows work
- [ ] Firefox: Basic navigation works
- [ ] Safari: Basic navigation works
- [ ] Mobile browser: Responsive and functional

---

## Regression Testing

### 7.1 Existing Features Still Work
- [ ] Course listing page loads
- [ ] Course enrollment status shows correctly
- [ ] User progress tracking works (mark complete)
- [ ] MathJax/LaTeX rendering works in lessons
- [ ] Section carousel navigation works
- [ ] Canvas tools (pen, eraser, colors) work
- [ ] Offline canvas functionality (if implemented)

---

## Common Issues to Watch For

### Symptoms & Solutions

**Issue**: ClassSelector shows no classes but teacher is assigned
- Check: `class_teachers` table has correct entries
- Check: Course ID matches between class and lesson

**Issue**: Student redirect loops infinitely
- Check: RPC function `get_student_class_for_lesson` returns valid classId
- Check: LessonRedirect component has proper error handling

**Issue**: Canvas shows "Nothing to show" for teacher
- Check: `classId` is present in URL
- Check: `resolveCanvasViewForUser` receives classId parameter
- Check: Teacher has permission via `is_teacher_for_class` RPC

**Issue**: Wrong class canvas shown
- Check: URL contains correct classId
- Check: Canvas query filters by class_id
- Verify: Each tab maintains separate state (no shared global state)

**Issue**: Breadcrumbs missing class level
- Check: LessonPage extracts classId from URL params
- Check: Class name loaded from database
- Verify: Breadcrumb items array includes class entry

---

## Sign-Off Checklist

Before deploying to production:

- [ ] All Part 1 tests pass (Teacher flows)
- [ ] All Part 2 tests pass (Student flows)
- [ ] All Part 3 tests pass (Edge cases)
- [ ] Part 4 database verification complete
- [ ] Part 5 UI/UX looks good
- [ ] No errors in console
- [ ] Performance is acceptable
- [ ] At least 2 people have tested the flows
- [ ] Documentation updated (if applicable)
- [ ] Rollback plan ready (emergency revert SQL saved)

---

## Quick Smoke Test (5 minutes)

If time is limited, run this minimal test:

1. **Teacher**: Login → Course → Select Class → Open Lesson → Draw on class canvas → Verify it saves
2. **Student**: Login → Course → Open Lesson → Verify auto-redirect → Draw on student canvas → Verify it saves
3. **Both**: Check console for errors
4. **Both**: Verify URLs contain classId
5. **Both**: Test "Next Lesson" navigation

If all 5 pass, core functionality works.

---

## Testing Complete!

Once all tests pass, your class-aware URL implementation is ready for production use.