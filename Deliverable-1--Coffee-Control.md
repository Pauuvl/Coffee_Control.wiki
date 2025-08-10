# **Coffee Control**

# Logo
<img width="1024" height="1024" alt="imagen_2025-08-06_102340977" src="https://github.com/user-attachments/assets/08bf6db8-5d2c-470e-8362-9205cfb80cef" />

# Vision Board

![Imagen de WhatsApp 2025-07-26 a las 14 27 50_912e122d](https://github.com/user-attachments/assets/a51ddaf8-cabe-4ec6-a7a6-95a76057f866)

# 1. Introduction
 Coffee Control is a web application designed to improve order management in coffee shops, aimed at administrators and waitstaff. Its main goal is to optimize the handling of orders, their history, and staff performance control. Currently, many workers rely on memory or improvised notes; this solution aims to professionalize the process by facilitating traceability, customer service, and operational analysis.

## 1.1 Product Perspective

### a) System interfaces:

The interface will be intuitive, simple, and minimalist. A clear user experience is prioritized, avoiding visual overload, which differentiates Coffee Control from robust but hard-to-use solutions like FrontRest.

### b) User interfaces:

There will be two main access points: Sign Up and Log In. The administrator can create accounts for the waiters; however, they can also register independently if their accounts have not been previously created.

### c) Hardware Interfaces:

The system will work on any computer running Windows or Linux that has access to web browsers like Google Chrome. No installation is required.

### d) Software interfaces:

There will be two user roles: waiter and administrator.

• Waiter: Can create orders, check their order history, and register regular customers.

• Administrator: Has access to the complete order history, can update the menu, and register employees.

### e) Communications interfaces:

Communication between waiter and administrator is facilitated through features such as menu updates, order history, and staff management.

### f) Memory:

The system will store each order with the following information: products, payment method, comments, total amount, service type (takeaway or dine-in), name or table number, date, responsible waiter, and possible rewards. It will also store the real-time updated inventory.

### g) Operations:

The system will automatically calculate the total of the order, show a confirmation before sending it, allow for review and error correction, and update the order status (pending, ready, delivered, canceled).

### h) Site adaptation requirements:

The application must run properly on modern browsers such as Google Chrome, Opera, and Firefox, as well as on devices like tablets and smartphones.

## 1.2 Product functions

The main functions of the system are:

• Allow waiters to create orders by selecting products with images and specifying quantities.

• Consult the order history filtered by day or week, with real-time status updates.

• Let the administrator update the menu from the control panel.

• Identify if the order is for takeaway or dine-in, requesting the name or table number.

• Automatically calculate the total order value and generate an invoice before confirmation.

• Add comments, register the payment method, and search for products by name.

• Clearly separate the roles of administrator and waiter.

• Allow editing or deletion of items before confirming the order and show a preview for review.

## 1.3 User Characteristics
The product is aimed at coffee shop waiters and administrators, who typically have basic education (high school). Ease of use is prioritized, as workers must handle multiple tasks in a short amount of time, especially during peak hours. The application does not require advanced technical knowledge and guides the user step-by-step through the order-taking process.

## 1.4 Limitations

### a) Regulatory policies:

The Habeas Data laws for handling personal data will be respected, ensuring that stored information is used exclusively for internal operational purposes.

### b) Hardware limitations:

At least one functional computer with internet access and a web browser is required.

### c) Interfaces to other applications:

In the future, integration with the billing or cash register system could be implemented, depending on the coffee shop's existing infrastructure.

### d) Parallel Operation:

The application will update the product inventory in real time to prevent duplication between waiters.

### e) Auditing functions:

A detailed history will be kept to validate claims, monitor performance, and ensure traceability.

### f) Control functions:

The system will require authentication for access, and only authorized users will be able to view or modify information.

### g) Signal handshake protocols:

The system will use the HTTPS protocol to ensure secure and encrypted communication between users and the server. Additionally, WebSockets will be considered for efficient, real-time data transmission, such as updating order statuses or inventory changes across multiple users. This combination guarantees stable connectivity, fast response times, and ease of integration.

### h) Quality requirements:

• System reliability (at least 99% availability).

• Response time under 3 seconds.

• Data security and privacy (with roles and restrictions).

• Compliance with data protection regulations.


### i) Criticality of the application:

The system is essential for the coffee shop's operation, ensuring order organization and staff management.

### j) Safety and security considerations:

Use of authentication for access and a secure database to protect sensitive information.

### k) Physical/mental considerations:

It is designed for people with basic reading and writing skills and can be used with a brief orientation.

# 2. References

### a) Input format:

The waiter can log into the system using their employee account, which was previously created by the administrator. Then, the waiter selects the products that the customer wants, interacting with the menu more easily since they only need to click on the image of the product they wish to add.

Output format:

Once the order is confirmed, the system automatically saves all the order details. Moreover, not only is the order stored, but the system also calculates the total price, so the waiter doesn’t have to do the math manually.

### b) Supporting or background information:
Currently, many waiters still take customer orders manually or use some existing applications that complicate the process. While these systems may allow product selection digitally, they often lack proper order history storage and, most importantly, require the waiter to manually calculate the total cost of the order.
“Coffee Control” offers a visual, fast, and simple solution, where waiters only need to click on product images to build the order, while the system automatically calculates the total and stores all the relevant information.

### c) Problems the software aims to solve:

• The disorganization that some coffee shops experience when taking orders, especially on days with a high number of customers, making it difficult for waiters to manage handwritten orders and pass them to the kitchen.

• The difficulty of calculating large orders, which, while solvable with a calculator, can slow down the process. The software eliminates the need for any manual calculations.

• The complexity of other existing applications, which often present a lifeless and hard-to-understand interface.
“Coffee Control” solves these problems by offering a clean, visual interface, an individual login system for each waiter, and automatic order history tracking.


### The technologies that we will use in our project are:
• Django: 
https://www.djangoproject.com/

• React: 
https://es.react.dev/

• Boostrap: 
https://getbootstrap.com/docs/5.3/utilities/link/

• HTML: 
https://lenguajehtml.com/

• CSS: 
https://lenguajecss.com/

### d) Special packaging instructions:
No special packaging is required to use Coffee Control. The application is web-based and accessible directly from a browser. No local installation or export process is needed.

# User history

• US-01.
As a waiter, I want to register orders digitally (for take-out or dine-in), so the kitchen receives the information clearly and quickly.

• US-02.
As a waiter, I want to add notes to each order (e.g., "no sugar" or "double espresso") to meet customer preferences.

• US-03.
As a waiter, I want to see the real-time availability of each product to avoid offering items that are out of stock.

• US-04.
As a waiter, I want to view all my active orders to track what has been sent, prepared, or delivered.

• US-05.
As a waiter, I want to see the order status (pending, preparing, ready, delivered) to know when to serve or pack it.

• US-06.
As a waiter, I want to assign an order to a specific table or order number to ensure proper delivery.

• US-07.
As a server, I want to see my pending orders so I know which ones I need to get soon.

• US-08.
As a server, I want to see the orders ready for the day to know how I performed.

• US-09.
As a waiter, I want to register the payment method (cash, card, etc.) to help the cashier at checkout.

• US-10.
As an admin, I want the system to keep an order history per waiter to monitor performance and conduct audits.

• US-11.
As a waiter, I want the system to automatically calculate the total amount of the order to make payment easier.

• US-12. 
As a waiter, I want to search for products by name or category using a search bar to create orders faster.

• US-13.
As a waiter, I want to enter the customer’s name (optional) to identify the take-out orders.

• US-14.
As an admin, I want to update the menu to avoid offering products that are no longer available.

• US-15.
As a waiter, I want to mark customers who exceed a certain purchase amount to assign them rewards.

• US-16.
As a waiter, I want to delete canceled orders to don't full the principal page of orders with that.

• US-17.
As an admin, I want to create accounts to the waiters to have a control of the workers.

• US-18.
As a waiter, I want to register myself with my role in the system to use the app without problems. 

• US-19.
As a waiter, I want to see a summary of my orders at the end of my shift to see my performance. 

• US-20.
As a waiter, I want to receive a visual notification when a new order is ready to go and take it to the table or customer. 

# 3. Specific requirements

## 3.1 Functions

### Functional requirements

• FR-01
If a waiter places an order, then the system shall register it

• FR-02
When creating an order, the system shall allow selection between dine-in and take-out

• FR-03
If a product is selected, then the system shall allow the waiter to add a note to it

• FR-04
While placing an order, the system shall display all available products

• FR-05
If an order is registered, then the system shall show its status

• FR-06
If dine-in is selected, then the system shall associate the order with a table number

• FR-07
After login, the system shall display all orders created by the logged-in waiter

• FR-08
During the viewing of orders, the system shall allow filtering by status

• FR-09
While finalizing an order, the system shall allow the selection of a payment method

• FR-10
If a waiter registers an order, then the system shall store it in that waiter's order history

•  FR-11
After selecting products, the system shall display the total cost of the order

•  FR-12
During product selection, the system shall allow searching by product name

•  FR-13
If take-out is selected, then the system shall allow adding an optional customer name

•  FR-14
After admin login, the system shall allow updating the product menu

• FR-15
If a customer exceeds a purchase threshold, then the system shall flag them

• FR-16
If an order is not delivered, then the system shall allow its deletion

• FR-17
After admin login, the system shall allow creating waiter accounts

• FR-18
Before accessing the system, the waiter shall login with valid credentials

• FR-19
After the work shift, the system shall generate a summary of orders per waiter

• FR-20
As soon as an order status changes, the system shall display a notification

### Non functional requirements

• NFR-01
The system must support compatibility with the latest versions of modern web browsers, including Google Chrome, Mozilla Firefox, Microsoft Edge, and Safari, following W3C standards.

• NFR-02
The system must implement responsive design to automatically adapt its layout and functionality across various screen sizes and device types (e.g., smartphones, tablets, desktops).

• NFR-03
The system must enforce secure user authentication mechanisms using credentials (e.g., username and password) for waiter access.

• NFR-04
The entire user interface, including messages, buttons, and labels, must be displayed in Spanish, following localization standards.

• NFR-05
The system must achieve an average page load time of less than 3 seconds under normal operating conditions, as measured in standard browser performance audits.

• NFR-06
All user data, including active orders, must be stored in a cloud-based database in real-time to prevent loss due to accidental page closure or network disconnection.

• NFR-07
The system must be a web-based solution accessible through standard web browsers without requiring local installation or plug-ins.

• NFR-08
The interface must be designed with usability principles suitable for users with minimal digital literacy, incorporating intuitive navigation and clear visual hierarchy.

• NFR-09
The system must support concurrent access by multiple waiters without performance degradation, ensuring data consistency through session control and concurrency management.

• NFR-10
Order data must be isolated per user session so that only the assigned waiter can access, edit, or cancel their own orders, following role-based access control (RBAC) policies.

## 3.2 Usability requirements

• WHILE the user navigates through the platform, THEN THE Coffee Control system SHALL PROVIDE a simple and consistent interface structure, maintaining the same layout and visual logic across all views, to ensure intuitive use for non-technical users.


• AS SOON AS a new order is submitted, THEN THE Coffee Control system SHALL DISPLAY a confirmation message and SHALL LOAD the updated invoice in less than 3 seconds, allowing the waiter to verify that the process was completed successfully.


• DURING the use of the application, interface elements such as buttons, menus, and pop-up messages SHOULD BE visually consistent, USING the same style, color palette and typography to enhance recognition and reduce user confusion.


• IF the system is accessed from a device other than a desktop computer (e.g., tablet or smartphone), THEN THE Coffee Control system SHOULD ADAPT all content responsively to ensure optimal readability and usability, assuming a stable internet connection.


• AFTER the creation or deletion of an order, THEN THE Coffee Control system SHOULD DISPLAY a two-step message: one to confirm the action before execution, and another to notify the user that it was successfully completed.

## 3.3 Logical database requirements

### Requirement 1: Order Information

a) The database must store detailed information about customer orders, including: the waiter who attended the table, the products ordered by the customer, the quantity of each product, and the total price of the order.

b) This information will be queried frequently, for example, when reviewing the order history of a specific day or week (high frequency of use).

c) Waiters will only be able to access the orders they have placed. Administrators, on the other hand, will have full access to all system orders to monitor the individual performance of each waiter.

d) Entities involved: Order, Waiter, and Product.

Relationships: An Order is placed by a single Waiter (one-to-many relationship), and an Order can contain one or more Products (many-to-many relationship).

e) It will not be possible to register an order without associated products, and each product must have a valid quantity (greater than zero).

f) Orders will be retained for a minimum period of 3 months before being archived. This period allows administrators to review performance history and evaluate waiters.

### Requirement 2: User Information (Waiters)

a) The database must store the basic information of each waiter, including: full name, email address assigned by the administrator, password (also assigned and securely encrypted), and the role they fulfill within the system.

b) This information will be used constantly, as it is required for the login and authentication process in the application.

c) Only users with the administrator role will be able to view the full list of active waiters. Waiters will not have access to information about other users.

d) Entities involved: Waiter, Order, Product.

Relationships: A Waiter can place multiple Orders (one-to-many relationship), and each Order can contain multiple Products (many-to-many relationship).

e) The system must enforcey email uniqueness. It will not be allowed to register more than one waiter with the same email address, to prevent duplicates.

f) Information of waiters who are no longer affiliated with the coffee shop will be retained for 3 months from their last activity, in order to maintain reports and history. After this period, the information may be permanently deleted. If the waiter returns, they must be registered again as a new user.

### Requirement 3: Menu Product Information

a) The database must store information for each menu item, including: product name, price, associated image, and category (e.g., hot drinks, breakfast, snacks, desserts, etc.). This information is essential for waiters to visually select products when creating an order.

b) This information will be accessed very frequently, as waiters interact with the menu every time a new order is created.

c) All users (administrators and waiters) can view the menu. However, only administrators will have permission to add, edit, or remove products from it.

d) Entities involved: Product, Order, Waiter.

Relationships: A Product can be associated with many Orders (many-to-many relationship).

e) A product that has been used in previous orders cannot be deleted. Instead, it can be marked as inactive so that it no longer appears in the menu, while preserving order history.

f) Information about active products will be retained indefinitely. Inactive products must be retained in the database for at least 3 months to preserve historical data integrity.

### Requirement 4: User Session Logging

a) The database must store a record of each session initiated by users (waiters and administrators). Stored data must include: user ID, login date and time, and logout date and time (whether manually or due to browser closure).

b) This information will be used occasionally, mainly by administrators who need to verify usage patterns, monitor attendance, or conduct internal audits.

c) Only administrators will have access to this information. Waiters will not be able to view session logs, whether their own or those of others.

d) Entities involved: Waiter, Session.

Relationship: A Waiter can have multiple Sessionsy (one-to-many relationship). The Session entity must include fields for login and logout timestamps.

e) Each session must be strictly associated with a valid user. It will not be possible to store session records without linking them to an existing user.

f) Session data must be retained for at least 3 months, which is sufficient time for any internal analysis needed by the administration.

### Requirement 5: User Authentication

a) The database must store the necessary information to authenticate system users (waiters and administrators). This includes email address, encrypted password, and user role.

b) This information will be used every time a user attempts to log in to the application, which implies constant and critical system usage.

c) The system must validate authentication data at the start of each session. Access will be granted only if the email and password match the records in the database. The authentication process must distinguish between roles (waiter or administrator) to redirect the user to the correct interface.

d) Entities involved: User, Role.
Relationships: Each User is assigned a Role (one-to-one relationship). The role defines the user's permissions within the system.

e) Passwords must be securely stored using appropriate encryption algorithms (e.g., hashing with salt). Plain-text password storage is strictly prohibited.

f) Failed login attempts must be logged for at least 3 months for potential security audits. Additionally, a password recovery mechanism via email must be implemented.

 ## 3.4 Constraints

The development and operation of the *Coffee Control* system are subject to the following constraints:

### 1. Technology and Platform

• The system must be developed using Django and must use a relational database 

### 2. Data Security and Privacy

• The system must comply with Colombia’s *Ley 1581 de 2012* for the protection of personal data.

• All sensitive user and order data must be stored securely.

### 3. User Roles and Access

• Only authorized restaurant personnel (e.g., administrators and waiters) may access system functionalities.

• Customers do not interact directly with the system.

### 4. System Availability

• The system must be available for use during the restaurant’s business hours.

### 5. Performance Constraints

• The system must handle multiple concurrent users (restaurant staff) without significant delays in core operations (creating orders, viewing products).

### 6. Regulatory Compliance

• The system must retain digital records of orders for at least **one month**, as required by internal restaurant policies for audits and control.

### 7. Design and UI Constraints

• The interface must be simple, responsive, and functional for use on tablets or computers typically used by restaurant staff.

• Branding elements (logo, colors, typography) must follow the style guide agreed upon with the client.

### 8. Project Limitations

• The initial version does not include payment integrations or external delivery service connections.

• Advanced features like order prediction or customer-facing modules are out of scope for the current phase.

# 4. Video
[Youtube video](https://youtu.be/nS49NaX9yJo)

# 5. Project management

## Weekly Meetings

### Week 1:

During the first week, we conducted a brainstorming session that allowed us to define the product we will develop: an application focused on improving processes in coffee shops. We established the overall approach of the project and agreed on key points such as the frequency of weekly meetings (*weeklies*) and communication channels. This stage also helped us get to know each other better as a team, identify individual strengths, and thus enable a more efficient task distribution.

At the end of the meeting, we divided the *vision board* tasks so that each team member could work on their part during the week, and it was agreed that progress would be presented in the next session.

### Week 2:
As planned, we met on Saturday to share individual progress on the assigned topics. During the session, we exchanged feedback and provided support to those who faced difficulties.
We also focused on the components of **Delivery #1**, dividing the sections among the team members. In addition, we organized the structure of the GitHub repository under the name **Coffee\_Control**, which allowed us to centralize the team’s work and manage tasks collaboratively. It was agreed that the following week would be dedicated to developing each section of the delivery.

### Week 3:
We met again on Saturday, as in previous weeks. The discussion focused on the progress of **Delivery #1**. At that point, we were waiting for feedback from the professor to publish the content on the wiki. We also organized the distribution of speaking parts for the explanatory video (*pitch*), agreed to add the technologies to section #2, and discussed possible dates for recording the video for section #4.

Although we wanted to define the initial coding tasks, we decided to postpone that decision until we received the professor's approval. Therefore, the distribution of development tasks was scheduled for Week 4.

### Week 4:
In the meeting we held on Thursday, we recorded the video for the delivery; we divided the tasks that must be ready for the presentation, and finally, we took care of verifying minor details such as ensuring that the wiki included the pitch, the high-level model table, a missing requirement and its description, as well as this weekly’s description, which we planned to finalize on the holiday to wrap things up.

## Report Retrospective

### Continue doing (good practices we will keep):

• Holding weekly meetings on Saturdays, the day when everyone is available.
• Using the WhatsApp group as an active channel to quickly resolve questions and share suggestions.
• Keeping the code clean from the beginning, documenting it properly with comments.

### Start doing (process improvements):**

• Deepening our knowledge of Django on our own, since the initial workshop was helpful but not enough for full development.
• Using a shared document to increase visibility of each member's work in real time.
• Planning ahead for the assignment of coding tasks, once we receive feedback from the professor.

### Stop doing (practices we will leave behind):

• Avoiding isolated work without coordination. We will use the shared document and the repository to foster more transparent and effective collaboration.


## Class Assignments

The class assignments have been developed collaboratively and are being progressively integrated into the **Coffee\_Control** repository wiki, as we receive the professor's instructions. Among the elements we are currently including are:

• The project's vision board.

•  The user stories prior to the formulation of the main requirements or functions.

•  The system architecture, which is based on a layered structure to facilitate maintainability and scalability.

• The script for the pitch, which will serve as a review for Delivery #1.


# 6. Pitch

Imagine a coffee shop during rush hour.
Waiters running around, orders mixed up, chaos in the kitchen—a total disaster.

Now picture the opposite: speed, order, and full control from any device.

That’s why we created Coffee Control—a simple yet powerful web application that allows waiters to instantly register orders, whether for dine-in or takeout.

No installations. No complications. Just open a browser, log in, and get to work.

Plus, an admin profile makes it easy to manage users and view the order history in real time.

Our focus: speed, clarity, and efficiency in service.

We’re ready to digitize coffee shops with a lightweight, accessible system—100% in Spanish.

Why invest in Coffee Control?
Because it transforms chaos into organization, disorder into efficiency, and frustration into satisfaction.
It boosts staff productivity, reduces human error, and improves the experience for the end customer.

# 7.High-level design

<img width="788" height="452" alt="image" src="https://github.com/user-attachments/assets/664e7763-2a8d-4ef5-890b-6200261505a2" />






