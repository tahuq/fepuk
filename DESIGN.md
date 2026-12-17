# fepuk design notes

These design notes explain why fepuk keeps its recurrence map report sorted, small and free of runtime dependencies.

Goal: recurrence map for calendar files. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Exceptions to a recurrence are stored as separate RECURRENCE-ID events, so this case is handled explicitly.
