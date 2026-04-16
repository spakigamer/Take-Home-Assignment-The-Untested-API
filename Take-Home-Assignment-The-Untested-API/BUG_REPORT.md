# Bug Report: Task Manager API

## 1. Substring Status Filtering
**Expected Behavior:** Filtering tasks by status (e.g., `?status=todo`) should only return tasks with that exact status.
**Actual Behavior:** The API returns any task where the status string contains the query string (e.g., `status=o` would return `todo` tasks).
**Discovery:** Found during unit testing of `taskService.getByStatus`.
**Proposed Fix:** Use strict equality (`===`) instead of `.includes()` in `taskService.js`.

## 2. Incorrect Pagination Offset
**Expected Behavior:** `?page=1&limit=10` should return the first 10 tasks (index 0-9).
**Actual Behavior:** It returns tasks starting from index 10 (skipping the first page). The formula `offset = page * limit` assumes 0-based indexing for pages, but usually APIs use 1-based indexing for `page`.
**Discovery:** Found during integration testing of the `GET /tasks` endpoint.
**Proposed Fix:** Change formula to `offset = (page - 1) * limit`.

## 3. Priority Reset on Completion
**Expected Behavior:** Marking a task as complete should only change the `status` and `completedAt` fields.
**Actual Behavior:** The task's priority is hardcoded to reset to `medium` when `completeTask` is called.
**Discovery:** Found during unit testing of `taskService.completeTask`.
**Proposed Fix:** Remove the line `priority: 'medium'` from the `completeTask` function in `taskService.js`.

## 4. Missing Validation for Update
**Expected Behavior:** Updating a task should validate the new values.
**Discovery:** I noticed `validateUpdateTask` in `validators.js` doesn't check if at least one field is provided, and the route handler doesn't handle empty bodies gracefully (though it's not strictly a bug, it's a minor weakness).
**Proposed Fix:** Enhance `validateUpdateTask` to ensure it's not an empty update.
