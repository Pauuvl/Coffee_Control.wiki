# **Coffee Control**
![Imagen de WhatsApp 2025-07-26 a las 14 27 50_912e122d](https://github.com/user-attachments/assets/a51ddaf8-cabe-4ec6-a7a6-95a76057f866)
## 2. References
### a) Input format:
The waiter can log into the system using their employee account, which was previously created by the administrator. Then, the waiter selects the products that the customer wants, interacting with the menu more easily since they only need to click on the image of the product they wish to add.
Output format:
Once the order is confirmed, the system automatically saves all the order details. Moreover, not only is the order stored, but the system also calculates the total price, so the waiter doesn’t have to do the math manually.

### b) Supporting or background information:
Currently, many waiters still take customer orders manually or use some existing applications that complicate the process. While these systems may allow product selection digitally, they often lack proper order history storage and, most importantly, require the waiter to manually calculate the total cost of the order.
“Coffee Control” offers a visual, fast, and simple solution, where waiters only need to click on product images to build the order, while the system automatically calculates the total and stores all the relevant information.
### c) Problems the software aims to solve:
•	The disorganization that some coffee shops experience when taking orders, especially on days with a high number of customers, making it difficult for waiters to manage handwritten orders and pass them to the kitchen.
•	The difficulty of calculating large orders, which, while solvable with a calculator, can slow down the process. The software eliminates the need for any manual calculations.
•	The complexity of other existing applications, which often present a lifeless and hard-to-understand interface.
“Coffee Control” solves these problems by offering a clean, visual interface, an individual login system for each waiter, and automatic order history tracking.


### The technologies that we will use in our project are:
•	Django
•	React
•	Boostrap
•	HTML
•	CSS

### d) Special packaging instructions:
No special packaging is required to use Coffee Control. The application is web-based and accessible directly from a browser. No local installation or export process is needed.

# US
### US-01.
As a waiter, I want to register orders digitally (for take-out or dine-in), so the kitchen receives the information clearly and quickly.

### US-02.
As a waiter, I want to add notes to each order (e.g., "no sugar" or "double espresso") to meet customer preferences.

### US-03.
As a waiter, I want to see the real-time availability of each product to avoid offering items that are out of stock.

### US-04.
As a waiter, I want to view all my active orders to track what has been sent, prepared, or delivered.

### US-05.
As a waiter, I want to see the order status (pending, preparing, ready, delivered) to know when to serve or pack it.

### US-06.
As a waiter, I want to assign an order to a specific table or order number to ensure proper delivery.

### US-07.
As a waiter, I want to view my pending orders.

### US-08.
As a waiter, I want to see the ready orders of the day.

### US-09.
As a waiter, I want to register the payment method (cash, card, etc.) to help the cashier at checkout.

### US-10.
As an admin, I want the system to keep an order history per waiter to monitor performance and conduct audits.

### US-11.
As a waiter, I want the system to automatically calculate the total amount of the order to make payment easier.

### US-12.
As a waiter, I want to search for products by name or category using a search bar to create orders faster.

### US-13.
As a waiter, I want to enter the customer’s name (optional) to identify the take-out orders.

### US-14.
As an admin, I want to update the menu.

### US-15.
As a waiter, I want to mark customers who exceed a certain purchase amount to assign them rewards.

### US-16.
As a waiter, I want to delete canceled orders.

### US-17.
As an admin, I want to create accounts for waiters.

### US-18.
As a waiter, I want to register myself with my role in the system.

### US-19.
As a waiter, I want to see a summary of my orders at the end of my shift.

### US-20.
As a waiter, I want to receive a visual notification when a new order is ready.

### US-21.
As a waiter, I want to get a short message (popup) when the kitchen updates the status of my orders.

# 3.1 FR

### FR-01
If a waiter places an order, then the system shall register it

### FR-02
When creating an order, the system shall allow selection between dine-in and take-out

### FR-03
If a product is selected, then the system shall allow the waiter to add a note to it

### FR-04
While placing an order, the system shall display all available products

### FR-05
If an order is registered, then the system shall show its status

### FR-06
If dine-in is selected, then the system shall associate the order with a table number

### FR-07
After login, the system shall display all orders created by the logged-in waiter

### FR-08
During the viewing of orders, the system shall allow filtering by status

### FR-09
While finalizing an order, the system shall allow the selection of a payment method

### FR-10
If a waiter registers an order, then the system shall store it in that waiter's order history

### FR-11
After selecting products, the system shall display the total cost of the order

### FR-12
During product selection, the system shall allow searching by product name

### FR-13
If take-out is selected, then the system shall allow adding an optional customer name

### FR-14
After admin login, the system shall allow updating the product menu

### FR-15
If a customer exceeds a purchase threshold, then the system shall flag them

### FR-16
If an order is not delivered, then the system shall allow its deletion

### FR-17
After admin login, the system shall allow creating waiter accounts

### FR-18
Before accessing the system, the waiter shall login with valid credentials

### FR-19
After the work shift, the system shall generate a summary of orders per waiter

### FR-20
As soon as an order status changes, the system shall display a notification
#  NFR
### NFR-01
The system must support compatibility with the latest versions of modern web browsers, including Google Chrome, Mozilla Firefox, Microsoft Edge, and Safari, following W3C standards.

### NFR-02
The system must implement responsive design to automatically adapt its layout and functionality across various screen sizes and device types (e.g., smartphones, tablets, desktops).

### NFR-03
The system must enforce secure user authentication mechanisms using credentials (e.g., username and password) for waiter access.

### NFR-04
The entire user interface, including messages, buttons, and labels, must be displayed in Spanish, following localization standards.

### NFR-05
The system must achieve an average page load time of less than 3 seconds under normal operating conditions, as measured in standard browser performance audits.

### NFR-06
All user data, including active orders, must be stored in a cloud-based database in real-time to prevent loss due to accidental page closure or network disconnection.

### NFR-07
The system must be a web-based solution accessible through standard web browsers without requiring local installation or plug-ins.

### NFR-08
The interface must be designed with usability principles suitable for users with minimal digital literacy, incorporating intuitive navigation and clear visual hierarchy.

### NFR-09
The system must support concurrent access by multiple waiters without performance degradation, ensuring data consistency through session control and concurrency management.

### NFR-10
Order data must be isolated per user session so that only the assigned waiter can access, edit, or cancel their own orders, following role-based access control (RBAC) policies.

## 3.2 Usability requirements

1. WHILE the user navigates through the platform, THEN THE Coffee Control system SHALL PROVIDE a simple and consistent interface structure, maintaining the same layout and visual logic across all views, to ensure intuitive use for non-technical users.


2. AS SOON AS a new order is submitted, THEN THE Coffee Control system SHALL DISPLAY a confirmation message and SHALL LOAD the updated invoice in less than 3 seconds, allowing the waiter to verify that the process was completed successfully.


3. DURING the use of the application, interface elements such as buttons, menus, and pop-up messages SHOULD BE visually consistent, USING the same style, color palette and typography to enhance recognition and reduce user confusion.


4. IF the system is accessed from a device other than a desktop computer (e.g., tablet or smartphone), THEN THE Coffee Control system SHOULD ADAPT all content responsively to ensure optimal readability and usability, assuming a stable internet connection.


5. AFTER the creation or deletion of an order, THEN THE Coffee Control system SHOULD DISPLAY a two-step message: one to confirm the action before execution, and another to notify the user that it was successfully completed.

## 3.3 Requirement 4: User Session Logging

The database must store a record of each session initiated by users (waiters and administrators). Stored data must include: user ID, login date and time, and logout date and time (whether manually or due to browser closure).

b) This information will be used occasionally, mainly by administrators who need to verify usage patterns, monitor attendance, or conduct internal audits.

 c) Only administrators will have access to this information. Waiters will not be able to view session logs, whether their own or those of others.
d) Entities involved: Waiter, Session.
Relationship: A Waiter can have multiple Sessions (one-to-many relationship). The Session entity must include fields for login and logout timestamps.

e) Each session must be strictly associated with a valid user. It will not be possible to store session records without linking them to an existing user.

f) Session data must be retained for at least 3 months, which is sufficient time for any internal analysis needed by the administration.
 

