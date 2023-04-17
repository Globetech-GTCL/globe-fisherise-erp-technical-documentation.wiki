# Purpose
General purchase management is a way to maintain general purchase, requisition, CS and Negotiation , general item stock. Its a process flow from requisition to receiving. 
# Pre Requisite's
* Need to create General Items.
* Crud on  Item types
* Crud on Unit
# Features
## Items
From Items create Items with specification, Item type ,Unit name. From here Current Item stock condition can be monitored.
## General Stock
In general stock there is two Feature
1. Disbursement: In disbursement the a user can disburse items to a selected user.
2. Disbursement List: From Disbursement List All disburse Items can be shown here.
## Requisition
### Add Requisition
From this page a requisition initiate with item types and selected item. This requisition is created under a department with multiple products.
### Requisition List 
After created the requisition this will wait in pending list as a draft. After Confirming by  the requisition this will go to quotation List.
### Quotation List
In quotation List list an assigned user can create quotation for a product with  multiple supplier and price.
### CS List
At the cs list an admin can confirm by negotiation price or can add a new negotiation price with the functionality of reject and confirm.
### Negotiation List
From negotiation list User can give some negotiation price from multiple supplier for a single product
### Purchase Order
After confirming the product form CS list the data is come to Purchase order. After confirming the purchase order this data is waiting for gate man General Item check-in.
###  General Item check-in
Once the product get pass form the general item check-in then this stored in general store. 
# Process Diagram
![image](https://user-images.githubusercontent.com/96407849/232437946-a5963369-8655-436e-8cb6-456bd70a630a.png)
# Route and End point
<html xmlns:o="urn:schemas-microsoft-com:office:office"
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
	{color:black;
	text-align:center;
	vertical-align:middle;
	border:.5pt solid windowtext;
	white-space:normal;}
.xl66
	{color:black;
	vertical-align:middle;
	border:.5pt solid windowtext;
	white-space:normal;}
.xl67
	{color:windowtext;
	border:.5pt solid windowtext;}
.xl68
	{color:white;
	text-align:center;
	vertical-align:middle;
	border:.5pt solid windowtext;
	background:#0B5394;
	mso-pattern:#0B5394 none;
	white-space:normal;}
.xl69
	{border:.5pt solid windowtext;}
-->
</head>

<body link="#1155CC" vlink="#1155CC">



Module   Name | Sub Module name | Sub-Sub Module | Sub-Sub-Sub-Module | File path | URI | Controller | Initial Function
-- | -- | -- | -- | -- | -- | -- | --
Production   Managemen | General   Purchase | Items |   | resources/views/backend/production/general_purchase/production_purchase_item/index.blade.php | admin/production-purchase-item | App\Http\Controllers\ProductionPurchaseItemController | index
  |   | General   Stock |   | resources/views/backend/production/general_purchase/general_stock/index.blade.php | admin/general/stock | App\Http\Controllers\GeneralItemStockController | GeneralStock
  |   | Requisition | Add   Requisition | resources/views/backend/production/general_purchase/production_purchase_requisition/create.blade.php | admin/production-purchase-requisition/create | App\Http\Controllers\ProductionPurchaseRequisitionController | create
  |   |   | Requisition   List | resources/views/backend/production/general_purchase/production_purchase_requisition/index.blade.php | admin/production-purchase-requisition | App\Http\Controllers\ProductionPurchaseRequisitionController | index
  |   |   | Quotation   List | resources/views/backend/production/general_purchase/quotation/index.blade.php | admin/production/purchase/quotation | App\Http\Controllers\ProductionPurchaseRequisitionController | quotation
  |   |   | Negotiation   List | resources/views/backend/production/general_purchase/production_purchase_negotiation/index.blade.php | admin/production/purchase/negotiation | App\Http\Controllers\ProductionPurchaseRequisitionController | negotiation
  |   |   | CS   List | resources/views/backend/production/general_purchase/cs/cs_list.blade.php | admin/production-quotation-confirmquotation | App\Http\Controllers\ProductionGeneralPurchaseQuotationController | confirmquotation
  |   |   | Purchase   Order | resources/views/backend/production/general_purchase/production_purchase_requisition/order.blade.php | admin/production-purchase-requisition/Order | App\Http\Controllers\ProductionPurchaseRequisitionController | order



</body>

</html>
