### Aspose.Slides

```
//Instantiate Presentation class that represents a presentation file
Presentation pres = new Presentation("data/presentation.pptx");

//Apply circle type transition on slide 1
pres.getSlides().get_Item(0).getSlideShowTransition().setType(TransitionType.Circle);

//Apply comb type transition on slide 2
pres.getSlides().get_Item(1).getSlideShowTransition().setType( TransitionType.Comb);

//Apply zoom type transition on slide 3
pres.getSlides().get_Item(2).getSlideShowTransition().setType(TransitionType.Zoom);

//===============================================
//Apply circle type transition on slide 4
pres.getSlides().get_Item(3).getSlideShowTransition().setType(TransitionType.Circle);
//Set the transition time of 3 seconds
presentation.getSlides().get_Item(3).getSlideShowTransition().setAdvanceOnClick( true);
presentation.getSlides().get_Item(3).getSlideShowTransition().setAdvanceAfterTime (3000);
```

**Download** [Source Code](https://asposejavadocx4j.codeplex.com/downloads/get/917675)

For More Examples, Please Visit [Aspose Docs](http://www.aspose.com/docs/display/slidesjava/Programmers+Guide)