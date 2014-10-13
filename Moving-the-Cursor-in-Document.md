### Aspose.Words

```
Document doc = new Document("data/document.doc");
DocumentBuilder builder = new DocumentBuilder(doc);

//Shows how to access the current node in a document builder.
Node curNode = builder.getCurrentNode();
Paragraph curParagraph = builder.getCurrentParagraph();

// Shows how to move a cursor position to a specified node.
builder.moveTo(doc.getFirstSection().getBody().getLastParagraph());

// Shows how to move a cursor position to the beginning or end of a document.
builder.moveToDocumentEnd();
builder.writeln("This is the end of the document.");

builder.moveToDocumentStart();
builder.writeln("This is the beginning of the document.");
```

**Download** [Source Code](https://asposejavadocx4j.codeplex.com/downloads/get/920056)

For More Examples, Please Visit [Aspose Docs](http://www.aspose.com/docs/display/wordsjava/Programmers+Guide)