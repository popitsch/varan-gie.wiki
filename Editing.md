### Basic Editing Functions

* Intervals can be added/clipped/merged by clicking the red/blue/green VARAN icons (or using the keyboard shortcuts) and then clicking directly on loaded IGV tracks to define left and right endpoint. 
* Intervals of the currently selected layer are displayed in the top panel of IGV an clicking an interval will open a context menu that enables, e.g., the upstream/downstream extension intervals by x bases
* Intervals can also be added by right-clicking intervals in a IGV feature track (e.g., a loaded BED file or the RefSeq annotation track) and selecting "Add to GIE...". "Add all visible to GIE" will add all intervals of this track that are currently visible in IGV.
* Interval endpoints or widths can directly be edited in the "Genomic Intervals" table.
    * Telomeric coordinates can be entered by using the logical names "**pter**" (interpreted as genomic coordinate "0") and "**qter**"(interpreted as chromosome length/rightmost coordinate). 
    * Interval widths can be entered using unit multiple such as "10kb", "5mb", "1gb", ...
    * Endpoints can be shifted using "relative coordinates" such as "+1000", "-50"
* Intervals can also be entered via the "Import Intervals" dialog that allows loading text files or copy/pasting interval coordinates from external sources (such as spreadsheets or scientific papers). Intervals can be specified in the compact "chr:start-stop" notation or in a BED-like format separated by tabs.

