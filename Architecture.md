### Question Navigation
`1`  [Is it a SPA or traditional? or mix? Explain](#question-1)
<br>
`2`  [List of URLs you will implement](#question-2)
<br>
`3`  [Rest API](#question-3)
<br>
`4`  [The Views of your app](#question-4)
<br>
`5`  [The Database Schema](#question-5)
<br>
`6`  [Common Queries](#question-6)


#### Question 1
#### Is it a SPA or traditional? or mix? Explain.

Our web application will be a SPA (single page application) because we are using Angular.  Angular loads a single `index.html` file that is then changed using an `app-routing` module.  The `app-routing` module uses type script to change the 'appearance' or view that the user sees.  <br>

The `app-routing` module is also able to add directed routes.  So while we are serving a SPA (single page application), you can still enter a different URL to 'navigate' around the application.  <br>

For instance, `seating-app.com/` would be our landing page that displays three components.  These three components would be our About Component, Login Component, and Registration Component.  When a user logs in clicking the `Login` button from the Login Component, the route will be changed to `seating-app.com/dashboard=id` which will completely change the view through type script.  The same `index.html` document is still the only thing being served, thus being an SPA, but the routing module is able to create URL paths by adjusting components or views displayed. <br>

[Back to top](#question-navigation)

#### Question 2
#### List of URLs you will implement. Explain any search arguments in English. Link (actual hyperlink) each URL to the page it shows in your Detailed Design milestone.

Landing Page URL: <br>
**`seating-app.com/`**

[[/img/landing.jpg|Landing Page]]

Live View URL: <br>
**`seating-app.com/dashboard=id/liveview`**

[[/img/liveview.jpg|Live View Page]]

Reservations URL: <br>
**`seating-app.com/dashboard=id/reservations`**

[[/img/reservation.jpg|Reservation Page]]

Store Manager URL: <br>
**`seating-app.com/dashboard=id/manager`**

[[/img/sm1.jpg|Store Manager Page]]
[[/img/sm2.jpg|Store Manager 2 Page]]

Floor Plan Editor URL: <br>
**`seating-app.com/dashboard=id/manager/floorplan`**

[[/img/floorplan.jpg|Floor Plan Page]]

Account Setting Page URL: <br>
**`seating-app.com/dashboard=id/settings`**

[[/img/account.jpg|Account Page]]

[Back to top](#question-navigation)

#### Question 3
#### If implementing a REST API, document it. List all methods, parameters, and give English description of what they do.

Angular uses a built in dependency called `HttpClient` which offers a simplified client HTTP API for Angular applications that rests on the XMLHttpRequest interface exposed by browsers.  Additional benefits of HttpClient include testability features, typed request and response objects, request and response interception, Observable apis, and streamlined error handling.

**User Methods:** <br>
`addUser(id: int, firstName: string, lastName: string, email: string, password: string)` <br>
> Creates a new user with the following information

`deleteUser(email: string, password: string)` <br>
> Deletes a user with the following information

`updateUser(id: int, *additional information*)` <br>
> Will allow users to add additional information to their user profile that could help us with some functional utilities, or change basic information

`getUser(id: int)` <br>
> Will fetch user information based on the user's id

**Store Methods:** <br>
`addStore(storeID: int, storeName: string, storeOwner: int)` <br>
> Creates a new store with the following information

`deleteStore(storeID: int, storeOwner:int)` <br>
> Deletes a store, only if the store owner is trying to delete it

`updateStore(storeID: int, *additional information*)` <br>
> Will allow the owner to add additional information about a store, or change existing information about a store

`getStore(storeID: int)` <br>
> Gets a store by ID and returns its information

**Reservation Methods** <br>
`addReservation(resID: int, storeID: int, resID: string, resTime: string, resSize: int, resPhoneNum: string)` <br>
> Creates a new reservation with the following information

`deleteReservation(resID: int)` <br>
> Deletes a reservation using the reservation number.

`updateReservation(resID: int, *additional information*)` <br>
> Will allow users to update reservation information, such as time or size.

`getReservation(resID: int)` <br>
> gets a reservation by ID and return its information

**Host Methods:** <br>
`addHost(hostID: int, storeID: int, hostFirstName: string, hostLastName: string, hostEmail: string, hostPassword: string)` <br>
> Creates a new host with the above information
`deleteHost(hostID: int)` <br>
> Deletes a host using the host number

`updateHost(hostID: int, *additional information*)` <br>
> Will allow users to update host information, such as name or email

`getHost(hostID: int)` <br>
> Gets and returns host information using the hostID

**Server Methods:** <br>
`addServer(serverID: int, storeID: int, serverFirstName: string, serverLastName: string, serverEmail: string, serverPassword: string)` <br>
> Creates a new server with all the attributes listed above

`deleteServer(serverID: int)` <br>
> Removes a previously created server based on their ID number

`updateServer(serverID: int, *additional information)` <br>
> Will allow users to update server information, such as name or email

`getServer(serverID: int)` <br>
> Gets and returns server information using the serverID

**Table Methods:** <br>
`addTable(tableID: int, storeID: int, tableSize: int)` <br>
> Creates a new table with all of the above attributes

`deleteTable(tableID: int)` <br>
> Removes a table based on its ID number

`updateTable(tableID: int, *additional information*)` <br>
> Allows the user to add or update information to the table

`getTable(tableID: int)` <br>
> Gets and returns information using the tableID


[Back to top](#question-navigation)

### Question 4
#### The Views of your app. Typically a webpage includes multitple views. For example, this webpage has a Header, Menu, and Content views (at least).
Landing Page URL: **`seating-app.com/`** <br>
Components:
1. About Component
2. Login Component
3. Registration Component

Live View URL: **`seating-app.com/dashboard=id/liveview`** <br>
Components:
1. Sidenav Component
2. Main View Component (Live View of Floor Plan)
3. Guest Component
4. Server Component (Not in design*)

Reservations URL: **`seating-app.com/dashboard=id/reservations`** <br>
Components:
1. Sidenav Component
2. Reservation Header Component
3. Reservation Main Component

Store Manager URL: **`seating-app.com/dashboard=id/manager`** <br>
Components:
1. Sidenav Component
2. Manager Main Component
3. Add Store Component
4. Restaurant Tracker Component
5. Add Host Component
6. Add Server Component

Floor Plan Editor URL: **`seating-app.com/dashboard=id/manager/floorplan`** <br>
Components:
1. Sidenav Component
2. Floor Plan Header Component
3. Floor Plan Main Component

Account Setting Page URL: **`seating-app.com/dashboard=id/settings`** <br>
Components:
1. Sidenav Component
2. Profile Settings Component
3. General Settings Component

[Back to top](#question-navigation)

#### Question 5
#### The Database schema: set of tables/documents with list of attributes and their types. Describe each table and attribute in English.

[[/img/databasemodels_v2.png | Database Schema]]

[Back to top](#question-navigation)

#### Question 6
#### List of common queries you expect will be needed. Do any of then need to join tables?

- Show store information from user id. This will require joining the store and user relations.
- List all reservations at a certain restaurant within a certain date or time.
- Show all servers at a restaurant.
- Sort restaurants by number of reservations over time. This will require joining the store and reservation relations.
- View tables at a restaurant that are not currently occupied.
- view all tables at a restaurant that can seat over x number of guests.

[Back to top](#question-navigation)