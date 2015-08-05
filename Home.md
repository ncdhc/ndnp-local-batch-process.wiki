# An approach to producing NDNP-compatible batch ingest packages locally

Stephanie Williams  
North Carolina Digital Heritage Center  
August 2015

> **Disclaimer:** This is a convoluted process that’s very dependent on a specific environment and set of resources. This approach is presented here, as-is, in the hopes that might help inform others' development efforts.

## Introduction

The [National Digital Newspaper Program](http://www.loc.gov/ndnp/) (NDNP) maintains a set of standards governing the creation of digitized newspaper batch packages; these provide structure and description to a set of digitized newspaper files and is fairly widely supported. Batches created according to NDNP standards can be ingested into a variety of applications intended to store, index and display digitized newspaper content, including [Chronam](https://github.com/LibraryOfCongress/chronam), [CONTENTdm](http://www.contentdm.org/), and [Veridian](http://www.veridiansoftware.com/).

At this time, it’s possible to receive NDNP batch packages as a deliverable from digitization service vendors for around .45 cents/page. For many newspaper or newspaper-like materials, this is either too costly or otherwise unfeasible--some materials cannot be shipped to vendors for digitization, or cannot be out of circulation for as long as outsourced digitization requires. 

To address the problems posed by these materials, the North Carolina Digital Heritage Center developed an approach to produce NDNP-compatible batch ingest packages locally.

## Digitization

The North Carolina Digital Heritage Center has historically scanned materials into TIFF format, according to [NDNP guidelines](http://www.loc.gov/ndnp/guidelines/NDNP_201517TechNotes.pdf).  Exceptions are made for materials printed in color (NDNP guidelines stipulate grayscale). 

The bulk of the description process traditionally takes place after scanning, but we have had some success with a homegrown mobile ‘Scanning Assitant’ tool intended to aid in the generation of page-level metadata at the time of scanning.

## Description and Derivative Generation

A spreadsheet (Excel or Google Sheets) is created, and either edited by hand to describe each page/frame of the batch, or populated with data exported from our ‘Scanning Assistant.’  We use a standard template to create newspaper spreadsheets ([view the sample batch spreadsheet here](https://github.com/ncdhc/ndnp-local-batch-process/blob/master/sample_batch_spreadsheet/sample_batch_spreadsheet.xlsx)). Using the template is hugely important, because consistently-named column headings is a large part of what makes automation possible later on. Template formulas also help generate much of the spreadsheet data. 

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

>**Note:** This may seem like an extraneous step, or something that can be rolled into another part of the process, but keeping this step separate is actually very useful: this is the first time anything we try to automate anything using the spreadsheet data as a base, and most things that have the potential to cause headaches later in the process will become apparent during this step (when it’s much easier to troubleshoot). 

