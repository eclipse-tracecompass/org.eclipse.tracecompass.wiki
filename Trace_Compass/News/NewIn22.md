# NewIn22

## Latency analysis enhancements

### Local latency statistics

The Latency statistics view now will display the local statistics for a
selection range in the trace. This is applicable to the Latency
statistics view created by the data-driven pattern analysis or in Java
like the System Call analysis.

![Image:LocalStats.png](Trace_Compass/News/images/LocalStats.png)

## Custom parser extra fields

The custom parser text and XML wizard now allows the user to define
per-event extra fields whose field name are dynamically extracted from
the trace event data.

![Image:CustomExtraFields1.png](Trace_Compass/News/images/CustomExtraFields1.png)
![Image:CustomExtraFields2.png](Trace_Compass/News/images/CustomExtraFields2.png)

## Trace import

A new compression library is used allowing the user to import new
archive formats and providing better handling of archives, for example
ignoring pax headers in tar files.

## Segment store enhancements

The segment store internal data structure now supports lazy loading to
improve its efficiency. The table data and statistics can be exported to
TSV format.

![Image:ExportLatencyStats.png](Trace_Compass/News/images/ExportLatencyStats.png)

## Flame Graph view

Double-clicking on the Flame Graph view now zooms to the selected flame
graph event.

## General enhancements

functionalities.

![Image:icons.png](Trace_Compass/News/images/icons.png)

## Bugs fixed in the 2.2.0 release

See Bugzilla report [Bugs Fixed in Trace
Compass 2.2.0](https://bugs.eclipse.org/bugs/buglist.cgi?bug_status=RESOLVED&bug_status=CLOSED&classification=Tools&product=Tracecompass&query_format=advanced&resolution=FIXED&target_milestone=2.2.0)
