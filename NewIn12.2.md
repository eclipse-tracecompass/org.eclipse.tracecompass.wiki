# NewIn12.2
## Added

- ctf: add CTF2 fixed-length bit array field class
- ctf: add CTF2 fixed-length bit map field class
- ctf: add CTF2 optional field class
- callstack: get an experiment analysis to show in the flame chart

## Changed

- releng: upgrade all plugins to Java 25
- releng: build with target e4.42 (2026-12) by default
- releng: group source features and bundles under a separate category in the update site
- releng: replace generated source features with explicit source feature modules
- releng: remove the RCP source features (rcp.source and rcp.branding.feature.source) from the RCP product repository
- releng: enable automatic updates and change the update site to stable
- releng: align tycho extension declaration with used tycho version
- releng: align tycho-extras version with tycho
- releng: replace deprecated compilerArguments with compilerArgs
- releng: stop skipping the p2 repository archive
- releng: remove all example urls from feature.xml files
- releng: (.git)ignore tycho generated manifests
- releng: use `verify` instead of `install` in CI
- releng: upgrade setup-java to v6 in CI workflow
- Normalize manifests for `org.eclipse.tracecompass.ctf` and `org.eclipse.tracecompass.btf`
- Remove excessive Activators in `analysis.graph.ui`, `analysis.counters.ui`, `analysis.counters.core` and `alltests`
- doc: update default path of generated documentation

## Removed

- ICTFMetadataNode.getChild() (internal)

## Fixed

- ctf: only resolve CTF2 field class aliases in field class properties, so that a structure member named like an alias no longer has its name replaced
- ctf: remove the "alias is not supported" error in TSDL variants as aliases are supported
- tmf: replace readLine with getNextLine to fix test
- tmf: modify test so that it only checks for a subset of categories to be present
- doc: upgrade guava requirement to fix a security warning

