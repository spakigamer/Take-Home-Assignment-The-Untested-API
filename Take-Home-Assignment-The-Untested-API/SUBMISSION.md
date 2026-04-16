# Submission: Task Manager API

## Summary of Work
- **Tests:** Implemented 34 tests (unit and integration) achieving 92% code coverage.
- **Bugs Found & Fixed:**
    - Fixed the strict status filtering (was using `includes` which matched substrings).
    - Fixed 1-based pagination indexing (was skipping the first page).
    - Fixed the priority reset bug in `completeTask` (was hardcoding priority to 'medium').
- **New Feature:** Added `PATCH /tasks/:id/assign` endpoint with validation and tests.

## Notes

### What I'd test next
- **Concurrent Updates:** Since the API uses an in-memory array, I'd test for any potential race conditions if multiple requests modify the same task simultaneously (though JS is single-threaded, logical race conditions can still happen with async code, though not here specifically).
- **Large Dataset Performance:** I'd test the `getStats` and `getPaginated` functions with thousands of tasks to see how the in-memory array handles it.
- **Input Sanitization:** Deeper tests for malicious strings or very large payloads in `title` and `description`.

### What surprised me
- The `completeTask` function explicitly resetting `priority` to `medium` was quite surprising—it felt like a deliberate but illogical piece of code.
- The use of `status.includes(status)` for filtering was also unexpected as it breaks the primary use case of status lookup.
- The pagination logic starting at `page * limit` effectively made page 0 the first page, which is uncommon for public-facing APIs.

### Questions before shipping
1. **Persistence:** Since this is in-memory, do we need to implement a database (MongoDB/PostgreSQL) before production?
2. **Authentication:** There's currently no auth. Should any user be able to delete or assign any task?
3. **Data Integrity:** Should we prevent deleting tasks that are in a certain state (e.g., `in_progress`)?
4. **Validation:** Should `assignee` be a validated user ID from a user service rather than just a free-text string?
