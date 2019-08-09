General overview of the project structure and components

## [App.js](https://github.com/jwrichardson15/OtsTeamMichael-FrontEnd/blob/develop/national_parks/src/App.js)
The `App` component shows a very broad overview of the general structure of our application pages.   
All pages of this application show the `Header` component and pages are accessed via the `Routes` component. The entire application is surrounded by the `BrowserRouter` component from `react-router-dom` to enable routing.

## [AuthenticationService.js](https://github.com/jwrichardson15/OtsTeamMichael-FrontEnd/blob/develop/national_parks/src/services/AuthenticationService.js)
The `AuthenticationService` service handles reading and writing the user object and authentication token to and from browser storage.
* Login state can be changed by calling the `login` and `logout` functions from within the `AuthenticationService`. These will update internal state. 
* To use the `AuthenticationService`, it is best to subscribe observables to the `currentToken` and `currentUser', to allow any state dependent on them to update with the `AuthenticationService` state. Good examples of this can be found in the `LoginHeader` component.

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
    * Check out [React-Table](https://www.npmjs.com/package/react-table) for more information on column header properties
    * The filter methods of the Status, Category, and Assigned Employee columns are set to enable dropdown menus that filter by the categories, statuses, and employees obtained from api calls
    * The last column (View/Edit) contains buttons 
        * View button 
            * On selection this calls the _viewModal function which will set the viewModal state to true, set the current ticket to the the one from the row the button was selected (more on this when `EditTicketModal` is described)
        * Assign/Unassign buttons
            * If the current user IS assigned to a ticket, that row will display an 'Unassign' button which on selection will call `_handleAssignment` which will make an api call to `updateTicket` removing the current user's name from the ticket
            * If the current user IS NOT assigned to a ticket, that row will display an 'Assign' button which on selection will call `_handleAssignment` which will make an api call to `updateTicket` setting the current user's name to the ticket
* Handling Editing functions are defined
    * The following functions are passed to the `EditTicketModal` component and are called upon from that modal.
        * **_handleSave** (parameter: ticket that was updated in the modal)
            * Makes an api call to `updateTicket` to save the updated information in the database
            * Updates the state of `tickets` so that all of the information displayed to the employee is current 
        * **_handleCancel** (parameter: ticket that was updated in the modal)
            * Returns the ticket without any changes back to the modal
* What the component actually returns:
    * `ReactTable` component where the rows are defined in the `tickets` state
    * `EditTicketTable` component which is displayed when the `viewModal` state is set to true

## [EditTicketModal.js](https://github.com/jwrichardson15/OtsTeamMichael-FrontEnd/blob/develop/national_parks/src/components/common/tickets/EditTicketModal.js)
The `EditTicketModal` component is a modal that shows detailed information about a selected ticket. This modal also enables user to edit the ticket's information.
* Properties that are passed in to the EditTicketTable from the TicketsTable:
    * currentTicket: the ticket that was selected to view
    * show: bool whether modal should be open or not
    * hide: function that will change the viewModal state 
    * onSave: function that will call _handleSave from `TicketsTable`
    * user: the current user 
* On initial opening of the modal, the user sees a form that displays the current information of the ticket. All of the form fields are disabled - they are view only. 
* At the top of the screen is an edit icon. On selection of this button, all the form fields (except for user email address, employee username, and date created) become editable. Also, on selection of the edit button, save and cancel buttons take the place of the edit button. 
* On save, the props.onSave function is called. 
* On cancel, the information that was edited is reverted back to its original state

## [Statistics.js](https://github.com/jwrichardson15/OtsTeamMichael-FrontEnd/blob/develop/national_parks/src/components/common/statistics/Statistics.js)
The `Statistics` component shows additional information about the page
* On render, the following information is obtained via api calls - all categories (getCategories), all statuses (getStatuses), all parks (getParks). 
    * Another api call is made to get all the tickets. Tickets are sorted by parkId and they are then sorted by the type of status and the type of category.
    * This information is saved and is then used to fill the table and the doughnut chart
* A dropdown menu is filled with information of the different park. By default, it is set to be the park of the current logged in user but can be changed to be any park. If the park value is changed, the information displayed is also updated.
* A table shows all the tickets for the selected park separated by status
* A doughnut chart shows all the tickets for the selected park separated by category
* A history table (using ReactTable) shows all the previous tickets assigned to that park