## How to Open a Parquet File for Viewing:
1. Go to File → Open (CTRL + O)

![](https://github.com/mukunku/ParquetViewer/blob/master/wiki_images/open.png)

2. Select the Parquet File you'd like to open    

![](https://github.com/mukunku/ParquetViewer/blob/master/wiki_images/open2.png)

3. Once file analysis is done, select the fields you would like loaded.
* The lesser the amount of fields selected the faster the data will be loaded
* File analysis might take several minutes depending on the Parquet file's size (Multiple GB's)

![](https://github.com/mukunku/ParquetViewer/blob/master/wiki_images/fieldselection.png)

4. By default the first 1000 records will be displayed in the UI
* This is because records need to be loaded into memory in order to be displayed
* This can be adjusted by the settings in the top-right corner

## Selected Fields
Changed your mind and want to load a different set of fields from the open parquet file? 

* Go to Edit → Add/Remove Fields (CTRL + F)

![](https://github.com/mukunku/ParquetViewer/blob/master/wiki_images/addremove.png)
This will let you skip the File Analysis step
