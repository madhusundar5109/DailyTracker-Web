DAILY TRACKER WEB APP — UPDATED MASTER DATA / TASK TRACKING MODEL

Subjects tab: create subjects, topics, curriculum items, source URLs and estimated times. This is master data only; no progress is tracked here.

Tasks tab: create Normal tasks or Learning tasks. For a Learning task, choose a subject, then a topic. All curriculum items belonging to that topic load automatically into the task. Their progress is tracked independently inside that task. Overall task progress is the average of its curriculum percentages; completion requires every loaded item to be 100%. Existing tasks retain their copied curriculum if the master library is later edited.

Task tracking includes progress sliders, start/pause/stop timer, manual actual-time entry, task status, date and estimated time. Normal tasks do not need a subject.

Data uses IndexedDB in the browser. Use Backup and Restore to transfer records. Data does not automatically sync between devices.

Local test: extract ZIP and open index.html in a modern browser.
Vercel: upload extracted folder contents to https://vercel.com/drop. Static/Other, no build command, root output. Open deployed HTTPS site online once to cache the offline app shell.
