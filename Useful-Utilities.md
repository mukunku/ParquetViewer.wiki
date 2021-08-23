Parquet Viewer contains some bonus utilities that strive to make every developer's day a little bit easier. 

These are located under the '**Tools**' menu.

## Get SQL Create Table Scripts

This utility will generate an ANSI SQL 'CREATE TABLE' script matching the schema of the *selected* fields for the currently loaded parquet file. This is handy if a SQL table is needed that matches the schema of the parquet file. Or if the data types of each field needs to be quickly analyzed for any reason.

## Metadata Viewer

This tool will read the Thrift metadata that is stored in every parquet file (at least in the parquet-dotnet library we use that's how it is) as well as any additional custom metadata that is found. Supported metadata are: `thrift` (default), `pandas`, `arrow:schema`. Other metadata will be displayed raw. If you come across custom metadata that is not human readable, feel free to open an issue ticket to see if we can add support for that type of metadata.

