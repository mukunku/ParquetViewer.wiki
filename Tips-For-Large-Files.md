Here are some tips on how to deal with larger Parquet files.

# Load only fields you care about
By default the application will try to load all the fields within the Parquet file. This might be okay for smaller files but when dealing with larger files selecting all the fields might not be very efficient

![](https://github.com/mukunku/ParquetViewer/blob/main/wiki_images/subsetfields.png)

Reducing the amount of fields to load will decrease load times and reduce memory usage, allowing more records to be loaded into memory for display and querying.

# View your file in smaller chunks
If your Parquet file has too many records it might not be possible to load all of them into memory. 

Instead you could set the [Record Count](https://github.com/mukunku/ParquetViewer/wiki/Basics#record-count-row-count) value to something your PC can handle:

![record count screenshot](https://github.com/mukunku/ParquetViewer/blob/main/wiki_images/recordcount.png)

And then utilize the [Record Offset](https://github.com/mukunku/ParquetViewer/wiki/Basics#record-offset-navigating-files) field to navigate the file instead:

![record offset screenshot](https://github.com/mukunku/ParquetViewer/blob/main/wiki_images/recordoffset.png)