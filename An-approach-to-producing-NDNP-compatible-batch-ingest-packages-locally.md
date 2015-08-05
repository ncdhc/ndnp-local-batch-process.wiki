> **Disclaimer:** This is a convoluted process that’s very dependent on a specific environment and set of resources. This approach is presented here, as-is, in the hopes that it might at least help inform others' development efforts.

## Introduction

The [National Digital Newspaper Program](http://www.loc.gov/ndnp/) (NDNP) maintains a set of standards governing the creation of digitized newspaper batch packages; these provide structure and description to a set of digitized newspaper files and are fairly widely supported. Beyond participating in the NDNP program itself, batches created according to NDNP standards can be ingested into a variety of applications intended to store, index and display digitized newspaper content, including [Chronam](https://github.com/LibraryOfCongress/chronam), [CONTENTdm](http://www.contentdm.org/), and [Veridian](http://www.veridiansoftware.com/).

At this time, it’s possible to receive NDNP batch packages as a deliverable from digitization service vendors for around .45 cents/page. For many newspaper or newspaper-like materials, this is either too costly or otherwise unfeasible--some materials cannot be shipped to vendors for digitization, or cannot be out of circulation for as long as outsourced digitization requires. 

To address the problems posed by these materials, the North Carolina Digital Heritage Center developed an approach to produce NDNP-compatible batch ingest packages locally.

## Digitization

The North Carolina Digital Heritage Center has historically scanned materials into TIFF format, according to [NDNP guidelines](http://www.loc.gov/ndnp/guidelines/NDNP_201517TechNotes.pdf).  Exceptions are made for materials printed in color (NDNP guidelines stipulate grayscale). 

The bulk of the description process traditionally takes place after scanning, but we have had some success with a homegrown mobile ‘Scanning Assistant’ tool intended to aid in the generation of page-level metadata at the time of scanning (see below).

![Newspaper Scanning Assistant](http://www.digitalnc.org/wp-content/uploads/2015/08/scanningassistant.png)

## Description and Derivative Generation

A spreadsheet (Excel or Google Sheets) is created and then edited by hand to describe each page/frame of the batch. Data exported from the 'Scanning Assistant' facilitates this process. We use a standardized template to create newspaper spreadsheets ([view the sample batch spreadsheet here](https://github.com/ncdhc/ndnp-local-batch-process/blob/master/sample_batch_spreadsheet/sample_batch_spreadsheet.xlsx)). Using the template is hugely important, because consistently-named column headings is a large part of what makes automation possible later on. Template formulas also help generate much of the spreadsheet data. 

A batch now exists as a folder of TIFFs with arbitrary names (often assigned by the scanner’s software).  To generate NDNP-compatible derivatives, we send this batch folder to [ABBYY Recognition Server](http://www.abbyy.com/recognition-server/) 3.5 for processing via a predefined “recipe.” When it’s done we have a batch directory containing four versions of each page: a TIFF, a JPEG2000, a PDF, and an OCR XML file in “ABBYY ALTO” format.

At this point, we can begin to organize the batch. We create a directory and name it to distinguish one batch from another. We go ahead and name these according to the Chronicling America naming scheme (“batch_orgcode_batchname_verNN”).  Inside that directory, we place our folder of derivatives, renaming it “data.”  The resulting tree looks something like this:

    \---MyBatch Workspace
        |   
        | mybatch.xlsx
        |
        \---batch_orgcode_mybatch_verNN
            |
            \---data
                  | [derivative files]

## Processing

### Processing Overview

Here’s a quick rundown of the steps we’ll follow during processing:

+ Rename files to reflect spreadsheet Frame ID (if necessary)
+ Run script to reformat ABBYY ALTO
+ Convert batch spreadsheet to XML
+ Run script to process Files
+ Remove TIFFs (if desired)

### Renaming Files

The first thing we do once the directory structure has been established is rename the files (often arbitrarily named in sequence by the scanning software) to the corresponding Frame ID in the spreadsheet. We do this by building a list of rename commands in the spreadsheet itself using the “Digital_Filename” and “Frame_ID” columns. 

>**Note:** This may seem like an extraneous step, or something that can be rolled into another part of the process, but keeping this step separate is actually very useful: this is the first time we try to automate anything using the spreadsheet data as a base, and most things that have the potential to cause headaches later in the process will become apparent during this step (when it’s much easier to troubleshoot). 

### Reformatting ABBYY ALTO

The ALTO that Recognition Server 3.5 spits out has some issues:
+ it uses a different measurement unit than the one specified by the NDNP guidelines;  
+ it uses a different namespace than the one specified by the NDNP guidelines;
+ it contains a large amount of data not required by NDNP specifications

The “reformatALTO” script is a Windows batch (.bat) file that requires access to [Saxon](http://sourceforge.net/projects/saxon/files/) and [Find and Replace Text](http://fart-it.sourceforge.net/) to run. It makes use of an XSLT stylesheet, “[abbyyalto_to_ndnpalto.xsl](https://github.com/ncdhc/ndnp-local-batch-process/blob/master/lib/abbyyalto_to_ndnpalto.xsl).”

&#9654; [reformatALTO.bat in the repository](https://github.com/ncdhc/ndnp-local-batch-process/blob/master/reformatALTO.bat)

>**Note:** for both the reformatALTO and processFiles script (discussed below), the dependencies are packaged together in a “lib” directory so that dropping a copy of the whole package into the batch we're working on is all we need to do. 

### Converting Spreadsheet Data to XML

Both Excel and Google Sheets have means of exporting to XML, and there are free online tools and command line utilities to do the same. We want to end up with a basic, valid XML document containing a record for each row in the spreadsheet. Cell data should be wrapped in an element whose name reflects that of the corresponding column header. We use [Oxygen XML Editor](http://www.oxygenxml.com/) widely, so its “Import to XML” function is our tool of choice.  

Elements reflecting a standard column header are important; the XSLT used by the processFiles script (discussed below) assumes that elements are named after the column headers. 

Once the spreadsheet XML is saved into the “data” directory alongside the derivative files, we can run the Process Files script.

### Processing Files

The “process files” script is a Windows batch (.bat) file. It requires access to [Saxon](http://sourceforge.net/projects/saxon/files/) and [PDFTK](https://www.pdflabs.com/tools/pdftk-server/) to run, and makes use of three XSLT files to transform the batch spreadsheet XML into:

+ Temporary scripts that make directories, move files, and rename them ([mkdirMove.xsl](https://github.com/ncdhc/ndnp-local-batch-process/blob/master/lib/mkdirMove.xsl))
+ Issue-level METS ([makeMETS.xsl](https://github.com/ncdhc/ndnp-local-batch-process/blob/master/lib/makeMETS.xsl))
+ A batch-level catalog file ([makeBatchXML.xsl](https://github.com/ncdhc/ndnp-local-batch-process/blob/master/lib/makeBatchXML.xsl)).

Here’s a rundown of what processFiles.bat does:

+ Creates issue-level folders within the “data” directory
+ Moves files into their issue-level folders
+ Renames files inside issue-level folders (000N.*) 
+ Gleans image dimensions from image files for use in METS technical metadata
+ Generates issue-level METS files inside issue folders
+ Generates issue-level PDFs (‘all.pdf’) inside issue folders (see note below) 
+ Generates batch-level catalog files (batch_1.xml)

&#9654; [processFiles.bat in the repository](https://github.com/ncdhc/ndnp-local-batch-process/blob/master/processFiles.bat)

>**Note:** Issue-level PDF files are not NDNP-specified. We used to create these because if it was present in the batch directory CONTENTdm would offer it as a download option. We no longer use CONTENTdm for newspapers, but we didn’t stop doing this--they’ve been useful for QC, and one day we’ll let people download them from our current interface.

### Removing TIFFs

The North Carolina Digital Heritage Center recently decided not to retain TIFFs in newspaper batches so that they’re easier to manage.  This represents a departure from the NDNP specification, but one that’s still compatible with at least a few of the applications designed to ingest NDNP batches. 

The “remove TIFFs” script is a Windows batch (.bat) file. It requires access to [Find and Replace Text](http://fart-it.sourceforge.net/) to run. It accomplishes two tasks: deleting TIFF files from issue folders, and changing the METS to designate the JPEG2000 file as each page's "master file" in the fileSec.

This will likely become part of the processFiles script in the future. As the decision is fairly new and we still want to allow ourselves the option of producing batches with TIFFs, it’s still a separate step.

### Finishing Up

After deleting the batch spreadsheet XML, the “lib” directory, and the batch scripts from the workspace, we should be left with a batch directory that’s ready for ingest/preservation:

    \---MyBatch Workspace
        |   
        | mybatch.xlsx
        |
        \---batch_orgcode_mybatch_verNN
            |
            \---data
                  |
                  | batch_1.xml
                  |
                  \---[issue folders]
                      | 
                      | [page image derivatives]
                      | all.pdf
                      | issuefolder_1.xml

>**Note:** We preserve the original metadata spreadsheet alongside the batch packages. If changes need to be made we make them in the spreadsheet, convert it to XML again, and regenerate the METS using “regenerateMETS.bat,” which is just a copy of the processFiles script that has been stripped of everything except the batch-spreadsheet-to-METS transformation and the catalog file generation.

## Conclusion

As convoluted as this process is, it's worked quickly and well for (to date) 450+ batches and around 50,000 issues. If there's an advantage to multiple steps and separate scripts, it's troubleshooting; it's fairly clear when something has gone wrong before it results in data loss. 

Please feel free to contact us with questions. 

Compiled August 2015 by Stephanie Williams (sadamson@email.unc.edu)  
North Carolina Digital Heritage Center (http://www.digitalnc.org)  
North Carolina Newspapers, powered by Chronam (http://newspapers.digitalnc.org)
