This document describes the basic functionality of VARAN-GIE, an editing extension to the popular IGV genome browser. We recommended to start with the core data model to understand how VARAN organizes its data and then read about the various editing functionality while in parallel trying them out in a running VARAN instance.

***

### VARAN data model
![VARAN datamodel](https://github.com/popitsch/varan-gie/raw/master/VARAN-GIE-Datamodel.png "VARAN datamodel")

VARAN **datasets** are organized in **categories** and may contain multiple named **versions**. Versions may be associated with arbitrary **custom annotation** fields (key/value pairs) for annotating genomic intervals (default attributes include name, score, strand and color as defined in the BED standard). Each dataset version is associated with an arbitrary number of **layers** (there is always one mandatory "main" layer) that contain the actual **genomic intervals**. Intervals in a layer are non-overlapping. Creation of an interval set with overlapping intervals can be achieved by defining multiple layers and merging them when exporting from VARAN. 

### Basic Editing Functions

* Intervals can be added/clipped/merged to the current layer by clicking the red/blue/green VARAN icons (or using the keyboard shortcuts) and then clicking directly on loaded IGV tracks to define left and right endpoint. 
* Intervals of the current layer are displayed in the top panel of IGV an clicking an interval will open a context menu that enables, e.g., the upstream/downstream extension intervals by x bases
* Intervals can also be added by right-clicking intervals in a IGV feature track (e.g., a loaded BED file or the RefSeq annotation track) and selecting "Add to GIE...". "Add all visible to GIE" will add all intervals of this track that are currently visible in IGV.
* Interval endpoints or widths can directly be edited in the "Genomic Intervals" table.
    * Telomeric coordinates can be entered by using the logical names "**pter**" (interpreted as genomic coordinate "0") and "**qter**"(interpreted as chromosome length/rightmost coordinate). 
    * Interval widths can be entered using unit multiple such as "10kb", "5mb", "1gb", ...
    * Endpoints can be shifted using "relative coordinates" such as "+1000", "-50"
* Interval attributes (name, score, strand, color and custom attributes) can be entered in the "Genomic Intervals" table which also supports to set values of multiple selected intervals. _NOTE: to remove a color selection from an interval, close the color selection dialog without pressing one of the buttons_

### Interval Import / Export

* Intervals can be imported into the current layer via the "Import Intervals" dialog that allows loading text files or copy/pasting interval coordinates from external sources (such as spreadsheets or scientific papers). Intervals can be specified in the compact "chr:start-stop" notation or in a BED-like format separated by tabs. Logical names such as "qter" are also supported (see above).
* Intervals of one or multiple layers can be exported via the "Export intervals" dialog. VARAN supports export in UCSC's BED format or as tab-separated value files that can be loaded into spreadsheet programs such as EXCEL. Interval sets from multiple selected layers will be merged, the output is coordinate sorted.

### Dataset Import / Export


### Other Functionality / IGV extensions

* "Load session" allows to extend/merge current session which enables users to quickly load multiple igv session in parallel
* VARAN enables users to adda data grid to IGV data tracks. The grid spacing can be configured via the track context menu, grids are always centered on the "mid" value of the configured data range.
* Overlay track handling: track context menu allows to set windowing function and height for overlay tracks; configured renderer of overlay-tracks is kept when session is saved
* Proper UTF-8 encoding of session XML.
* VARAN includes several bug fixes of the branched IGV version, see commit logs for details.


### VARAN Key Mappings

The following shortcut key combinations can be used in VARAN (see "About" menu):

|Key|Mapping|
|---|-----|
|CTRL-ALT-A|Add region (hold CTRL to merge new region with all overlapping)|
|CTRL-ALT-C|Clip region|
|CTRL-ALT-M|Merge visible/selected regions|
|CTRL-ALT-D|Delete visible/selected regions|
|CTRL-ALT-R|Save and reload BED track|
|CTRL-F|Next (downstream) region|
|CTRL-B|Previous (upstream) region|
|CTRL-Z|Undo last action|
|CTRL-C|Copy region coordinates|
|CTRL-H|Show/hide reference lines|
|CTRL-#|Switch to layer (#=1..9)|

***

## About

VARAN was developed at the [Children's Cancer Research Institute (CCRI)](http://science.ccri.at/) where we have used it in several projects (e.g., for curating CNV calls coming out of bioinformatics pipelines or for visualizing and editing data in a gene panel project).
