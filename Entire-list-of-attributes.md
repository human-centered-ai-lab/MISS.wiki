n MISS 0.1  ...


| Attribute Code | Attribute Name | Allowed Values | Description|
|---|---|---|---|
| MISS-0.1-01-001 | Slide-UUID | Text | Unique identifier of the slide |
| MISS-0.1-01-002 | SampleSource-UUID | Text | Unique identifier of the sample source |
| MISS-0.1-01-003 | Case-UUID | Text | Unique identifier of the case |
| MISS-0.1-01-004 | SampleCreationDate | Date, ISO8601 | The date and time (YYYYMMDDThhmm) when the sample was created |
| MISS-0.1-01-005 | Staining | Text | Staining method of the tissue |
| MISS-0.1-01-006 | LabelTranscript | Text | Transcribed slide label |
| MISS-0.1-01-007 | Organism | Text | Type of the organism (Human, Mouse,....) |
| MISS-0.1-01-008 | OrganismPart | Text | Part of the organism (Colon, Liver,....) |
| MISS-0.1-01-009 | ExtractionMethod | Text | Type of the extraction (Biopsy, Operational Sample, ...) |
| MISS-0.1-01-010 | SlideType | Text | Slide type (TMA, Cellsmear, ...) |
| MISS-0.1-01-011 | SampleSourceTags | Array of Tags | Informations about the sample source |
| MISS-0.1-01-012 | StudyTags | Array of Tags | Informations about the study |
| MISS-0.1-01-013 | CaseTags | Array of Tags | Informations about the case (for example: ICD Codes, ...) |
| MISS-0.1-01-014 | SlideTags | Array of Tags | Informations about the slide (for example: Gleason Score 3+4, ...) |
| MISS-0.1-01-015 | SlideDimensions | Array | X and Y dimensions of the slide in mm |
| MISS-0.1-01-016 | LabelDimensions | Array | X and Y dimensions of the label area in mm |
| MISS-0.1-01-017 | PreviewImage | JPG/PNG | Complete low magnification image of the slide |
| MISS-0.1-02-001 | Scan-UUID | Text | Unique identifier of the scan |
| MISS-0.1-02-002 | SlideConditionTags | Array of Tags | Slide conditions before scanning (e.g: Scanable, unscanable, bleached, cracked cover,..) |
| MISS-0.1-02-003 | SlidePreprocessing | Array of Tags | Slide operations performed before scanning (e.g: Cleaned, Re-covered) |
| MISS-0.1-02-004 | ScannerType | Text | Manufacturer and type of the scanner |
| MISS-0.1-02-005 | Scanner-UUID | Text | Serial Number of the scanner |
| MISS-0.1-02-006 | Resolution | Number | Scanning resolution in µm/pixel |
| MISS-0.1-02-007 | Spectrum | Text | Type of scan specturm (RGB, Flourescense....)  |
| MISS-0.1-02-008 | SpectrumColorResolution | Number | Bit depth of the spectrum (e.g: 8/10/12/14 Bit) |
| MISS-0.1-02-009 | ScannerSW-Version | Text | Software version of the scanner |
| MISS-0.1-02-010 | ScannerHW-Version | Text | Hardware version of the Scanner |
| MISS-0.1-02-011 | ScannerFW-Version | Text | Firmware version of the Scanner |
| MISS-0.1-02-012 | ScanningMode | Text | Scanning mode of the scanner (e.g: Automated, Semi-Automated, Manuel)  |
| MISS-0.1-02-013 | OperationMode | Text | Operation mode of the scanner (e.g: Single Layer, Z-Stacking, Extened Focus....)  |
| MISS-0.1-02-014 | ScanningParameterTags | Array of Tags | Configured parametes of the scanner(color correction, focus distance,...) | 
| MISS-0.1-02-015 | CompessionType | Text | Compession type of the scan |
| MISS-0.1-02-016 | Comressio Quality | Text | Compession quality of the scan |
| MISS-0.1-02-017 | ScanDate | Date, ISO8601 | Date when the scan was created |
| MISS-0.1-02-018 | ScanArea | Array | X and Y dimensions of the area scanned |
| MISS-0.1-02-019 | MaxScanableDimesion | Array | X and Y dimensions of the harware limits of the scanner in mm |
| MISS-0.1-02-020 | MD5Checksum | Number | MD5 Checksum of the complete scan |
| MISS-0.1-02-021 | ScanedFileFormat | Text | Original file format |
| MISS-0.1-02-022 | ScanedFileFormatVersion | Text | Version of the file format |
| MISS-0.1-02-023 | Filesize | Number | File size in byte |
| MISS-0.1-03-001 | PreviewAvailable | Boolean | Flag if a preview image is available |
| MISS-0.1-03-002 | LabelAvailable | Boolean | Flag if a label image is available |
| MISS-0.1-03-003 | StitchingErrorRate | Number | Count of stitching errors |
| MISS-0.1-03-004 | OOFErrorRate | Number | Count of pixes out of focus |
| MISS-0.1-03-005 | TisuueAreaNotScanned | Boolean | Flag if the complete tissue is scanned |
| MISS-0.1-03-006 | MD5Checksum | Number | MD5 Checksum of the complete scan |
| MISS-0.1-03-007 | CompessionType | Text | Compession type of the scan |
| MISS-0.1-03-008 | ComressionQuality | Text | Compession quality of the scan |
| MISS-0.1-03-009 | FileFormat | Text | File format |
| MISS-0.1-03-010 | FileFormatVersion | Text | Version of the file format |
| MISS-0.1-03-011 | Filesize | Number | File size in byte |
| MISS-0.1-03-012 | Resolution | Number | Scanning resolution in µm/pixel |
| MISS-0.1-03-013 | PixelDimensions | Array | Image size in pixels |
| MISS-0.1-03-014 | Levels | Array | Pyramid layer description if available in the file |
| MISS-0.1-03-015 | FormatUsage | Text | Type of the file format (Archive, Processing, Viewing, ML....) |
| MISS-0.1-03-016 | Anonymized | Boolean | Flag if the slide is anonymized |
| MISS-0.1-03-017 | ImageParameterTags | Array of Tags | Additional informations about the image |
| MISS-0.1-03-018 | ScanQualityTags | Array of Tags | Additional informations about the scan quality |