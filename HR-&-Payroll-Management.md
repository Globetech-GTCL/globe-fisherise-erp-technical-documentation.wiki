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
# Collaboration Diagram 
![image](https://user-images.githubusercontent.com/96407849/232286240-ccc98e96-77f1-452c-aa89-161edcdf6a4a.png)

# Route end points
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
	{color:white;
	text-align:center;
	vertical-align:middle;
	border:.5pt solid black;
	background:#0B5394;
	mso-pattern:#0B5394 none;
	white-space:normal;}
.xl66
	{color:white;
	text-align:center;
	vertical-align:middle;
	background:#0B5394;
	mso-pattern:#0B5394 none;
	white-space:normal;}
.xl67
	{color:black;
	text-align:center;
	vertical-align:middle;
	border:.5pt solid black;
	white-space:normal;}
.xl68
	{color:black;
	text-align:center;
	vertical-align:middle;
	border:.5pt solid black;}
.xl69
	{color:black;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	text-align:center;
	vertical-align:middle;
	border:.5pt solid black;
	white-space:normal;}
.xl70
	{color:black;
	text-align:center;
	vertical-align:middle;
	border-top:.5pt solid black;
	border-right:.5pt solid black;
	border-bottom:.5pt solid black;
	border-left:none;
	white-space:normal;}
.xl71
	{color:white;
	text-align:center;
	vertical-align:middle;
	border-top:.5pt solid black;
	border-right:.5pt solid black;
	border-bottom:none;
	border-left:.5pt solid black;
	background:#0B5394;
	mso-pattern:#0B5394 none;
	white-space:normal;}
.xl72
	{color:black;
	text-align:center;
	vertical-align:middle;
	border:.5pt solid windowtext;
	white-space:normal;}
.xl73
	{color:black;
	vertical-align:middle;
	border:.5pt solid windowtext;
	white-space:normal;}
.xl74
	{color:windowtext;
	border:.5pt solid windowtext;}
-->

</head>

<body link="#1155CC" vlink="#1155CC">



Sub   Module name | Sub-Sub Module | File path | URI | Controller | Initial Function
-- | -- | -- | -- | -- | --
Manage   Departments |   | resources/views/backend/department/department-list.blade.php | admin/department | App\Http\Controllers\DepartmentController | index
Employee | Employee List | resources/views/backend/employee/employee-list.blade.php | resources/views/backend/employee/employee-list.blade.php | App\Http\Controllers\EmployeeController | index
  | Employee Bill | resources/views/backend/employee/tiffin/index.blade.php | admin/tiffin-bill | App\Http\Controllers\TiffinBillController | index
  | Employee Shift | resources/views/backend/employee/user_shift/index.blade.php | admin/user-shift | App\Http\Controllers\UserShiftController | index
  | Assign Shift | resources/views/backend/employee/assign_shift.blade.php | admin/employee/assign/shift | App\Http\Controllers\EmployeeController | ajaxlist
Attendance | Attendance List | resources/views/backend/hr_management/attendance/create.blade.php | admin/employee/attendance | App\Http\Controllers\AttendanceController | index
  | My Attendance | resources/views/backend/hr_management/attendance/index.blade.php | admin/employee-attendance | App\Http\Controllers\EmployeeAttendanceController | index
  | Absent   Application | resources/views/backend/hr_management/applications/absent_application/index.blade.php | admin/absent-application | App\Http\Controllers\AbsentApplicationController | index
  | Late/ Delay   Application | resources/views/backend/hr_management/applications/late_applications/index.blade.php | admin/show-cause-application | App\Http\Controllers\AttendanceShowCauseController | index
Employee Payroll | Disburse Salary | resources/views/backend/payroll/disburse_salary.blade.php | admin/disburse-salary | App\Http\Controllers\payroll\DisburseSalaryController | index
  | Salary Chart | resources/views/backend/payroll/payroll-chart.blade.php | admin/payroll/chart | App\Http\Controllers\PayrollController | show
  | Increment/Decrement | resources/views/backend/payroll/add_increment.blade.php | admin/increment | App\Http\Controllers\payroll\IncrementController | index
  | Advance/Loan | resources/views/backend/office_loan/index.blade.php | admin/office/loan | App\Http\Controllers\OfficeLoanController | officeLoanIndex
  | Provident Fund | resources/views/backend/payroll/provident_fund.blade.php | admin/provident-fund | App\Http\Controllers\payroll\ProvidentFundController | index
  | Bonus/ Additions | resources/views/backend/payroll/bonus_index.blade.php | admin/bonus | App\Http\Controllers\payroll\BonusController | index
Award Management |   | resources/views/backend/award/award.blade.php | admin/award | App\Http\Controllers\AwardController | index
Work Performance |   | resources/views/backend/production/production-data/production_user_performance/index.blade.php | admin/user-performance | App\Http\Controllers\ProductionUserPerformanceController | index
Notice Management |   | resources/views/backend/notice/notice.blade.php | admin/notice | App\Http\Controllers\NoticeController | index
Holiday Management |   | resources/views/backend/holiday/holiday.blade.php | admin/holidays | App\Http\Controllers\HolidayController | index



</body>

</html> 