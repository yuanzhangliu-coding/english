# Interview Answer: Front-End UI Refactoring

## Question

Describe the biggest problem you resolved in your previous role.

## Polished Answer

One of the biggest challenges I tackled in my previous role was refactoring a front-end UI to improve responsiveness without compromising data correctness.

Originally, we displayed a loading overlay that blocked user interaction until all the data requests had completed. This prevented users from adding or deleting rows while the data was still loading, which could otherwise lead to incorrect operations.

However, when the requests were slow, users had to wait a long time before they could interact with the page. Some thought the application had frozen or stopped working and raised support tickets.

To improve the experience, I changed the page so that the loading overlay disappeared as soon as the main data was loaded, while the remaining requests continued in the background.

This made the page usable sooner, but it exposed another problem: we were using row indices to apply asynchronous updates.

For example, imagine a table with ten rows, where each row triggers a separate HTTP request to fetch additional data. If a user adds or deletes a row before those requests finish, the row indices can change. When a response arrives, updating the table using the original index can apply the data to the wrong row.

I solved this by using a stable, unique identifier for each row instead of its index. This allowed us to update the correct row even when its position in the table changed.

The result was a more responsive UI that could handle asynchronous row updates correctly. My main takeaway was that making a UI more responsive also requires checking assumptions about how asynchronous responses are matched to the current UI state.

## Shorter Spoken Version

One of the biggest challenges I tackled was improving the responsiveness of a data-heavy UI.

Originally, we blocked user interaction until all the data requests had finished. This helped prevent incorrect operations, but slow requests made the page feel frozen and led to support tickets.

I changed the page so users could interact with it once the main data had loaded, while the remaining requests continued in the background.

However, this exposed a bug. We were updating table rows by index, so if a user added or deleted a row while a request was still pending, the response could update the wrong row.

I fixed this by using stable, unique row IDs instead of indices. This made the UI more responsive while ensuring that responses were applied to the correct rows.

## If Asked: Was This a Race Condition?

Yes. It was a race condition between user actions that changed the table and asynchronous responses that updated it. More specifically, the update logic relied on a stale row index rather than a stable row identifier.

Using stable IDs addressed the row-matching problem, but it does not solve every possible race condition. For example, handling responses for deleted rows or preventing older responses from overwriting newer data would require additional checks.
