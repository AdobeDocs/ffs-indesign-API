---
title: Changelog - InDesign APIs
description: >-
  Stay updated with the latest features, improvements, and bug fixes for Adobe
  InDesign APIs.
hideBreadcrumbNav: true
keywords:
  - Adobe InDesign API
  - InDesign automation
  - document processing
  - Data Merge API
  - Rendition API
  - Custom Scripts API
  - Remap Links API
  - Convert PDF to InDesign API
  - Convert InDesign to IDML API
  - PDF to InDesign
  - REST API
  - cloud services
  - enterprise solutions
  - design automation
  - creative automation
  - content delivery
  - batch processing
  - InDesign API
og:
  title: Changelog - InDesign APIs
  description: >-
    Stay updated with the latest features, improvements, and bug fixes for Adobe
    InDesign APIs.
twitter:
  card: summary
  title: Changelog - InDesign APIs
  description: >-
    Stay updated with the latest features, improvements, and bug fixes for Adobe
    InDesign APIs.
---

# Changelog

## Overview

This page contains the release notes and version history for Adobe InDesign APIs. Stay updated with the latest features, improvements, and bug fixes.

## December 10, 2026

### Enhancements

- **Page Selection & Layout Selection**: Use `%Page_Selection` and `%Layout_Selection` CSV columns to output only the pages and alternate layouts each record needs. [Learn more about page and layout selection.][26]

## December 1, 2026

### Enhancements

- **Input asset caching**: Introducing support for reusing previously downloaded input assets across jobs. Input asset caching is supported for files ranging from 1 MB to 100 MB. File size limits and supported file extensions for input asset caching are subject to change. Any changes will be updated in the documentation. Caching is enabled by default. Set `params.generalSettings.assetCache.enabled` to `false` to disable caching for an individual job, or contact the InDesign APIs team at [sharewithID@adobe.com](mailto:sharewithID@adobe.com) to disable it for your organization. Setting the job parameter to `true` cannot override organization-level disablement. [Learn more about input asset caching](../../guides/input-asset-caching/index.md).

## November 6, 2026

### New Features

*Convert InDesign to IDML API*

- **Convert an InDesign document to IDML**: New `POST /v3/convert-indesign-to-idml` endpoint converts an INDD file to IDML. [View endpoint documentation][22]. See [Working with the Convert InDesign to IDML API][23] for a quickstart.

*Advanced Data Merge API*

- **New endpoint**: `POST /v4/merge-data` merges CSV data with InDesign templates and adds support for rules, copyfitting, folder output, and pre-signed URLs. [View endpoint documentation][25]
- **Conditional Visibility and Dynamic Styling**: The `rulesFile` parameter accepts a JSON rules file that can show or hide layers, frames, and placeholders, restyle and recolor content, replace text, and resize or move frames for each record. [Learn more about conditional visibility and dynamic styling.][16]
- **Copyfitting**: The `copyfittingSettings` object in `params` automatically reduces font size within defined limits to resolve overset text after a merge. [Learn more about copyfitting.][17]
- **Folder Structure and Zipped Output**: Organize merge outputs into a folder hierarchy using a CSV column prefixed with `~`, and optionally compress the output using `outputCompressMediaType`. [Learn more about folder structure and zipped output.][18]
- **Pre-signed URL Support in CSV**: Set the `presignedUrlsInDataSource` parameter to `true` to supply pre-signed image URLs directly in the CSV Image columns (prefixed with `@`). The images are fetched during the merge. [Learn more about pre-signed URL support.][19]
- **Output Path Structure**: Unlike `/v3/merge-data`, the `POST /v4/merge-data` endpoint does not nest outputs in `rangeN` batch subfolders. All output files are saved in the resolved output folder, and duplicate file names get a `(n)` suffix. [Learn more about output path variations.][20]
- **Parameter Name Change**: The `pagesPerDocument` parameter from `/v3/merge-data` is named `recordsPerFile` in `/v4/merge-data`. The behavior is the same. [Learn more about the parameter name change.][21]

*Adobe Fonts Enablement*

- **Adobe Fonts Free library support**: The InDesign API can now resolve fonts from the [Adobe Fonts Free library](https://fonts.adobe.com/fonts?library=basic) automatically through your Adobe entitlement, so you no longer need to upload or host those font files. To enable this feature, add a product profile with Fonts enabled to your API credential. [Learn more about using Adobe Fonts.][24]

## June 2, 2026

### Enhancements

- **Variable File Naming Support in Data Merge API:** The `POST /v3/merge-data` endpoint now supports variable file naming. [Learn more about variable file naming support.][14]
- **Increased Asset Size Limit:** The maximum supported asset size has been increased from 1GB to 2GB, enabling processing of larger InDesign documents and linked assets. [Learn more about file size limits.][15]

## March 18, 2026

### Enhancements

- **API Capability Naming Rules for Custom Scripts:** We have introduced key changes in custom script naming. See [Key Concepts — API Capability Naming Rules][13] for details and examples.

## February 24, 2026

### New Features

*Convert PDF to InDesign API*

- **Convert PDF to InDesign**: New `POST /v3/convert-pdf-to-indesign` endpoint to convert PDFs into editable InDesign (INDD or IDML) documents. [View endpoint documentation][11]. See [PDF to InDesign conversion notes][12] for additoinal notes about the new API.

## February 6, 2026

### Enhancements

- **Multiline records support in DataMerge**: The `POST /v3/merge-data` and `POST /v3/merge-data-tags` endpoints now support and correctly process multiline records. Multiline content can be included by enclosing field values in double quotes (""), and any line breaks within those values will be preserved during processing. [Learn more about multiline support.][9]
- **UTF-8 encoded CSV file support**: The `POST /v3/merge-data` and `POST /v3/merge-data-tags` endpoints now accept and process UTF-8 encoded CSV files, enabling support for special characters such as emojis and international text. [Learn more about UTF-8 support.][10]
- **HTML5 Export using custom scripts**: Using a custom script, users can now export HTML5 pages from InDesign API.

  ```javascript
  doc.html5ExportPreferences.textExportFormat = TextExportFormatEnum.HTML_TAG;
  doc.exportFile(ExportFormat.HTML5, html_File_path);
  ```

## November 20, 2025

### New Features

*Custom Scripts API - New Endpoints*

- **Update Custom Script App Version**: New `PUT /v3/scripts/{script_name}/app-version` endpoint to update InDesign app version configuration for registered scripts. Supports three strategies: latest_version, fixed_major_version, and fixed_major_and_minor_version. [View endpoint documentation][6]
- **Get Available App Versions**: New `GET /v3/app-versions` endpoint to retrieve all available InDesign app versions with their status information. [View endpoint documentation][8]

### Enhancements

- **Specify or Update Custom Script App Version**: The `POST /v3/scripts` endpoint now allow `appVersionStrategy`, `majorAppVersion` and `minorAppVersion` fields in the manifest file to control Indesign app version for new or registered Custom Script.
- **List Custom Scripts Response Enhancement**: The `GET /v3/scripts` endpoint now includes `appVersionStrategy`, `majorAppVersion` and `minorAppVersion` fields in the response, providing information about the InDesign application version requirements for each registered script.
- **Get Custom Script Details Enhancement**: The `GET /v3/scripts/{script_name}` endpoint now also includes the above mentioned version fields.

## November 13, 2025

### New Features

*DocumentInfo API*

- **Get InDesign Document Information**: New `POST /v3/document-info` endpoint to retrieve information about INDD/IDML documents. [View endpoint documentation][7]

## September 3, 2025

### Enhancements

*Data Merge API*

- Now manage hyphenation in merged documents with `hyphenationSettings`. Also, manage exclusion lists and fix break location using `dictionarySettings`. Details are available in [the Data Merge API documentation][4] and [How-to example.][5]

## August 4, 2025

### New features

*Remap Links API*

- Added new `/v3/remap-links` endpoint for remapping file-based links to AEM links.
- Supports batch link remapping operations. Ideal for customers working with AEM using Adobe Asset Link (AAL).
- [Explore the API documentation][1]

*Custom Scripts API enhancements*

- **List Custom Scripts**: New `GET /v3/scripts` endpoint to retrieve all registered scripts.
- **Get Script Details**: New `GET /v3/scripts/{script_name}` endpoint for individual script information.
- **Delete Custom Scripts**: New `DELETE /v3/scripts/{script_name}` endpoint for script deletion management.
- [Explore the API documentation][2]

### Documentation updates

- Added comprehensive [User data handling][3] documentation.
- Enhanced API reference with detailed examples.
- Improved error code documentation and troubleshooting guides.

[//]: # (Links)
[1]: ../../api/index.md
[2]: ../../api/index.md
[3]: ../../getting-started/usage/index.md#user-data-handling
[4]: ../../api/index.md
[5]: ../../guides/working-with-datamerge-api/index.md
[6]: ../../api/index.md
[7]: ../../api/index.md
[8]: ../../api/index.md
[9]: ../../guides/working-with-datamerge-api/index.md#multiline-records-in-data-merge-api
[10]: ../../guides/working-with-datamerge-api/index.md#utf-8-encoded-csv-file-support
[11]: ../../api/index.md
[12]: ../../guides/pdf-to-indesign-conversion-notes/index.md
[13]: ../concepts/index.md#api-capability-naming-rules
[14]: ../../guides/working-with-datamerge-api/index.md#variable-file-naming-support-in-data-merge-api
[15]: ../usage/index.md#file-size-limits
[16]: ../../guides/working-with-advanced-data-merge-api/index.md#conditional-visibility--dynamic-styling
[17]: ../../guides/working-with-advanced-data-merge-api/index.md#copyfitting
[18]: ../../guides/working-with-advanced-data-merge-api/index.md#folder-structure-and-zipped-output
[19]: ../../guides/working-with-advanced-data-merge-api/index.md#pre-signed-url-support-in-csv
[20]: ../../guides/working-with-advanced-data-merge-api/index.md#output-path-variations-in-advanced-data-merge-api
[21]: ../../guides/working-with-advanced-data-merge-api/index.md#parameter-name-change-in-advanced-data-merge-api
[22]: ../../api/index.md#tag/Convert-InDesign-to-IDML
[23]: ../../guides/working-with-convert-indesign-to-idml-api/index.md
[24]: ../../guides/using-adobe-fonts/index.md
[25]: ../../api/index.md#tag/Advanced-Data-Merge
[26]: ../../guides/working-with-advanced-data-merge-api/index.md#page--layout-selection
