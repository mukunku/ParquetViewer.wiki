This page lists user configurable settings that affect how ParquetViewer works.

| Setting | Explanation |
| ------------ | ---------- |
| Edit → Date Format | Changes how date values are formatted when being displayed or exported. <br> -**Default**: Dates will be displayed in the user's local date format <br> -**ISO 8601**: The following date format will be used: `yyyy-MM-ddTHH:mm:ss.fffZ` <br> -**ISO 8601 (Alt 1)**: The following date format will be used: `yyyy-MM-dd HH:mm:ss.fff` <br> -**ISO 8601 (Alt 2)**: The following date format will be used: `yyyy-MM-dd HH:mm:ss` | 
| Edit → Column Sizing | Determines the default column sizing when a new parquet file is loaded.<br> -**Default**: All columns will start with the same size, regardless of their contents. <br> -**Column Names**: Columns will be as wide as their name requires. <br> -**Columns and Contents**: Column widths will be adjusted to fit all cell contents. |
| Edit → Always Load All Records | If checked, whenever a parquet file is opened the **Record Count** field will initially contain the exact count needed to load all the data into memory. |