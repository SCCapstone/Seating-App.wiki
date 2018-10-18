#### Is it a SPA or traditional? or mix? Explain.

Our web application will be a SPA (single page application) because we are using Angular.  Angular loads a single `index.html` file that is then changed using an `app-routing` module.  The `app-routing` module uses type script to change the 'appearance' or view that the user sees.  <br>

The `app-routing` module is also able to add directed routes.  So while we are serving a SPA (single page application), you can still enter a different URL to 'navigate' around the application.  <br>

For instance, `seating-app.com/` would be our landing page that displays three components.  These three components would be our About Component, Login Component, and Registration Component.  When a user logs in clicking the `Login` button from the Login Component, the route will be changed to `seating-app.com/dashboard=id` which will completely change the view through type script.  The same `index.html` document is still the only thing being served, thus being an SPA, but the routing module is able to create URL paths by adjusting components or views displayed. <br>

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

Store Manager 1 URL: <br>
**`seating-app.com/dashboard=id/manager`**

[[/img/sm1.jpg|Store Manager Page]]
[[/img/sm2.jpg|Store Manager 2 Page]]

Floor Plan Editor URL: <br>
**`seating-app.com/dashboard=id/manager/floorplan`**

[[/img/floorplan.jpg|Floor Plan Page]]

Account Setting Page URL: <br>
**`seating-app.com/dashboard=id/settings`**

[[/img/account.jpg|Account Page]]


#### If implementing a REST API, document it. List all methods, parameters, and give English description of what they do.


#### The Views of your app. Typically a webpage includes multitple views. For example, this webpage has a Header, Menu, and Content views (at least).
Landing Page URL: **`seating-app.com/`** <br>
Components:
1. About Component
2. Login Component
3. Registration Component

Live View URL: **`seating-app.com/dashboard=id/liveview`** <br>


Reservations URL: **`seating-app.com/dashboard=id/reservations`** <br>


Store Manager 1 URL: **`seating-app.com/dashboard=id/manager`** <br>


Floor Plan Editor URL: **`seating-app.com/dashboard=id/manager/floorplan`** <br>


Account Setting Page URL: **`seating-app.com/dashboard=id/settings`** <br>


#### The Database schema: set of tables/documents with list of attributes and their types. Describe each table and attribute in English.


#### List of common queries you expect will be needed. Do any of then need to join tables?
