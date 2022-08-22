## The problem
The BSAs used in Bethesda's games from Oblivion to Skyrim (non SE edition) use the [zlib compression format](https://en.wikipedia.org/wiki/Zlib). Unity does not natively support decompressing this format. As a result, this project needs a library that can be used to decompress this format. The decompression must both accurately reproduce the original data, and be as fast as possible.


## Libraries tested
The following libraries have been tested as candidates:
* [LibDeflate.NET](https://github.com/jzebedee/LibDeflate.NET) - This library is a managed wrapper around the C library [libdeflate](https://github.com/ebiggers/libdeflate). In addition to zlib compression and decompression, it also supports the same for DEFLATE and gzip.
* [SharpZipLib](https://github.com/icsharpcode/SharpZipLib) - A pure C# library that was originally ported from the [GNU Classpath](http://www.gnu.org/software/classpath/) java.util.zip library. In addition to zlib compression and decompression, it also supports the same for DEFLATE, BZip2, GZip, LZW, Tar, and ZIP.


## Tests
The two libraries above were run using the script at the bottom of this page.

The test setup involved creating a BSA using [BSAopt](https://www.nexusmods.com/skyrim/mods/247/), set to maximum compression and to create an Oblivion BSA using a single 20MB DDS texture. I then chopped all the header data out of the BSA and left only the raw compressed zlib data. This data was then provided to the script for use by the decompression algorithms.

[BenckmarkDotNet](https://benchmarkdotnet.org/articles/overview.html) was used to measure the average time taken to run through each one, as well as the amount of memory allocated. This benchmark was run under the NET 6 runtime.

Additionally, I also included some code outside the benchmark that can be switched on and off using the DO_BENCHMARK field, to compare the decompressed texture output by each library against the original.


## Results
BenckmarkDotNet gave me the following results:

|      Method |      Mean |    Error |   StdDev |    Gen 0 |   Allocated |
|------------ |----------:|---------:|---------:|---------:|------------:|
|  LibDeflate |  46.09 ms | 0.287 ms | 0.268 ms |        - |       908 B |
| SharpZipLib | 225.48 ms | 0.878 ms | 0.686 ms | 666.6667 | 4,042,856 B |

// * Legends *
  Mean      : Arithmetic mean of all measurements
  Error     : Half of 99.9% confidence interval
  StdDev    : Standard deviation of all measurements
  Gen 0     : GC Generation 0 collects per 1000 operations
  Gen 1     : GC Generation 1 collects per 1000 operations
  Gen 2     : GC Generation 2 collects per 1000 operations
  Allocated : Allocated memory per single operation (managed only, inclusive, 1KB = 1024B)
  1 ms      : 1 Millisecond (0.001 sec)


With the benchmarking code disabled, the binary data output by both libraries was identical to both each other, and the original texture.


## Interpretation of results
LibDeflate.NET is the obvious winner here, managing to achieve a decompression speed of around 5x faster than SharpZipLib. It also creates a lot less garbage on the memory heap (908 bytes vs. 4MB). That said, BenckmarkDotNet does not measure memory allocations in C land; it can only measure garbage created by the C# wrapper.


## Conclusions and Recommendations
LibDeflate.NET is the strongly recommended choice of the two libraries tested, mainly thanks to it's much faster decompression speed. The much lower GC pressure is also a nice bonus.


## Testing code
I am licensing all code on this wiki page under the [CC0](https://creativecommons.org/share-your-work/public-domain/cc0/), which effectively means that you can do whatever you want with it. 


```c#
internal static class Program
{
	private const bool DO_BENCHMARK = true;

	// ReSharper disable once InconsistentNaming
	private static void Main(string[] args)
	{
#pragma warning disable CS0162
		// ReSharper disable HeuristicUnreachableCode
		if (DO_BENCHMARK)
		{
			BenchmarkRunner.Run(typeof(Program).Assembly);
			return;
		}

		const int UNCOMPRESSED_SIZE = 22369776;
		byte[] data = File.ReadAllBytes("E:/Repos/random-code/C_Sharp_Projects/Scratch/bin/Release/out.bsa");

		byte[] libDeflateDecompressedData = new byte[UNCOMPRESSED_SIZE];
		ReadOnlySpan<byte> inputData = data;
		Span<byte> outputData = libDeflateDecompressedData;
		using ZlibDecompressor decompressor = new();
		decompressor.Decompress(inputData, outputData, out int libDeflateBytesWritten);

		Inflater dataDecompressor = new();
		dataDecompressor.SetInput(data, 0, data.Length);
		byte[] sharpZipLibDecompressedData = new byte[UNCOMPRESSED_SIZE];
		int sharpZipLibBytesWritten = dataDecompressor.Inflate(sharpZipLibDecompressedData);

		Console.WriteLine($"SharpZipLib wrote {sharpZipLibBytesWritten.ToString()} bytes.");
		Console.WriteLine($"LibDeflate wrote {libDeflateBytesWritten.ToString()} bytes.");

		if (libDeflateDecompressedData != null && libDeflateBytesWritten > 0)
			File.WriteAllBytes("E:/Repos/random-code/C_Sharp_Projects/Scratch/bin/Release/LibDeflateOut.dds", libDeflateDecompressedData);

		if (sharpZipLibDecompressedData != null && sharpZipLibBytesWritten > 0)
			File.WriteAllBytes("E:/Repos/random-code/C_Sharp_Projects/Scratch/bin/Release/SharpZipLibOut.dds", sharpZipLibDecompressedData);

		if (libDeflateDecompressedData != null && sharpZipLibDecompressedData != null)
		{
			if ((libDeflateDecompressedData.Length == sharpZipLibDecompressedData.Length) && (libDeflateDecompressedData.SequenceEqual(sharpZipLibDecompressedData)))
				Console.WriteLine("The two arrays are identical.");
			else
				Console.WriteLine("The two arrays are different.");
		}
		// ReSharper restore HeuristicUnreachableCode
#pragma warning restore CS0162
	}
}

[MemoryDiagnoser]
public class BenchmarkMethods
{
	private const int UNCOMPRESSED_SIZE = 22369776;
	private readonly byte[] data;
	private readonly byte[] output;


	public BenchmarkMethods()
	{
		data = File.ReadAllBytes("E:/Repos/random-code/C_Sharp_Projects/Scratch/bin/Release/out.bsa");
		output = new byte[UNCOMPRESSED_SIZE];
	}

	[Benchmark]
	public void LibDeflate()
	{
		ReadOnlySpan<byte> inputData = data;
		Span<byte> outputData = output;

		using ZlibDecompressor decompressor = new();
		decompressor.Decompress(inputData, outputData, out _);
	}

	[Benchmark]
	public void SharpZipLib()
	{
		Inflater dataDecompressor = new();
		dataDecompressor.SetInput(data, 0, data.Length);

		dataDecompressor.Inflate(output);
	}
}
```