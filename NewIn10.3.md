# NewIn10.3

## Added

- capabilities data structure to IDataProviderDescriptor
- PID, PPID and TID column in the ThreadStatusDataProvider tree

## Fixed

- tmf: Fix HistogramDataProvider index OOB
- listing UST domains if there are no logger agents

## Changed

- releng: Upgrade all plug-ins to Java 17
- profiling: cache symbol key interval
- Return one callsite in TmfEventTableDataProvider if not a list

## Deprecated

- common: Deprecate TraceCompassLogUtils and use trace-event-logger lib
