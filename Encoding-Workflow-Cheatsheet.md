# LEDA Encoding Workflow Cheatsheet

This page will walk you through the steps of our LEDA encoding process for letters and periodicals. Reference the [LEDA Encoding Guidelines](https://github.com/cmccraw/LiliElbe_EngagedLearners/blob/master/ProjectDocs/encodingGuidelines.md) for more specific questions. 

**Quick Links:**
- [**LEDA Encoding Guidelines**](https://github.com/cmccraw/LiliElbe_EngagedLearners/blob/master/ProjectDocs/encodingGuidelines.md)
- [**LEDA Prosopography**](https://github.com/RJP43/LiliElbe_EngagedLearners/blob/master/ProjectDocs/LEDA_Prosopography.xml) (for key IDs)
- [**Complete Letter Example**](https://github.com/cmccraw/LiliElbe_EngagedLearners/blob/master/ProjectDocs/Examples/0000-00-00ThomsenTHoyer.xml)
- [**TEI Header Template**](https://github.com/cmccraw/LiliElbe_EngagedLearners/blob/master/ProjectDocs/TEIHeader_Template.xml)
- **TEI Header Metadata Spreadsheets:**
  - [**#1: "TEI Header Info for Supplemental Materials"**](https://docs.google.com/spreadsheets/d/1yrAgk_F5xjuH9PuGPC4IcQKpynV04X9tASpehm_9-vQ/edit#gid=0)
  - [**#2: "LEDA Metadata Spreadsheet"**](https://docs.google.com/spreadsheets/d/1mjx2woFRvFUyuGWtDUyObjb6D2OXvWsbyIhWzeHwxZ8/edit?usp=sharing)
- [**LEDA ODD**](https://github.com/cmccraw/LiliElbe_EngagedLearners/blob/master/ProjectDocs/LEDA_ODD.rng) (for schema validation)
- **Team Member Initials/Refs:**
  - [Fall 2019 Engaged Learners](https://github.com/cmccraw/LiliElbe_EngagedLearners/wiki/Meet-Our-Engaged-Learners)
  - [Additional LEDA Team Members](https://github.com/RJP43/LiliElbe_EngagedLearners/issues/35#issuecomment-476646163)
- Post technical questions/problems on our [GitHub Issues](https://github.com/cmccraw/LiliElbe_EngagedLearners/issues). If there is not a relevant Issue already open to comment on, create a new Issue with the "help wanted" label. Be sure to tag @cmccraw and your groupmates. 
- Post content-related questions/problems on your [Hour Tracking Spreadsheet](https://docs.google.com/spreadsheets/d/1pnN_HHr5SKX0AgF3wYu3F1XlqMcjZK-rfms4DCGTQug/edit?usp=sharing) under "Questions for the Editor(s)." These questions will be monitored by Dr. Caughie and Emily. 

## I. Getting Set Up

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
See [letterExample_0000-00-00ThomsenTHoyer.xml](https://github.com/cmccraw/LiliElbe_EngagedLearners/blob/master/ProjectDocs/Examples/letterExample_0000-00-00ThomsenTHoyer.xml) as an example. 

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
See [periodicalExample_Sanheden.xml](https://github.com/cmccraw/LiliElbe_EngagedLearners/blob/master/ProjectDocs/Examples/periodicalExample_Sanheden.xml) as an example. 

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

3. [Mimicking Print Stylistic Renderings](https://github.com/cmccraw/LiliElbe_EngagedLearners/blob/master/ProjectDocs/encodingGuidelines.md#mimicking-print-stylistic-renderings)

4. [Footnotes/Endnotes](https://github.com/cmccraw/LiliElbe_EngagedLearners/blob/master/ProjectDocs/encodingGuidelines.md#footnotes--endnotes)

5. [Additions, Deletions, Annotations](https://github.com/cmccraw/LiliElbe_EngagedLearners/blob/master/ProjectDocs/encodingGuidelines.md#encoding-tricky-transcriptions)

6. [Capturing Special Characters](https://github.com/cmccraw/LiliElbe_EngagedLearners/blob/master/ProjectDocs/encodingGuidelines.md#capturing-special-characters)

7. [Adding Editor, Translator, Encoder Comments](https://github.com/cmccraw/LiliElbe_EngagedLearners/blob/master/ProjectDocs/encodingGuidelines.md#editortranslator-comments)

## V. Checking for Errors

Make sure your XML is well-formed by seeing if oXygen presents any errors; make corrections accordingly. Reference [Introduction to XML](https://github.com/cmccraw/LiliElbe_EngagedLearners/wiki/Lesson-%236:-Introduction-to-Encoding:-XML) if needed.

## VI. Saving and Uploading

1. Save your .xml file in your "LEDA Encoding" folder. 

2. If there is not already an .xml file for your document on GitHub, simply upload the document to its folder in archivalMaterials. If you are updating a preexisting .xml file, either copy and paste your updated text into the GitHub file, or delete the old .xml file and upload the new .xml file. (See: [Uploading and Downloading Files on GitHub](https://github.com/cmccraw/LiliElbe_EngagedLearners/wiki/Lesson-%233%3A-Introduction-to-Version-Control-Software#uploading-files-on-the-github-web-interface))

3. When finished, tag Caroline and your groupmates on [Issue #10](https://github.com/cmccraw/LiliElbe_EngagedLearners/issues/10) to let her know that your document is ready for the next step.

## VII. XML Proofing
_forthcoming_

## VIII. HTML Proofing
_forthcoming_