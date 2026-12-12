# CISC2007 Group G: UM CourseWise

This browser-based prototype supports course comparison (R3) and prerequisite and timetable-conflict checks (R4). It uses University of Macau Computer Science courses as examples. The interface is in Chinese, with English course titles.

## 1. Open the prototype

Open the online prototype using the link below in a desktop web browser with JavaScript enabled. Alternatively, open the submitted HTML file locally. If the file opens in a text editor, right-click it and choose **Open With**, then select a web browser. Extract the files first if they were provided in a ZIP archive.

The HTML file contains the styles, scripts, images and course data. No installation or build step is required.
Online version: [UM CourseWise](https://xssssss-ss.github.io/um-coursewise/)

## 2. Set up the semester

1. In **本学期计划** (Semester Plan), select **Year 3** and **Semester 1**.
2. Click **确认本学期计划** (Confirm Semester Plan). This loads the semester's default course arrangement and marks earlier compulsory courses as completed.
3. Use the left navigation to switch between **课程比较** (Course Comparison), **成长地图** (Growth Map) and **课程查询** (Course Search).

## 3. Demonstrate the main functions

### R3: Compare and select courses

1. In the Course Comparison area, click **添加课程** (Add Courses), search by course code or name, and select a candidate course. Repeat to add another candidate.
2. Compare the course cards alongside the timetable. Click a course title to view further details.
3. Choose an elective and click **加入课表** (Add to Timetable). Select the desired section and confirm with **加入课表** in the section dialog.

### R4: Check prerequisites and time conflicts

The five courses in the Task 2 scenario are **CSCI3012, CSCI3022, CSCI2008, CSCI2007 and CSCI3014**. The prerequisite check focuses on **CSCI3012**, which requires **CSCI2006**; the timetable-conflict check focuses on **CSCI3022 and CSCI2008**. **CSCI2007 and CSCI3014** can both be added to the timetable normally in this scenario. **CSCI2006** is included to demonstrate the prerequisite requirement.

**Prerequisite check**

1. Open the Growth Map and locate **CSCI2006** under **Year 2**. Untick its completion checkbox.
2. Return to Course Comparison and add **CSCI3012** to the comparison area.
3. Click **先修未完成 · 查看** (Prerequisites Not Met · View). The alert lists CSCI2006 as incomplete and explains why CSCI3012 cannot be added to the timetable.

**Time-conflict check**

1. Add **CSCI3022, Section 001** to the timetable.
2. Attempt to add **CSCI2008, Section 001**. The alert shows the overlap on **Monday and Thursday, 11:30 to 12:45**.
3. Choose **保留已选课程** (Keep Selected Courses) to retain the existing timetable, or **替换冲突课程** (Replace Conflicting Courses) to replace the conflicting course with the new one.

## 4. Restart and data notes

To restart the demonstration, expand **本学期计划**, select the semester and confirm again. This rebuilds the timetable and clears the comparison area.

The prototype stores course-completion progress locally in the browser.

**Data sources:** Course details and programme requirements were compiled from University of Macau course materials, including course syllabi, study plans and course-structure flowcharts. Class schedules were based on available timetable information. Teacher and course reviews were collected from third-party student-review platforms. If information for a particular course or class section was unavailable, representative values were simulated for demonstration. These simulated details are illustrative only and are not official course offerings or enrolment information.

**Data labelling:** Page-level data notices in the prototype indicate the use of real and simulated data. Simulated data are used for prototype demonstration only and are kept separate from the evidence collected during usability testing.

The prototype is an academic demonstration and does not submit registrations to the university's enrolment system.
