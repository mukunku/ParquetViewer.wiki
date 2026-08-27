## Getting Started

To get started using ParquetViewer checkout the [Basics](https://github.com/mukunku/ParquetViewer/wiki/Basics) page. It contains information on how to open parquet files and navigate them.

## Running SQL Queries

To learn more about how to query your parquet data using predicates, checkout the [Running Queries](https://github.com/mukunku/ParquetViewer/wiki/Running-Queries) page.

## Video Tutorials
Video tutorials created by the community can be found below
* [Introduction on how to use ParquetViewer](https://youtu.be/YV4WjdRv8mc?t=211)
* [How to install .NET Desktop Runtime and run ParquetViewer for the first time](https://www.youtube.com/watch?v=3sQi9Y7BFBw)

## Self-Contained Executable

Differences between app variants are shown in the following table:
<table>
<tr>
<th></th>
<th>ParquetViewer.exe</th>
<th>ParquetViewer_SelfContained.exe</th>
</tr>
<tr>
<td>App Startup Speed</td>
<td>Fast</td>
<td>Slow</td>
</tr>
<tr>
<td>Needs .NET Desktop Runtime</td>
<td>Yes</td>
<td>No</td>
</tr>
<tr>
<td>Parquet Engine(s)</td>
<td>ParquetNET</td>
<td>ParquetNET + DuckDB</td>
</tr>
</table>

To keep the regular executable size reasonable the DuckDB parquet engine is only included with the self-contained version. This means the self-contained version might be able to open files that the regular version cannot but is a bit slower to launch comparatively.

## Learn More

To learn more about ParquetViewer and its features, take a look at these other pages in the wiki.

* [Tips For Large Files](https://github.com/mukunku/ParquetViewer/wiki/Tips-For-Large-Files)
* [Useful Tools](https://github.com/mukunku/ParquetViewer/wiki/Useful-Tools)
* [Advanced Guide](https://github.com/mukunku/ParquetViewer/wiki/Advanced-Guide)
* [User Settings](https://github.com/mukunku/ParquetViewer/wiki/User-Settings)
* [Translations](https://github.com/mukunku/ParquetViewer/wiki/Translations)
* [Privacy Policy](https://github.com/mukunku/ParquetViewer/wiki/Privacy-Policy)
* [Code Signing Policy](https://github.com/mukunku/ParquetViewer/wiki/Code-signing-policy)
* [Make Default App for .parquet Files](https://github.com/mukunku/ParquetViewer/wiki/Make-Default-App-for-.parquet-Files)