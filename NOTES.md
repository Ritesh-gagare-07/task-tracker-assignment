 NOTES.md

 Summary of Changes

I focused on fixing issues that affected functionality and user experience.

* Fixed a pagination issue in the frontend. When users changed the search term or status filter while on a later page, the application could incorrectly show "No tasks found". The page now resets to page 1 when filters change.
* Fixed a SQL query logic issue in TaskRepository. The query mixed AND and OR conditions without proper grouping, which could lead to incorrect filtering results. Parentheses were added to ensure the intended logic is applied.
* Fixed loading state handling in the React hook. If an API request failed, the loading state was not always cleared. The hook now properly resets loading after both successful and failed requests.

 What I Chose Not to Change

I limited my changes to issues that I could reproduce, verify, and understand completely within the exercise timebox. I avoided larger refactors and architectural changes to keep the patch focused.

 Biggest Remaining Risk

The application currently uses custom filtering and pagination logic. As the application grows, additional automated testing and more robust query handling would help prevent regressions and improve maintainability.

 AI / Tool Usage

I used ChatGPT as a debugging and learning aid while reviewing the codebase. I manually tested the application, verified the bugs, applied the fixes, and ensured I understood the changes before including them in the submission.
