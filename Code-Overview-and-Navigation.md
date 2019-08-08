General overview of the project structure and components

## [App.js](https://github.com/jwrichardson15/OtsTeamMichael-FrontEnd/blob/develop/national_parks/src/App.js)
The `App` component shows a very broad overview of the general structure of our application pages.   
All pages of this application show the `Header` component and pages are accessed via the `Routes` component. The entire application is surrounded by the `BrowserRouter` component from `react-router-dom` to enable routing.

## [Header.js](https://github.com/jwrichardson15/OtsTeamMichael-FrontEnd/blob/develop/national_parks/src/components/common/Header.js)
The `Header` component is displayed on every page of the application. 
* Utilizing the `AuthenticationService`, it determines whether a user is logged in or not
    * If a user IS logged in (meaning the user is an employee of a park), the `Header` will display navigation links to the rest of the application 
    * If a user IS NOT logged in (meaning the user is either a visitor of a park or an employee who has not logged in yet), the `Header` will not display the navigation links
* Regardless of a user's logged-in status the `LoginHeader` will be displayed

## [LoginHeader.js](https://github.com/jwrichardson15/OtsTeamMichael-FrontEnd/blob/develop/national_parks/src/components/common/LoginHeader.js)
The `LoginHeader` component is displayed at the top inside the `Header` component on every page.
* Utilizing the `AuthenticationService`, it determines whether a user is logged in or not
    * If a user IS logged in, a `Button` displaying *Logout* will be displayed that on selection will:
        * Call the `AuthenticationService` to logout the current user
        * Reroute the user to the `CreateTicket` component (the '/' path for non-employees)
    * If a user IS NOT logged in, a `Button` displaying *Employee Login* that on selection will:
        * Display a react-bootstrap `Popover` component that will display the `Login` Component

## [Login.js](https://github.com/jwrichardson15/OtsTeamMichael-FrontEnd/blob/develop/national_parks/src/components/common/Login.js)
The `Login` component displays a `Form` that allows a user to enter their username and password. 
* On hitting the Login Button, the `AuthenticationService` is called to try and login with the given credentials  
    * If a user IS authenticated, the user is given a 'success' status and is then rerouted to the 'all-tickets' page via the `Routes` component
    * If a user IS NOT authenticated, the user is given an 'error' status and remains on the current page

## [Routes.js](https://github.com/jwrichardson15/OtsTeamMichael-FrontEnd/blob/develop/national_parks/src/components/common/Routes.js)
The `Routes` component determines which addresses a user can access (determined by their logged-in status)
* Again, using the `AuthenticationService` it is determined whether a user is logged in or not
    * If a user IS logged in (meaning the user is an employee of a park):
        * their main page is updated to display the `TicketsTable` component with the 'park' property type.
        * they are able to access routes to the `TicketsTable` component with the 'employee' property type, the `CreateTicket` component, and the `Statistics` component
    * If a user IS NOT logged in (meaning the user is a visitor of a park):
        * their main page is updated to display the `CreateTicket` component.
        * they are able NOT able to access another other pages

## [CreateTicket.js](https://github.com/jwrichardson15/OtsTeamMichael-FrontEnd/blob/develop/national_parks/src/components/common/tickets/CreateTicket.js)
The `CreateTicket` component is a form that is used to submit maintenance requests. It is what is shown to visitors to the site and is a simple, easy-to-use form that makes submitting requests simple.
* At render, the useEffect() hook makes api calls (getParks and getCategories) to obtain information about all of the park and all of the categories, respectively. These values are stored and are used to late populate the dropdown menus
* The form displays the following options:
    * **Park**: This is a dropdown selection menu. Values of the dropdown were obtained getParks api call in the useEffect() hook. Required field
    * **Category**: This is a dropdown selection menu. Values of the dropdown were obtained getCategories api call in the useEffect() hook. Required field
    * **Email address**: This is an input field for users to submit their email address. React-bootstrap handles checking whether it is a valid address or not
   * **Description**: This is a textarea input field
* On submission of the form, the handleSubmit function ensures that a selection has been made for the Park and Category dropdown menus. If selection has not been made, the request to submit is denied and a StatusAlert is displayed. If both selections have been made, an api call is made that will create a new ticket with all of the entered information (createTicket)

## [TicketTable.js](https://github.com/jwrichardson15/OtsTeamMichael-FrontEnd/blob/develop/national_parks/src/components/common/tickets/TicketTable.js)
The `TicketTable` component is used twice in this application - once for the "All Tickets" page and once for the "My Tickets" page. 
* The "All Tickets" page displays all of the tickets for the park that the logged in employee works for
* The "My Tickets" page displays all of the tickets that are assigned to the logged in employee    

The property that distinguishes between "All Tickets" and "My Tickets" is `props.type`. If `props.type == 'park'` then information for the "All Tickets page is displayed. If `props.type == 'employee'` then information for the My Tickets page is displayed.

* Whenever a new `props.type` is passed to the `TicketsTable` component, the useEffect() hook is called which completes the following
    * Obtains the information of the currently logged-in employee (until this is achieved, 'loading' state is set to true)
    * If `props.type == 'park'`
        * Makes an api call to `getParkTickets` passing in the value of the logged in user's parkId.
        * Set the result of the api call (which is all of the tickets with the user's parkID) to the `tickets` state
    * If `props.type == 'employee'`
        * Makes an api call to `getEmployeeTickets` passing in the value of the logged in user's username.
        * Set the result of the api call (which is all of the tickets assigned to the user) to the `tickets` state
    * Obtains all of the categories through an api call to `getCategories`
    * Obtains all of the statuses through an api call to `getStatuses`
    * Obtains all of the employee usernames through an api call to `getEmployees`
* Column Header information is set
    * 

