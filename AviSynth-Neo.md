AviSynth Neo ([Download here](https://github.com/rainman74/AviSynthNeo/releases)) is a derivative of AviSynth, based on AviSynth+ with extended functionality.  

For features added in AviSynth+, see [AviSynth+](http://AviSynth.nl/index.php/AviSynth%2B).  

Since new syntax has been added, it is recommended to use the [compatible version](https://github.com/gispos/AvsPmod/releases) of AvsPmod.  

Below is an explanation of the features added in [Neo](https://github.com/rainman74/AviSynthNeo/releases).  

# CUDA Support

By using specially written CUDA-enabled filters, processing can be performed with CUDA. CUDA filters are wrapped with OnCPU and OnCUDA.  

#### Sample script (KNNEDI3 requires the KNNEDI.dll included in [KTGMC](https://github.com/rainman74/AviSynthCUDAFilters/releases))
```
srcfile="..."
LWLibavVideoSource(srcfile)
OnCPU(2)
KNNEDI3(field=-2)
OnCUDA(2)
```

Data transfers between GPU and CPU occur at OnCPU and OnCUDA.  
OnCPU means "everything **before** OnCPU is processed on the CPU." Not after—before. The same applies to OnCUDA.  

Be careful not to forget the final OnCUDA, or things will go badly.  

* CUDA filter implementations:
  * [AviSynthCUDAFilters](https://github.com/rainman74/AviSynthCUDAFilters)

## Functions added in Neo for CUDA

### OnCPU(clip, int "num_prefetch")
Process the specified clip on the CPU.  
* clip  
   * This clip will be processed on the CPU. In other words, everything before this point is processed on the CPU.  
* int num_prefetch = 0  
  * Specifies the number of frames to prefetch. Around 2 is usually enough for good performance. This prefetch parallelizes GPU and CPU processing, but unlike Prefetch, it only uses 1 thread. A value of 0 means no threads are used, and calls are synchronous.  

### OnCUDA(clip, int "num_prefetch", int "device_index")
Process the specified clip on the GPU.  
* clip  
  * This clip will be processed with CUDA. That means everything before this point is processed with CUDA. Filters not supporting CUDA will throw an error. Currently, most internal filters don’t support CUDA, so only specially written external filters can be used.  
* int num_prefetch = 0  
  * Same prefetch behavior as OnCPU.  
* int device_index = 0  
  * Specifies the GPU to use. If only one GPU is present, only 0 is valid. With two GPUs, 0 or 1 can be specified. There is no upper limit.  

[Detailed explanation of OnCPU/OnCUDA behavior](https://github.com/rainman74/AviSynthPlus/wiki/OnDevice)  

### SetDeviceOpt(int)
Option settings  
* int  
  * The following value can be used:  
    * DEV_CUDA_PINNED_HOST: Allocates CPU-side frame data in pinned memory, speeding up GPU⇔CPU transfers. However, since pinned memory occupies physical memory, the system may become unstable if memory runs low.  

### SetMemoryMax(int, int "type", int "index")
This is an existing function, but arguments have been added for devices such as GPUs. Memory usage is managed individually for each device.  
* int  
  * Memory limit (MB) of the device (including CPU).  
* int type = DEV_TYPE_CPU  
  * Device type. Possible values:  
    * DEV_TYPE_CPU: CPU  
    * DEV_TYPE_CUDA: GPU  
* int index = 0  
  * Device index. Same as device_index in OnCUDA. For DEV_TYPE_CPU, only 0 is valid.  

# MT Improvements

In the original Plus, Prefetch could only be used once, but in Neo it can be used multiple times. An argument to specify the number of frames to prefetch has also been added.  

### Prefetch(clip, int "threads", int "frames")
* clip  
  * The clip to parallelize  
* int threads = (system logical cores)+1  
  * Number of threads. 0 means no action is taken, passing through unchanged.  
* int frames = threads * 2  
  * Number of frames to prefetch. 0 means no action is taken, passing through unchanged.  

Example: pipeline parallelization  
```
FilterA
Prefetch(1,4)
FilterB
Prefetch(1,4)
FilterC
Prefetch(1,4)
```
`Prefetch(1,4)` spawns 1 thread and prefetches 4 frames. In the above example, FilterA, B, and C are executed in a pipeline-parallelized manner.  
The thread count can be set individually per Prefetch. For example, if FilterB is heavy and you want more parallelism only there, you can increase it like this:  
```
FilterA
Prefetch(1,4)
FilterB
Prefetch(4)
FilterC
Prefetch(1,4)
```

# Filter Graph Dump Function

This feature outputs the filter processing flow as a graph.  
At the start of the avs script, place `SetGraphAnalysis(true)`, then call `DumpFilterGraph()` on the output clip to dump the filter graph.  

Example:  
```
SetGraphAnalysis(true)
srcfile="..."
LWLibavVideoSource(srcfile)
QTGMC()
DumpFilterGraph("graph.txt", mode=2)
```

The output is in dot format, which can be converted into an image using [Graphviz](http://www.graphviz.org/):  
```
dot -Tsvg graph.txt -o graph.svg
```

### SetGraphAnalysis(bool)
* bool  
  * Enables (True) or disables (False) insertion of graph nodes into instantiated filters. To output a filter graph, graph nodes must be inserted.  
  * Insertion of graph nodes increases internal function calls slightly, which may cause a minor performance drop. (In most cases, this drop is negligible.)  

### DumpFilterGraph(clip, string "outfile", int "mode", int "nframes", bool "repeat")
Outputs the filter graph.  
* clip  
  * The clip for which to output the filter graph  
* string outfile = ""  
  * Output file path  
* int mode = 0  
  *   
* int nframes = -1  
  * Outputs the filter graph when the specified frame is processed. At that point, cache sizes and memory usage of each filter are output as well. Useful for monitoring per-filter memory usage.  
  * -1 means the graph is output at the DumpFilterGraph call (before any frame is processed).  
* bool repeat = false  
  * Only valid if nframes > 0. If true, outputs the filter graph repeatedly every nframes.  

## [Function Objects](https://github.com/rainman74/AviSynthPlus/wiki/Language-New-Features)

## How to Develop CUDA Filters

See the [sample](https://github.com/rainman74/AviSynthPlusCUDASample) and [AviSynthCUDAFilters](https://github.com/rainman74/AviSynthCUDAFilters).  

Also, [Device Check](https://github.com/rainman74/AviSynthPlus/wiki/Device-Check) and [Plugin Interface specifications](https://github.com/rainman74/AviSynthPlus/wiki/Plugin-Interface) may be useful references.  
