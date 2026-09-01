# NewIn12.1
## Changed
- Add all discovered analyses to map used in getter function for getDependentAnalyses() function.
## Added
- Support CTF2 empty structs
- Synchronize the start/stop LTTng trace action in Control view with the external trace
## Fixed
- ctf: fix bits interpreted as bytes in index creation
- linux.core: fix irq exit handler not finding quark
- Add fallback in PieChartViewer refresh. If there is a selection chart but not enough event types in the selection, show the global pie chart instead.
- Fix a bug where CTF2 node was added twice to its parent
- Remove sequence bit length calculation as it cannot be known