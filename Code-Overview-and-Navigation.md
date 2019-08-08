General overview of the project structure and components

## [App.js](https://github.com/jwrichardson15/OtsTeamMichael-FrontEnd/blob/develop/national_parks/src/App.js)
The `App` component shows a very broad overview of the general structure of our application pages.   
All pages of this application show the `Header` component and pages are accessed via the `Routes` component. The entire application is surrounded by the `BrowserRouter` component from `react-router-dom` to enable routing.

## [Header.js](https://github.com/jwrichardson15/OtsTeamMichael-FrontEnd/blob/develop/national_parks/src/components/common/Header.js)
The `Header` component is displayed on every page of the application. 
* Utilizing the `AuthenticationService`, it is determined whether a user is logged in or not
    * If a user IS logged in (meaning the user is an employee of a park), the `Header` will display navigation links to the rest of the application 
    * If a user IS NOT logged in (meaning the user is either a visitor of a park or an employee who has not logged in yet), the `Header` will not display the navigation links
* Regardless of a user's logged-in status the `LoginHeader` will be displayed

## [LoginHeader.js]