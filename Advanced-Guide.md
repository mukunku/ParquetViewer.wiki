This page shares details on some of the less visible functionality of ParquetViewer tailored to power users.

## Column Formatting
It is possible to control how ParquetViewer renders some data types.

### Date / DateTime

By default, datetime values are rendered in the user's local format. However, you can globally control the format used for both rendering and exporting via the `Edit → Date Format` options. See: [User Settings](https://github.com/mukunku/ParquetViewer/wiki/User-Settings) for more details.

### Float / Double

By right-clicking on the header of a column of this type you will be presented with two rendering options:
* Scientific (Default)
* Decimal

Scientific rendering is the more accurate and default option. But decimal rendering can be useful for readability when dealing with very small/large fractions:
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

By default, binary data will be rendered in hexadecimal digits: `A0-B1-C2-...`. However by right-clicking the header of such a column users can select from a list of different rendering options.

The three default options are:
* Hex (Default)
* Base64
* Size

<img width="206" height="102" alt="477279426-365795ba-9426-4db4-ac90-a2fe981b7604" src="https://github.com/user-attachments/assets/041b268d-6f63-49a4-a052-edc376a39326" />

Note: Unlike date format changes, this formatting change won't affect file exports. 

## Middle-Click Image Peek

If a Struct field conforms to the [HuggingFace image format](https://huggingface.co/docs/hub/en/datasets-image#parquet-format) you may middle-mouse click on the field to directly quick peek at the image, skipping the step to open the Struct itself first.

**HuggingFace Image Format:**
```
{
    "bytes": ...
    "path": ...
}
```

<details>
<summary><b>Example:</b></summary>
<img alt="middle-click" src="https://github.com/user-attachments/assets/b0c0a479-1f7b-4879-8fb1-7ec721a4fa4e"/>
</details>

## Freezing Columns
If the horizontal scroll bar is visible you may right-click on the header of any column to freeze it and all columns before it. This allows those columns to always be visible when horizontally scrolling within the main grid of ParquetViewer.

<details>
<summary><b>Example:</b></summary>
<img alt="freeze-column" src="https://github.com/user-attachments/assets/0b92d5b8-18ad-49fe-945f-ee87f98ea0fb" />
</details>

It's worth noting that columns can be re-arranged by dragging and dropping them.
