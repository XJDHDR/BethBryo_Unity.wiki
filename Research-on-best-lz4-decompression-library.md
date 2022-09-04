## The problem
The BSAs used in Bethesda's games from Fallout 4 onwards use the [LZ4 compression format](https://en.wikipedia.org/wiki/LZ4_(compression_algorithm)). Unity does not natively support decompressing this format. As a result, this project needs a library that can be used to decompress this format. Even though implementing support for Fallout 4 onwards is not planned to happen for a very long time, it is very easy to add support for their BSAs in the meantime. Additionally, this format would possibly be useful for compressing save games.

The preferred library must both accurately reproduce the original data, and be as fast as possible. Since the data in said BSAs are also provided in the form of an [LZ4 Frame](https://github.com/lz4/lz4/blob/dev/doc/lz4_Frame_format.md), any chosen library needs to be able to understand this format.


## Libraries tested
The following libraries have been tested as candidates:
* [lz4](https://github.com/lz4/lz4) - The official library for the LZ4 format. It is written in C.
* [K4os.Compression.LZ4](https://github.com/MiloszKrajewski/K4os.Compression.LZ4) - A C# library for compressing and decompressing LZ4 data, in both block and stream format. It is built against .NET Standard 1.6.


## Tests
The two libraries above were run using the script at the bottom of this page.

The test setup involved creating a BSA using Archive.exe from the Skyrim SE Creation kit, using a single 40MB DDS texture. I then chopped all the header data out of the BSA and left only the raw compressed LZ4 data. This data was then provided to the script for use by the decompression algorithms.

[BenckmarkDotNet](https://benchmarkdotnet.org/articles/overview.html) was used to measure the average time taken to run through each one, as well as the amount of memory allocated. This benchmark was run under the NET 6 runtime.

Additionally, I also included some code outside the benchmark that can be switched on and off using the DO_BENCHMARK field, to compare the decompressed texture output by each library against the original.

It should be noted that I was not able to get [the](https://github.com/lz4/lz4/blob/dev/lib/lz4frame.c#L1247) [functions](https://github.com/lz4/lz4/blob/dev/lib/lz4frame.c#L1556) provided by LibLz4 for decompressing frames to work. As a result, I had to write my own C# code for reading the headers and footers associated with a Frame, and attached to the individual LZ4 Blocks, then pass the collected Blocks to the relevant functions used for decompressing them. The ideal solution would be figuring out how to get the Frame decompression functions working.


## Results
BenckmarkDotNet gave me the following results:

|      Method |     Mean |    Error |   StdDev | Allocated |
|------------ |---------:|---------:|---------:|----------:|
|      LibLz4 | 16.26 ms | 0.153 ms | 0.136 ms |      5 KB |
| SharpZipLib | 30.55 ms | 0.287 ms | 0.268 ms |  4,096 KB |

// * Legends *
  Mean      : Arithmetic mean of all measurements
  Error     : Half of 99.9% confidence interval
  StdDev    : Standard deviation of all measurements
  Allocated : Allocated memory per single operation (managed only, inclusive, 1KB = 1024B)
  1 ms      : 1 Millisecond (0.001 sec)

With the benchmarking code disabled, the binary data output by both libraries was identical to both each other, and the original texture.


## Interpretation of results
LibLz4 is the obvious winner here, managing to achieve a decompression speed of around 2x faster than SharpZipLib. It also creates a lot less garbage on the memory heap (5KB vs. 4MB). That said, BenckmarkDotNet does not measure memory allocations in C land; it can only measure garbage created by the C# wrapper.


## Conclusions and Recommendations
LibDeflate.NET is the strongly recommended choice of the two libraries tested, mainly thanks to it's much faster decompression speed. The much lower GC pressure is also a nice bonus.


## Testing code
I am licensing all code on this wiki page under the [CC0](https://creativecommons.org/share-your-work/public-domain/cc0/), which effectively means that you can do whatever you want with it. 


```c#

```