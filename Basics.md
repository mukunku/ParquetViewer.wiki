## Open a Parquet File for Viewing
1. Go to File → Open (CTRL + O)

    ![](https://github.com/mukunku/ParquetViewer/blob/main/wiki_images/open.png)

2. Select the Parquet File you'd like to open    

    ![](https://github.com/mukunku/ParquetViewer/blob/main/wiki_images/open2.png)

3. Select the fields you would like loaded
    * The lesser the amount of fields selected the faster the data will be loaded

    ![](https://github.com/mukunku/ParquetViewer/blob/main/wiki_images/fieldselection.png)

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

![](https://github.com/mukunku/ParquetViewer/blob/main/wiki_images/addremove.png)

***

## Record Count (Row Count)
Determines how many records (aka rows) will be loaded from the open parquet file(s). By default ParquetViewer loads 1000 records when opening a new file. 

![record count screenshot](https://github.com/mukunku/ParquetViewer/assets/4502154/3f04091d-3b5d-4472-9df6-fc8c52f401e6)

To load more data from your files into ParquetViewer increase this value as needed. Keeping in mind that loading more records will require more system memory.

You may also click the `Load all records (Ctrl+E)` button next to the Record Count to load all the rows available in the open parquet file(s).

![Load all records button screenshot](https://github.com/mukunku/ParquetViewer/assets/4502154/479e3a98-80eb-43ac-9b00-5f21f5bef2f1)

Note: If the button is disabled, all records have been loaded and there are no more records to load.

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

    ![](https://github.com/mukunku/ParquetViewer/blob/main/wiki_images/0to1000.png)

4. In order to look at the next 1000 records, you must increase the Record Offset by 1000
5. The utility will automatically load the next 1000 records
6. This can be confirmed by looking at the status bar:

    ![](https://github.com/mukunku/ParquetViewer/blob/main/wiki_images/1000to2000.png)

## Column Formatting
It is possible to control how ParquetViewer renders some data types.

### Date / DateTime

By default, datetime values are rendered in the user's local format. However, you can globally control the format used for both rendering and exporting via the `Edit → Date Format` options. See: [User Settings](https://github.com/mukunku/ParquetViewer/wiki/User-Settings) for more details.

### Float / Double

By right-clicking on the header of a column of this type you will be presented with two rendering options:
* Scientific (Default)
* Decimal

Scientific rendering is the more accurate and default option. But decimal rendering is useful when dealing with very small/large fractions if the user doesn't prefer scientific notations:
<table>
<thead>
<tr>
<th>Scientific Notation</th>
<th>Decimal Notation</th>
</tr>
</thead>
<tbody>
<tr>
<td>
<img width="204" height="75" alt="image" src="https://github.com/user-attachments/assets/4f16bdf2-5510-421f-87be-54a47b4d77a2" />
</td>
<td>
<img width="263" height="75" alt="477281039-7d37832c-bf6f-485d-a8e7-a9638e2fbe6a" src="https://github.com/user-attachments/assets/10e40f39-3a89-45d4-82d1-aa40a6ca2eae" />
</td>
</tr>
</tbody>
</table>

Note: Unlike date format changes, this formatting change won't affect file exports. 

### Binary Data

By default, binary data will be rendered in Hexadecimal digits: `A0-B1-C2-...`. However by right-clicking the header of such a column users can select from a list of different rendering options.

The three default options are:
* Hex (Default)
* Base64
* Size

<img width="206" height="102" alt="477279426-365795ba-9426-4db4-ac90-a2fe981b7604" src="https://github.com/user-attachments/assets/041b268d-6f63-49a4-a052-edc376a39326" />

Note: Unlike date format changes, this formatting change won't affect file exports. 