# Introduction 

This is fork of UCX with ROCm support. The special separated fork was created due to complexity of adding ROCm transport support as well as to have opportunity to easy to make changes and run experiments/tests. It is assumed that that eventually such support (after validation) will be merged back to UCX itself.

# Changes

The short summary of modifications:

* Added ROCm CMA and IPC transports
* Added support for testing GPU allocations in ucx_perftest
* Disabled CUDA transport by default (Added ".configure" option to enable it)

# How to build

## Prerequisites







