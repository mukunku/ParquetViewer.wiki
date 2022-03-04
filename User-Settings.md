This page lists user configurable settings that affect how Parquet Viewer works.

## User Settings
| Setting | Explanation |
| ------------ | ---------- |
| Edit -> Date Format | Changes how date values are formatted when being displayed. <br> -**Default**: Dates will be displayed in the user's local date format <br> -**ISO 8601**: The following date format will be used: 'yyyy-MM-ddTHH:mm:ss.fffZ' | 
| Edit -> Parquet Engine | Changes how parquet files are processed. <br> -**Default**: The default engine to read parquet files <br> -**Multithreaded**: Same as the default engine except all the threads on the users CPU will be utilized (Will increase read performance at the cost of CPU usage) |
| Edit -> Column Sizing | Determines the default column sizing when a new parquet file is loaded.<br> -**Default**: All columns will start with the same size, regardless of their contents. <br> -**Column Names**: Columns will be as wide as their name requires. <br> -**Columns and Contents**: Column widths will be adjusted to fit all cell contents. (May slow performance when loading many cells of data) |