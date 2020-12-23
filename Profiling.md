# Profiling

- In software engineering, profiling ("program profiling", "software profiling") is a form of dynamic program analysis that measures, for example, the space (memory) or time complexity of a program, the usage of particular instructions, or the frequency and duration of function calls. Most commonly, profiling information serves to aid program optimization.
- Profiling is achieved by instrumenting either the program source code or its binary executable form using a tool called a profiler (or code profiler). Profilers may use a number of different techniques, such as event-based, statistical, instrumented, and simulation methods.
- Profilers use a wide variety of techniques to collect data, including hardware interrupts, code instrumentation, instruction set simulation, operating system hooks, and performance counters. Profilers are used in the performance engineering process.
- See [Wikipedia web site](https://en.wikipedia.org/wiki/Profiling_(computer_programming)) for general information on profiling.

## Profiling of CPU runs

- CPU profiling of MPTRAC is enabled by means of gprof. See the [gprof web site](http://sourceware.org/binutils/docs/gprof/) for details.
- Uncomment "PROF = 1" in the Makefile, recompile the code, and run a testcase. Runtime information will be collected in the file "gmon.out". Use "gprof <binary>" to see the runtime profile.

## Profiling of GPU runs

- GPU profiling is enabled by means of NVIDIA Nsight Systems. See the [NVIDIA Nsight Systems web site](https://developer.nvidia.com/nsight-systems) for details.
- Please find in the attachment an example script with Nsight systems profilings. To see NVTX markers in the timeline, uncomment "USE_NVTX = 1" in the Makefile before the compilation. After the execution, you can visualize .qdrep files in nsys-ui.
- Take a look at "Nsight Sytems notes" for other useful options.
