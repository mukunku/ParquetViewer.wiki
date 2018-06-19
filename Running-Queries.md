The utility allows users to run some simple SQL-like queries on the Parquet data.

## Query Syntax
The syntax for the queries can be found under **Help → Query Syntax**

![](https://github.com/mukunku/ParquetViewer/blob/master/wiki_images/help_querysyntax.png)

The syntax is very similar to SQL except for how Dates are handled. Example query formats can be found below:

| Type of Data | Example(s) |
| ------------ | ---------- |
| NULL Check | WHERE field_name IS NULL <br> WHERE field_name IS NOT NULL | 
| NULL Check | WHERE field_name IS NULL WHERE field_name IS NOT NULL | 
| Datetime | field_name >= #01/01/2000# |
|  |  |
|  |  |
|  |  |
|  |  |
	

	
WHERE 
Numeric	
WHERE field_name <= 123.4
String	
WHERE field_name LIKE '%value%'
WHERE field_name = 'string value'
Using Multiple Conditions	
WHERE (field_1 > #01/01/2000# AND field_1 < #01/01/2001#) OR field_2 = 100 OR field_3 = 'string value'
