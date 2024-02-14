# NewIn63

## Added

- File stream is passed to SortingJob\#processMetadata of Json traces
- Fetch event table lines by timestamp
- Custom cursors to indicate the state of histogram navigation.
- static create() method in TmfTimeGraphCompositeDataProvider
- UST markers to Resources View
- UST markers to Control Flow View
- IOutputAnnotationProvider to TmfTreeCompositeDataProvider
- Add support for VERTICAL_ALIGN style for annotation symbols
- Support the offset_s parameter in the metadata file

## Fixed

- Don't return empty experiment in TmfTraceManager.getTraceSet()
- Resources Status and Thread Status DP factories for experiments
- build issues for java11 builds on certain Linux distributions
- Avoid event request for empty trace in TmfEventTableDataProvider
- Aggregate all tooltips in TmfTimeGraphCompositeDataProvider

## Changed

- Strip leading underscore from CTF packet context field names
- Use dataprovider to provide state styles for resources view
- only request new visible markers from time graphs
- Events table data provider now sends timestamps in nanoseconds as well as a formatted one.
- move frequency from relative to absolute scale

## Deprecated

- AbstractTimeGraphView\#getViewMarkerList without entries

## Bugs fixed in the 6.3.0 release

See Bugzilla report [Bugs Fixed in Trace
Compass 6.3.0](https://bugs.eclipse.org/bugs/buglist.cgi?bug_status=RESOLVED&bug_status=CLOSED&classification=Tools&product=Tracecompass&query_format=advanced&resolution=FIXED&target_milestone=6.3.0)
