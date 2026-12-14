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
