**_markup_** = annotation or other marks within a text intended to instruct a compositor, typist, or web developer how a particular passage should be printed, laid out, or displayed  
  
**_markup language_** = set of markup conventions specifying how markup is to be distinguished from text, what markup is allowed, what markup is required, and what the markup means  
  
Generalizing from that sense, we define **_encoding_** as any means of making explicit an interpretation of a text using a markup language.
  
# What is XML?  
 
XML stands for e**X**tensible **M**arkup **L**anguage, and it’s a standard system for storing and accessing information used practically everywhere around the world. For our purposes as researchers, it’s an excellent method for storing information, and for preparing to share it with the public. We write XML to form hierarchies (or nested structures) of information in order to locate and extract said information (whether that be for presentation as HTML, creation of data visualizations, or more simply—information searchability.) 

XML is _descriptive_ rather than _presentational_. For our purposes,  
- **XML = _convey document's content & structure_**  
                            and  
- **HTML = _convey document's appearance on a webpage_**.

**XML is interested in the meaning of data more than in its presentation.** While most other markup languages are concerned with mimicking how a document appears, XML can extend beyond presentation markup **because it does not have a fixed set of tags**. This makes XML documents multi-purposing. So that you can mark up a text only once and then use it for multiple purposes.     

## Some XML Vocabulary:
  
![image of example XML element: <element attribute="attribteValue">Hello I am the content of this element.</element>](https://github.com/RJP43/LiliElbe_EngagedLearners/blob/master/WIKIandREADMEmaterials/element.jpg)

---

- **TAG:** _the text between the left angle bracket (`<`) and the right angle bracket (`>`)._  

There are starting tags and ending tags. A start tag is defined with angle brackets, and an end tag looks like a start tag, except it has a forward slash after the opening angle bracket. In its most basic form, this is what tagged text looks like:
```
<instructor>Caroline McCraw</instructor>
```
```<instructor>``` is the **start tag**  
```Caroline McCraw``` is the **content**  
```</instructor>``` is the **end tag**  

This tag classifies the name "Caroline McCraw" as an instructor. You can imagine how we could then create tags for _students_, _editors_, etc. 

--- 

- **ELEMENT:** _the start tag, content, and end tag._  

In the example above, ```<instructor>Caroline McCraw</instructor>``` is the **element**.  

Elements can include text and/or other elements! Elements can be _nested_ inside one another to provide more detailed information.  

An example of _nested elements_ is:
```
<instructor>Caroline <surname>McCraw</surname></instructor>
```  

The ```surname``` element is nested _inside_ the ```instructor``` element.  

The **element name** refers to the text written inside of the start and end tags. In this example, the **element names** is ```instructor``` and ```surname```.  

---
  
* **ATTRIBUTE:** _a name-value pair inside the start tag of an element._  

Elements can include something called attributes— an additional markup that gives supplementary information about an element (attributes are sort of like adjectives, or descriptive modifiers). They consist of an _attribute name_ and an _attribute value_. 

Here is an example of an element with an attribute:  
```
<instructor username="cmccraw" pronoun="she">Caroline <surname>McCraw</surname></instructor>
```

Whew! Let's break it down—  

```<instructor username="cmccraw" pronoun="she">Caroline <surname>McCraw</surname></instructor>``` is an **element**  
```<surname>McCraw</surname>``` is also an **element** that is nested inside the ```instructor``` element  
```instructor``` and ```surname``` are both an **element names**   
```username``` and ```pronoun``` are both **attribute names**; they add classification information to the ```instructor``` element  
```cmccraw``` and ```she``` are both **attribute values**; they are attribute information specific to the content (```Caroline McCraw```)

---   
    
- **SELF-CLOSING ELEMENT:**   
![image of example self-closing element; <lb n="1251"/>](https://github.com/RJP43/LiliElbe_EngagedLearners/blob/master/WIKIandREADMEmaterials/selfClosing_element.jpg)  
In special cases, XML elements can actually have no content at all! These are called _self-closing elements_ and they have a special syntax so that they open and close inside a single tag.  
  
* Don't contain text or any other elements.  
   
* Consist of a single tag - *smush* the start and end tag together.  
  
* May have attributes. 
  
## This is a XML Comment:  
`<!-- comment text goes here -->`  
_Note: Two dashes in the middle of a comment are not allowed._ When writing XML comments we recommend encoders provide their initials and the date the comment is being left. We want you to think of XML comments as breadcrumbs to future encoders and processors of your XML; therefore, be sure to use complete sentences and leave logical comments that can be understood by others even after you are no longer working on the project.    

## These are XML Reserved Characters & How To Escape Them:
`<` less than - `&lt;`      
`>` greater than - `&gt;`  
`&` ampersand - `&amp;`  	       

# Understanding the XML Hierarchy  
Elements when brought together conform to a particular hierarchy. The following three analogies will help you better understand a *well-formed*, *properly-nested* XML hierarchy:  
  
1. [Nesting Dolls](https://github.com/RJP43/LiliElbe_EngagedLearners/blob/master/WIKIandREADMEmaterials/XML_nestingDolls.jpg)  
![photo of Russian Nesting Dolls with each doll sitting outside of their parent doll](https://github.com/RJP43/LiliElbe_EngagedLearners/blob/master/WIKIandREADMEmaterials/XML_nestingDolls.jpg)  
Elements are Russian Nesting Dolls - “Well-formedness = Nested-ness” - Everything is properly delimited, There is a single root element (“the big doll”) that contains all of the other elements both structural and contextual in nature, No elements overlap 
 
2. [Family Tree](https://github.com/RJP43/LiliElbe_EngagedLearners/blob/master/WIKIandREADMEmaterials/XML_FamilyTree.jpg)  
![a data tree with book as the root and page divisions as the youngest child](https://github.com/RJP43/LiliElbe_EngagedLearners/blob/master/WIKIandREADMEmaterials/XML_FamilyTree.jpg)  
Elements form trees - Reference relationships: Ancestor, Descendant, Sibling, Parent, Grandparent. Humanities scholars use XML to represent their documents because the tree model is convenient both as a logical representation (meaning some aspects of the inherent structure of documents are tree-like) and for programming purposes (meaning computers can process tree representations efficiently).    
  
3. [Boxes in Boxes](https://github.com/RJP43/LiliElbe_EngagedLearners/blob/master/WIKIandREADMEmaterials/XML_BoxesInBoxes.jpg)  
![a data visualization of a book's content divided out into boxes sitting within other boxes with book being the outer box and page divisions being the smallest most internal box](https://github.com/RJP43/LiliElbe_EngagedLearners/blob/master/WIKIandREADMEmaterials/XML_BoxesInBoxes.jpg)  
Elements are boxes - Attributes distinguish box types  
  
# Rules for "Well-Formed" XML
  
* The XML prolog is optional; however, if it exists, it must come first in the document.  
           _Example XML prolog:_ `<?xml version="1.0" encoding="UTF-8"?>`  

* An XML document must be contained in a single element. That single element is called the root element, and it contains all the text and any other elements.   

* XML elements can't overlap - elements must be _properly nested_ - need a start and end (or self-closing)  

* XML elements are case sensitive - the start and end tag must match - `<person>` vs `<PERSON>` vs `<Person>`  

* Attributes must have values and those values must be enclosed within quotation marks.  
  

# So... what does this all look like?

For this project, the encoding process looks something like this:  

**Encoding Phase 1:**

![Encoding Stage #1 Screenshot](https://github.com/cmccraw/LiliElbe_EngagedLearners/blob/master/WIKIandREADMEmaterials/encoding_stage1.png)

On the left is the original text; on the right is the XML text. What do you notice?  

There are ```<p></p>``` tags to show paragraph elements. There are ```<name></name>``` tags wrapped around people's names. 
The next phase of encoding adds more information.  

**Encoding Phase 2:**  

![Encoding Phase #2 Screenshot](https://github.com/cmccraw/LiliElbe_EngagedLearners/blob/master/WIKIandREADMEmaterials/encoding_stage2.png)  

The ```type``` attribute indicates that this is a ```chapter```.  

The ```key``` attributes provide specific keywords that link people and places that are repeated throughout the text.  

Ultimately, when the XML is converted to HTML and posted to the website, the text will appear like this:
![Website view of XML encoded text](https://github.com/cmccraw/LiliElbe_EngagedLearners/blob/master/WIKIandREADMEmaterials/encoding_view.png)  

You can see that the people and place names are all hyperlinked. The paragraph numbers are listed on the left, and the chapter number is at the top. All of this information is drawn from the information in the XML!
