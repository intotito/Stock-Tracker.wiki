## Welcome to the Stock-Tracker wiki!
This wiki page describes the assessment rubrics for this project and explains how the application was designed to capture all the requirements as stated on the Project brief. The list shown below as a summary of the minimum requirements for the project. 
- The Application must run
- The Application should use the following Angular/Ionic techniques
  *  Data Binding: both the one-way property and event binding and the two-way Banana in a Box binding.
  *  Navigation: the Application should navigate to different pages.
  *  Ionic Native/Cordova Plugin: At the students discretion, which Native/Cordova Plugin to implement.
  *  The Application must use a `HttpClient` to fetch JSON data form an external URL.
  *  Data Persistence: The Application must have some form of data persistence.
- The Application must be structed in a standard organized and consistent fashion
- The Application must be created using the student ID Number (i.e the G00######)

### Data Binding
#### Property Binding
Property binding was used on the [select-stock.page.html](../../blob/main/src/app/select-stock/select-stock.page.html#L26) to initialize the default
value on the `<ion-select>` element.
To set the source of the image displayed on the Home Page, property binding was also used on the [home.page.html](../../blob/main/src/app/home/home.page.html#L23).

