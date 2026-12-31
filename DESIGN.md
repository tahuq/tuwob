# tuwob design notes

These design notes explain why tuwob keeps its tzid summary report sorted, small and free of runtime dependencies.

Goal: tzid summary for calendar files. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- VTIMEZONE blocks can disagree with the current IANA rules, so this case is handled explicitly.
