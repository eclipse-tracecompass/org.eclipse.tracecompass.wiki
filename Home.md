# Trace Compass Wiki

This page aggregates all the wiki pages related to the [Trace Compass](https://github.com/eclipse-tracecompass/org.eclipse.tracecompass) project.

## General information about the project

- [Release Preparation](Trace_Compass/Release_Preparation.md)
- [Project Meetings](Trace_Compass/Project_Meetings.md)
- [New and Noteworthy](Trace_Compass/New_In_Trace_Compass.md)
- [Test Reports](Trace_Compass/Test_Reports.md)

## Contributing to Trace Compass

- [Trace Compass Development Environment Setup](https://github.com/eclipse-tracecompass/org.eclipse.tracecompass/blob/master/DEVELOPMENT_ENV_SETUP.md)
- [How to contribute patches](https://github.com/eclipse-tracecompass/org.eclipse.tracecompass/blob/master/CONTRIBUTING.md)
- [Trace Compass API Policy](https://github.com/eclipse-tracecompass/org.eclipse.tracecompass/blob/master/API_POLICY.md)
- [Contribute through the Trace Compass Incubator](https://github.com/eclipse-tracecompass-incubator/org.eclipse.tracecompass.incubator/blob/master/CONTRIBUTING.md)
- [Align Incubator to Trace Compass Releases](Trace_Compass/Incubator/Align_to_tc_releases.md)

## User Guides

| Guide                              | Versions |
| :--------------------------------- | :------: |
| Trace Compass User Guide           | [Latest stable](http://archive.eclipse.org/tracecompass/doc/stable/org.eclipse.tracecompass.doc.user/User-Guide.html) <br> [Nightly](http://archive.eclipse.org/tracecompass/doc/org.eclipse.tracecompass.doc.user/User-Guide.html)|
| RCP-specific instructions          |   [Latest stable](http://archive.eclipse.org/tracecompass/doc/stable/org.eclipse.tracecompass.rcp.doc.user/User-Guide.html) <br> [Nightly](http://archive.eclipse.org/tracecompass/doc/org.eclipse.tracecompass.rcp.doc.user/User-Guide.html)   |
| Trace Compass Developer Guide      |  [Latest stable](http://archive.eclipse.org/tracecompass/doc/stable/org.eclipse.tracecompass.doc.dev/Developer-Guide.html) <br> [Nightly](http://archive.eclipse.org/tracecompass/doc/org.eclipse.tracecompass.doc.dev/Developer-Guide.html)   |
| Pcap Support User Guide            |  [Latest stable](http://archive.eclipse.org/tracecompass/doc/stable/org.eclipse.tracecompass.tmf.pcap.doc.user/User-Guide.html) <br> [Nightly](http://archive.eclipse.org/tracecompass/doc/org.eclipse.tracecompass.tmf.pcap.doc.user/User-Guide.html)   |
| GDB Tracepoint Analysis User Guide | [Latest stable](http://archive.eclipse.org/tracecompass/doc/stable/org.eclipse.tracecompass.gdbtrace.doc.user/User-Guide.html) <br>[Nightly](http://archive.eclipse.org/tracecompass/doc/org.eclipse.tracecompass.gdbtrace.doc.user/User-Guide.html) |

## Additional Trace Types

The following trace types are provided under the Eclipse Public License
V2.

- [Gerrit logs](https://git.eclipse.org/r/plugins/gitiles/tracecompass.incubator/org.eclipse.tracecompass.incubator/+/refs/heads/master/tracetypes/org.eclipse.tracecompass.incubator.gerrit.core/resources);
    [User Guide](https://git.eclipse.org/r/plugins/gitiles/tracecompass.incubator/org.eclipse.tracecompass.incubator/+/refs/heads/master/doc/org.eclipse.tracecompass.incubator.gerrit.doc.user/doc/User-Guide.mediawiki)
- [System logs](https://git.eclipse.org/r/plugins/gitiles/tracecompass.incubator/org.eclipse.tracecompass.incubator/+/refs/heads/master/tracetypes/org.eclipse.tracecompass.incubator.system.core/resources), including these listed below; [User Guide](https://git.eclipse.org/r/plugins/gitiles/tracecompass.incubator/org.eclipse.tracecompass.incubator/+/refs/heads/master/doc/org.eclipse.tracecompass.incubator.system.doc.user/doc/User-Guide.mediawiki)
  - Catalina, an implementation of Apache Tomcat.
  - HAProxy, high availability proxy and load balancer.
  - HTTPd, HTTP server log.
  - JVM GC, Java VM garbage collection log.
  - OpenSSHd, Open Secure Shell server log.
  - A simple SSH failed-connections XML analysis, to see the cause of connection failures wrt the user.
  - PostgreSQL database logs
- [Hadoop logs](Trace_Compass/media/hadoop.xml.zip) -from Apache Hadoop, a distributed file system.
- [Microsoft Teams](Trace_Compass/media/microsoft-teams.xml.zip) client log.

## Presentations

- [Using Theia to take trace analysis and visualization to the next level(EclipseCon 2019)](https://www.eclipsecon.org/europe2019/sessions/using-theia-take-trace-analysis-and-visualization-next-level)
- [EASEly extending Eclipse Trace Compass (EclipseCon 2019)](https://www.eclipsecon.org/europe2019/sessions/easely-extending-eclipse-trace-compass)
- [Eclipse Trace Compass – Past, Present and Future (EclipseCon 2018)](https://www.eclipsecon.org/europe2018/sessions/eclipse-trace-compass-%E2%80%93-past-present-and-future)
- [Introducing: Trace Server Protocol (Theia Community Day at EclipseCon 2018)](Trace_Compass/media/EclipseTSP-CommunityMeeting-28March2019.pdf)
- [Advanced trouble-shooting of real-time systems](Trace_Compass/media/TechTalkOnlineDemoFeb2017_v1.pdf)

## Looking forward

- [Feature Roadmap](Trace_Compass/Feature_Roadmap.md)
- [Design Documents](Trace_Compass/Design_Documents.md)
