n MISS 0.1  ...


| Attribute Code | Attribute Name | Allowed Values | Description|
|---|---|---|---|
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
| MISS-0.1-02-015 | CompressionType | Text | Compession type of the scan |
| MISS-0.1-02-016 | CompressionQuality | Text | Compession quality of the scan |
| MISS-0.1-02-017 | ScanDate | Date, ISO8601 | Date when the scan was created |
| MISS-0.1-02-018 | ScanArea | Array | X and Y dimensions of the area scanned |
| MISS-0.1-02-019 | MaxScanableDimesion | Array | X and Y dimensions of the harware limits of the scanner in mm |
| MISS-0.1-02-020 | MD5Checksum | Number | MD5 Checksum of the complete scan |
| MISS-0.1-02-021 | ScanedFileFormat | Text | Original file format |
| MISS-0.1-02-022 | ScanedFileFormatVersion | Text | Version of the file format |
| MISS-0.1-02-023 | Filesize | Number | File size in byte |