To run the XSLT that converts our XML documents to HTML:
1. Open the XML file you want to convert and [Contextual_ReadingView.xsl](https://gitlab.com/ctsdh/lili-elbe-code/blob/master/XSLT_sandbox/readingViews/Contextual_ReadingView.xsl) (GitLab >> lili-elbe-code >> XSLT_sandbox >> readingViews) in oXygen. 
2. Click on "XSLT view" in upper right corner.
3. In the drop-down boxes along the top, select: 
  - XML: "blahBlah.xml"
  - XSL: "XSLT_sandbox_readinViews_Contextual_ReadingView.xsl"
  - Output: click the folder icon, select where you want the HTML file saved, and then type "proofing_blahBlah.html" in the Save As box to create the HTML file. Then hit Save. 
4. Hit the single curly brace icon (says "Run to End" when you hover over it)
5. The XSLT will run, the HTML will appear in the "Output" window; it will automatically be saved in the HTML file that you just created. 
6. Open the HTML file in oXygen and confirm that the sidebar is green (if red, that means something in the XSLT transformation messed up, and you can just delete the old HTML file and run it again!). 
7. Once you've checked it in oXygen, upload the HTML file to the item's respective folder on GitHub; make sure you have the word "proofing" appended to the beginning, so we don't get wires crossed with the final version!


**This link is helpful to review re: XSLTs and your oXygen settings: [https://newtfire.org/courses/dh/explainXSLT.html](https://newtfire.org/courses/dh/explainXSLT.html)**