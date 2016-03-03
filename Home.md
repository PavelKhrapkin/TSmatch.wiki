# TSmatch 
_TSmatch_ application get connected with a Tekla Structures model and material repository in local information bases to seek and setup the materials in match with ones, listed in the repository. As a result the _TSmatch_ Report file placed into the model directory. This Report could be updated, when the model is changed.
The repository in also matter of updates -- both manually, and automatically from the Internet sources, however, after user command.
## TSmatch description
1. ***Access to Tekla model*** is available over Tekla Open API. In future we expect to make this access bi-directional: when materials get changed, the model in Tekla should also being upgraded. To the moment we read Tekla model into Report only.
2. Material **Repository** consist on the **Documents**. Now the _Documents_ are just the Excel files - tables with list is available materials from the variety of suppliers. Further we are going to expand it with the html (XML?) files, taken from Internet.
3. The Documents in Repository are recognized with their **Stamps** - small text fragments existing in the original Documents. It is necessary, when the Document get upgraded from the external file, and also during _getDoc_ sub-program to ensure the Repository consistency.
4. List of Documents as well as other detailed information, including Stamp description, CRC, Handlers links ets is stored in TSmatch.xlsx file on the Sheet _**TOC**_ - Table Of Content.

## TSmatch History
In 2010-2012 Alexander Pass and I used to word on the project [match](https://github.com/PavelKhrapkin/match)-- initially as a VBA code, later on as a C#.
The aim of this application was to provide connection and data exchange between cloud CRM Salesforce, Autodesk portal partnercenter.com, local accounting application 1C. Later this code was adapted to Tekla Structure with Alexander Bobtsov.