# Purpose 
HR & Payroll Management is a way to make Automation of HR Operation and HR function. This Module contains Departments, Employee ,shift, attendance, Salary Disburse, increment/decrement, Advance/loan payment, Provident fund ,Bonus, worker performance, Notice and Holiday Management modules. This Modules represents all functionality about HRM system in ERP.  
# Pre Requisite's
* Departments needs to be created
* Make Designations under department
## Departments
A crud page which maintained for departments. All departments and designations are listed here. 
## Designation
Designation Created Under departments. Multiple designation can be created under one department
# Features
## Employee
### Employee List
All employee listed here category wise (eg. probational, permanent, retired, terminated).Crud operation can be done here.
### Employee Bill
Employee bills like TA/DA, Tiffin, Mobile/internet allowance are listed and maintained here.
### Employee Shift
All Employee shifts crud operation here. Where need to mention entry time, late time, out time, over time 
### Assign Shift
In assign shift module listed sifts are assign here.
## Attendance
### Attendance list
From attendance list attendance are taken from the attendance endpoint machines and show in a filtered way.
### My attendance
Individual users are view here their attendances summery and can make flowed actions
* Absent Application
* Delay/Late Application
### Absent Application
In absent application section an accessed user can view, accept and reject a user application
### Late/delay Application 
In Late/delay application section an accessed user can view, accept and reject a user application
## Employee Payroll
### Disburse Salary 
This page contains information about 
1. Employee info
2. Gross Salary
3. Overtime info
4. Deduction info 
5. Net Payable
6. Attendance info
After analyzing all the info an authorized user can disburse salary as 
* Paid [i.e. If paid then needs to provide a paid date]
* Due 
### Salary Chart
Salary Chart info same as disburse salary. But there is some unique feature 
* Individually Salary Disburse and overtime disburse
* Salary Full and partial payment
### Increment/Decrement
 An admin can make increment or decrement amount for an employee in this module.
### Advance/Loan
 A user can make advance/loan. But there need some precaution
*If advance salary then the selected users amount and pervious advance salary is checked and can't disburse more the the gross salary
*For loan a user can take a loan what an admin offered and maintained a chain of command added bellow
![image](https://user-images.githubusercontent.com/96407849/231717570-0890a998-00dc-4ea1-bc7f-b36d8525c56f.png)
### Provident fund
Provident fund added for applicable users and there some inputs to make a package
* Package name
* Fund amount percentage
* Duration in month
* Detention Month
* Detention amount percentage
* Detention completion bonus percentage
### Bonus/Additions
An admin can create bonus with disburse date with category of 
* Festival
* performance
* Donation
* Other
## Worker Performance
In this section a user performance can be recorded
## Notice Management
If there any notice/announcement for employees then this could be maintained in this module
## Holiday Management
At this section holiday can be managed and effective for employee attendance 