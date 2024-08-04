# Mini Project
<img width="1352" alt="image" src="https://github.com/user-attachments/assets/5f0e64cd-2207-42b0-ac32-4a74e6a56c7c">


## COMMON SPEC
### Navi ( All page )
Need Hard Coding
* School Name - Hard Coding 
* Content of School motto - Hard Coding
* School basic Info - Hard Coding 

Category name
* Home - Click function > Move to homepage
* Attendance - Click function > Move to Attendance management page
* Students Info - Click function > Move to Students Info page

## HOME PAGE ONLY
### Attendance Summary
* Grade and Class selection fields 
1. can select the grade and the class
* attendance rate
1. attendance rate = number of student attendance / Total number of students * 100%
2. Display as the correct information according to the class setting
* DETAIL LIST
1. Absentee and early leave list
2. Number of Absentee and early leave list = 100% - (number of student attendance / Total number of students) * 100%

### Calendar
* Calendar
1. Can Select the data and date need sync with event data
* Date-based event
1. Hard-coding school events.
2. Displays holiday information and school events for selected dates on the calendar

### Teacher's notepad
* Save data in 2 types ( Need a date table in the database )
1. School Event Registration - Target (Student (Grade), Teacher)
> Should be saved in the school event table and reflected in the date-based event 
1. Teacher communication
> functions
> > Posting
> > Mark Completion (Cancel Line)
> > Albe to Delete


## ATTENDANCE PAGE ONLY
<img width="1353" alt="image" src="https://github.com/user-attachments/assets/14e3d7be-5542-4eaf-8a2b-335eda367521">

### Option field of Year/Month
* Shows the overall attendance status for the selected month
1. Selected past month: Information entered can be exposed and modified.
2. Selected future month: Not active
3. Fixed view, provided swipes in case of lack of space left and right
4. Page navigation provided at the bottom 

## STUDENT INFO PAGE ONLY
<img width="1353" alt="image" src="https://github.com/user-attachments/assets/6dbf3538-f431-442d-bee0-4c4126f36e23">

### Grade and Class selection fields 
1. Can select the grade and the class 
2. Sync with Student Info table

### Student Info table
1. Only selected class's student information shows on Student Info table
2. Fixed view, provided swipes in case of lack of space left and right
3. Page navigation provided at the bottom 

> function
> 1. deactivate: provide 2 options
> > transfer to another school & drop out of school

> 2. Add students: provide 2 options
> > new student & transfer students


## IF HAVE TIME
<img width="1353" alt="image" src="https://github.com/user-attachments/assets/d9c20cd0-ea74-48a9-bed9-54b46b11fb30">

### Sign-up 
* Teacher can sign up
### Login
* Sign up teacher use the ID/PW can login 
> Super authority (Principal / vice principal)
> > Full class inquiry available

> General authority (homeroom teacher / Deputy homeroom teacher)
> > Only the information of the self-responsible class inquiry available