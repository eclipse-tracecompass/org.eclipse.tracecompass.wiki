# NewIn21

## Operating system overview

A new perspective with a set of predefined views is available showing
CPU Usage, Disk I/O Activity and Kernel Memory Usage populated with from
LTTng Kernel traces.

![Image:OSOverviewPerspective.png](Trace_Compass/News/images/OSOverviewPerspective.png)

## Call graph analysis

A new analysis has been added to analyze the call stack data provided by
a call stack analysis (e.g. LTTng UST call stack analysis based on gcc's
finstrument-functions). For that 2 new views are available to provide
information on the performance of the traced application: **Flame
Graph** view and **Function Duration Density** view.

**Note**: The current implementation is limited by the available RAM.
Future improvements will be done to overcome this limitation.

### Flame graph view

The **Flame Graph** view visualizes the aggregation of each function
call duration per stack depth and per caller. The x-axis represents the
function call duration. They are ordered by duration from left to right
and it's easy to spot the function with longest duration and the code
path that is used the most. The y-axis shows the call stack depth
ordered from root at the top to leaf at the bottom. Multiple threads are
grouped together in its own **Flame Graph**.

![Image:FlameGraph.png](Trace_Compass/News/images/FlameGraph.png)

### Function duration density view

The **Function Duration Density** view shows the distribution of
function call durations for the current active window range.

![Image:FunctionDensity.png](Trace_Compass/News/images/FunctionDensity.png)

## LTTng Control view enhancements

### Enabling all kernel tracepoints and syscall at once

It is now possible to enable all LTTng kernel tracepoints and syscall at
the same time.

![Image:EnableAllTracepointsAndSyscalls.png](Trace_Compass/News/images/EnableAllTracepointsAndSyscalls.png)

### Enabling LTTng Kernel events by name

It is now possible to enable LTTng Kernel events by specifying one or
more names. This is useful when tracing Kernel modules that are loaded
manually.

![Image:LTTng2EnableKernelEventsByName.png](Trace_Compass/News/images/LTTng2EnableKernelEventsByName.png)

### Enabling specific LTTng Kernel syscall events

It is now possible to specify which LTTng Kernel syscall(s) to enable
when enabling syscall events. Previously, only enabling all syscalls was
supported.

![Image:LTTng2EnableSelectedSyscalls.png](Trace_Compass/News/images/LTTng2EnableSelectedSyscalls.png)

### Support for tracing Java and Python applications

It is now possible to create tracing sessions to trace Java and Python
applications. For java, the loggers can be either JUL
(java.util.logging) or LOG4J (org.apache.log4). User can enable specific
loggers with or without specifying the loglevels to apply.

![Image:LTTng2JulLog4jPythonDomainSupport.png](Trace_Compass/News/images/LTTng2JulLog4jPythonDomainSupport.png)

## Control Flow view enhancements

### Following events per TID

Two navigation buttons have been added to the toolbar of the Control
Flow view to follow events for the selected thread. With this is
possible to go to the next or previous event from the current time for
the selected thread.

![Image:LTTngCFVNextPrevEventPerTID.png](Trace_Compass/News/images/LTTngCFVNextPrevEventPerTID.png)

### Optimizing threads grouping

Support for automatic threads grouping by activity using a graph
placement algorithm has been added to the LTTng Control Flow view.

![Image:OptimizeThreadGroupingInCFV.png](Trace_Compass/News/images/OptimizeThreadGroupingInCFV.png)

## Custom Text/XML parser enhancements

### Support for event types in custom parsers

It is now possible to assign an event type in custom text and XML parser
wizard.

![Image:CustomTextParserInputWithEventType.png](Trace_Compass/News/images/CustomTextParserInputWithEventType.png)

The event type will be displayed in Event type column. Data-driven
analysis can take advantage of the event type definition.

![Image:CustomTextParserOutputWithEventType.png](Trace_Compass/News/images/CustomTextParserOutputWithEventType.png)

## Latency analysis enhancements

### Total latency statistics

The Latency statistics view now will display the sum of a latencies per
type in the Totals column. This is applicable to the Latency statistics
view created by the data-driven pattern analysis or in Java like the
System Call analysis.

![Image:LatencyStatisticsViewWIthTotals.png](Trace_Compass/News/images/LatencyStatisticsViewWIthTotals.png)

## Other enhancements

### Open XML Editor for data-driven analysis

It is now possible to edit data-driven analyses directly within Trace
Compass using the "Edit..." of the XML analysis manager.

![Image:ManageXMLAnalysisWithEdit.png](Trace_Compass/News/images/ManageXMLAnalysisWithEdit.png)

This will open a XML editor provided by the Eclipse WST project.
![Image:TraceCompassXMLEditor.png](Trace_Compass/News/images/TraceCompassXMLEditor.png)

### Multiple instances of XML views of same type

It is now possible to have multiple XML view instances of same type
(Time chart or XY chart) open at the same time.

### Augmented XSD for data-driven analysis

The XSD definition for data-driven state provider and data-driven
pattern detection have been augmented in this release.

### Progress bar for indexing of CTF traces

The progressing of the trace indexing of CTF traces will be shown in the
Progress view as well as the status bar of Trace Compass.

![Image:IndexingProgrossForCTF.png](Trace_Compass/News/images/IndexingProgrossForCTF.png)

### Support for LTTng-Analyses 0.5+

The integration with
[LTTng-Analyses](https://github.com/lttng/lttng-analyses) was updated to
support the latest 0.5 stable branch, as well as the project's master
branch. This now follows the more standardized [LAMI
specification](https://github.com/lttng/lami-spec), so future protocol
changes should be easier too. The 0.4 branch is still supported, but
users are advised to update to the latest version.

### Java utility logging tracepoints for troubleshooting of Trace Compass

Trace Compass now contains some Java Utility Logging (JUL) tracepoints
in various places in the code. To diagnose issues with Trace Compass or
when reporting problems with the application, a JUL trace may be useful
to help pinpoint the problem. See [this
section](http://archive.eclipse.org/tracecompass/doc/org.eclipse.tracecompass.doc.user/Java-Logging.html#Java_Logging)
of the documentation, as well as [this blog
post](http://lttng.org/blog/2016/07/25/tracing-java-applications-and-tc/)
for more information.

## Bugs fixed in the 2.1.0 release

See Bugzilla report [Bugs Fixed in Trace
Compass 2.1.0](https://bugs.eclipse.org/bugs/buglist.cgi?bug_status=RESOLVED&bug_status=CLOSED&classification=Tools&product=Tracecompass&query_format=advanced&resolution=FIXED&target_milestone=2.1.0)
