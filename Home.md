# VARAN-GIE: An IGV extension for the annotation of genomic intervals. 

VARAN-GIE (aka "VARAN") is a *branch* of [Broad's popular Integrative Genomics Viewer (IGV)](http://software.broadinstitute.org/software/igv/).
It *extends* the IGV by adding **functionality to create, edit and annotate sets of genomic intervals**.
By this, VARAN supports an integrative approach to viewing and annotating large genomic data sets. 

**VARAN usage is described in the [[User Guide|User Guide]].**

Application scenarios for VARAN-GIE include

* Manual curation of genomic annotations, e.g., gene lists, CNV or SV calls, novel transcripts
* Merging and curation of multiple BED files
* De-novo authoring of *multi-layer* interval sets 
* etc.

## Installation

1. Download and unzip the release archive
2. Start VARAN-GIE with the respective shell script or by directly running the (executable) JAR file

_Notes: Prior installation of IGV is not required as the VARAN-GIE release ZIP will contain IGV + the extension. When first started, VARAN-GIE will create a subdirectory "gie" in your IGV home directory (usually ~/igv) where it will store all GIE-related files. If IGV+VARAN-GIE is slow or runs out of memory, consider updating the -Xmx parameter in the startup shell script to reserve more memory for VARAN-GIE_

	
## Core Functionality

* **Simple and intuitive editing and annotation of genomic interval sets** 
    * Editing functionality includes: add/delete/clip/merge.
    * VARAN supports authoring of complex annotation sets containing potentially overlapping intervals on multiple layers.

* **Simple merging/curation of multiple genomic interval sets (e.g., a set of BED files)**
    * Intervals can be organized in multiple custom layers to enable the authoring of complex annotation sets

* **Interval annotation capabilities**
    * VARAN supports editing of extended BED features such as score, strand and color and arbitrary custom attributes

* **Comprehensive navigation and editing capabilities**
    * E.g., zoom to intervals/endpoints, extend intervals 5'/3', etc.
    * Curated intervals can be filtered, sorted and exported.

* **Session management: users can easily switch between different VARAN annotation data sets/versions.**
    * Datasets can be organized in custom categories by the user

* **Support for linked intervals (experimental).**
    * define directed links between intervals (e.g., regions containing gene fusion breakpoints), e.g., for quick navigation. BEDPE data can be imported.
    
* **Export functionalites**
    * Interval sets can be exported in spreadsheet-compatible formats (CSV/TSV) or as UCSC bed tracks
    * Whole datasets can be exported as zipped "bundles" and exchanged with other researchers (referenced file paths can be mapped to new locations at import)

* **Autosave, versioning and "undo" functionalities**
    * VARAN contains several automatic backup mechanism to prevent data loss when working with very large genomics datasets

## Example Screenshot

![VARAN screenshot showing 3 windows:](https://raw.githubusercontent.com/popitsch/varan-gie/master/gieweb/screenshot1.png "VARAN screenshot")

* The main IGV window in the background shows the data for two SNP array datasets (2A and 2B) that were created by a bioinformatics pipeline that extracts and analyses BAF and LogR signals and predicts CNV segments from these data. The fragmented output from this pipeline ("Segments" tracks) was curated using VARAN's interval editing functionality, resulting in two segments (a gain and a loss) for datasets 2A. The segements are indicated by the blue and red bars above the data tracks and in the "2A" track.
* The upper window in the foreground shows all datasets in the "Example" category known to the running VARAN instance. The first dataset ("p003") has 2 different versions, the second one ("p001") is currently loaded. 
* The lower window in the foreground shows the two intervals that are currently stored in layer "2A".

## Roadmap for next version

* Improved support for linked genomic intervals2
* Improve undo to also support interval edits (currently only additions/removals of intervals are tracked)
* http(s) URI support

## About

VARAN is being developed at the [Children's Cancer Research Institute (CCRI)](http://science.ccri.at/) where we have used it in several projects (e.g., for curating CNV calls coming out of our bioinformatics pipelines or for visualizing and editing data in a gene panel project).
