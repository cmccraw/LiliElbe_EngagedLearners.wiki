# LEDA Encoding Workflow Cheatsheet

This page will walk you through the steps of our LEDA encoding process for letters and periodicals. Reference the [LEDA Encoding Guidelines](https://github.com/cmccraw/LiliElbe_EngagedLearners/blob/master/ProjectDocs/encodingGuidelines.md) for more specific questions. 

**Quick Links:**
- :star: [**Encoding Workflow Cheatsheet**](https://github.com/cmccraw/LiliElbe_EngagedLearners/wiki/Encoding-Workflow-Cheatsheet) :star: - _Step-by-step guide for encoding, XML proofing, and HTML proofing supplemental archival materials for LEDA._
- [**LEDA Encoding Guidelines**](https://github.com/cmccraw/LiliElbe_EngagedLearners/blob/master/ProjectDocs/encodingGuidelines.md) - _Reference-style list of specific LEDA encoding rules._
- [**LEDA Prosopography**](https://github.com/RJP43/LiliElbe_EngagedLearners/blob/master/ProjectDocs/LEDA_Prosopography.xml) - _For locating key IDs for people and places._
- [**Sample Encoded Documents**](https://github.com/cmccraw/LiliElbe_EngagedLearners/tree/master/ProjectDocs/encodingExamples) - _Finished encoded documents, for reference._ ```(LiliElbe_EngagedLearners >> ProjectDocs >> encodingExamples)```
- [**TEI Header Template**](https://github.com/cmccraw/LiliElbe_EngagedLearners/blob/master/ProjectDocs/TEIHeader_Template.xml) - _Blank LEDA TEI header to be copy and pasted._
- **TEI Header Metadata Spreadsheets** - _For locating metadata about archival material to include in the TEI header._
  - [**#1: "TEI Header Info for Supplemental Materials"**](https://docs.google.com/spreadsheets/d/1yrAgk_F5xjuH9PuGPC4IcQKpynV04X9tASpehm_9-vQ/edit#gid=0)
  - [**#2: "LEDA Metadata Spreadsheet"**](https://docs.google.com/spreadsheets/d/1mjx2woFRvFUyuGWtDUyObjb6D2OXvWsbyIhWzeHwxZ8/edit?usp=sharing)
- [**LEDA ODD**](https://github.com/cmccraw/LiliElbe_EngagedLearners/blob/master/ProjectDocs/LEDA_ODD.rng) - _For schema validation during XML proofing._
- **Team Member Initials/Refs** - _For attributing credit to LEDA team members in respStmts in the TEI header._
  - [Fall 2019 Engaged Learners](https://github.com/cmccraw/LiliElbe_EngagedLearners/wiki/Meet-Our-Engaged-Learners)
  - [Additional LEDA Team Members](https://github.com/RJP43/LiliElbe_EngagedLearners/issues/35#issuecomment-476646163)
- [**Using Git Through Command Line**](https://github.com/cmccraw/LiliElbe_EngagedLearners/blob/master/WIKIandREADMEmaterials/Git_BasicCommands.md)
- **Questions?**
  - Post technical questions/problems on our [GitHub Issues](https://github.com/cmccraw/LiliElbe_EngagedLearners/issues). If there is not a relevant Issue already open to comment on, create a new Issue with the "help wanted" label. Be sure to tag @cmccraw and your groupmates. 
  - Post content-related questions/problems on your [Hour Tracking Spreadsheet](https://docs.google.com/spreadsheets/d/1pnN_HHr5SKX0AgF3wYu3F1XlqMcjZK-rfms4DCGTQug/edit?usp=sharing) under "Questions for the Editor(s)." These questions will be monitored by Dr. Caughie and Emily. 

## I. Getting Set Up

** _**If working in [command line](https://github.com/cmccraw/LiliElbe_EngagedLearners/blob/master/WIKIandREADMEmaterials/Git_BasicCommands.md), YOU MUST PULL before you start working!**_ **

1. Navigate to the file you will be working with on GitHub ```LiliElbe_EngagedLearners homepage >> ProjectDocs folder >> archivalMaterials >> Letters or Periodicals```, or click here for [archivalMaterials](https://github.com/cmccraw/LiliElbe_EngagedLearners/tree/master/ProjectDocs/archivalMaterials). 

2. Download the word processing document (.doc, .docx) and the image file (.jpeg, .pdf). _**Use the image file for reference as needed, and the word doc to copy/paste text from.**_

3. Open a new file in oXygen ```File >> New >> TEI >> All```

4. Save file in your designated "LEDA Encoding" folder. ```File >> Save As >> documentName.xml``` (For example, _1931-03-06ElbeKnudsen.xml_). See ["Standardize XML Filename"](https://github.com/cmccraw/LiliElbe_EngagedLearners/blob/master/ProjectDocs/encodingGuidelines.md#standardize-xml-filename) for more details. 

## II. Copy & Paste!

1. Replace the first line (```<? xml Version=”1.0” encoding=”UTF-8?>```) through ```</teiHeader>``` with everything from the [TEI Header Template](https://github.com/cmccraw/LiliElbe_EngagedLearners/blob/master/ProjectDocs/TEIHeader_Template.xml). 

2. **For Letters:**
Replace everything from ```<text>``` through ```</text>``` with the following:

```
<text>
   <body>
      <div type="original">
         <div rend="head" style="letter">
            <!--letter head; often includes address lines (with <placeName> elements) and date (in <date> elements)use <p> elements to separate lines -->
         </div>
         <div rend="body">
            <p><!--salutation; dear so and so--></p>
            <!--<p> elements should be used for each of the paragraphs making up the letter body-->
            <signed><!--transcription of signature in a linked <persName> element--></signed>
            <postscript>
               <!--transcription of content written after signature by letter author; ps-->
               <!--<p> elements should be used for each of the paragraphs making up postcript-->
            </postscript>
         </div>
      </div>
      <div type="translation">
         <div rend="head" style="letter">
            <!--letter head; often includes address lines (with <placeName> elements) and date (in <date> elements)use <p> elements to separate lines -->
         </div>
         <div rend="body">
            <p><!--salutation; dear so and so--></p>
            <!--<p> elements should be used for each of the paragraphs making up the letter body-->
            <signed><!--transcription of signature in a linked <persName> element--></signed>
            <postscript>
               <!--transcription of content written after signature by letter author; ps-->
               <!--<p> elements should be used for each of the paragraphs making up postcript-->
            </postscript>
         </div>
      </div>
   </body>
</text>

```
See [letterExample_0000-00-00ThomsenTHoyer.xml](https://github.com/cmccraw/LiliElbe_EngagedLearners/blob/master/ProjectDocs/encodingExamples/0000-00-00ThomsenTHoyer.xml) as an example. 

3. **For Periodicals (Journals, Magazines, Newspaper Articles):**
Replace everything from ```<text>``` through ```</text>``` with the following:
```
<text>
   <body>
      <div type="original">
         <div rend="head" style="periodical">
            <!--text that appears before headlines; could include title and date-->
            <p>
               <title><!--name of newspaper/mag/journal, if included in facsimile image otherwise delete--></title>
               <date when="yyyy-mm-dd"
                  ><!--exact transcription of date, if included in facsimile image otherwise delete--></date>
            </p>
         </div>
         <div rend="headlines">
            <list>
               <item rend="primary"><!--text of main headline--></item>
               <!--additional <item> elements with no @rend attribute value can be used to list sub-headlines-->
            </list>
         </div>
         <div rend="body">
            <!--<p> elements should be used for each of the paragraphs making up the article body-->
         </div>
      </div>
      <div type="translation">
         <div rend="head" style="periodical">
            <!--text that appears before headlines; could include title and date-->
            <p>
               <title><!--name of newspaper/mag/journal, if included in facsimile image otherwise delete--></title>
               <date when="yyyy-mm-dd"
                  ><!--exact transcription of date, if included in facsimile image otherwise delete--></date>
            </p>
         </div>
         <div rend="headlines">
            <list>
               <item rend="primary"><!--text of main headline--></item>
               <!--additional <item> elements with no @rend attribute value can be used to list sub-headlines-->
            </list>
         </div>
         <div rend="body">
            <!--<p> elements should be used for each of the paragraphs making up the article body-->
         </div>
      </div>
   </body>
</text>

```
See [periodicalExample_Sanheden.xml](https://github.com/cmccraw/LiliElbe_EngagedLearners/blob/master/ProjectDocs/encodingExamples/Sanheden.xml) as an example. 

4. Copy and paste the text from your document's word doc into the body of the XML doc.

## III. Metadata
1. Remove any unneeded sections of the TEI Header (when in doubt, don't remove and leave an encoder note). 

2. For now, don't worry about any of the link addresses. 

3. Add your name to the "Encoding Completed By" [respStmt](https://github.com/cmccraw/LiliElbe_EngagedLearners/blob/master/ProjectDocs/encodingGuidelines.md#responsibility-stmts-and-source-attributes).

4. Fill in any metadata that you can, drawing from the two metadata spreadsheets:
+ [**#1: "TEI Header Info for Supplemental Materials"**](https://docs.google.com/spreadsheets/d/1yrAgk_F5xjuH9PuGPC4IcQKpynV04X9tASpehm_9-vQ/edit#gid=0)
+ [**#2: "LEDA Metadata Spreadsheet"**](https://docs.google.com/spreadsheets/d/1mjx2woFRvFUyuGWtDUyObjb6D2OXvWsbyIhWzeHwxZ8/edit?usp=sharing)

5. Leave **Encoder Notes** if you have any questions, using the following format:
```<!-- Encoder Initials:yyyy-mm-dd: Encoder comment here.-->```

## IV. Body Text

1. Add ```<p>``` tags around paragraphs

2. Tag people (```<persName key="lili">Mrs. Lili Elvenes</persName>```) and places (```<placeName key="dresden">Dresden</placeName>```) using key IDs from the **_[LEDA_Prosopography.xml](https://github.com/RJP43/LiliElbe_EngagedLearners/blob/master/ProjectDocs/LEDA_Prosopography.xml)_**

See [Prosopography Markup](https://github.com/cmccraw/LiliElbe_EngagedLearners/blob/master/ProjectDocs/encodingGuidelines.md#prosopography-markup) for more details.

3. Dates: ```<date when="yyyy-mm-dd"><!--exact transcription of date, if included in facsimile image otherwise delete--></date>```

4. [Mimicking Print Stylistic Renderings](https://github.com/cmccraw/LiliElbe_EngagedLearners/blob/master/ProjectDocs/encodingGuidelines.md#mimicking-print-stylistic-renderings)

5. [Footnotes/Endnotes](https://github.com/cmccraw/LiliElbe_EngagedLearners/blob/master/ProjectDocs/encodingGuidelines.md#footnotes--endnotes)

6. [Additions, Deletions, Annotations](https://github.com/cmccraw/LiliElbe_EngagedLearners/blob/master/ProjectDocs/encodingGuidelines.md#encoding-tricky-transcriptions)

7. [Capturing Special Characters](https://github.com/cmccraw/LiliElbe_EngagedLearners/blob/master/ProjectDocs/encodingGuidelines.md#capturing-special-characters)

8. [Adding Editor, Translator, Encoder Comments](https://github.com/cmccraw/LiliElbe_EngagedLearners/blob/master/ProjectDocs/encodingGuidelines.md#editortranslator-comments)

## V. Checking for Errors

Make sure your XML is well-formed by seeing if oXygen presents any errors; make corrections accordingly. Reference [Introduction to XML](https://github.com/cmccraw/LiliElbe_EngagedLearners/wiki/Lesson-%236:-Introduction-to-Encoding:-XML) if needed.

## VI. XML Proofing

_When downloading files **you must be aware of where you save your project files** (so you can access them in oXygen and re-upload them after proofing) **and the file type (i.e. `.xml`, `.txt`, **`.rng`**)** of the files you are downloading/saving._
  

1. Have the XML file that you want to proof downloaded to your computer and stored in a specific folder (for example, create a folder called "_LEDA Encoding_" on your Desktop, and put the XML file there).

2. Then download the [`LEDA_ODD.rng`](https://raw.githubusercontent.com/cmccraw/LiliElbe_EngagedLearners/master/ProjectDocs/LEDA_ODD.rng) file **TO THE SAME FOLDER** where your XML file is. 

** **_When downloading the schema please note the file type must be `.rng`! If you download the schema and it comes in as a `.txt` file type your XML will not validate correctly!_**

** _Because the schema is being updated regularly, **you must download the schema fresh to your local computer at the start of EVERY WORK SESSION**! You can simply delete any old versions of LEDA_ODD.rng that are on your computer._

3. With the XML file open in Oxygen [associate the TEI-based LEDA schema to your XML](https://github.com/cmccraw/LiliElbe_EngagedLearners/wiki/Lesson-%237:-Introduction-to-Encoding:-Schematizing-&-TEI#how-to-associate-the-lili-elbe-digital-archives-tei-based-schema):
  - In the XML document you wish to validate against the schema, navigate to the taskbar and click ``` Document >> Schema >> Associate Schema```
  - Click on the file folder to browse your computer and locate your schema file (LEDA_ODD.rng)
  - Click ```ok```; oXygen should insert a superscript that looks like this:
```<?xml-model href="LEDA_ODD.rng" type="application/xml" schematypens="http://relaxng.org/ns/structure/1.0"?>```

- The above schema line with REPLACE the TEI schema lines in your XML file; therefore, it should appear after the XML prolog but before the root element (```<TEI xmlns="http://www.tei-c.org/ns/1.0">```). 

4. Run a validation check (which is the same as XML proofing) by clicking the icon that looks like a red check mark on a sheet of paper, and oXygen will run a fresh validation check. If your document fails its schema validation, the square in the upper left corner turns red and you can click through the errors to try and fix them. 

** **TIPS** **
Take note of your XML's structural hierarchy. Remember to use oXygen features that help you see the entirety of your file -- for example, it might be useful to use the soft-wrap feature in oXygen to avoid horizontal scrolling. Hold  `ctrl` or `cmd` (on Mac) + `shift` + `y` to invoke soft-wrap. 

The errors highlighted by the schema validation will direct your attention to some of the problematic encoding of you XML file; however, you must reference the [encoding guidelines](https://github.com/cmccraw/LiliElbe_EngagedLearners/blob/master/ProjectDocs/encodingGuidelines.md) to verify your XML has all of the components that make up the basic structural hierarchy of your text type. 

5. Read through the XML and be sure all of the people and places are encoded (see [Prosopography Markup section in the Guidelines](https://github.com/cmccraw/LiliElbe_EngagedLearners/blob/master/ProjectDocs/encodingGuidelines.md#prosopography-markup)) and properly linked to the correct `key` attribute-value assigned in the `xml:id` of each person and place in our [`LEDA_Prosopography.xml`](https://raw.githubusercontent.com/cmccraw/LiliElbe_EngagedLearners/master/ProjectDocs/LEDA_Prosopography.xml). 

If you are working on a file with a translation you will also need to implement our [Translation Segmentation markup](https://github.com/cmccraw/LiliElbe_EngagedLearners/blob/master/ProjectDocs/encodingGuidelines.md#texts-with-translations).  

## VII. Saving and Uploading

1. Save your .xml file in your "LEDA Encoding" folder. 

2. If there is not already an .xml file for your document on GitHub, simply upload the document to its folder in archivalMaterials. If you are updating a preexisting .xml file, either copy and paste your updated text into the GitHub file, or delete the old .xml file and upload the new .xml file. (See: [Uploading and Downloading Files on GitHub](https://github.com/cmccraw/LiliElbe_EngagedLearners/wiki/Lesson-%233%3A-Introduction-to-Version-Control-Software#uploading-files-on-the-github-web-interface))

3. When finished, tag Caroline and your groupmates on [Issue #10](https://github.com/cmccraw/LiliElbe_EngagedLearners/issues/10) to let her know that your document is ready for the next step.

**OR, see [Using Git Through Command Line](https://github.com/cmccraw/LiliElbe_EngagedLearners/blob/master/WIKIandREADMEmaterials/Git_BasicCommands.md) to pull/push your changes.**

## VIII. HTML Proofing
# Proofing HTML
 
_Here is the step-by-step process of proofing HTML:_  

## Preparing to Proof
1. Download HTML file to be proofed from its respective folder in ```archivalMaterials```.

2. Have the facsimile images of the original document ready to view (easiest way is to download them from the same ```archivalMaterials``` folder). 

3. Download  [`main.css`](https://github.com/cmccraw/LiliElbe_EngagedLearners/blob/master/ProjectDocs/main.css) in the same folder where you downloaded the HTML. **The CSS must be in the same folder as the HTML in order for you to see the proofing styles.**  

4. Open the HTML file in oXygen and change the CSS link line to reflect the CSS is in the same folder as your HTML. Like this: 
  - In the `<head>` element you will see this line: `<link rel="stylesheet" href="../../includes/main.css" />`  
  - Replace the line above with this: `<link rel="stylesheet" href="main.css" />`      
  
##  Proofing HTML   
1.  Open the HTML file that you downloaded in your web browser (Chrome, Firefox, etc.) by double-clicking on it, or by right clicking on the file, choosing ```Open With``` and select your web browser. 
 
2. In each HTML proofing view, it is listed what the various color coding and text styles indicate. You should first look over the file to be sure all parts of the document are rendering in the HTML. For example: if your file has a postscript does it appear in the HTML? Are people/places showing up as tagged?

Also check for:
  - typos
  - correct numbering (if applicable)
  - make sure both original and translation appear (if applicable)
  - make sure all parts of the letter are appearing (salutations, dates, etc.)

3. Use the facsimile images to confirm that all aspects of the letter are encoded and are appearing correctly.

4. Mark any errors or questions on the [HTML Proofing Corrections](https://docs.google.com/spreadsheets/d/14u5E9qRmaMs51TSS6GdRaHztSNG_KAuKKD1r5sRwcE4/edit?usp=sharing) spreadsheet.
  
_** Please note besides changing the CSS link, you will not make changes to the HTML. You do not need to save any changes to the HTML file, as we will use your notes from the spreadsheet to make changes to the XML. **_ 