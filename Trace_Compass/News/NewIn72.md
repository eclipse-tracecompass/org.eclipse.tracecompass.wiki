# NewIn71

## Added

- SegmentStoreStatisticsDataProviderFactory\#getDescriptors()
- Hide arrow button to Critical Path View
- tmf.core: Enable custom backends
- graph.ui: add hide arrows option

## Removed

- xml: delete internal XmlPatternLatencyStatisticsDataProviderFactory

## Changed

- tmf.ui: make analysis Help dialog a JFace Dialog

## Fixed

- ConcurrentModificationException in EventAnnotationProvider
- Bug 572889: Remove target definitions older than 4.16
- Bug 575843 - Handle arrows/annotations in callstack fetchTooltip
- analysis: Bug 577098: CpuUsageDataProvider does not return all yValues
- Bug 576647: analysis: Add WaitForCompletion for segment store analysis
- tmf: Bug 576814: Mishandled duplicate marker sets
- Bug 576757: Remove dependency on ICU4j from Tracecompass
- analysis: Bug 576483: provide a group name for syscall_unknown
- Bug 575843 - Handle arrows/annotations in CallStackProvider\#fetchTooltip

## Security

- CVE-2021-44228
