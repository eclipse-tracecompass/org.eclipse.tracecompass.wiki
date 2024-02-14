# Feature Roadmap

This page is currently not maintained. Feature and bugs request are tracked using [GitHub issues](https://github.com/eclipse-tracecompass/org.eclipse.tracecompass/issues)

---

This page is meant to track all the higher-level planned features and feature requests. As features get implemented, we could move them to "Targeted for version x.y" and "Delivered in version x.y" sections. It would always track the "current" roadmap, but over time would also become a history of which feature was delivered in which version.

## Wishlist

These features have been proposed and deemed interesting to have, but nobody has committed to work on them yet.

- Enhanced call graph analysis and views (partially done)
- Call stack views using data-driven analysis (incubator) (done)
- Enhanced searching, filtering and highlighting in Gantt charts (done)
- Data-driven analysis and view enhancements
- Cropping of traces (done)
- Support for perf traces in standard perf.data
- Support for ftrace traces (done)
  - Documentation at <https://www.kernel.org/doc/Documentation/trace/ftrace.txt> (done)
  - Investigate if we could re-implement the KernelShark view using a generic time graph view (done)
- Reduce the size of state system history files (done)
  - Timestamps (2x 64 bits) are repeated for every single interval. Low-hanging fruit (done)
  - Compress often-used values (including strings). (done)
- Support for data-driven Sequence Diagrams
- Sequence Diagrams for PCAP traces
- Visually define data-driven state providers with state diagrams
- Support for perf traces in CTF format - incubator (done)
- [Aligned X axis (time)](Design_Documents/Aligned_x_axis.md)(Parts 2 and 3) (done in Theia trace extension and multi-view of
    incubator)

## Released in [7.3](https://projects.eclipse.org/projects/tools.tracecompass/releases/7.3.0)

For more details about released features see
[N\&N 7.3](News/NewIn73.md)

## Released in [7.2](https://projects.eclipse.org/projects/tools.tracecompass/releases/7.2.0)

For more details about released features see
[N\&N 7.2](News/NewIn72.md)

## Released in [7.1](https://projects.eclipse.org/projects/tools.tracecompass/releases/7.1.0)

For more details about released features see
[N\&N 7.1](News/NewIn71.md)

## Released in [7.0](https://projects.eclipse.org/projects/tools.tracecompass/releases/7.0.0)

For more details about released features see
[N\&N 7.0](News/NewIn70.md)

## Released in [6.3](https://projects.eclipse.org/projects/tools.tracecompass/releases/6.3.0)

For more details about released features see
[N\&N 6.3](News/NewIn63.md)

## Released in [6.2.1](https://projects.eclipse.org/projects/tools.tracecompass/releases/6.2.1)

For more details about released features see
[N\&N 6.2.1](News/NewIn621.md)

## Released in [6.2](https://projects.eclipse.org/projects/tools.tracecompass/releases/6.2.0)

For more details about released features see
[N\&N 6.2](News/NewIn62.md)

## Released in [6.1](https://projects.eclipse.org/projects/tools.tracecompass/releases/6.1.0)

For more details about released features see
[N\&N 6.1](News/NewIn61.md)

## Released in [6.0](https://projects.eclipse.org/projects/tools.tracecompass/releases/6.0.0)

For more details about released features see
[N\&N 6.0](News/NewIn60.md)

## Released in [5.3](https://projects.eclipse.org/projects/tools.tracecompass/releases/5.3.0)

For more details about released features see
[N\&N 5.3](News/NewIn53.md)

## Released in [5.2](https://projects.eclipse.org/projects/tools.tracecompass/releases/5.2.0)

For more details about released features see
[N\&N 5.2](News/NewIn52.md)

## Released in [5.1](https://projects.eclipse.org/projects/tools.tracecompass/releases/5.1.0)

For more details about released features see
[N\&N 5.1](News/NewIn51.md)

## Released in [5.0](https://projects.eclipse.org/projects/tools.tracecompass/releases/5.0.0)

For more details about released features see
[N\&N 5.0](News/NewIn50.md)

## Released in [4.3](https://projects.eclipse.org/projects/tools.tracecompass/releases/4.3.0)

For more details about released features see
[N\&N 4.3](News/NewIn43.md)

## Released in [4.2](https://projects.eclipse.org/projects/tools.tracecompass/releases/4.2.0)

For more details about released features see
[N\&N 4.2](News/NewIn42.md)

## Released in [4.1](https://projects.eclipse.org/projects/tools.tracecompass/releases/4.1.0)

For more details about released features see
[N\&N 4.1](News/NewIn41.md)

## Released in [4.0](https://projects.eclipse.org/projects/tools.tracecompass/releases/4.0.0)

For more details about released features see
[N\&N 4.0](News/NewIn40.md)

## Released in [3.3](https://projects.eclipse.org/projects/tools.tracecompass/releases/3.3.0)

For more details about released features see
[N\&N 3.3](News/NewIn33.md)

## Released in [3.2](https://projects.eclipse.org/projects/tools.tracecompass/releases/3.2.0)

For more details about released features see
[N\&N 3.2](News/NewIn32.md)

## Released in [3.1](https://projects.eclipse.org/projects/tools.tracecompass/releases/3.1.0)

For more details about released features see
[N\&N 3.1](News/NewIn31.md)

## Released in [3.0](https://projects.eclipse.org/projects/tools.tracecompass/releases/3.0.0)

For more details about released features see
[N\&N 3.0](News/NewIn30.md)

## Released in [2.3](https://projects.eclipse.org/projects/tools.tracecompass/releases/2.3.0)

For more details about released features see
[N\&N 2.3](News/NewIn23.md)

## Released in [2.2](https://projects.eclipse.org/projects/tools.tracecompass/releases/2.2.0)

For more details about released features see
[N\&N 2.2](News/NewIn22.md)

## Released in [2.1](https://projects.eclipse.org/projects/tools.tracecompass/releases/2.1.0)

For more details about released features see
[N\&N 2.1](News/NewIn21.md)

## Released in [2.0](https://projects.eclipse.org/projects/tools.tracecompass/releases/2.0.0)

For more details about released features see
[N\&N 2.0](News/NewIn20.md)

## Released in [1.1](https://projects.eclipse.org/projects/tools.tracecompass/releases/1.1.0)

For more details about released features see
[N\&N 1.1](News/NewIn11.md)

## Released in [1.0](https://projects.eclipse.org/projects/tools.tracecompass/releases/1.0.0)

For more details about released features see
[N\&N 1.0](News/NewIn10.md)
