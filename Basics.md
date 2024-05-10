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
    * All parquet files in the folder and its subfolders will be loaded in alphabetical order based on their relative file paths.
    * Files with the `.parquet` extension will be loaded. If none are found, all files will be loaded regardless of extension.  
3. Select the fields you would like loaded
    * The lesser the amount of fields selected the faster the data will be loaded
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

![record offset screenshot](https://github.com/mukunku/ParquetViewer/assets/4502154/f54103d9-fa44-4af9-a408-1652e9b02e8e)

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

## Record Count (Row Count)
Determines how many records (aka rows) will be loaded from the open parquet file(s). By default ParquetViewer loads 1000 records when opening a new file. 

![record count screenshot](https://github.com/mukunku/ParquetViewer/assets/4502154/3f04091d-3b5d-4472-9df6-fc8c52f401e6)

To load more data from your files into ParquetViewer increase this value as needed. Keeping in mind that loading more records will require more system memory.

You may also click the `Load all records (Ctrl+E)` button next to the Record Count to load all the rows available in the open Parquet file(s).

![Load all records button screenshot](https://github.com/mukunku/ParquetViewer/assets/4502154/479e3a98-80eb-43ac-9b00-5f21f5bef2f1)

Note: If the button is disabled, that means all records have been loaded and there are no more records to load.

## `ParquetViewer.exe` vs `ParquetViewer_SelfContained.exe`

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
</table>

Both versions of the app are equivalent in performance when in comes to opening parquet files. 