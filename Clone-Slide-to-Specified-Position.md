### Aspose.Slides

```
//Instantiate Presentation class that represents a presentation file
Presentation pres = new Presentation("data/presentation.pptx");

//Clone the desired slide to the end of the collection of slides in the same presentation
ISlideCollection slds = pres.getSlides();

//Clone the desired slide to the specified index in the same presentation
slds.insertClone(2, pres.getSlides().get_Item(1));
```

**Download** [Source Code](https://asposejavadocx4j.codeplex.com/downloads/get/959953)

For More Examples, Please Visit [Aspose Docs](http://www.aspose.com/docs)