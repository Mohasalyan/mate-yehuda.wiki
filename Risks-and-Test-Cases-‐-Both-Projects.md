![](https://github.com/Mohasalyan/mate-yehuda/blob/main/wiki_images/mate_yehuda.jpg)
# Overview

Mate Yehuda Nursing Home is a dedicated long-term care facility that provides medical, emotional, and daily living support for elderly residents, including veterans and individuals requiring specialized care. The center emphasizes personalized attention, continuous monitoring, and a respectful, homelike environment to ensure the well-being and dignity of each resident.

The healthcare staff, particularly nurses, who play a critical role in managing daily routines, medical tests, medication schedules, and follow-up care. Given the complexity of tasks and the need for accurate and real-time data handling, Mate Yehuda required a digital solution to streamline operations and reduce manual workload.

To support the operational needs of the facility, Mate Yehuda also manages a storage unit for essential supplies such as food and cleaning materials. To ensure accurate stock tracking, budget control, and reduce manual inventory logging, a digital solution was required. The IMS system was developed to streamline storage operations by enabling real-time management of products, purchases, and monthly budgets, while generating clear, printable reports for administrative oversight.

# Risks:

## Risk Case: Team Split and Push Conflicts

During the development process, the original team was divided into two separate teams due to scheduling conflicts and differing work focuses 
The project was like two websites that are not related to each other. So we made this step and split.

### Impact:

*   ⁠Coordination between team members became more complex.
* ⁠  ⁠Shared responsibilities such as data modeling and component design required additional alignment meetings.
* ⁠  ⁠Integration of separate codebases became more time-consuming and error-prone.

### Resolution:

* ⁠  ⁠We split up into two teams, and established clear responsibilities for each sub-team.
* ⁠  ⁠Regular check-ins were held to align progress.
* ⁠  ⁠Git branching and pull request conventions were reinforced to maintain code consistency and ensure smooth merging, where the projects' repositories were also different.

## Risk Case: Inconsistent Data Handling Across Features

During development, inconsistencies emerged in how product data, timestamps, and category references were handled across different features of the system. For example, while some components used JavaScript Date objects, others relied on Firebase Timestamp, leading to errors in report filtering and sorting. Additionally, variations in how categories were referenced (by ID vs. name) created potential mismatches in data relationships.

### Impact:

* Budget reports and purchase histories showed incorrect or incomplete data.
* Filtering and sorting by date failed in certain views.
* Debugging was time-consuming due to scattered and inconsistent data models.

### Resolution:

* Standardized all timestamp handling using Firebase Timestamp across the app.
* Enforced strict schema definitions and validation for categories and products.
* Refactored affected components and ran full regression testing to ensure stability.


# Some test cases for Veteran Health Management System:

## Test Case 1: Follow-Up List Collection Error

### Issue:
A misnaming in the Firestore collection used for storing follow-up data caused a disconnect between the frontend and backend, leading to a failure in rendering the follow-up list.

### Impact:

* ⁠  ⁠Nurses were unable to view or manage veterans requiring follow-up care.
* ⁠  ⁠The frontend was working correctly , while the backend was not storing the data under a wrongly named collection.

### Solution:

* ⁠  ⁠We revised and standardized collection naming conventions across the codebase.
* ⁠  ⁠Added error logging in both frontend and backend to catch future collection mismatches.
* ⁠  ⁠Verified functionality end-to-end after correction.

## Test Case 2: UI Issues and Fixes

### Issue:
We encountered several UI problems, including misaligned buttons, inconsistent text sizes, and non-responsive elements on smaller screens.

### Impact:
* ⁠  ⁠The user experience was negatively affected
* ⁠  ⁠Navigation was unclear in some views, impacting workflow efficiency.

### Solution:

* ⁠  ⁠Conducted a full UI review and applied consistent styling using responsive CSS techniques.
* ⁠  ⁠Used media queries and layout adjustments to ensure proper rendering across devices.
* ⁠  ⁠Validated the interface with test users (nurses) to confirm usability improvements.


# Some test cases for Inventory Management System (IMS):

## Test Case 1: Duplicate Product/Category Entries

### Issue:
Users could add the same product or category multiple times due to lack of validation.

### Impact:
*   Duplicated entries in dropdowns and reports
*   Incorrect total usage or budget allocation

### Solution:
*   Input validation added to prevent duplicates
*   Real-time check against existing entries by name
*   Clear user feedback messages

## Test Case 2: Product Deletion and Historical Data Breakage

### Issue:
Deleting a product that existed in past transactions caused those entries to fail in reports.

### Impact:
*   Report generation crashed or returned incomplete data
*   Loss of historical accuracy

### Solution:
*   Restricted deletion of products tied to past records
*   Implemented archive feature instead of deletion
*   Updated reports to exclude archived items without breaking data