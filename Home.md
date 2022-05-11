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

### Binding
#### Property Binding
- Property binding was used on the [select-stock.page.html](../../blob/main/src/app/select-stock/select-stock.page.html#L26) to initialize the default
value on the `<ion-select>` element.
- To set the source of the image displayed on the Home Page, property binding was also used on the [home.page.html](../../blob/main/src/app/home/home.page.html#L23).
- Hiding the search result table before a search is performed and showing of the results after a search is accomplished using data binding to set the [`hidden`](../../blob/main/src/app/search-symbol/search-symbol.page.html#L24) property of the `<ion-item>` container. The [`found`](../../blob/main/src/app/search-symbol/search-symbol.page.ts#L15) variable will be set to true when the search is completed thus showing the results.  
#### Event Binding
The application makes extensive use of Event Binding for handling click event on buttons and links. Some of the event binding implementations are listed below. 
##### Home Page
  * [Directing stock Select Stock Page](../../blob/main/src/app/home/home.page.html#L30)
  * [Directing to Search Symbol Page](../../blob/main/src/app/home/home.page.html#L37)
##### Select Stock Page
  * [Fetching stock data from an external url](../../blob/main/src/app/select-stock/select-stock.page.html#L35)
##### Search Symbol Page
  * [Redirecting to the Select Stock Page](../../blob/main/src/app/search-symbol/search-symbol.page.html#L49)
  * [Copying the Stock Symbol to the clipboard](../../blob/main/src/app/search-symbol/search-symbol.page.html#L58)
#### Two-way Binding
##### Select Stock Page
Tow way binding was used on three occasions on the Select Stock Page to get data from the user at the same time bind the data to the relevant variables on the business logic of the application. There usages are described below. 
* [Input field for stock symbol is bound to the `symbol` variable](../../blob/main/src/app/select-stock/select-stock.page.html#L22)
* [Interval to be fetched is bound to the array variable `values`](../../blob/main/src/app/select-stock/select-stock.page.html#L26)
* [Range of values to be fetched is bound to the variable `number`](../../blob/main/src/app/select-stock/select-stock.page.html#L32)
##### Search Symbol Page
Two way binding was used to bound the variable `symbol` to the search string provided by the user as [follows](../../blob/main/src/app/search-symbol/search-symbol.page.html#L20) 
### Navigation
The application has four different pages with Home as the root node, Select Stock Page and Search Symbol Page as siblings while the Quote Viewer Page is a leaf node. 
### Ionic Native/Cordova Plugins
* The Ionic Native Clipboard plugin was used to [copy Searched values](../../blob/main/src/app/search-symbol/search-symbol.page.ts#L34-L41) to the clipboard for subsequent pasting on the Select Stock page to fetch data for the symbol. In line with Ionic standards, the plugins where downloaded through the CLI and imported on the `app.module.ts` file and subsequently injected into the business code through the constructor. 
* The Ionic Native Storage Plugin was also used to save the last stock fetched from previous session. 
### Data Persistence 
Data persistence functionality is based on saving the last stock fetched and having them appear on the input the next time the user attempts to select a stock to view. Also Quote Viewer Page offers the user the opportunity to save the generated chart as a png image. 
### Application Structuring
The application structure was done in line with all Ionic/Angular standards, all the business codes are located on a separate file from the templates per Component/Page. Services are used to fetch data from external URL and are done asynchronously using the `rxjs` Observable object.

### Application screenshots
#### Home Page
![image](https://user-images.githubusercontent.com/85821666/167906500-dce01e87-a711-4928-bd78-56b14bad565c.png)
#### Select Stock Page
![image](https://user-images.githubusercontent.com/85821666/167906670-3575a0fd-fc5e-4fbf-8479-6b2f20ca898e.png)
#### Symbol Search Page
![image](https://user-images.githubusercontent.com/85821666/167906846-8cedf2fd-3207-4879-9016-81d3afbcf029.png)
#### Quote Viewer Page
![image](https://user-images.githubusercontent.com/85821666/167906969-36e181f0-54f7-4b66-9162-f4a3639b671f.png)

