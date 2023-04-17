# Purpose
Export Management is a way to make Automation of Export Operation. This Module contains Sales contract, Commercial list, Packaging list modules. This Modules represents all functionality about Export system in ERP.
# Prerequisite
* Export Pack size List
* Manage Buyer
* Processing Items
* Grade/Block List
# Features
## Create Sales Contract
This module represents creating sales contract. For creating a sales contract Important things are needed
* Select a buyer
* Selecting Consignment Type and code
* Processing Type 
* Processing Variant
* Grade
* Advising Bank
* Importer Bank

After creating a sales contract the created sales contact will be shown in Sales Contract List 
## Sales Contract List
In the list there is two included modules 1.Pending list,2.Confirm List
* Pending list is a draft page and from here the user can do crud operation and send to admin for further procedure. After approve this sales contract will affect approve lists, commercial pending list, packing list.
* From confirm list a admin can revise the all the affected data and there is print option.
## Commercial List
After confirming the data from sales contract list the data will here. There is some functionality described bellow
* **Pending List**
### Edit Invoice Details
* Exp No
* EXP Date
* Production Date
* Net Weight
* Gross weight
### Add Document
* Document Title
* Upload Document

* **Approve List**
* Print Invoice
* Print Packing List
* Print certificate of origin
From document uploaded documents can be downloaded
## Packing List
In packing list there is three section 
### Pending List 
* **Add Production Date:** Here user can add production date
* **Add Gross weight:** Here User add gross weight
* print
*confirm
### Approve List
At here an admin can print this document and make request for approval
# Process Diagram
![image](https://user-images.githubusercontent.com/96407849/232401909-a4d21b78-acfc-4460-a2ba-bbc207a3f639.png)

# Route and Endpoints
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 12">
<link id=Main-File rel=Main-File
href="file:///C:\Users\SPANDA~1\AppData\Local\Temp\msohtmlclip1\01\clip.htm">
<link rel=File-List
href="file:///C:\Users\SPANDA~1\AppData\Local\Temp\msohtmlclip1\01\clip_filelist.xml">
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:10.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Arial;
	mso-generic-font-family:auto;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{color:white;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	text-align:center;
	vertical-align:middle;
	border-top:1.0pt solid black;
	border-right:1.0pt solid black;
	border-bottom:1.0pt solid black;
	border-left:1.0pt solid #CCCCCC;
	background:#0B5394;
	mso-pattern:black none;
	white-space:normal;}
.xl66
	{color:white;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	text-align:center;
	vertical-align:middle;
	border-top:1.0pt solid #CCCCCC;
	border-right:1.0pt solid #CCCCCC;
	border-bottom:1.0pt solid black;
	border-left:1.0pt solid #CCCCCC;
	background:#0B5394;
	mso-pattern:black none;
	white-space:normal;}
.xl67
	{font-size:11.0pt;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	text-align:center;
	vertical-align:middle;
	border-top:1.0pt solid #CCCCCC;
	border-right:1.0pt solid black;
	border-bottom:1.0pt solid black;
	border-left:1.0pt solid #CCCCCC;
	white-space:normal;}
.xl68
	{font-family:Arial, sans-serif;
	mso-font-charset:0;
	text-align:center;
	vertical-align:middle;
	border-top:1.0pt solid #CCCCCC;
	border-right:1.0pt solid black;
	border-bottom:1.0pt solid black;
	border-left:1.0pt solid #CCCCCC;
	white-space:normal;}
.xl69
	{font-size:11.0pt;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	border-top:1.0pt solid #CCCCCC;
	border-right:1.0pt solid black;
	border-bottom:1.0pt solid black;
	border-left:none;
	background:white;
	mso-pattern:black none;
	white-space:normal;}
.xl70
	{font-size:11.0pt;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	text-align:center;
	vertical-align:middle;
	border-top:1.0pt solid #CCCCCC;
	border-right:1.0pt solid black;
	border-bottom:1.0pt solid black;
	border-left:none;
	white-space:normal;}
.xl71
	{font-family:Arial, sans-serif;
	mso-font-charset:0;
	text-align:center;
	vertical-align:middle;
	border-top:1.0pt solid #CCCCCC;
	border-right:1.0pt solid black;
	border-bottom:1.0pt solid black;
	border-left:none;
	white-space:normal;}
.xl72
	{color:white;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	text-align:center;
	vertical-align:middle;
	border-top:1.0pt solid black;
	border-right:1.0pt solid black;
	border-bottom:none;
	border-left:1.0pt solid black;
	background:#0B5394;
	mso-pattern:black none;
	white-space:normal;}
.xl73
	{color:white;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	text-align:center;
	vertical-align:middle;
	border-top:1.0pt solid black;
	border-right:1.0pt solid black;
	border-bottom:none;
	border-left:1.0pt solid #CCCCCC;
	background:#0B5394;
	mso-pattern:black none;
	white-space:normal;}
.xl74
	{font-size:11.0pt;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	vertical-align:middle;
	border:.5pt solid windowtext;
	white-space:normal;}
.xl75
	{font-family:Arial, sans-serif;
	mso-font-charset:0;
	vertical-align:middle;
	border:.5pt solid windowtext;
	white-space:normal;}
.xl76
	{font-size:11.0pt;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	text-align:center;
	vertical-align:middle;
	border:.5pt solid windowtext;
	white-space:normal;}
.xl77
	{font-family:Arial, sans-serif;
	mso-font-charset:0;
	text-align:center;
	vertical-align:middle;
	border:.5pt solid windowtext;
	white-space:normal;}
-->
</head>

<body link="#1155CC" vlink="#1155CC">



Module   Name | Sub Module name | Sub-Sub Module | File path | URI | Controller | Initial Function
-- | -- | -- | -- | -- | -- | --
Export   Management | Configuration | Export Pack Size | resources/views/backend/export_management/configuration/export_pack_size/index.blade.php | admin/export-pack | App\Http\Controllers\ExportPackSizeController | index
  |   | Manage   BUYER | resources/views/backend/export_management/manage_buyer/index.blade.php | admin/export-buyer | App\Http\Controllers\Export\ExportBuyerController | index
  | Create   Sales Contract |   | resources/views/backend/export_management/sale_contract/create_sale_contract.blade.php | admin/sale_contract/create | App\Http\Controllers\Export\SalesContractController | create
  | Sale   Contract List |   | resources/views/backend/export_management/sale_contract/sale_contract_list.blade.php | admin/sale_contract | App\Http\Controllers\Export\SalesContractController | index
  | Commercial   List |   | resources/views/backend/export_management/commercial_list.blade.php | admin/commercial/list | App\Http\Controllers\Export\CommercialListController | index



</body>

</html>
