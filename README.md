Name : Abdul Jalal Kazmi
Roll NO : 2025-SE-41

##Task 1: Cohesion Diagnosis & Grouping

###Step 1: Cohesion Diagnosis

Original Class: HostelSuperSystem

Identified Cohesion: Coincidental Cohesion (Low Cohesion)

Justification:

The HostelSuperSystem class has Coincidental Cohesion because it contains many unrelated tasks in a single class. These tasks include assigning rooms, cooking breakfast, generating electricity bills, repairing Wi-Fi routers, and calculating warden salaries. All these operations have different responsibilities and are not directly related to each other. This makes the system difficult to maintain, update, and test.

###Step 2: High-Cohesion Groups

###1. StudentManagement

Attributes:

- studentName
- studentRollNo
- roomNumber

Operations:

1. assignRoomToStudent()
2. issueGymMembershipCard()

Cohesion Type: Informational Cohesion

###2. MessManagement

Attributes:

- breakfastMenu
- vegetableStockKg

Operations:

1. cookDailyBreakfast()
2. orderVegetablesFromMarket()

Cohesion Type: Informational Cohesion

###3. FinanceAndBilling

Attributes:

- electricityUnitsUsed
- feeAmountPaid
- wardenMonthlyPay

Operations:

1. generateElectricityBill()
2. calculateWardenSalary()
3. printStudentFeeReceipt()

Cohesion Type: Informational Cohesion

###4. FacilityMaintenance

Attributes:
###1. repairBrokenWiFiRouter()

Cohesion Type: Functional Cohesion
