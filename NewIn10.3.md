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

## Issues fixed in the 10.3 release

[Issues closed in Trace
Compass 10.3.0](https://github.com/eclipse-tracecompass/org.eclipse.tracecompass/issues?q=is%3Aissue+is%3Aclosed+milestone%3A10.3.0)
