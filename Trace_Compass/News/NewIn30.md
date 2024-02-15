# NewIn30

## Configurable Marker Sets

It is now possible for a user to configure marker sets to be visible in
time graph views. The marker set defines a periodic marker with a
specific period, reference and index range. The markers can further be
split into equal length sub-markers or unequal length segments,
recursively. The color, category, and label of each marker is
configurable.

To configure a marker set, from the view menu select **Marker Set** \>
**Edit...**, and edit and save the XML file. To enable a marker set,
select it from the same menu.

![Image:ConfigurableMarkerSets.png](Trace_Compass/News/images/ConfigurableMarkerSets.png)

## Display Trace Range in Project Explorer

It is now possible to show the beginning and end time stamps for a trace
in the project explorer. This is useful if you have many traces and know
when an issue occurred. To activate this option, head to **Preferences
\> Tracing** and check the box **Show trace time range in Project
Explorer**. The time is displayed in the Time Format from Tracing
preferences.

If a trace is empty or its type unknown, nothing will be shown. It the
range has not been fully read from the trace or the supplementary files,
**\[...\]** will be shown. If the trace is being read and only its start
time **start** is known, **\[start - ...\]** will be shown. Finally,
when the end time **end** is also known, **\[start - end\]** will be
shown.

![Image:ProjectExplorerDisplayRangePreferences.png](Trace_Compass/News/images/ProjectExplorerDisplayRangePreferences.png)
![Image:ProjectExplorerDisplayRange.png](Trace_Compass/News/images/ProjectExplorerDisplayRange.png)

## Enable/Disable Trace Types

It is now possible to enable/disable the trace types through the **Trace
Types Preference Page**. The enabled trace types will be available under
the **Select Trace Type...** menu and will be used to import traces
while the disabled trace types will be ignored. To open the **Trace Type
Preference Page**, select **Preferences \> Tracing \> Trace Types**.

![Image:TraceTypesPreferencePage.png](Trace_Compass/News/images/TraceTypesPreferencePage.png)

## Aggregating threads in the Flame Graph

The flame graph now allows aggregation of individual threads or display
of a flame graph per thread. To change the layout, click on the
drop-down menu and select the **Content Presentation**.

![Image:FlameGraphLayout.png](Trace_Compass/News/images/FlameGraphLayout.png)

## Latency analysis for IRQ handlers

The **Latency analysis for IRQ handlers** measures the latency between
the IRQ handlers entry and exit events. The durations are visualized
using the **Latency views**. For more information about the **Latency
views** see chapter [Latency
Analyses](http://archive.eclipse.org/tracecompass/doc/org.eclipse.tracecompass.doc.user/Latency-Analyses.html)
in the user guide.

![Image:IRQAnalysis.png](Trace_Compass/News/images/IRQAnalysis.png)

## Descriptive Statistics of Function Calls

Tracecompass now shows per-function statistics of any trace capable of
filling a Call Stack view. This will work well with the flame graph, the
call stack and the functions density view to give a whole view of the
application performance execution.

![Image:function_stats.png](Trace_Compass/News/images/function_stats.png)

## Control Flow View Thickness

The Control Flow View now supports line thickness to show if a given
thread is executing or not.

![<File:cfv_thickness.png>](Trace_Compass/News/images/cfv_thickness.png)

## Open Selected Traces As Experiment

An experiment can now be quickly created and opened automatically by
selecting one or more traces and/or trace folders in the **Project
Explorer** view, and then selecting the **Open As Experiment...**
context menu. A sub-menu with the available experiment types will be
opened. After selecting the desired experiment type from the sub-menu,
all selected traces and traces recursively found in selected trace
folders will be added to the created experiment.

![Image:OpenAsExperiment.png](Trace_Compass/News/images/OpenAsExperiment.png)

## Show Analyses From Traces Under Experiments

The Project Explorer has been enhanced to show all available analyses
defined for traces under the "Views" node of the Experiment. If there
are multiple traces of the same type the "Views" node will aggregate all
available analysis that are the same to one entry in the tree. Each
analysis output (view) can now be opened from the experiment context.

![Image:TraceAnalysesUnderExperiment.png](Trace_Compass/News/images/TraceAnalysesUnderExperiment.png)

## Segment Store on Disk

Until now, Segment Stores were backed by in memory data structures,
limiting their size. Now, they can be also implemented in a similar way
to the State History Tree, with an external memory tree data structure.
This enables Segment Stores to store far more data and some efficient
operations such as lazy iteration and lazy sorting. These new data
structures are used by the System Call Analysis and the Scatter Graph
Viewer.

## Extensible XML schema

The XML schema for data-driven analyses can now be extended, so that
external and third-party plugins can add their own XSD elements and
parsers to enhance the behavior of data-driven analyses.

## Bugs fixed in the 3.0.0 release

See Bugzilla report [Bugs Fixed in Trace
Compass 3.0.0](https://bugs.eclipse.org/bugs/buglist.cgi?bug_status=RESOLVED&bug_status=CLOSED&classification=Tools&product=Tracecompass&query_format=advanced&resolution=FIXED&target_milestone=3.0.0)
