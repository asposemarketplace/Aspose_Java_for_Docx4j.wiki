### Aspose.Slides

```
//Instantiate Presentation class that represents PPTX file
Presentation pres = new Presentation(dataPath + "presentation.pptx");

HtmlOptions htmlOpt = new HtmlOptions();
htmlOpt.setHtmlFormatter(HtmlFormatter.createDocumentFormatter("",false));

//Saving the presentation to HTML
pres.save(dataPath + "AsposeHTML.html", SaveFormat.Html, htmlOpt);
```

[![Download](https://cloud.githubusercontent.com/assets/4299380/6079154/3820b350-ae23-11e4-96b8-0a8f39dd2dde.png)](https://asposejavadocx4j.codeplex.com/releases) [**Download Example Code**](https://asposejavadocx4j.codeplex.com/downloads/get/1427084)

### PPTX4j

```
String inputfilepath = dataPath + "pptx-basic.xml";

// Where to save images
SvgExporter.setImageDirPath(dataPath);

PresentationMLPackage presentationMLPackage = 
	(PresentationMLPackage)PresentationMLPackage.load(new java.io.File(inputfilepath));		

// TODO - render slides in document order!
Iterator partIterator = presentationMLPackage.getParts().getParts().entrySet().iterator();
while (partIterator.hasNext()) {
	
    Map.Entry pairs = (Map.Entry)partIterator.next();
    
    Part p = (Part)pairs.getValue();
    if (p instanceof SlidePart) {
    	
    	System.out.println(
    			SvgExporter.svg(presentationMLPackage, (SlidePart)p)
    			);
    }
}

// NB: file suffix must end with .xhtml in order to see the SVG in a browser
```

[![Download](https://cloud.githubusercontent.com/assets/4299380/6079154/3820b350-ae23-11e4-96b8-0a8f39dd2dde.png)](https://asposejavadocx4j.codeplex.com/releases) [**Download Example Code**](https://asposejavadocx4j.codeplex.com/downloads/get/1427084)