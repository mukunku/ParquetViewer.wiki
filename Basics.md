## Open a Parquet File for Viewing
1. Go to File → Open (CTRL + O)

    ![](https://github.com/mukunku/ParquetViewer/blob/master/wiki_images/open.png)

2. Select the Parquet File you'd like to open    

    ![](https://github.com/mukunku/ParquetViewer/blob/master/wiki_images/open2.png)

3. Select the fields you would like loaded
    * The lesser the amount of fields selected the faster the data will be loaded

    ![](https://github.com/mukunku/ParquetViewer/blob/master/wiki_images/fieldselection.png)

4. By default the first 1000 records will be displayed in the UI
    * This is because records need to be loaded into memory in order to be displayed
    * This can be adjusted by the settings in the top-right corner

## Open a Folder for Viewing
1. Go to File → Open Folder (CTRL + SHIFT + O)
2. Select the folder containing your partitioned parquet data
    * All parquet files in the folder and its subfolders will be loaded in alphabetical order
    * Files with the `.parquet` extension will be loaded. If none are found, all files will be loaded regardless of extension.  
3. Select the fields you would like loaded
    * The lesser the amount of fields selected the faster the data will be loaded

    ![](https://github.com/mukunku/ParquetViewer/blob/master/wiki_images/fieldselection.png)

4. By default the first 1000 records will be displayed in the UI
    * This is because records need to be loaded into memory in order to be displayed
    * This can be adjusted by the settings in the top-right corner

***

## Select Fields
Changed your mind and want to load a different set of fields from the open parquet file? 

* Go to Edit → Add/Remove Fields (CTRL + F)

![](https://github.com/mukunku/ParquetViewer/blob/master/wiki_images/addremove.png)

This will let you skip the File Analysis step

***

## Record Offset (Navigating Files)
By default the first 1000 records are loaded and displayed within the utility.  
In order to look at the second 1000, for example, you must increase the Record Offset option:

![](https://github.com/mukunku/ParquetViewer/blob/master/wiki_images/recordoffset.png)

This option can be located at the top right portion of the UI

### Example
1. Let's say we have a parquet file with 28000 records.
2. By default the utility will load the first 1000:
    Record Offset: 0 - Record Count: 1000
3. This can be seen in the bottom right of the status bar:

    ![](https://github.com/mukunku/ParquetViewer/blob/master/wiki_images/0to1000.png)

4. In order to look at the next 1000 records, you must increase the Record Offset by 1000
5. The utility will automatically load the next 1000 records
6. This can be confirmed by looking at the status bar:

    ![](https://github.com/mukunku/ParquetViewer/blob/master/wiki_images/1000to2000.png)

Note: You can increase the record count to view a larger window of records.