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
