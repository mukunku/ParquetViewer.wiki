The Parquet Viewer contains some unique bonus utilities that strive to make every developer's day a little bit easier. 

These are located under the '**Tools**' menu.

## Get SQL Create Table Scripts

This utility will generate an ANSI SQL 'CREATE TABLE' script matching the schema of the *selected* fields for the currently loaded parquet file. This is handy if a SQL table is needed that matches the schema of the parquet file. Or if the data types of each field needs to be quickly analyzed for any reason.

## Metadata Viewer

This tool will read the Thrift metadata that is stored in every parquet file (at least in the parquet-dotnet library we use that's how it is) as well as any additional custom metadata that is found. Values will mostly be provided raw as currently there is no easy way to deserialize custom metadata such as `ARROW:schema` [metadata](https://arrow.apache.org/docs/cpp/parquet.html#serialization-details).

