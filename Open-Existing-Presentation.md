### Aspose.Slides

```
//Instantiate Presentation class that represents PPTX file
Presentation pres = new Presentation(dataPath + "presentation.pptx");

// Save presentation with chart
pres.save(dataPath + "Aspose-Duplicate.pptx", SaveFormat.Pptx);
```

[![Download](https://cloud.githubusercontent.com/assets/4299380/6079154/3820b350-ae23-11e4-96b8-0a8f39dd2dde.png)](https://asposejavadocx4j.codeplex.com/releases) [**Download Example Code**](https://asposejavadocx4j.codeplex.com/downloads/get/1427083)

### PPTX4j

```
String inputfilepath = dataPath + "presentation.pptx";

PresentationMLPackage presentationMLPackage = 
	(PresentationMLPackage)OpcPackage.load(new java.io.File(inputfilepath));
		
System.out.println("\n\n saving .. \n\n");
presentationMLPackage.save(new java.io.File(dataPath + "Pptx4j-Duplicate.pptx"));
```

[![Download](https://cloud.githubusercontent.com/assets/4299380/6079154/3820b350-ae23-11e4-96b8-0a8f39dd2dde.png)](https://asposejavadocx4j.codeplex.com/releases) [**Download Example Code**](https://asposejavadocx4j.codeplex.com/downloads/get/1427083)