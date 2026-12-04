# ciciv design notes

These design notes explain why ciciv keeps its global trace report sorted, small and free of runtime dependencies.

Goal: global trace for INI and config files. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Keys outside any section are accepted by some parsers and rejected by others, so this case is handled explicitly.
