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
# Collaboration Diagram
# Route and End point
