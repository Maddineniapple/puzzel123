# Online Test Platform - TODO

## Database & Backend
- [x] Create database schema: participants table with name, roll_number, start_time, end_time, total_time, score, status
- [x] Create database schema: test_answers table with participant_id, round, question_id, selected_answer
- [x] Create database schema: admin_credentials table for password-protected admin panel
- [x] Implement user registration API: accept name and roll number, check for duplicates, generate unique user ID
- [x] Implement test submission API: calculate score, save all answers and timings
- [x] Implement admin login API with password verification
- [x] Implement admin data retrieval API: fetch all participants ranked by score (desc) then time (asc)
- [x] Implement session management: track active test sessions, prevent re-entry after submission

## Frontend - Login & Instructions
- [x] Build Login page: form with Name and Roll Number fields
- [x] Implement login validation: check for duplicate roll numbers, block re-entry
- [x] Build Instructions page: display test rules (no refresh, no back, one attempt, complete all rounds)
- [x] Implement "Start Test" button: initialize timer on click, redirect to Round 1
- [x] Implement browser back button blocking throughout entire test

## Frontend - Test Rounds
- [x] Build Round 1 (Easy): display 5 MCQ/puzzle questions with instant answer saving
- [x] Implement Next button for Round 1: validate all questions answered, advance to Round 2
- [x] Build Round 2 (Medium): display 5 harder questions with instant answer saving
- [x] Implement Next button for Round 2: validate all questions answered, advance to Round 3
- [x] Build Round 3 (Hard): display 5 tough puzzle questions with instant answer saving
- [x] Implement Submit button for Round 3: finalize test, calculate score, show submission page
- [x] Implement question navigation: no back button, no skipping allowed within rounds

## Frontend - Timer & Session Management
- [x] Implement hidden timer: starts on "Start Test" click, runs across all rounds
- [x] Implement session persistence: save test state to localStorage for refresh recovery
- [x] Implement page refresh handling: resume test from saved state if user accidentally refreshes
- [x] Implement exit prevention: block re-entry after test submission or exit
- [x] Store start_time, end_time, and calculate total_time on submission

## Frontend - Final Submission
- [x] Build Final Submission page: display "Test Submitted Successfully ✅" message
- [x] Ensure score is NOT displayed to participant
- [x] Implement redirect or completion flow after submission

## Admin Panel
- [x] Build Admin login page: password-protected access to admin panel
- [x] Build Admin dashboard: display all participants with their data
- [x] Implement ranking logic: sort by highest score first, then by lowest time as tiebreaker
- [x] Display participant details: name, roll number, score, time taken, answers for each round
- [x] Implement answer review: show all answers submitted by each participant per round

## Security & Anti-Cheat
- [x] Block browser back button: prevent navigation backward during test
- [x] Prevent multiple login attempts: block users with same roll number from logging in again
- [x] Prevent refresh loss: implement localStorage-based session recovery
- [x] Prevent re-entry: block access after submission or test exit
- [ ] Implement session timeout: optional - auto-submit after inactivity period
- [x] Secure admin panel: password-protected with session management

## UI/UX & Styling
- [x] Design and implement consistent dark/modern theme across all pages
- [x] Implement responsive layout for desktop and mobile
- [x] Add smooth transitions and animations for better UX
- [x] Ensure clear visual hierarchy and readability
- [x] Add loading states and error handling UI

## Critical Fixes Needed
- [x] Remove Previous button from Round component - enforce forward-only navigation
- [x] Implement proper resume-test flow after page refresh/reopen
- [x] Implement backend admin authentication with hashed passwords and session management
- [x] Stop returning score from submitTest API to participant-facing client
- [ ] Detect participant exit/abandonment and update status accordingly
- [ ] Implement session timeout with auto-submit after inactivity

## Integration Testing Gaps
- [ ] Full participant flow integration test (login → instructions → rounds → submission)
- [ ] Back button blocking behavior verification
- [ ] Refresh recovery with route/state restoration
- [ ] Admin panel ranking and filtering tests

## Testing & Deployment
- [x] Write unit tests for scoring logic
- [ ] Write integration tests for test flow (login → instructions → rounds → submission)
- [ ] Test browser back button blocking
- [ ] Test refresh recovery mechanism
- [ ] Test admin panel ranking and filtering
- [ ] Create final checkpoint before delivery
