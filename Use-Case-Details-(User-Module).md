## Title: Sign Up

Actor: User  
This use case starts when a system user is not logged in to the system and goes to the login page.

Scenario:

* 	The System prompts the user for a username and password or registers a new account.  
* 	The user selects the registration option.
* 	The System prompts the user for registration information, username, password, etc
* 	The user enters in their information
* 	The system verifies information and creates an account
* 	The use case ends.

Exception:  
Cancel Registration:

* 	The user selects the cancel option.
* 	The system returns the user to the home page without the user being logged in and any information entered has been erased.

Invalid Information Entered:

* 	User clicks submit after entering the information system asked for.
* 	System displays information with appropriate messages to correct invalid information.
* 	User re-enters information.

Precondition:

* 	Users can write and read English
* 	Users must have an internet connection
* 	Users must be familiar with web browsing and can interact with websites.

Postcondition:

* 	Successful: The user entered successful information and is returned to the home page as a Logged In User
* 	Unsuccessful: Users are unable to log in for one or more reasons and is returned to the home page as a Guest.

Exception : 
* 	None

## Title: Login

Actor: User  
This use case starts when a system user is not logged in to the system and goes to the login page. 
Scenario:

* 	The System prompts the user for a username and password or registers a new account 
* 	The user enters his/her username and password.
* 	The system validates the entered username and password, making sure that the entered username is a valid username in the System, and that the 
        required password is entered for the entered username.
* 	The user is signed in and returned to the home page as a Logged In User.
* 	The use case ends.

Exception:  
User Fails Authentication:

If the Users entered an invalid username and/or password, the following occurs:

* 	The system describes the reasons why the User failed authentication.
* 	The system presents the Users with suggestions for changes necessary to allow the User to pass authentication.
* 	The system prompts the Users to re-enter the valid information.
* 	The Basic Flow continues where the User enters new information

Precondition:

* 	Users can write and read English
* 	Users must have an internet connection
* 	Users must be familiar with web browsing and can interact with websites.

Postcondition:

* 	Successful: The User is authenticated and the system displays a home page based on the user type
* 	Unsuccessful: The user is unable to log in for one or more reasons.

Exception : 

* 	None


## Title: Book Room

Actor: User  
This use case starts when a system user enters into the booking tab

Scenario:

* 	User has to choose a room from the available room category.  
* 	The System prompts the user for booking information, Name, ID, etc
* 	User has to put guest’s name, mobile number, email address, id type, number/Passport number/Birth Certificate number, contact number, gender,         
        address, check-in, and check-out date.
* 	The user enters in their information
* 	System verifies information and books a room.
* 	The use case ends.

Exception:

* 	Too many server requests is not controllable for the server. 
* 	Too many users at the same time can cause server traffic. 
* 	User Input error.

Precondition:

* 	User registered as a member
* 	Users can write and read English
* 	Users must have an internet connection
* 	Users must be familiar with web browsing and can interact with websites.

Postcondition:

* 	Successful: User successfully booked a room 
* 	Unsuccessful: The user is unable to book for one or more reasons and is returned to the home page as a registered user.

Exception: 
* 	None


## Title: View Booking Details

Actor: User  
This use case starts when a system user enters into my booking tab from my account

Scenario:

* 	User can see their booking details.  
* 	Users can also see the room detail like room price, room type, room image, etc.
* 	Users can see final order status and admin remarks.
* 	Users can see the invoice and print the invoice

Exception:

* 	Too many server requests are not controllable for the server. 
* 	Too many users at the same time can cause server traffic. 

Precondition:

* 	User registered as a member
* 	Users can write and read English
* 	Users must have an internet connection
* 	Users must be familiar with web browsing and can interact with websites.

Postcondition:

* 	Successful: User successfully view booking details 
* 	Unsuccessful: User is unable to see booking details or unable to print the invoice for one or more reasons and is returned to the home page as a registered user.

Exception: 

* 	None


## Title: View Services

Actor: User  
This use case starts when a system user enters into the home page

Scenario:

* 	Users can see the available services offered by the hotel like meeting facilities, 24-hour doctor on call, tour & excursions, etc.  

Exception:

* 	Too many server requests are not controllable for the server. 
* 	Too many users at the same time can cause server traffic. 

Precondition:

* 	Users can write and read English
* 	Users must have an internet connection
* 	Users must be familiar with web browsing and can interact with websites.

Postcondition:

* 	Successful: 
* 	Unsuccessful: 


## Title: View Gallery

Actor: User  
This use case starts when a system user enters into “Gallery” from the home page

Scenario:

* 	Users can view the photos of different rooms from different categories on a single page to choose the desired room.

Exception:

* 	Too many server requests are not controllable for the server. 
* 	Too many users at the same time can cause server traffic. 

Precondition:

* 	Users can write and read English
* 	Users must have an internet connection
* 	Users must be familiar with web browsing and can interact with websites.

Postcondition:

* 	Successful: 
* 	Unsuccessful: 

## Title: View About Us

Actor: User  
This use case starts when a system user enters into “About” from the home page

Scenario:

* 	The User can collect and view more detailed information regarding the establishment.

Exception:

* 	Too many server requests are not controllable for the server. 
* 	Too many users at the same time can cause server traffic. 

Precondition:

* 	Users can write and read English
* 	Users must have an internet connection
* 	Users must be familiar with web browsing and can interact with websites.

Postcondition:
* 	Successful: 
* 	Unsuccessful: 


## Title: Contact Us

Actor: User  
This use case starts when a system user enters into “Contact Us” form home page

Scenario:

* 	The user can send an inquiry regarding his concern to the hotel authority.

Exception:

* 	User failed to send the message.
* 	User input error.
* 	Too many server requests are not controllable for the server. 
* 	Too many users at the same time can cause server traffic.

Precondition:

* 	User needs to provide his name and contact details
* 	Users can write and read English
* 	Users must have an internet connection
* 	Users must be familiar with web browsing and can interact with websites.

Postcondition:

* 	Successful: 
* 	Unsuccessful: 


## Title: Update Profile

Actor: User  
This use case starts when a system user enters the “Profile” tab from “My Account” on the home page.  

Scenario:

* The user can update his name and contact number information. 

Exception:

* 	User input error.
* 	Too many server requests are not controllable for the server. 
* 	Too many users at the same time can cause server traffic.

Precondition:

* 	Users need to provide their name and contact details
* 	Users can write and read English
* 	Users must have an internet connection
* 	Users must be familiar with web browsing and can interact with the website.

Postcondition:

* 	Successful: Users successfully updated their profiles.
* 	Unsuccessful: Users cannot update their booking details for one or more reasons and are returned to the home page as registered users.





