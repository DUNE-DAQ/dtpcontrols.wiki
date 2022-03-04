Plan for dtpcontrols in 2.10 patch :

1.     skeleton C++ classes that map firmware nodes + unit test (ready-ish in PR #7)
2.     control interface for use by DAQ modules + C++ tests (proposal ready-ish to discuss in PR #7)
3.     implement reset, config functionality (already on JS branch)
4.     integrate reset, config with dunedaq
5.     define monitoring interface
6.     implement monitoring + integrate with dunedaq
7.     add Python bindings (done but not on a branch yet ?)
8.     port butler scripts to use C++ lib Python binding
