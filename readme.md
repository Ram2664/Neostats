# NeoConnect --- Staff Feedback & Complaint Platform

## Overview

NeoConnect is a full-stack web application built as part of a hackathon
assessment.

The system allows employees to submit feedback or complaints and track
how they are handled by management. It also provides tools for
management to assign cases, track progress, create polls, and analyze
recurring issues within departments.

The goal of the system is to improve transparency and ensure employee
concerns are addressed in a structured way.

------------------------------------------------------------------------

## Features

### 1. Complaint Submission

Employees can submit feedback or complaints through a form.

Fields included:

-   Category (Safety, Policy, Facilities, HR, Other)
-   Department
-   Location
-   Severity (Low / Medium / High)
-   Anonymous toggle
-   File upload (image or PDF)

Each complaint automatically receives a unique tracking ID.

Example:

    NEO-2026-001

------------------------------------------------------------------------

### 2. Case Lifecycle

Every complaint follows a defined status flow:

    New → Assigned → In Progress → Pending → Resolved → Escalated

------------------------------------------------------------------------

### 3. Case Management

Secretariat users can:

-   View all complaints
-   Assign complaints to case managers
-   Monitor complaint status

Case managers can:

-   View assigned complaints
-   Update case status
-   Add notes
-   Resolve cases

------------------------------------------------------------------------

### 4. 7-Day Escalation Rule

If a case manager does not respond within **7 days**, the system
automatically:

-   Marks the case as **Escalated**
-   Adds an escalation note
-   Flags it for management attention

A scheduled job runs daily to check for cases that need escalation.

------------------------------------------------------------------------

### 5. Polling System

Management can create polls to gather staff feedback.

Employees can:

-   Vote once per poll
-   View results after voting

------------------------------------------------------------------------

### 6. Public Hub

The public hub shows how employee feedback leads to company actions.

It contains:

-   Quarterly Digest of resolved cases
-   Impact Tracking table (Issue → Action → Result)
-   Meeting Minutes archive (PDF documents)

------------------------------------------------------------------------

### 7. Analytics Dashboard

The analytics dashboard provides insights such as:

-   Complaints by department
-   Complaints by category
-   Case status distribution
-   Hotspot detection (5+ complaints from the same department and
    category)

------------------------------------------------------------------------

## User Roles

  -----------------------------------------------------------------------
  Role                Permissions
  ------------------- ---------------------------------------------------
  Staff               Submit complaints, vote in polls, view updates

  Secretariat         View all complaints, assign case managers, create
                      polls

  Case Manager        Manage assigned cases and update statuses

  Admin               Manage users and system settings
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## Tech Stack

### Frontend

-   Next.js
-   React
-   Tailwind CSS
-   shadcn-style UI components

### Backend

-   Node.js
-   Express.js
-   MongoDB with Mongoose

### Authentication

-   JWT-based authentication
-   Role-based access control

### Additional Libraries

-   Multer (file uploads)
-   node-cron (scheduled escalation checks)

------------------------------------------------------------------------

## Project Structure

    neo/
    ├── backend/
    │   ├── src/
    │   │   ├── config
    │   │   ├── controllers
    │   │   ├── middleware
    │   │   ├── models
    │   │   ├── routes
    │   │   ├── scripts
    │   │   ├── utils
    │   │   ├── app.js
    │   │   └── server.js
    │   ├── uploads
    │   └── .env.example
    │
    ├── frontend/
    │   ├── app
    │   ├── components
    │   ├── lib
    │   └── .env.local.example
    │
    └── README.md

------------------------------------------------------------------------

## API Endpoints

  Method   Endpoint          Description
  -------- ----------------- ------------------------
  POST     /register         Register new user
  POST     /login            Login user
  POST     /complaints       Submit complaint
  GET      /complaints       Get complaints list
  GET      /complaints/:id   Get single complaint
  PATCH    /complaints/:id   Update complaint
  POST     /polls            Create poll
  GET      /polls            List polls
  POST     /polls/vote       Vote in poll
  POST     /minutes          Upload meeting minutes
  GET      /minutes          List meeting minutes
  GET      /analytics        Get analytics data

------------------------------------------------------------------------

## Running the Project

### Backend Setup

``` bash
cd backend
npm install
cp .env.example .env
npm run dev
```

### Frontend Setup

``` bash
cd frontend
npm install
cp .env.local.example .env.local
npm run dev
```

------------------------------------------------------------------------

## Running Escalation Job Manually

    npm run escalate

------------------------------------------------------------------------

## Notes

-   File uploads are stored in the `backend/uploads` folder.
-   Authentication uses JWT tokens stored on the frontend.
-   Environment variables are stored in `.env` files.
-   The project is intentionally implemented in a simple structure for
    demonstration purposes.

------------------------------------------------------------------------

## Author

Developed as part of the NeoStats Hackathon Assessment.
