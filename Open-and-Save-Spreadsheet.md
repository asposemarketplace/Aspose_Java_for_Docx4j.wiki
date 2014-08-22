### Aspose.Cells

```
//Creating an Workbook object with an Excel file path
Workbook workbook = new Workbook("data/xlsx4j/pivot.xlsm");

//Saving the Excel file
workbook.save("data/xlsx4j/pivot-rtt-Aspose.xlsm");
```

### Xlsx4j

```
String inputfilepath  = "data/xlsx4j/pivot.xlsm";

boolean save = true;
String outputfilepath = "data/xlsx4j/pivot-rtt-xlsx4j.xlsm";

// Open a document from the file system
// 1. Load the Package
OpcPackage pkg = OpcPackage.load(new java.io.File(inputfilepath));

// Save it

if (save) {     
    SaveToZipFile saver = new SaveToZipFile(pkg);
    saver.save(outputfilepath);
}
```

**Download** [Source Code](https://github.com/asposemarketplace/Aspose_Java_for_Docx4j/releases/download/Cells-vs-xlsx4j-1.0/Open.Save.Spreadsheet.Aspose.Cells.vs.Xlsx4j.zip)