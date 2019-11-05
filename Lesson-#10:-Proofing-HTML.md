# Proofing HTML
 
_Here is the step-by-step process of proofing HTML:_  

## Preparing to Proof
1. Download HTML file to be proofed from its respective folder in ```archivalMaterials```. ** **_Be sure that the file has a .html filename extension._**

2. Have the facsimile images + .docx transcription of the original document ready to view (easiest way is to download them from the same ```archivalMaterials``` folder). 

3. Download  [`main.css`](https://github.com/cmccraw/LiliElbe_EngagedLearners/blob/master/ProjectDocs/main.css) in the same folder where you downloaded the HTML.

** **The CSS must be in the same folder as the HTML in order for you to see the proofing styles.**  
** **_Be sure that the file has a .css filename extension._** 

4. Open the HTML file in oXygen and change the CSS link line to reflect the CSS is in the same folder as your HTML. Like this: 
  - In the `<head>` element you will see this line: `<link rel="stylesheet" href="../../includes/main.css" />`  
  - Replace the line above with this: `<link rel="stylesheet" href="main.css" />`      
  - Save file
  
##  Proofing HTML   
1.  Open the HTML file that you downloaded in your web browser (Chrome, Firefox, etc.) by double-clicking on it, or by right clicking on the file, choosing ```Open With``` and select your web browser. 
 
2. Check for the following aspects in the HTML reading view in your browser:

- [ ] Reference the .docx transcription and facsimile image(s) to confirm that all components of the document are represented (dates, signatures, postscripts, etc.)
- [ ] Reference the .docx transcription and facsimile image(s) to confirm that paragraph breaks are accurate
- [ ] Reference the .docx transcription to confirm that all translator and editor notes are appearing
- [ ] Check people and place tags (hover over text in green to confirm that tags are correct, i.e. Paris is not tagged as "Dresden" etc.; also note if anything should be tagged that isn't)
- [ ] Confirm that all tagged people, strikethroughs, etc. are present in both original and translation
- [ ] Look for general typos and errors
- [ ] Review header information 
- [ ] Check for any encoder comments in the XML file on GitHub

4. Mark any errors or questions on the [HTML Proofing Corrections](https://docs.google.com/spreadsheets/d/14u5E9qRmaMs51TSS6GdRaHztSNG_KAuKKD1r5sRwcE4/edit?usp=sharing) spreadsheet.

5. Move item to next stage on the [Encoding Project Board](https://github.com/cmccraw/LiliElbe_EngagedLearners/projects/5).
  
_** Please note besides changing the CSS link, you will not make changes to the HTML. You do not need to save any changes to the HTML file, as we will use your notes from the spreadsheet to make changes to the XML. **_ 