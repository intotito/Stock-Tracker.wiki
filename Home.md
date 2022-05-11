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
- Property binding was used on the [select-stock.page.html](../../blob/main/src/app/select-stock/select-stock.page.html#L26) to initialize the default
value on the `<ion-select>` element.
- To set the source of the image displayed on the Home Page, property binding was also used on the [home.page.html](../../blob/main/src/app/home/home.page.html#L23).
- Hiding the search result table before a search is performed and showing of the results after a search is accomplished using data binding to set the [`hidden`](../../blob/main/src/app/search-symbol/search-symbol.page.html#L24) property of the `<ion-item>` container. The [`found`](../../blob/main/src/app/search-symbol/search-symbol.page.ts#L15) variable will be set to true when the search is completed thus showing the results.  
#### Event Binding
The application makes extensive use of Event Binding for handling click event on buttons and links. Some of the event binding implementations are listed below. 
##### Home Page
  * Directing stock Select Stock Page
  * Directing to Search Symbol Page
