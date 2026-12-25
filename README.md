[index.md](https://github.com/user-attachments/files/36344562/index.md)
# CIU Library Study-Room Reservation System

## Team Members

- [Abdullahi Abdullahi](https://github.com/mohet2023-crypto) - Student No. 22116026

## Project Description

The CIU Library Study-Room Reservation System is a web application that lets students sign in, see which study rooms and time slots are free, and reserve or cancel their own bookings. It prevents double bookings and gives library staff a daily list of reservations. Student data is kept private and visible only to authorised staff.

## Lab 1: Project Schedule (Gantt Chart)

![Lab 1 Gantt chart](gantt-chart.png)

**Total duration:** 44 days (14 Dec 2026 to 27 Jan 2027)
**Critical path:** 1 → 2 → 3 → 8 → 9 → 10 → 11 → 12 → 14



## Lab 2, Part 1: Resource Allocation (Sample Project)

![Lab 2 Part 1 Gantt chart with staff](lab2-resource-gantt.png)

| ID | Task | Days | Schedule | Assigned to |
|----|------|------|----------|-------------|
| 1 | Requirements Gathering | 5 | Day 0-5 | Alex Chen |
| 2 | Use Case Analysis | 3 | Day 5-8 | Alex Chen, Jamie Lee |
| 3 | System Architecture Design | 4 | Day 8-12 | Jamie Lee |
| 4 | Database Design | 3 | Day 8-11 | Casey Johnson |
| 5 | UI/UX Prototyping | 5 | Day 8-13 | Taylor Smith |
| 6 | Setup Development Environment | 2 | Day 5-7 | Casey Johnson |
| 7 | Frontend Development | 10 | Day 13-23 | Taylor Smith |
| 8 | Backend Development | 12 | Day 12-24 | Jamie Lee |
| 9 | API Integration | 5 | Day 24-29 | Jamie Lee, Taylor Smith |
| 10 | Testing (Unit + Integration) | 7 | Day 29-36 | Morgan Brown |
| 11 | User Acceptance Testing | 4 | Day 36-40 | Morgan Brown, Alex Chen |
| 12 | Bug Fixing | 3 | Day 40-43 | Jamie Lee, Taylor Smith, Morgan Brown |
| 13 | Deployment Preparation | 2 | Day 36-38 | Casey Johnson |
| 14 | Final Deployment | 1 | Day 43-44 | Casey Johnson, Alex Chen |
| 15 | Project Documentation | 8 | Day 11-19 | Casey Johnson |

**Total duration:** 44 days. **Critical path:** 1 → 2 → 3 → 8 → 9 → 10 → 11 → 12 → 14. No one is double-booked.

### Why I assigned people this way

- **Alex Chen (Project Manager)** leads requirements and use cases, joins user acceptance testing to speak for the client, and signs off the final deployment.
- **Jamie Lee (Lead Developer)** takes architecture, backend and API integration, which are Jamie's core skills, and reviews the database design.
- **Taylor Smith (Frontend)** owns UI/UX prototyping and frontend development, then helps Jamie with API integration and bug fixing.
- **Morgan Brown (QA)** runs testing and user acceptance testing and tracks bugs through bug fixing.
- **Casey Johnson (DevOps)** sets up the environment, prepares and runs deployment, and writes the documentation.

**Conflicts I found and fixed:**
1. Jamie was needed for System Architecture and Database Design at the same time (days 8-11). I gave Database Design to Casey, with Jamie reviewing it, so the critical path stays at 44 days.
2. Casey's Project Documentation (days 5-13) overlapped with environment setup. I moved it to days 11-19, which is safe because it has 31 days of spare time.

| Person | Role | Busy days |
|--------|------|-----------|
| Alex Chen | Project Manager | 13 of 44 |
| Jamie Lee | Lead Developer / Backend | 27 of 44 |
| Taylor Smith | Frontend Developer | 23 of 44 |
| Morgan Brown | QA / Tester | 14 of 44 |
| Casey Johnson | DevOps / Support | 16 of 44 |

---

## Lab 2, Part 2: Project Plan (Library Reservation System)

![Lab 2 Part 2 Gantt chart](lab2-project-gantt.png)

| Task ID | Task Name | Duration (days) | Dependencies |
|---------|-----------|-----------------|--------------|
| P1 | Define scope and user stories | 2 | - |
| P2 | Set up GitHub repo and dev environment | 1 | P1 |
| P3 | Gather requirements (students and library staff) | 2 | P1 |
| P4 | Write requirements specification | 2 | P3 |
| P5 | Design system architecture | 1 | P4 |
| P6 | Design database (rooms, slots, bookings) | 2 | P4 |
| P7 | Create UI wireframes and prototype | 2 | P4 |
| P8 | Implement login and accounts | 2 | P2, P5, P6 |
| P9 | Implement room and time-slot availability view | 2 | P7, P8 |
| P10 | Implement booking with double-booking check | 3 | P9 |
| P11 | Implement cancellation | 1 | P10 |
| P12 | Implement staff daily list and privacy controls | 2 | P10 |
| P13 | Unit and integration testing | 3 | P11, P12 |
| P14 | User acceptance testing | 2 | P13 |
| P15 | Bug fixing | 2 | P14 |
| P16 | Project documentation (user manual, tech docs) | 3 | P12 |
| P17 | Final deployment | 1 | P15, P16 |
| P18 | Final report and presentation | 2 | P17 |

### Plan description

The project is planned in five phases: planning and requirements, design, implementation, testing, and documentation and release. It starts on Mon 14 Dec 2026 and takes 35 working days, finishing on Fri 29 Jan 2027. The core feature (booking with a double-booking check) is built first, and cancellation, the staff daily list and the privacy controls follow it.

### Assumptions

- Durations are working days (Mon-Fri). Holidays are not counted.
- I work alone, full time, on one task at a time, so every task is on the critical path.
- Library staff and a few students are available for requirements and user acceptance testing.
- The scope stays fixed once the requirements specification is written.

### Team roles

| Person | Role |
|--------|------|
| Abdullahi Abdullahi | Project manager, analyst, designer, developer, tester and writer (solo project) |


---

## Lab 3, Part 1: Use Case Diagram (Online Bookstore)

![Lab 3 Part 1 use case diagram for the online bookstore](lab3-bookstore-usecase.png)

### Actors

| Actor | Type | Description |
|-------|------|-------------|
| Customer | Person | Anyone who visits the bookstore to search for books and look at them. |
| Registered Customer | Person | A customer with an account. Can do everything a Customer can, and can also log in, use the cart and place orders. |
| Administrator | Person | Bookstore employee who manages the inventory and the orders. |
| Payment Gateway | External system | Outside service that processes the payments. |
| Email System | External system | Outside service that delivers confirmations and notifications to customers. |

### Use cases

| Use case | Actor | Purpose |
|----------|-------|---------|
| Search Books | Customer | Find books in the store. |
| Search by Title / Author / Genre | Customer | Three specific ways to search for books. |
| View Book Details | Customer | See the price, description and reviews of a book. |
| Log In | Registered Customer | Sign in to the customer's account. |
| Add to Cart | Registered Customer | Put a book in the shopping cart to buy it later. |
| Place Order | Registered Customer | Check out and buy the books in the cart. |
| Provide Shipping and Payment Information | Registered Customer (through Place Order) | Enter the delivery address and payment details during checkout. |
| Process Payment | Payment Gateway | Charge the customer through the external gateway. |
| Send Order Confirmation | Email System | Email the customer after the payment succeeds. |
| View Order Status | Administrator | See the current status of customer orders. |
| Update Order Status | Administrator | Change an order's status, for example to shipped or delivered. |
| Send Order Status Notification | Email System | Tell the customer that the order status has changed. |
| Manage Inventory | Administrator | Keep the list of books in the store up to date. |
| Add New Book | Administrator | Add a new book to the inventory. |
| Update Book Details | Administrator | Change a book's price or stock quantity. |
| Remove Book | Administrator | Delete a book that is out of print. |

### Relationships

- **Include:** Place Order always includes Provide Shipping and Payment Information and Process Payment. Update Order Status always includes Send Order Status Notification.
- **Extend:** Log In extends Place Order only if the customer is not logged in yet. Send Order Confirmation extends Process Payment only if the payment succeeds.
- **Generalization:** Registered Customer is a type of Customer. Search by Title, Author and Genre are types of Search Books. Add New Book, Update Book Details and Remove Book are types of Manage Inventory.

---

## Lab 3, Part 2: Use Case Diagram (Library Reservation System)

![Lab 3 Part 2 use case diagram for the library reservation system](lab3-project-usecase.png)

### Actors

| Actor | Description | Main goals |
|-------|-------------|------------|
| User | Anyone with an account. A general actor for what students and staff have in common. | Log in safely |
| Student | A CIU student who needs a study room. A type of User. | Find a free room, reserve it, cancel if plans change |
| Library Staff | An authorised library employee. A type of User. | Know who has reserved which room each day |

There are no external system actors. The database is part of the system, and the project does not use a payment gateway or an outside API.

### Use cases

| Use case | Actor | Description |
|----------|-------|-------------|
| Create Account | Student | A student registers so that bookings can be linked to them. |
| Log In | User (Student, Library Staff) | The user signs in. This is needed before every other use case except Create Account. |
| View Available Rooms and Time Slots | Student | Shows which study rooms are free and at what times. |
| Reserve Study Room | Student | The student books a free room for a chosen time slot. |
| Check for Double Booking | Student (through Reserve Study Room) | The system checks that the slot is still free before saving. If it is taken, the booking is refused. |
| View My Bookings | Student | Shows the student their own bookings only. |
| Cancel Booking | Student | The student cancels one of their own bookings, and the slot becomes free again. |
| View Daily Reservation List | Library Staff | Shows staff all the reservations for the day. |
| View Student Booking Details | Library Staff | Staff open one reservation to see which student made it. |
| Check Staff Authorisation | Library Staff (through the two staff use cases) | The system confirms that the user is authorised staff before showing student data. This keeps the data private. |

### Relationships

- **Include:** Reserve Study Room always includes Check for Double Booking. Both staff use cases always include Check Staff Authorisation.
- **Extend:** Cancel Booking extends View My Bookings when the student chooses to cancel. View Student Booking Details extends View Daily Reservation List when staff open a booking.
- **Generalization:** Student and Library Staff are both types of User.

### Review

- Every actor has at least one use case.
- The diagram covers the main features in the project description and the Lab 2 plan: login and accounts (P8), availability (P9), booking with the double-booking check (P10), cancellation (P11), and the staff daily list with privacy controls (P12).
