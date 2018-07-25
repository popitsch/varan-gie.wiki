# VARAN GIE: An IGV extension for the annotation of genomic intervals

This **user guide** describes the basic functionality of VARAN-GIE ("VARAN"), an editing extension to the popular [IGV genome browser](http://software.broadinstitute.org/software/igv/). VARAN extends IGV by adding **functionality to create, edit and annotate sets of genomic intervals**.
By this, VARAN supports an integrative approach to viewing and annotating large genomic data sets. 

Application scenarios for VARAN include
* Manual curation of genomic annotations, e.g., gene lists, CNV or SV calls, novel transcripts
* Merging and curation of multiple BED files
* De-novo authoring of *multi-layer* interval sets 
and many more.

We recommended to first look at the core data model to understand how VARAN organizes its data and then continue reading about the various editing functionality while trying them out in a running VARAN instance in parallel.

***
<a name="installation"></a>
## Installation

1. Download and unzip the [release ZIP file](https://github.com/popitsch/varan-gie/releases/)
2. Start VARAN-GIE with the respective shell script or by directly running the (executable) JAR file

_Notes: Prior installation of IGV is not required as the VARAN-GIE release ZIP will contain IGV + the extension. When first started, VARAN-GIE will create a subdirectory "gie" in your IGV home directory (usually ~/igv) where it will store all GIE-related files. If IGV+VARAN-GIE is slow or runs out of memory, consider updating the -Xmx parameter in the startup shell script to reserve more memory for VARAN-GIE. Please note that VARAN-GIE is currently not automatically updated when IGV is updated as it was branched from the main IGV development tree._

<a name="datamodel"></a>
## VARAN data model
![VARAN datamodel](https://raw.githubusercontent.com/popitsch/varan-gie/master/gieweb/datamodel.png "VARAN datamodel")

VARAN **datasets** are organized in **categories** and may contain multiple named **versions**. Versions may be associated with arbitrary **custom annotation** fields (key/value pairs) for annotating **genomic intervals** (default attributes include name, score, strand and color as defined in the BED standard). Each dataset version is associated with an arbitrary number of **layers** (there is always one mandatory "main" layer) that contain the actual **genomic intervals**. Intervals in a layer are non-overlapping. Creation of an interval set with overlapping intervals can be achieved by defining multiple layers and merging them when exporting from VARAN. Genomic intervals can be **linked**, e.g., to represent gene fusion events.

<a name="example"></a>
## Example Screenshot

![VARAN core GUI:](https://raw.githubusercontent.com/popitsch/varan-gie/master/gieweb/screenshot1.png "VARAN core GUI")

The screenshot above shows the core elements of VARAN-GIE. The window on the left is the regular IGV GUI while the three windows on the right are VARAN-GIE specific. Not shown are (extensions to) several context menus that seamlessly into the IGV user interface.

You may also click here to access a short youtube introduction video and see VARAN-GIE in action (make sure to watch the video in HD!). Please note that this video was created from an earlier (alpha) release of VARAN-GIE and does not cover all functionality / differs slightly in the GUI from the current beta version. However, it will still give you a good first impression about how to use VARAN-GIE. 
[![Introduction video](https://raw.githubusercontent.com/popitsch/varan-gie/master/gieweb/intro-video-screenshot.png)](https://www.youtube.com/watch?v=aBHKEviy9g4&list=PLvayEaZ7ZDgwyUiv5h0ygUTdGVGj_U061)

<a name="editing"></a>
## Basic Editing Functions

* Intervals can be added/clipped/merged to the currently selected layer by clicking the red/blue/green VARAN icons (or using the keyboard shortcuts) and then clicking directly on loaded IGV tracks to define left and right endpoint. 
* Intervals of the currently selected layer are displayed in the top panel of IGV an clicking an interval will open a context menu that enables, e.g., the upstream/downstream extension intervals by x bases, editing interval meta-data such as name, score, strand or merging with upstream/downstream intervals.
* Basic editing operations can also be applied to sets of intervals, e.g., the set of all currently visible intervals.
* Additionally, VARAN will automatically create a BED-track for each layer of the currently selected dataset version and will display them at the bottom of the IGV track list (red background color).
* Intervals can also be added/removed by right-clicking intervals in a IGV feature track (e.g., a loaded BED file) and selecting "Add to VARAN...". Selecting "Add all visible to VARAN", for example, will add all intervals of this track that are currently visible in IGV.
* Interval endpoints or widths can directly be edited in the "Genomic Intervals" table.
    * Values can be directly edited in the table cells. Selecting (including multi-select) and right-clicking rows will display a context menu with additional editing possibilities.
    * Telomeric coordinates can be entered by using the logical names "**pter**" (interpreted as genomic coordinate "0") and "**qter**"(interpreted as chromosome length/rightmost coordinate). 
    * Interval widths can be entered using unit multiples such as "10kb", "5mb", "1gb", ...
    * Endpoints can be shifted using "relative coordinates" such as "+1000", "-50"
* Interval attributes (name, score, strand, color and custom attributes) can be entered in the "Genomic Intervals" table which also supports to set values of multiple selected intervals. _NOTE: to remove a color selection from an interval, close the color selection dialog without pressing one of the buttons_
* VARAN supports an undo/redo functionality by clicking the respective icons or pressing CTRL-Z/CTRL-Y

<a name="annotations"></a>
## Custom Annotations

* VARAN intervals can be annotated by arbitrary key/value pairs (custom annotations). Custom annotations are data layer specific. Values are arbitrary strings that can, e.g., later be processed by downstream analysis pipelines. 
* Values for multiple intervals can be set by selecting them in the intervals table and selecting "Set XXX" from the context menu. Then one may input a fixed value or use on of the following special values:
    * "ATTR [attr]": this will copy values from the [attr] attribute
    * "PRE [prefix]": add a prefix to all values
    * "POST [postfix]": add a postfix to all values

<a name="linking"></a>
## Interval Linking (experimental)

* Genomic intervals can be "linked" by 
    * selecting a "source" interval in the interval table, right-clicking and selecting "Set Link Source..."
    * selecting a "target" interval in the interval table, right-clicking and selecting "Link with `interval`..."
* Linked intervals will be displayed in "blue" color in the data table. Links can be followed, e.g., by right-clicking the interval and selecting "Show linked source/target"
* Please note that "links" are independent of the actual genomic intervals that were used to create them, i.e., they will persist even if the respective intervals are removed. A list of links for the currently selected layer are accessible via the "Links/Show Links" menu in the data table.
* Importing BEDPE files will automatically create linked (paired) intervals, see below.

<a name="filtering"></a>
## Interval Table Filtering And Sorting

* VARAN supports user-specific filtering of the "Genomic Intervals" table. Filters are specified by clicking the "Filter button" and applied only if the "Filter Intervals" checkbox is checked.
* The filter "Scope" defines which part of the genome is considered
    * "Genome": the whole genome
    * "Chr": the currently displayed chromosome
    * "Visible": the genomic regions currently visible in IGV
* Attribute filters are applied to each interval and filter based on specified thresholds. 
    * Supported operators are `"=", ">", "<", ">=", "<=", "!="(not equal), "&&" (bit set), "^^" (bit unset)`
    * All attributes (including custom ones) can be used. Custom attribute are treated as "Integers" of the threshold value is numeric or as "Strings" otherwise. Be careful wrt. side-effects in mixed-datatype columns. Usage of "=" and "!=" operators should be safe, however.
    * All configured filters are applied sequentially (logical conjunction).
    * Example filters
        * `Scope=GENOME, "Chr!=X", "Chr!=Y", "Width>10kb"`: show all autosomal segments longer than 10kb.
        * `Scope=Chromosome, "CN=1"`: Show all copynumber=1 segments on the currently cisible chromosome (where CN is a custom attribute)
* The "Genomic Intervals" table can be sorted by clicking the table headers. Restore the default genomic order by reloading the dataset.
* Columns can also be rearranged via drag-and-drop which is, e.g., useful to define the column order for copy+pasting from this table to a spreadsheet application.

<a name="datasets"></a>
## Dataset organization

* Datasets can be organized in arbitrary "categories", the dataset view can be filtered for these category tags.
* Dataset versions can be added by clicking the "Add Dataset Version" button which will copy the currently selected one.
* Datasets and Layers have full-text descriptions that can be attached to exported files (see below)

<a name="importexport"></a>
## Interval Import / Export

* Intervals can be imported into the current layer via the "Import Intervals" dialog that allows loading BED/TSV files or copy/pasting interval coordinates from external sources (such as spreadsheets or scientific papers). Supported input formats include:
    * The compact "chr:start-stop" notation, e.g., "chr1:10000-20000 `\t` A"
    * A BED-like format separated by tabs, e.g.,  "chr1 `\t` 10000 `\t` 20000 `\t` A"
    * A BEDPE-like format separated by tabs, "chr1 `\t` start1`\t` end1 `\t` chr2 `\t` start2 `\t` end2 `\t` name [`\t` score `\t` strand1 `\t` strand2]
        * NOTE that the two created intervals will be linked and will share the same name and score (if any).
        * Example: "chr1 `\t` 10000 `\t` 20000 `\t` chr2 `\t` 30000 `\t` 40000 `\t` A `\t` 1.5 `\t` + `\t` -". 
        * This will create two linked intervals named 'A' with score 1.5, the first on the + and the second on the - strand. 
    * A "FULL" format that may include custom annotation fields, "chr1 `\t` start `\t` end `\t` name `\t` score `\t` strand `\t` color [`\t` custom1=val1 `\t` custom2=val2 `\t` ...]"
        * NOTE that the field positions in this format correspond to the (default) column in the VARAN data table. Data that was copied from this table via copy&paste should import properly.
        * Example: chr1 `\t` 10000 `\t` 20000 `\t` A `\t` 1.5 `\t` + `\t` 128,128,128 `\t` CUSTOM=5
    * NOTE that VARAN will try to guess what import format was provided from the first imported entry and will ask in ambiguous cases.
    * NOTE that logical names such as "qter" are also supported (see above).
* Intervals can be loaded from BED or TSV files into this dialog. When a TSV file is selected, users can provide a mapping between column names and interval metadata fields (see example screenshot) below.
* Intervals of one or multiple layers can be exported via the "Export intervals" dialog. VARAN supports export in UCSC's BED format or as tab-separated value (TSV) files that can be loaded into spreadsheet programs such as EXCEL or statistics tools such as R. Interval sets from multiple selected layers will be merged, the output is coordinate sorted, data headers and descriptions are optional.

### Data import from TSV file


![VARAN TSV import](https://raw.githubusercontent.com/popitsch/varan-gie/master/gieweb/tsvimport.png "VARAN TSV import")
Screenshot demonstrating the import of data from a Tab-separated value (TSV) file which is a common file format for many bioinformatics tools. The imported file is shown in the spreadsheet program on the left. When the user selects this file for import, VARAN shows an import dialog that allows the user to provide a mapping between column headers and interval attributes (including custom attributes). In the depicted example, the user maps, e.g., the „Left“ column to the „Start“ coordinate of the imported intervals. The VARAN data table on the right shows the result of this data import.

<a name="datasetimportexport"></a>
## Dataset Import / Export
* When creating a new dataset, users can specify an (optional) BED file containing genomic intervals that will be imported
* Alternatively, datasets can be created by importing from tab-separated (TSV) files. Users can provide a mapping between the columns in the TSV file and VARAN interval attributes (including custom ones). This enables users to e.g., edit/keep track of additional data created by an upstream bioinformatics pipeline (see Interval Import/Export section above).
* Datasets can be exported/archived by clicking on the respective disk icon in the datasets table. Datasets will be exported as ZIP files containing all required configuration files for this dataset but not including any genomics data files. ZIP files are usually very small (few kb) and can, e.g., be sent via email.
* Dataset import can be done via the "Import Datasets" dialog. When importing datasets that were configured ion a different machine, VARAN will
    * Check whether the referenced genome (id) is available in the local IGV instance. If not, users will be asked to select the respective genome id from the list of installed genomes.
    * Check for each referenced data file whether it is accessible on the local system. If there are "broken" links, VARAN will display a dialog that enables users to fix such links either by manually selecting the respective data file on the local system or by using a simple find/replace mechanism to update all broken file paths (an example application is to replace a drive letter in all file paths)

### Collaborative Editing Example

![VARAN Collaborative Editing](https://raw.githubusercontent.com/popitsch/varan-gie/master/gieweb/collaborative_editing.png "VARAN Collborative Editing")

In this example scenario, user 1 creates a VARAN dataset by loading various tracks into IGV, carefully configuring various track parameters (such as height, data range or colour) and defining/curating genomic intervals for annotating the shown genomics data [1]. While doing this, VARAN keeps track of track configurations in an IGV session XML file and of genomic intervals in various BED files (one per layer) that are stored in the local file system [2]. The IGV session file contains file references to the actual (large) genomics data files (e.g., BAM) files that are usually stored in a special storage area (e.g., a storage server) [3].  When user 1  exports a dataset, VARAN creates a ZIP file containing only the BED and session files (blue boxes). This (small)  ZIP file can then be transferred to user 2, e.g., per email [4]. When user2 imports this ZIP file, VARAN extracts and stores the respective files in the local user storage. 
VARAN then checks all referenced file links in the IGV session file and if a path cannot be resolved, the user is asked to fix such “broken” links by providing proper (local) file links [6], see below. Finally, user 2 can load the imported VARAN dataset and look at the genomics data exactly as user1 did when exporting the dataset.

![VARAN Fixing Broken Links](https://raw.githubusercontent.com/popitsch/varan-gie/master/gieweb/fixbrokenlinks.png "VARAN Fixing Broken Links]")

If VARAN detects that some references genomics data files cannot be accessed on the local system, it will ask the user to "fix" such broken links. In the example above, the 4 red files are not accessible on the local system whereas the two green ones are. The user can now "fix" these broken links by either clicking the "Select..." button next to the red file entries and manually selecting a respective file that is accessible from the local system or by find/replacing path names using the "Find/Replace" button. The latter is, for example, useful if both (exporting and importing) users work in the same institution but might have provided different "drive letters" for accessing a common genomics data storage.

<a name="stats"></a>
## Interval Statistics

* The Statistics dialog shows per-chromosome statistics for the currently selected layer. Breakpoint counts are calculated by counting all interval endpoints that are within (0,chrlen) 
* Here, VARAN displays only the canonical chromosomes for hg19.

<a name="wgv"></a>
## Whole Genome View

* When selecting "Visualize/Whole Genome View" in the data table, a simple whole genome view containing chromosome idiograms and (colored) intervals from all layers will be rendered.

![VARAN WGV](https://raw.githubusercontent.com/popitsch/varan-gie/master/gieweb/wholegenomeview.png "VARAN WGV")

Whole datasets (i.e., all curated segments from all configured layers) can be visualized in a simple whole-genome view (foreground window) that renders (possibly colored) intervals below chromosome ideograms. This view augments IGV’s built-in whole-genome view (background) by showing only interval data in better resolution which can help to spot and interpret differences between configured layers (highlighted regions).

<a name="other"></a>
## Other Functionality / IGV extensions

* "Load session" allows to extend/merge current session which enables users to quickly load multiple igv session in parallel
* VARAN enables users to add data grids to IGV data tracks. The grid spacing can be configured via the track context menu, grids are always centered on the "mid" value of the configured data range. 
    * This enables, e.g., to "shift" the baseline in SNP-array derived LogR tracks
* Overlay track handling: track context menu allows to set windowing function and height for overlay tracks; configured renderer of overlay-tracks is kept when session is saved.
* Proper UTF-8 encoding of session XML.
* VARAN includes several bug fixes of the branched IGV version, see commit logs for details.


<a name="shortcuts"></a>
## VARAN Key Mappings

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
|CTRL-Y|Redo last action|
|CTRL-C|Copy region coordinates|
|CTRL-H|Show/hide reference lines|
|CTRL-#|Switch to layer (#=1..9)|



***

<a name="about"></a>
## About

VARAN is being developed at the [Children's Cancer Research Institute (CCRI)](http://science.ccri.at/) where we have used it in several projects (e.g., for curating CNV calls coming out of bioinformatics pipelines or for visualizing and editing data in a gene panel project).
