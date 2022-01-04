Admin module:
Title: Sign in
Actor: User 
Scenario:
	
* * •In the section user will be able to log in with an individual account.
* * •The System prompts the user for a username and password or register new account 
* * •The user enters hi/her username and password.
* * •The system validates the entered username and password, making sure that the entered username is valid in the system and that the required 
* *         password is entered for the required username.
* * •The user is signed in and return to the homepage as Logged in User.
* * •The use case ends.

* Exception:
* •	User Fails Authentication.
* •	The system describes the reason why the User failed authentication.
* •	The system presents the user with suggestions for changes necessary to allow the User to pass authentication.
* •	The system prompts the User to re-enter the valid information.
* •	The Basic Flow continues where the User enters new information.
* Pre condition:
* •	Users can write and read in English.
* •	Users must have internet connection.
* •	Users must be familiar with web browsing and can interact with website.
* Post condition:
* •	Successful: The user is authenticates and the system displays a home page based on the user type.
* •	Unsuccessful: User is unable to log in for one or more reasons.
* •	Exception: none.

* Title: Home Page
* Actor: Admin
* Scenario:
* •	In this section, admin can briefly view the total new booking.
* •	Approved bookings
* •	Cancelled bookings
* •	Total registered users and total read enquires and total unread enquires.
* Exception:
* •	Admin must be able to see the current updates in order not to miss out any updates.
* •	User input error
* Precondition:
* •	Users can write and read English
* •	Users must have internet connection
* •	Users must be familiar with web browsing and can interact with website.
* Post condition:
* •	User must be able to see all the add options.
* •	Gives the complete view how the page looks.
* Title: Add Room Category
* Actor: Admin
* Scenario
* •	In this section, admin must be able to add category of rooms
* •	Add room’s category. 
* •	Delete room’s category.
* •	If any new types of rooms that can be introduced.
* •	Shows the added category of rooms.
* Expectation
* •	Admin must be allowed to add and delete rooms whenever is required.
* •	User input error.
* Precondition
* •	Users can read and write English
* •	Users have devices that require internet connection or service
* •	Users must be familiar with web browsing and can interact with the web page
* Post condition:
* •	Successful in adding rooms.
* •	Unsuccessful for any reasons not being able to add rooms.
* •	Users must be registered for adding rooms.
* Title: Manage room Category (delete)
* Actor: Admin
* Scenario
* •	Admin can manage rooms.
* •	Add rooms.
* •	Updates rooms.
* Expectations
* •	User input Error.
* Precondition
* •	Users have devices that support internet service.
* •	Users must have internet connection.
* •	Users must be familiar with web browsing and can interact with web page.
* •	Must be able to read and write in English.
* Post condition:
* •	Successful in deleting rooms.
* •	Unsuccessful for any reasons not being able to delete rooms.
* •	Users must be registered for managing rooms.
* Title: Add Facility
* Actor: Admin
* Scenario:
* •	In this section admin will be able to add all the required facilities.
* •	View available facilities.
* •	Delete if some of the facilities not available.
* Expectations:
* •	User input error
* Precondition
* •	Users must be able to read and write in English
* •	Must be able to interact with the web page
* •	Users devices must have internet service
* •	Users must have devices that support internet connection.
* Post condition:
* •	Successful in adding facilities.
* •	Unsuccessful due to some reasons not being able to add facilities.
* •	Users must be registered.
* Title: Manage Facilities
* Actor: Admin
* Scenario:
* •	In this section, users will manage all the facilities available.
* •	Be able to add or delete facilities according to the availability.
* •	View the added facilities.
* Exception:
* •	User input error.
* •	Not able to log in.
* Pre condition:
* •	Users must be able to read and write in English.
* •	Must be able to interact with the web page.
* •	User’s devices must have internet service.
* •	Users must have devices that support internet connection.
* Post condition:
* •	Successful in managing the facilities.
* •	Unsuccessful due to some reasons being not able to manage facilities.
* •	Users must be registered.
* Title: Add room
* Actor: Admin
* Scenario:
* •	Able to add rooms.
* •	Add available room.
* •	Adding new category of rooms.
* Exception:
* •	User input error.
* Pre condition:
* •	Users must be able to read and write in English.
* •	Must be able to interact with the web page.
* •	User’s devices must have internet service.
* •	Users must have devices that support internet connection.
* Post condition:
* •	Successful in adding rooms.
* •	Unsuccessful due to some reasons being unable to add rooms.
* •	Users must be registered.
* Title: Manage rooms (update/add)
* Actor: Admin
* Scenario: 
* •	Able to add rooms.
* •	Update rooms.
* •	Manage rooms.
* •	Upgrade rooms.
* Exception:
* •	User input error.
* Pre condition:
* •	Users must be able to read and write in English.
* •	Must be able to interact with the web page.
* •	User’s devices must have internet service.
* •	Users must have devices that support internet connection.
* Post condition:
* •	Successful in updating rooms.
* •	Successful in adding rooms.
* •	Unsuccessful due to some reasons being able to update or add rooms.
* •	Users must be registered.
* Title: Page (about us/contact us)
* Actor: Admin
* Scenario:
* •	Able to see the contact details and page details.
* Pre condition:
* •	Users must be able to read and write in English.
* •	Must be able to interact with the web page.
* •	User’s devices must have internet service.
* •	Users must have devices that support internet connection.
* Post condition:
* •	Successful in seeing the details.
* •	Users must be registered.




* Title: Search
* Actor: Admin
* Scenario:
* •	In this section, admin can search enquiry.
* •	Booking details with help of numbers of the customers
* •	Booking numbers respectively
* Expectations:
* •	Users input error
* •	To able to see all the updates information regarding bookings and enquiry.
* Precondition:
* •	Users must have devices that support internet service.
* •	Users must be able to read and write in English.
* •	Users are able to interact with the web page or have idea about web browsing.
* •	Users must have register on the system.
* Post condition:




*  Title: facilities
* Actor: Admin
* Scenario:
* •	In the section, user will be able to add facilities
* •	Be able to remove new facilities
* •	Take remarks
* •	Availability of new facilities along with old
* •	Update it as well.
* Expectation:
* •	User input error
* •	To able to see view all the update, add updates, delete informations.
* Precondition:
* •	Users must have devices that support internet service
* •	Users must be able to read and write in English
* •	Users be able to interact with the web page or have idea about web browsing
* •	Users must have register on the system

* Title: update profile.
* Actor: Admin
* Scenario:
* •	User will be able to update their individual profile in order to make any changes.
* Exception:
* •	Users input error.
* •	Authentication error.
* •	Unidentified register.
* Pre condition:
* •	Users must have devices that support internet service.
* •	Users must be able to read and write in English.
* •	Users must be able to interact with the web page or have idea about web browsing.
* •	Users must have register on the system.
* Post condition:
* •	Users must be able to log in the system.
* •	Users must have authenticated id.
* •	Users must have internet connection. 
* Title: Change password
* Actor: Admin
* Scenario:
* •	User must be able to change password in order to avoid any problems or error.
* Exception:
* •	User input error.
* Pre condition:
* •	User must have devices that support internet service.
* •	Users must be able to read and write in English.
* •	Users must be able to interact with the web page or have idea about web browsing.
* •	Users must have register on the system.
* Post condition:
* •	Users must have an account.
* •	Users must have authenticated id.
* •	Users must have internet connection.
* Title: Password recovery
* Actor: Admin
* Scenario:
* •	User must be able to recover if he/she has forgets the password.

* Exception:
* •	User input error.
* •	No internet connection.
* Precondition:
* •	Users must have devices that support internet service
* •	Users must be able to read and write in English
* •	Users be able to interact with the web page or have idea about web browsing
* •	Users must have register on the system.
* Post condition:

* •	Users must have internet connection.
* •	Users must have register on the system.
* •	No authentication error.
* •	No identification error

