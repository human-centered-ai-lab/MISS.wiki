# MISS: Minimal Information about Slides and Scans

The Minimal Information about Slides and Scans (MISS) aims to standardise data elements used to describe glass slides and their scanned representations, e.g. whole slide images (WSI). High quality metadata and provenance information attached to glass slides and scans are essential assets to achieve the desired product quality in almost all areas of digital pathology. Especially when data sets are used to develop and validate algorithms in computational pathology, we need the appropriate information to document the technical and medical validation process and to support the regulatory approval.

## MISS 0.1

MISS 0.1 consists of three main components: "Pre-Scanning-Operations", "Scanning-Operations" and "Post-Scanning-Operations". 
* [Data describing Pre-Scanning-Operations](https://github.com/MIABIS/miabis/wiki/Data-describing-Biobank)
* [Data describing Scanning-Operations](https://github.com/MIABIS/miabis/wiki/Data-describing-Sample-Collection)
* [Data describing Post-Scanning-Operations](https://github.com/MIABIS/miabis/wiki/Data-describing-Study)
* [Entire list of attributes](https://github.com/MIABIS/miabis/wiki/Entire-list-of-attributes)


## Minimal quality standards and workflow requirements

The following minimal quality standards and workflow requirements should be covered by MISS:

### Pre-Scanning-Operations

Slide creation:
-	The position of the tissue should be at least 3mm away from the edge of the Slide.
-	The edges of the coverslip should not protrude over the glass.   
Slide documentation: 
-	Each slide should have a label on it. 
-	Containing a machine-readable (QC, Datamatrix, Barcode) and a human-readable part.
-	The label should not get blurred or get peeled away if ethanol is applied on it. 
-	The machine-readable must be an unique ID for each Slide, linked to a database with the meta-data description.
-	The label must be applied on the top of the slide and not cover the tissue Area. 
-	If there is no machine-readable label on it, the label must be applied retrospectively. In this case the original label should be documented, before the new label is applied to the glass.
-	Slide tracking for the scanning lab (documentation where each slide is in the scanning pipeline) 

Slide cleaning: 
-	All surface irregularities must be removed of the front and the back slide of the glass (this includes glass from the coverslip, glue, …)
-	If there are markers (pathologists often mark interesting areas with a pencil) on the slide they should be removed. Before this is done, the marker must be documented with a camera. 
-	Slides with broken coverslips and/or broken glass must be removed 
-	The slides must fulfill the minimal/maximal slide dimensions of the scanner. 
-	All fingerprints and dust must be removed with ethanol from both sides of the slides. 
-	After the cleaning the slides must be immediately stored in the Racks for the scanner.

### Scanning-Operations
-	Cleaning of the slides with compressed air, to remove the dust, and quality control of the previous steps
-	Scanning in semi-automatic mode (manually selection of the ROI), to remove the areas with air bubbles and not scanable tissue areas.
-	Scanner settings must be adjusted according to intended use.
-	Documentation of the scanner (Software-version, settings, serial number,…) 
-	Unique filename (ID) for the scans (not the same ID as on the slide)   

### Post-Scanning-Operations
-	Semi automated quality control of the scanned slides: 
-	Percentage of scanning artifacts (Out-of-focus, stitching errors, color-correction errors,…) must be below a threshold according to intended use.
-	Schedule rescan, for slides that does not fulfill the QC-Requirements. 
-	Generation of an MD5-Checksum or similar right after the scan was done. 







## Additional components accepted by BBMRI-ERIC:
* [Data describing Sample](https://github.com/MIABIS/miabis/wiki/Data-describing-Sample)
* [Data describing Sample Donor](https://github.com/MIABIS/miabis/wiki/Data-describing-Sample-Donor)
* Data describing Event

## Additional components (under active development):
* Data describing SOPs
* Data describing image collections

## Structured data and lists:
* [Structured data and lists](https://github.com/MIABIS/miabis/wiki/Structured-data-and-lists)

## Machine readable implementations:
* [MIABIS XML implementation](https://github.com/MIABIS/miabis-xml)
* [Database implementation](https://github.com/MIABIS/miabis/wiki/Database-implementation)