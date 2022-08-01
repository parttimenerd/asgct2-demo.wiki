Most of the profilers use the original ASGCT, this page collects these profilers and paraphrases the discussions with them (if they occur).

## AsyncProfiler
- used by JetBrains in IntelliJ and DataDog
- author was part of the initial JEP design process

## YourKit
(https://www.yourkit.com/docs/java/help/async_sampling_cpu.jsp)

## Cloud Profiler Java
(https://github.com/GoogleCloudPlatform/cloud-profiler-java)

## JProfiler
(https://www.ej-technologies.com/products/jprofiler/overview.html)

What they see positive about the new JEP
- Improved stability and more tests by being an official API
- Native frames are included in ASGCT2 result which is helpful as they are shown by the profiler
  - especially native frames in between Java frames in the call stack
 
 
Not part of the JEP but still areas of improvement:
- problems with aborted stack traces especially on aarch64
- UNKNOWN_JAVA error code is not really specific
- Add information on VirtualThreads