# Software Requirements Specification for 'Hotel Booking Management System.'

### Prepared by:

MD. Samiul Hasan -1512466642  
Rezwan Khan -1911437042  
Muktadir Mubassir – 1813243642  
Tasmiah Morol Nilima - 1620148642  

## Revision History

| Revision      | Date          | Author(s)      |
| ------------- | ------------- |--------------- |
|  1.0          |    28.11.2021 | Rezwan Khan    |
|  2.0          |    30.11.2021 |MD. Samiul Hasan|
|  3.0          |    05.12.2021 |Muktadir Mubassir|
|  4.0          |    06.11.2021 |Tasmiah Morol Nilima|

# Chapter 1

## Introduction

The Hotel Booking Management System has been designed to override the problem of the existing manual system. This web application is supported to eliminate and in some cases reduce the hardship faced by the manual systems. The application is reduced as much as possible to avoid errors while entering the data. Its also provide message while entering invalid data. No formal knowledge is required for the user to operate this system. Overall we said that Hotel Booking Management System is user-friendly.

### 1.1 Purpose

The aim of ‘Hotel Booking Management System’ is to automate its existing manual system with the help of computerized equipment and full-fledged computer software, fulfilling their requirements so that their valuable data can be stored for a longer period with easy accessing and manipulation of the same. Basically, the project describes how to handle good performance and provide better services to clients. This project can lead to an error-free, secure, reliable, and fast management system. This system will help the organization in better utilization of resources.

### 1.2 Intended Audience

* Developers
* Project Testers
* Marketing Department

### 1.3 Intended Use

* Developers:  
Developers can use this SRS to easily understand what’s the project about, which part they should focus more on, which part to improve, find if there is any scope to add new features or functions for an upgrade.

* Project Testers:  
Testers can use this SRS to test the software as per requirements. This will make the testing more organized as from SRS testers can easily get the idea of where to look and what error or bug they should be looking for.

* Marketing Department:  
The marketing department can use this SRS to get an idea about what they are going to promote and what are the features of this project and how these features will help the clients or users.

### 1.4 Product Scope

Hotel Booking management is to ensure a constant influx of visitors and guests to the hotel throughout the year, showcase the wide variety of services and USPs, and how it benefits the visiting guests through marketing initiatives. This is a completely new application that we will build from scratch which will contain some features and will ease up the travelers.  

Benefits of this web application:

1. user can Book a hotel room from home.
2. user can check hotel facilities on this website.
3. user can make conversation with hotel management.
4. service providers can also use this application to update their information and services.

The objective of our web application is to:

1. Give online hotel service ideas to travelers or visitors.
2. Give online hotel booking facilities to users.

Goals:

1. Our goal is to ensure that, everyone should quickly and easily find the hotel of their choice.
2. we are providing an online service so that users can take instant support from us.

### 1.5 Risk Definition

1. For unstable network connections, booking can be disrupted.
2. Too many server requests is not controllable for the server.
3. Too many users at the same time can cause server traffic.

# Chapter 2

## Overall Description

We are going to build a web-based application that will provide very useful hotel services to the users who are basically visitors or travelers. It will be a common platform for service takers and service providers. This is completely a new product and we are going to build it from scratch.

### 2.1 User Classes and Characteristics

This web-based application helps with booking and hotel services. Those who need a hotel room can take proper guidelines from this application. This application is user-friendly so anyone can use this application for an emergency situation.
*  User can be an individual tourist.
*  User can be a Business traveler.
*  User can be a group of friends.
*  User can be a family.

### 2.2 User Needs

Hotel Booking software is used for a range of different purposes, but convenience, efficiency, accuracy, and financial benefits are chief among them. Below, you will find five specific advantages associated with the use of hotel management software solutions within a property.

### 2.3 Operating Environment

The operating environment for the Hotel Booking Management System is as listed below.

* Operating system: Any kind of OS which supports browsing.
* Database: SQLite.
* Platform: PHP, MYSQL.

### 2.4 Constraints

*  We have to develop the application in PHP language.
*  The developed system must work in the client’s operating environment, which is Windows.
*  We have to finish the project within 4 months.

### 2.5 Assumptions

*  Users can read and write English.
*  Users have devices that support internet service.
*  Users have internet connections.
*  Users are familiar with web browsing and can interact with websites.

# Chapter 3

## Requirements

### 3.1 Functional Requirements

1. As a user  
**Make Reservations.**

*  User has to answer some questions in "YES/NO" format regarding Reservation.
*  If the condition match, the User provides their details (Number of children, Number of adults, check-in date, check-out date, status, Number of nights).

2. As a user  
**Login in or sign up into the system.**

*  User has to put guest's name, age, NID number/Passport number/Birth Certificate number, contact number, email id, and house address.
*  User will get an email and mobile text.

3. As a user  
**Search Room**

*  User has many options to select the best room for himself.
*  User sees a lot of categories of rooms.

4. As a user  
**Comment or rating on hotel service.**

* If the user is happy with services or if the user is not happy with services. Then users comment and also rating about their services.

5. As a user/ emergency services/ as a stuff  
**Get emergency services (illness, accident).**

*  User just clicks on the emergency button. The system automatically notifies management.
*  If gust outside form hotel, happened something bad with gust. Then hotel management tracks their location.
*  User has to select which service he/she needed (ambulance/oxygen).
*  User can view ambulance or oxygen service details.
*  User can call to reserve an ambulance service or oxygen service.

6. As a user  
**Room Service/Restaurant**

*  Create order, modify orders, view order, cancel an order, generate meal bill

7. As a user  
**Add Payment**

* If user wants to pay with the system .user will defiantly do with our system.

### 3.2 Non Functional Requirements

**Performance Requirements:**  

*  The system must not accumulate high numbers of users without any fault.
*  Response to any kind of interaction must take no longer than 5 seconds to appear on the screen.

**Security Requirements:**  

*  The system will use a secure database.
*  Normal users can just read or write information but they cannot edit or modify existing information.

**Error Handling:**

*  OS must handle expected or non-expected errors in ways that prevent loss in information and long downtime period.

**Safety Requirements:**
* System use must not cause any harm to human users.

# Appendix A

## Glossary

SRS: A software requirements specification (SRS) is a description of a software system to be developed. The software requirements specification lays out functional and non-functional requirements, and it may include a set of use cases that describe user interactions that the software must provide to the user for perfect interaction. 

NID: The National Identity Card (NID) is a compulsory identity document issued to every Bangladeshi citizen upon turning 18 years of age. The NID is a government-issued photo ID just like the Bangladeshi Driver’s license, which is also a bio-metric, microchip embedded, smart identity card. The NID is required by Bangladeshi citizens for multiple essential public services, such as obtaining utility connections, as well as private services, such as opening bank accounts, in Bangladesh.