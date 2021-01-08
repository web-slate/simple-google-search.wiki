## Google Search - Testing Sprint
### 9th Dec 20 - 22nd Dec 20
[Completed] - 1. FE: Simple Angular App and Spring Boot  
[Not Yet Started] - 1. FE: Search Page and Result page  
[Not Yet Started] - 1. API: Search API can have condition hard coded response at least for 2 keywords (facebook, youtube) 

## Google Search - v0.1 Release - Sprint 100 (46 Points - FE: 13, API: 33)
### 23rd Dec 20 - 5th Jan 21
[Completed] - 1. FE: (Hard Code HTML Content) - Create Home Router (Search Page) - `/` (5 Points)  
[Completed] - 1. FE: (Hard Code HTML Content) - Create Header Component -  (5 Points)  
[Completed] - 1. FE: (Hard Code HTML Content) - Create Footer Component -  (5 Points)  
[Completed] - 1. FE: (Hard Code HTML Content) - Create GoogleLogo Component -  (2 Points)  
[Not yet started] - 1. FE: (TextBox Content) - Create AutoComplete Component - (5 Points)  
[Not yet started] - 1. FE: (Hard Code HTML Content) - Create GoogleSearchButton Component - (5 Points)  
[Not yet started] - 1. FE: (Hard Code HTML Content) - Create Search Router (Search Page) - `/search` - (2 Points)  
[Not yet started] - 1. FE: (Hard Code HTML Content) - Create SearchForm Component  
[Not yet started] - 1. FE: (Hard Code HTML Content) - Create SearchResult Component   
[Not yet started] - 1. FE: (Hard Code HTML Content) - Create SearchResultList Component  
[Not yet started] - 1. FE: (Hard Code HTML Content) - Create SearchResultListItem Component   
[Not yet started] - 1. FE: (Rough) Search Page and Result page (3 Points)  
[Not yet started] - 1. FE: Create Angular Services and hard code data to result page - (5 Points)  
[Not yet started] - 1. FE: Shared Components `client/src/shared` - Header, Body, Footer (5 Points)  
[Completed] - 1. API: Search API can have condition hard coded response at least for 2 keywords [facebook, youtube] (13 Points)  
[Completed] - 1. API: Add Couch Base Dependency for Sprint Boot - (5 Points)  
[Completed] - 1. API: Add DB Unit (CouchBase) Dependency for Sprint Boot - (5 Points)  
[Completed] - 1. API: Add Mockito (Model, Services) Dependency for Sprint Boot - (5 Points)  
[Completed] - 1. API: Add jacoco Coverage Dependency for Sprint Boot - (5 Points)  

## Google Search - v0.2 Release - Sprint 102
### 6th Jan - 19th Jan 21
### Home Page
[Not yet started] - 1. FE: Create HomePage Component - (? Points)  
[Not yet started] - 1. FE: Add New Home Router `/`  

```
create client/google-search-app/src/app/app-routing.module.ts
const routes: Routes = [
 // ...here
];
// Reference -  https://angular.io/tutorial/toh-pt5#routes
```

[Not yet started] - 1. FE: Create GoogleLogo Component - (? Points)  
[Not yet started] - 1. FE: Create SimpleSearchInput Component - (? Points)  
[Not yet started] - 1. FE: Create GoogleSearchButton Component - (? Points)  
[Not yet started] - 1. FE: Call `<GoogleLogo><GoogleLogo/>` Component by Updating SearchForm Component  
[Not yet started] - 1. FE: Call `<SimpleSearchInput><SimpleSearchInput/>` Component by Updating SearchForm Component  
[Not yet started] - 1. FE: Call `<GoogleSearchButton><GoogleSearchButton/>` Component by Updating SearchForm Component  
[Not yet started] - 1. FE: Call `<SearchForm><SearchForm/>` Component by Updating HomePage Component  

### Search Page
#### General
[Not yet started] - 1. FE: Create SearchResultPage Component  
[Not yet started] - 1. FE: Add New Search Router `/search`  

```
Update the array routes in client/google-search-app/src/app/app-routing.module.ts
const routes: Routes = [];
// Reference -  https://angular.io/tutorial/toh-pt5#routes
```

#### Search Page Header
[Not yet started] - 1. FE: Call `<SearchForm><SearchForm/>` Component by Updating Header Component  
[Not yet started] - 1. FE: Detect Router (which page) and pass @Input to `GoogleLogo size="sm"`, `SimpleSearchInput size="sm"`) in SearchForm Component  
```
Reference URL:  
https://medium.com/@Carmichaelize/detecting-router-changes-with-angular-2-2f8c019788c3  
https://tutorialedge.net/typescript/angular/angular-detecting-route-changes/  
```
[Not yet started] - 1. FE: Hide (detect router and add `@Input` canShow="false") `<GoogleSearchButton><GoogleSearchButton/>` Component by Updating SearchForm Component  

#### Search Page Result Block
[Not yet started] - 1. FE: Create Empty SearchResult Component  
[Not yet started] - 1. FE: Create SearchResultListItem Component (with below example)  

```
<ul> <li> list ???
Facebook - Log In or Sign Up (link the url)
Create an account or log into Facebook. Connect with friends, family and other people you know. Share photos and videos, send messages and get updates.
```

[Not yet started] - 1. FE: Pass search result Array by calling `<SearchResultListItem></SearchResultListItem>` inside SearchResultList Component  
[Not yet started] - 1. FE: Call `SearchResultList` inside SearchResult Component  

## Google Search - v0.3 Release - Sprint 103
### 20th Jan 21 - 2nd Feb
1. FE: Implement AutoComplete Service
1. FE: Implement AutoComplete Component
1. API: FeelingLucky API
1. API: Search API Related Links
1. API: Login API
1. API: Search API get response from CouchBaseDB with seven keywords  
1. API: Search API Pagination  
1. API: Suggest API Services  

## Google Search - v0.4 Release - Sprint 104
### 20th Jan 21 - 2nd Feb
1. FE: I'm Feeling Lucky Feature
1. FE: Login Screen
1. FE: Guest Top Right Menu
1. API: User Account Details API

## Google Search - v0.5 Release - Sprint 105
### 3rd Feb 21 - 16th Feb 21
1. BE: Pagination of search result
2. FE: Pagination of search result
3. BE: No of result to be displayed on a page based on user preference
4. FE: No of result to be displayed on a page based on user preference
