# 1. Introduction:
## 1. 1. Purpose
This website is being developed for the libraries that still store all their information in books. Although it is less common nowadays, in some public schools or public libraries from smaller cities or with less money they still don't have a software for that purpose.

## 1. 2. Scope
The Library Management System (LMS) will also include features for managing book reservations and rentals. When a user logs in, they will have the ability to reserve a book if it's currently unavailable. Additionally, the system will keep track of rental durations, displaying the return date for each rented book. This functionality aims to streamline the process of borrowing books, providing users with real-time information on book availability and rental status. By allowing users to check the availability of books online, the system reduces unnecessary trips to the library, enhancing efficiency for both users and library staff. Overall, the software's objective is to improve the user experience by making it easier and quicker to access and borrow library materials.

## Product Overview
### 1. 3. 1. Product Perspective
The Library Management System (LMS) described in this Software Requirements Specification (SRS) document is a component of a larger system encompassing the library's infrastructure and associated processes. The relationship of the LMS with other related products entails various interfaces and constraints:

a)  System Interfaces: The LMS must be designed to accommodate various levels of technological infrastructure present in libraries, including those without established user management or book inventory systems. This ensures flexibility and adaptability to different library environments, while still aiming to improve data integrity and consistency in library operations.

b) User Interfaces: The LMS provides intuitive and user-friendly interfaces that allow users to efficiently search, reserve, and borrow books. These interfaces must be accessible to a variety of users, including students, faculty, and library staff. It should be accessible and easy to navigate, considering potential users with varying levels of technological proficiency.

c) Hardware Interfaces: The software should be compatible with standard hardware commonly found in library environments, such as desktop computers, laptops, tablets, and barcode scanners. It should also accommodate potential variations in hardware configurations due to budget constraints or technological limitations in smaller or underfunded libraries.

d) Software Interfaces: The software needs to connect with other commonly used library management software like content management systems, digital library platforms, or academic databases. This connection ensures smooth sharing of data and operations between different systems, making information management more efficient.

e) Communications Interfaces: The LMS must be capable of communicating with other systems and devices through standard communication protocols, such as HTTP, TCP/IP, or library-specific protocols.

f) Memory: The software should be optimized to operate within the memory constraints of the target hardware environment. It should efficiently manage memory resources to ensure responsive performance, especially in environments with limited computing resources.

g) Operations: The LMS must be capable of efficiently performing library management operations, including book cataloging, loan management, returns, and usage reporting.

h) Site Adaptation Requirements: The software should be adaptable to diverse library settings, considering variations in organizational structures, workflows, and local practices. It should allow for configuration and customization to meet the specific needs and preferences of individual libraries, regardless of their size or budgetary constraints.

### 1. 3. 2. Product Functions
Based on the provided context, the product functions of the library management software can include:

a) Cataloging: The software enables librarians to catalog books and other materials efficiently. This involves recording information such as title, author and a small description.

b) Search and Retrieval: Users can search for books using their title or a part of their title. The software provides quick and accurate search results, helping users find the desired materials easily.

c) Book Reservation: Users can reserve books, the software manages the reservation process, ensuring fair access to popular materials.

d) Loan Management: The software facilitates the borrowing and lending of books. It tracks loan durations, due dates, and overdue items.

e) User Management: The software maintains user records, including borrower information and borrowing history. It supports functions such as user registration, login authentication, and account management.

These functions collectively enable efficient library management, improve user experience, and enhance the accessibility and usability of library resources.

### 1. 3. 3. User Characteristics
Library Administrators and Staff:

Educational Level: Can vary, some librarians can have a degree and others may have nothing.
Experience: Professional experience in library management, cataloging, and information organization across various types of libraries, including public libraries or academic libraries.
Technical Expertise: Can vary, some librarians may have a lot of technical expertise while others don't.



Users:
Educational Level: Can vary, some users have a degree and others may have nothing.
Experience: Again, it can vary, some are accustomed to the library process and for some users, its their first time booking a book.
Technical Expertise: Usually, the users have good technical expertise, but some users don't have any technical expertise. 
Disability: Every information is now stored in the website, this will help people with disability since they can now reserve a book and the librarian will have it at the front desk, avoiding them the difficulty to search for the book in the library.


### 1. 3. 4. Limitations
Certainly, here's a general description of items that may limit the supplier's options:

a) Regulatory Policies: The supplier must comply with relevant regulatory policies governing the development and deployment of the software. This includes adherence to data protection laws, copyright regulations, and industry standards.

b) Hardware Limitations: The software must operate within the constraints of the hardware environment, considering factors such as processing power, memory capacity, and compatibility with peripheral devices.

c) Interfaces to Other Applications: The software may require integration with existing applications or systems utilized within the organization, such as the school database. Ensuring compatibility with these interfaces is essential for facilitating smooth data exchange and promoting interoperability between systems.

d) Parallel Operation: The software may need to support parallel operation with other systems or processes, requiring synchronization and coordination to avoid conflicts and ensure consistent performance.

e) Audit functions: Given that our website is currently very basic with only a login system in place for security, extensive audit functions may not be implemented at this stage. However, as our website evolves and potentially handles sensitive data or grows in complexity, we will reassess the need for audit functions to track user actions, system activities, and data modifications for compliance, security, and accountability purposes.

f) Control Functions: The software may need to incorporate control functions to manage access permissions, enforce security policies, and regulate system behavior in accordance with organizational requirements.

g) Signal Handshake Protocols: The software may need to support specific signal handshake protocols for reliable communication and data transfer, such as XON-XOFF or ACK-NACK protocols.

h) Quality Requirements: The software must meet specified quality requirements, including reliability, performance, usability, and maintainability standards, to ensure customer satisfaction and regulatory compliance. That includes real time information about the books.

i) Criticality of the Application: The importance of the software application, particularly its impact on business operations, safety, and security, will guide how we design, test, and manage risks associated with it.

j) Safety and Security Considerations: The software must address safety and security considerations to protect against unauthorized access.

k) Physical/Mental Considerations: The software should consider physical and mental factors that may affect user interaction, such as making the text bigger or using bright colors for the buttons. 

## 1. 4. Definitions
Acronyms and abbreviations:
Acknowledge-Negative Acknowledge (ACK-NACK): A protocol used in communication to confirm successful receipt (ACK) or indicate failure to receive (NACK) a data packet.
Hypertext Transfer Protocol (HTTP): A protocol used for transmitting hypermedia documents, such as HTML files, over the Internet.
Library Management System (LMS): Software designed to help libraries manage their resources, including books, patrons, and transactions.
Transmission Control Protocol/Internet Protocol (TCP/IP): A set of communication protocols used to interconnect network devices on the Internet.
XON-XOFF: A flow control protocol used in serial communication to control the flow of data between the sender and receiver by using special control characters.

Technical concepts used in the SRS document.
Flow Control Protocol: A protocol used to control the flow of data between communicating devices or systems to prevent data loss or overflow.
Interoperability: The ability of different systems or software applications to exchange and use information seamlessly.
Signal Handshake Protocols: Protocols used to manage the exchange of signals or messages between communicating devices to ensure reliable communication and data transfer.
Quality Requirements: Specifications or criteria that define the desired quality attributes of a software system, such as reliability, performance, usability, and maintainability.
Criticality of the Application: The importance or significance of a software application in terms of its impact on business operations, safety, or security.


# 2. References

a) In the context of a library management system, a sample input format could be when a user selects a specific book they wish to reserve or borrow. The system expects to receive this input in order to process it and carry out the corresponding action, whether it's reserving the book or initiating the borrowing process. On the other hand, a sample output format would be when the system provides the user with relevant information regarding the reservation or borrowing of the selected book. This could include details such as the due date for the reservation or borrowing, the availability status of the book, or any other pertinent information. This output from the system helps the user understand the status of their request and make informed decisions on how to proceed.

b) As supporting or background information for the SRS, it's worth mentioning that a team member experienced firsthand the challenges of using a paper-based library system during their high school years. This antiquated system often resulted in lengthy processes, making it difficult for students to borrow books efficiently, especially during short breaks between classes. Additionally, it's notable that some schools may lack the infrastructure or funding to implement a digital solution, further exacerbating the issue. This context underscores the necessity and potential impact of developing a modern library management system to address these challenges and improve accessibility to library resources for all users.

c) The problems that need to be addressed with the software include the need to create a system for institutions still reliant on paper-based methods. However, it's essential to develop a user-friendly system considering the potential limitations in these environments. These limitations may include underpowered computers or staff members who are not proficient with technology. Therefore, the software must be intuitive and easy to use to ensure effective adoption and utilization, even in resource-constrained settings.

d) The SRS should explicitly state whether or not special packaging instructions for the code and media are considered part of the requirements. In this case, as the software development is targeted towards environments with limitations, such as institutions using paper-based systems and possibly relying on a school database, no special packaging instructions will be required to meet security, export, or initial loading requirements. However, any relevant instructions for software installation and deployment, including integration with any database, will be provided as needed.

# 3. Specific Requirements

## 3. 1. External Interfaces

a) Name of item: Log in.
b) Description of purpose: Allows the user to enter the home page.
c) Source of input or destination of output: User inputs through the website interface are sent to the database to verify credentials. 
d) Valid range, accuracy, and/or tolerance:The valid range includes the username and password used to register. Accuracy is ensured through user input validation.
e) Units of measure:N/A
f) Timing: User input occurs in real-time.
g) Relationships to other inputs/outputs: Look up the user name and password in the database.
h) Screen formats/organization: Organized as a form with fields for user name and password.
i) Window formats/organization: Displayed within the website's interface.
j) Data formats: Form fields for text input (user name, password).
k) Command formats: Submit button triggers the log in process.
l) Endmessages: Confirmation message displayed upon successful log in.

 
a) Name of item: Home Page.
b) Description of purpose: The home of our website and allow the user to explore the library's catalog.
c) Source of input or destination of output: User entries through the website interface are sent to the database to search for the book of interest. 
d) Valid range, accuracy, and/or tolerance:The valid range includes title, author, and another book details. Accuracy is ensured through user input validation.
e) Units of measure:N/A
f) Timing: User input occurs in real-time.
g) Relationships to other inputs/outputs: Look up the book details in the database.
h) Screen formats/organization: Organized as a form with fields for search the books.
i) Window formats/organization: Displayed within the website's interface.
j) Data formats: Form fields for text input (book details).
k) Command formats: Submit button triggers the search process.
l) Endmessages: Confirmation message displayed upon successful search.


a) Name of item: Book Reservation Form
b) Description of purpose: This form allows users to reserve books that are currently unavailable in the library's inventory.
c) Source of input or destination of output: Input from users through the website's interface. Output is stored in the database and displayed to librarians for book management.
d) Valid range, accuracy, and/or tolerance: Valid range includes book titles available in the library's catalog. Accuracy is ensured through user input validation.
e) Units of measure: N/A
f) Timing: User input occurs in real-time.
g) Relationships to other inputs/outputs: Relates to the database of available books and user account information.
h) Screen formats/organization: Organized as a form with fields for book title, user details, and reservation date.
i) Window formats/organization: Displayed within the website's interface.
j) Data formats: Form fields for text input (book title, user details) and date input for reservation date.
k) Command formats: Submit button triggers the reservation process.
l) End messages: Confirmation message displayed upon successful reservation.


a) Name of item: User Data.
b) Description of purpose: This site allows users to know their credentials and the books they have reserved.
c) Source of input or destination of output: The user's data is displayed from the database.
d) Valid range, accuracy, and/or tolerance: Valid range includes the data provided by the user and the reservation information from the database.
e) Units of measure: N/A
f) Timing: User input occurs in real-time.
g) Relationships to other inputs/outputs: Relates to the database of reservation of books and user account information.
h) Screen formats/organization: Organized as a data table.
i) Window formats/organization: Displayed within the website's interface.
j) Data formats: First the user's information, then the reservation information.
k) Command formats: N/A.
l) End messages: N/A.

## 3. 2. Functions:

**FR01:** The system must provide the librarian with the ability to register as administrator using information such as username and password.  (allow librarians to register as administrators).

**FR02:** .

**FR03:** The system must log into as user or admin using information such as username and password.(Library administrators must be able to log into their accounts with a username and password).

**FR04:** If the user or admin forgets their username or password then the system must provide them with the ability to recovery as administrator or user. (A password recovery mechanism must be provided in case of forgetfulness).

**FR05:** The system must provide the librarian with the ability to add new books as administrator using information such as title, author, description and availability. (Library administrators must be able to add new books to the system, including information such as title, author, description and availability).

**FR06:** The system must provide the librarian with the ability to edit book's information as administrator.  (Administrators should be allowed to edit information about existing books).

**FR07:** The system must provide the librarian with the ability to remove book as administrator. (Administrators should have the ability to remove books from the system if necessary).

**FR08:** The system must provide the user with the ability to search book as user using book's title. (Users must be able to search for books by title).

**FR09:** The system must provide the user with the ability to show the book's information as user using the searcher. (Search results should display detailed information about the found books, including their availability).

**FR10:** .

**FR11:** The system must provide the user with the ability to request the loan of available book as user. (Registered users should be able to request the loan of available books).

**FR12:** The system must saved a record of borrowed books and associated loan information, such as the due date.

**FR13:** The system must provide the librarian with the ability to see the availability status of the returned book as admin. (The system must update the availability status of the returned book).

**FR14:** The system must provide the librarian with the ability to notify of overdue books as admin. (Notifications should be provided to users for delays).

**FR15:** The system must provide the librarian with the ability to register, edit and delete users as admin. (Administrators must be able to register, edit, or delete users from the system).

**FR16:** The system must provide the user with the ability to see history of rented books as user. (The user can view their history of rented books).

**FR17:** If not yet rented then the system must provide the user with the ability to cancel a reservation as user. (The user must be able to cancel a reservation if not yet rented).

**FR18:** If the user has not rented the book 24 hours after a reservation then the system must cancel the reservation as user. (If the user has not rented the book 24 hours after a reservation, the reservation is canceled).

**FR19:** The system must provide the user with the ability to modify their personal information as user. (The user must be able to modify their personal information).

**FR20:** If the book is damaged then the system must provide the user with the ability to report the damage as user. (The user must be able to notify if the book is damaged). 

## 3. 3. Usabilty Requirements
The system should enable users to learn its primary functions within a reasonable timeframe, such as completing basic proficiency within less than 30 minutes of direct interaction or under one hour of formal training.

Users ought to complete routine tasks promptly. For instance, conducting a booking process should take less than 3 minutes, or locating relevant information should require no more than 2 minutes.

The system should aim to minimize user errors, ensuring that less than 5% of user actions result in significant errors requiring intervention for correction.

Users should effortlessly remember how to execute fundamental tasks and access vital functions without relying on manuals or external assistance. For instance, recalling the login process even after a week of inactivity.
 
User satisfaction: The system should strive to ensure a positive user experience, quantifiable through satisfaction surveys or qualitative assessments.

## 3. 4. Performance Requirements
The system must respond to user input within 500 milliseconds under normal load conditions.

Throughput: The system should be able to process a minimum of 1000 transactions per minute during peak load conditions.

Concurrency: The software should support a minimum of 1000 concurrent connections/users without experiencing performance degradation.

Data Processing Speed: The system should process and analyze incoming data streams of up to 1 GB per hour without exceeding 80% CPU utilization.

Scalability: The system must be able to scale horizontally to accommodate an increase in the number of terminals and concurrent users by at least 20% without requiring significant infrastructure changes.

## 3. 5. Logical Database Requirements
The database should store information about books, including title, author, genre, number of pages, ISBN, and availability.
It should also contain information about library members, including name, e-mail address, ID number, and membership status.

Access to the database should be allowed for both library staff and registered members, with different levels of access privileges depending on the user's role. Users should be able to search and reserve available books through a user-friendly interface.

The database should model the relationships between the main entities such as books, authors, library members, and loans.
For example, a book may have multiple copies, each with an associated availability status.

Integrity constraints should be established to ensure that stored data is accurate and consistent. For example, ensure that the ISBN of a book is unique.Restrictions can also be set to maintain data consistency, such as not allowing a library member to have more than one book on loan at the same time.

The database must comply with relevant data retention regulations, which could include retaining loan and return records for a minimum period of time.In addition, data retention policies may be established to remove obsolete or inactive records after a certain period of time to keep the database clean and efficient.

## 3. 6. Design Constraints

The system must incorporate elements of the library management system already established by the library, such as an online catalog or an existing lending system. This limits the design options since the new system must be compatible and complementary to the existing system.

The system design must comply with data protection regulations. This could limit design options in terms of data storage and management, imposing specific restrictions on how user data is handled and protected.

# 4. Video
https://youtu.be/v8q115fBrXI





