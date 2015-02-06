### Aspose.Slides

```
// Instantiate Presentation class that represents the PPTX
Presentation pres = new Presentation();

//Get the first slide
ISlide sld = (ISlide)pres.getSlides().get_Item(0);

//Add an AutoShape of Rectangle type
IAutoShape ashp = sld.getShapes().addAutoShape(ShapeType.Rectangle, 150, 75, 150, 50);

//Add ITextFrame to the Rectangle
ashp.addTextFrame("Hello World");
```
[![Download](https://cloud.githubusercontent.com/assets/4299380/6079154/3820b350-ae23-11e4-96b8-0a8f39dd2dde.png)](https://asposejavadocx4j.codeplex.com/releases) [**Download Example Code**](https://asposejavadocx4j.codeplex.com/downloads/get/1427080)

### PPTX4j

```
// Where will we save our new .ppxt?
String outputfilepath = dataPath + "Pptx4jHelloWorld.pptx";
if (MACRO_ENABLE) outputfilepath += "m";

// Create skeletal package, including a MainPresentationPart and a SlideLayoutPart
PresentationMLPackage presentationMLPackage = PresentationMLPackage.createPackage(); 

if (MACRO_ENABLE) {
	ContentTypeManager ctm = presentationMLPackage.getContentTypeManager();
	ctm.removeContentType(new PartName("/ppt/presentation.xml") );
	ctm.addOverrideContentType(new URI("/ppt/presentation.xml"), ContentTypes.PRESENTATIONML_MACROENABLED);
}
 
// Need references to these parts to create a slide
// Please note that these parts *already exist* - they are
// created by createPackage() above.  See that method
// for instruction on how to create and add a part.
MainPresentationPart pp = (MainPresentationPart)presentationMLPackage.getParts().getParts().get(
		new PartName("/ppt/presentation.xml"));		
SlideLayoutPart layoutPart = (SlideLayoutPart)presentationMLPackage.getParts().getParts().get(
		new PartName("/ppt/slideLayouts/slideLayout1.xml"));

// OK, now we can create a slide
SlidePart slidePart = new SlidePart(new PartName("/ppt/slides/slide1.xml"));
slidePart.setContents( SlidePart.createSld() );		
pp.addSlide(0, slidePart);

// Slide layout part
slidePart.addTargetPart(layoutPart);

		
// Create and add shape
Shape sample = ((Shape)XmlUtils.unmarshalString(SAMPLE_SHAPE, Context.jcPML) );
slidePart.getContents().getCSld().getSpTree().getSpOrGrpSpOrGraphicFrame().add(sample);
```

[![Download](https://cloud.githubusercontent.com/assets/4299380/6079154/3820b350-ae23-11e4-96b8-0a8f39dd2dde.png)](https://asposejavadocx4j.codeplex.com/releases) [**Download Example Code**](https://asposejavadocx4j.codeplex.com/downloads/get/1427080)