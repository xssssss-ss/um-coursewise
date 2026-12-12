# CISC2007 Group G — UM CourseWise

This browser-based prototype supports course comparison (R3) and prerequisite and timetable-conflict checks (R4). The interface is in Chinese, with English course titles.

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

The five courses used in the test are **CSCI3012, CSCI3022, CSCI2008, CSCI2007 and CSCI3014**. **CSCI2006** is used to demonstrate the prerequisite requirement.

**Prerequisite check**

1. Open the Growth Map and locate **CSCI2006** under **Year 2**. Untick its completion checkbox.
2. Return to Course Comparison and add **CSCI3012** to the comparison area.
3. Click **先修未完成 · 查看** (Prerequisites Not Met · View). The alert lists CSCI2006 as incomplete and explains why CSCI3012 cannot be added to the timetable.

Set CSCI2006 to incomplete **after** confirming the semester plan. Confirming the plan again restores the default completion status of compulsory courses.

**Time-conflict check**

1. Add **CSCI3022, Section 001** to the timetable.
2. Attempt to add **CSCI2008, Section 001**. The alert shows the overlap on **Monday and Thursday, 11:30–12:45**.
3. Choose **保留已选课程** (Keep Selected Courses) to retain the existing timetable, or **替换冲突课程** (Replace Conflicting Courses) to replace the conflicting course with the new one.

## 4. Restart and data notes

To restart the demonstration, expand **本学期计划**, select the semester and confirm again. This rebuilds the timetable, clears the comparison area and resets compulsory-course completion defaults. Reapply the CSCI2006 setting before demonstrating the prerequisite restriction.

The prototype stores progress and layout settings locally in the browser.

The dataset is primarily based on collected course information. Simulated data are used only where specific course information is unavailable.

The prototype is an academic demonstration and does not submit registrations to the university's enrollment system.
