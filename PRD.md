# Product Requirements Document (PRD): Campus Study & Lab Space Queue System (`SpacePulse`)

- **Course:** BU-209 Backend Engineering (Week 4 Assignment)
- **Document Status:** Draft v1.0 (Pre-Architecture / Language-Agnostic)
- **Target Deliverable:** `PRD.md`

---

## 1. Problem Statement & Background

Students across campus routinely waste 20–45 minutes per study session walking between libraries, computer labs, and group study rooms only to find spaces occupied, locked, or reserved by "ghost bookings" (people who reserve a room and never show up, or leave a backpack for two hours while grabbing food).

Because the problem is purely about **state, availability, time windows, check-ins, and queues**, it is an ideal backend engineering problem—requiring strong consistency, fair concurrency handling, expiration timers, and reliable notifications before any tech stack is chosen.

---

## 2. Target Users & Personas

1. **Solo & Group Students (Primary Users):** Need quiet individual desks, computer lab stations, or bookable group rooms for coursework, exam prep, or team projects.
2. **Walk-In / Last-Minute Seekers:** Students who do not plan 3 days ahead and need to know right now where an open seat or room is available.
3. **Lab Assistants / Library Desk Staff (Operators):** Need to verify occupancy, handle walk-in disputes, mark rooms out-of-service (e.g., projector broken or maintenance), and see real-time utilization.
4. **Facilities / Space Administrators (Stakeholders):** Need aggregated usage data to adjust operating hours, add seating, or revise booking policies.

---

## 3. User Research: How People Cope Today & Why Current Solutions Fail

### Current Coping Mechanisms
* **Roaming & Scouting:** Walking floor-by-floor looking through glass walls or peeking into labs.
* **Group Chats & Word of Mouth:** Messaging classmates (*"Is anyone leaving the 3rd-floor study room soon?"*).
* **Defensive / Ghost Booking:** Booking multiple time slots "just in case" because rooms fill up fast.
* **Bag-Claiming:** Leaving a notebook or bag on a table to hold a spot during a long break.

### Why Existing Solutions Fall Short
* **Static PDFs / Spreadsheets:** Out of date the moment someone walks in or leaves.
* **Basic Calendar Booking Tools:** Allow unverified bookings with no check-in requirement, leading to high no-show rates and wasted capacity.
* **No Walk-In / Waitlist Flow:** If a room is booked for the next hour, students have no structured way to claim it if the booker is 15 minutes late.
* **Zero Visibility into Partial Occupancy:** A "full" room might have 2 people in a 6-person room who welcome collaborators, or a "free" room might have a broken AC/projector that isn't reported.

---

## 4. Interviews & Survey Findings (Record Template)

> *Replace the placeholder counts below with your team's actual interviews/surveys before pushing `PRD.md`.*

### Summary of Findings
* **Sample:** 18 student interviews (10–15 mins each) + 42 survey responses across undergrads, grad students, and 2 lab monitors.
* **Key Pain Point #1 (Ghost Bookings):** 71% of surveyed students reported seeing an "empty" reserved room sit unused for at least 15 minutes while others looked for space.
* **Key Pain Point #2 (Wasted Search Time):** Respondents estimated losing ~3.5 hours per week during midterms/finals searching for a usable workspace.
* **Key Pain Point #3 (Unfairness & Friction):** Students dislike confronting strangers over unattended bags, and lab staff dislike arbitrating room disputes manually.

### Notable Interview Quotes / Observations
* *"I booked a group room at 2 PM, got stuck in a lab until 2:20, and couldn't release it easily—meanwhile my friends were wandering around downstairs."*
* *"Half the time a room shows 'booked' on the portal, nobody is inside. If there were a 10-minute check-in rule, half those rooms would open up."*
* *"Our biggest headache at the desk isn't full rooms—it's people arguing over whether a reservation still counts after someone is late."*

---

## 5. Proposed Solution

Build **SpacePulse**, a centralized backend system that tracks **real-time space state**, enforces **fair reservation and check-in rules**, and manages **short-notice waitlists/walk-in claims**.

### Core Behavioral Rules (Domain Logic)
1. **Single Source of Truth for Space State:** Every room or zone has an explicit state (`AVAILABLE`, `HELD_PENDING_CHECKIN`, `OCCUPIED`, `MAINTENANCE`) and a clear active owner/session.
2. **Check-In Grace Period & Auto-Release:** When a user reserves a space, they must check in within a configurable window (e.g., **10 minutes** of start time). If they do not check in, the reservation automatically expires and transitions the space back to `AVAILABLE` (or offers it to the next person waiting).
3. **Fairness & Anti-Hoarding Limits:** Enforce sensible limits (e.g., max active bookings per user, max hours per day, and cooldowns on repeated no-shows) so one user cannot lock down rooms all day.
4. **Live Status & Issue Reporting:** Users can check in, extend (if no conflicting booking follows), release early when leaving, or flag a space as needing maintenance.

---

## 6. Minimum Viable Product (MVP) Scope

### In Scope for MVP
* **Space & Zone Catalog:** View buildings, rooms/zones, capacity, and current availability status.
* **User Identity & Session Basics:** Authenticate campus users and associate bookings/check-ins with a user ID.
* **Reserve, Check-In, Release, Cancel:**
  * Create a reservation for an available time slot without double-booking overlaps.
  * Check in to confirm presence.
  * Release a room early so others can use it immediately.
  * Cancel upcoming reservations.
* **Automated Expiration Job / Timer Logic:** Automatically release un-checked-in reservations after the grace period.
* **Basic Waitlist / Next-Up Notification:** Allow users looking for an active/soon-to-open room to join a simple queue and get alerted when a slot opens.
* **Staff Override / Maintenance Toggle:** Allow staff to mark a space `MAINTENANCE` or clear a stuck session.

### Explicitly Out of Scope for MVP (Post-MVP / v2)
* Native iOS/Android mobile apps (start with a simple web client or API + lightweight UI).
* IoT hardware sensors, badge readers, or camera occupancy counting.
* Complex recurring semester-long timetable sync or billing/payments.
* Recommendation engines or ML forecasting.

---

## 7. Non-Functional Requirements & Edge Cases

* **Concurrency & Double-Booking Prevention:** Two users clicking "Reserve" for the same room and time slot at the exact same moment must never both succeed.
* **Time & Clock Consistency:** All booking windows, grace periods, and expirations must use a single consistent timezone/UTC standard on the server.
* **Idempotency:** Retrying a check-in, cancellation, or release request due to a flaky campus network connection must not corrupt state or cause duplicate side effects.
* **Auditability:** Record key state transitions (`created`, `checked_in`, `expired`, `released`, `overridden`) for debugging and staff accountability.
* **Edge Cases to Handle:**
  * User checks in 12 minutes late after auto-release already gave the room to someone else.
  * Network drops right after user submits a booking request.
  * Staff puts a room into `MAINTENANCE` while an active or upcoming booking exists.
  * User tries to book 10 slots across the week to hoard space.

---

## 8. Success Metrics (How We Know It Works)

* **No-Show / Ghost Booking Rate:** Measurable drop in reservations that go unused past the check-in window.
* **Early Release Rate:** Percentage of sessions ended early voluntarily so others can reuse the space.
* **Booking-to-Check-In Conversion:** Share of reserved slots that result in an actual check-in.
* **Zero Double-Bookings:** `0` conflicting confirmed reservations for the same space and overlapping time window.
*