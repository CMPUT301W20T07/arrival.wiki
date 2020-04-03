# Part 3

### Reilly Keele
Request Manager
- Open new request in Firestore
- Update requests in Firestore
- Get request from Firestore
- Get user history from Firestore
- Unit testing 

Request Callback Interface
- Allows Firestore information to be used

Firebase Authentication
- Verify and test User email registration
- User sign out

Rider/Driver Map Activity
- Firebase functionality
- Maintaining current request
- Cancelling requests

### Jessica Brownell

Rider Map Activity
- Add pickup or destination location to map by clicking on the map
- Created SearchViews for searching for locations
- Used Android geocoder to get search suggestions based on user input
- Added markers to the map based on the geocoder and search results
- Update markers on the map as necessary 
- Basic unit testing

Ride Request
- Created confirmation fragment for ride requests
- Calculated a recommended price for the ride and allows the user to change it
- Calculated the distance between 2 lat/lon points

### Keshinee Moonian
Sign Up Screen
- Created a general sign up screen before the user chooses if they are a driver or rider
- Created a dialog screen for user to enter car details if user is a driver
- Basic Unit Testing

Login Activity
- Partly worked on signing users in (using google authentication)

Google Authentication 

_(Note: These are only partially functional right now and not tested. The google sign in button has been removed from the UI for project part 3 since it is not fully functional yet. Will fix for part 4)_
- Allowed user to sign up using their google account
- Allowed user to sign out of their google account

### Jason Branch-Allen

UI Screens
- Created a splash screen with our discussed upon logo and design

Login
- Worked on the login screens design
- Set up the login screens

### Nana Andoh

Splash Screen
- Helped set up the front end of the splash screen

Login and Registration
- Helped set up the front end of the login
- Set up the majority of the front and backend for the registration page

Payments
- Implemented scanning a QR code as a dialog fragment and returning the string that corresponds to it
- Implemented generating a QR code from a string that can be displayed to the driver

### Sirak Radaa

General Map Activity
- Initialized the map from Google Maps
- Setup up user location permission
- Found current users location and centered the map on that area

Driver Map Activity
- Drivers can view a RideRequest details prior to accepting the ride by clicking on the pin

# Part 4

### Reilly Keele
Driver Ratings
- Rider "Rate Driver" DialogFragment
- Driver "Reviews" Fragment

Auto-Refresh Runtime Handler

Request Status

Retrieving User Requests

### Jessica Brownell
Notifications
- Implemented an HTTP protocol to send notifications over the server
- Created Notifications objects
- Set up FirebaseMessaging with Firebase
- Extracted tokens from user's devices to send notifications to specific devices

Driver Details
- Allows riders to view their current driver's details by clicking on a button

Travis CI
- Set up Travis CI to allow automatic testing

### Keshinee Moonian

Driver Profile/Details:
- Allow rider to view driver profile (front end - Created UI for driver profile (alert dialog) and back end)

Contact driver:
- Allow rider to phone driver directly from the app

Unit Test:
- Created unit test for launching registration activity from login activity

README:
- Worked on README

Wiki:
- Worked on Wiki
- Added Project Problem Description

### Jason Branch-Allen
RiderMapActivity/DriverMapActivity
- Added persistent bottom sheet at the bottom of the activity.
- Reorganized map layout.
- Added navigation drawer with Ride History Button and Sign out button.
- Added a custom font in the bottom sheet, custom buttons, and reorganized edit texts with driver location and rider location.

LoginActivity
- Added forgot password dialog.
- Implemented custom "Forgot Password" template from Firebase.
- Added animations on empty email and password input.

General
- Cleaned up the UI overall.
- Updated the UI mockup and storyboard sequences.

README
- Added images to the README and made minor changes to the look of the README.

### Nana Andoh
- Added ride history page for both rider and drivers to see
- Redid delete account code to fix deleting picture bug
- Added user profile pictures
- Allowed users to edit contact info
- Finalized design on view driver profile dialog
- Optimized account manager code
### Sirak Radaa
DriverMapActivity
- Get current request after terminating and reinstalling app.
- Ride status
- Search by location
- Fixed permissions crash

RiderMapActivity
- Added request details


