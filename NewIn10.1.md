# NewIn10.1

## Fixed

- Add comma to supported chars in FilterParser ANTLR grammar
- tmf.ctf: Modify tests so it works with real end time

## Added

- "Timestamp ns" column in SegmentStoreTableDataProvder
- Add APIs to add and remove data provider factories
- Add API to retrieve data provider factories from dp manager
- tree structures to statistics to more hierarchies.
- AbstractSegmentStoreAnalysisModule.clearPersistentData()
- interface to clear persistent data of analysis modules
- API to refresh analysis modules of an ITmfTrace.
- ctf: support out of spec index files from LTTng
- ctf: add support for mappings

## Changed

- Change LttngUstTrace to validate as a CTFValidationStatus
- timing.tests: Move SegmentStoreAnalysisTest to stubs directory
- doc: improve development setup instructions

## Issues fixed in the 10.1 release

[Issues closed in Trace
Compass 10.1.0](https://github.com/eclipse-tracecompass/org.eclipse.tracecompass/issues?q=is%3Aissue+is%3Aclosed+milestone%3A10.1.0)
