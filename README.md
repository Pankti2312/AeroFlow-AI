# ✈️ AeroFlow AI
### Intelligent Flight Disruption Recovery & Passenger Operations Management System

> A production-inspired ServiceNow application that automates airline disruption management by intelligently handling flight delays, passenger recovery, operational coordination, and real-time monitoring through workflow automation.

---

# 📖 Overview

Airlines face significant operational challenges whenever flights are delayed, cancelled, or disrupted due to weather, technical issues, crew shortages, or security incidents. Managing these situations manually often results in delayed passenger communication, inconsistent recovery processes, operational inefficiencies, and increased customer dissatisfaction.

**AeroFlow AI** is an end-to-end ServiceNow application developed to streamline airline disruption management by automating critical operational workflows. The platform provides a centralized system for managing flights, disruptions, bookings, passenger notifications, recovery requests, and ground operations while offering real-time operational visibility through interactive dashboards.

This project demonstrates how ServiceNow's low-code platform can be used to build enterprise-grade operational applications with workflow automation, reporting, and centralized data management.

---

# 🎯 Business Problem

When a flight disruption occurs, multiple departments must coordinate simultaneously:

- Operations team updates flight information
- Customer service contacts passengers
- Recovery teams arrange alternate travel
- Ground staff prepare aircraft and airport operations
- Management monitors ongoing recovery activities

Managing these tasks manually introduces several challenges:

- Delayed passenger notifications
- Slow recovery request processing
- Poor coordination between departments
- Lack of operational visibility
- Increased workload for airline staff
- Reduced passenger satisfaction

---

# 💡 Solution

AeroFlow AI automates the disruption recovery lifecycle.

Whenever a new flight disruption is reported, the system automatically:

- Updates the flight status
- Identifies all affected passengers
- Creates passenger notification records
- Generates passenger recovery requests
- Assigns ground operation tasks
- Updates operational dashboards in real time

This minimizes manual effort and provides a structured recovery process.

---

# 🚀 Key Features

## ✈ Flight Management

Manage complete flight information including:

- Flight Number
- Airline
- Aircraft Model
- Origin Airport
- Destination Airport
- Departure Time
- Arrival Time
- Gate Number
- Terminal
- Delay Minutes
- Flight Status

Supported Flight Statuses:

- Scheduled
- Boarding
- Delayed
- Arrived
- Cancelled

---

## ⚠ Flight Disruption Management

Track and manage operational disruptions.

Supported Disruption Types:

- Weather
- Technical Issue
- Crew Availability
- Security Issue
- Medical Emergency

Each disruption includes:

- Flight
- Severity
- Notes
- Status

---

## 👤 Passenger Management

Maintain passenger information including:

- Passenger Profile
- Contact Information
- Passport Details
- Loyalty Tier
- Nationality
- Gender

---

## 🎫 Booking Management

Manage flight bookings with:

- Passenger
- Flight
- Seat Number
- Travel Class
- Booking Status
- Check-in Status

---

## 🔔 Passenger Notifications

Automatically generate notification records for affected passengers.

Supported Notification Status:

- Pending
- Sent
- Read
- Failed

---

## 📋 Recovery Request Management

Automatically create passenger recovery requests.

Supported Recovery Types:

- Flight Rebooking
- Meal Voucher
- Hotel Accommodation
- Refund Request
- Lounge Access

Supported Request Status:

- Requested
- In Progress
- Completed
- Rejected

---

## 🛠 Ground Operations

Automatically assign operational tasks.

Supported Teams:

- Cleaning Team
- Fuel Team
- Maintenance Team
- Security Team
- Catering Team
- Baggage Team

Supported Task Types:

- Aircraft Cleaning
- Cabin Inspection
- Refuelling
- Security Check
- Catering
- Baggage Loading
- Baggage Unloading
- Maintenance Inspection

---

# ⚙ Workflow Automation

The application uses **ServiceNow Flow Designer** to automate disruption recovery.

## Flight Disruption Recovery Flow

### Trigger

```
Flight Disruption Created
(Status = Open)
```

### Automated Process

```
Flight Disruption
        │
        ▼
Update Flight Status
        │
        ▼
Lookup Booking Records
        │
        ▼
Create Passenger Notification
        │
        ▼
Create Recovery Request
        │
        ▼
Create Ground Operation Tasks
        │
        ▼
Operational Dashboard Updated
```

---

# 🗄 Database Design

The application consists of the following custom tables:

| Table | Purpose |
|--------|----------|
| Flight | Stores flight information |
| Passenger | Stores passenger details |
| Booking | Maps passengers to flights |
| Flight Disruption | Records operational disruptions |
| Passenger Notification | Tracks passenger communication |
| Recovery Request | Stores passenger recovery actions |
| Ground Task | Manages airport operational tasks |

---

# 📊 Reporting & Analytics

The application includes operational dashboards and reports for monitoring airline activities.

## Dashboard Widgets

- Flights by Status
- Flight Disruptions by Type
- Recovery Requests by Status
- Passenger Notifications by Status
- Ground Tasks by Team
- Flights by Airline
- Total Flights KPI

These visualizations provide operational insights for airline administrators and operations teams.

---

# 🏗 Application Architecture

```
Passengers
      │
      ▼
Bookings
      │
      ▼
Flights
      │
      ▼
Flight Disruptions
      │
      ▼
Flow Designer
      │
 ┌───────────────┬──────────────────┬─────────────────┐
 ▼               ▼                  ▼
Notifications   Recovery Requests   Ground Tasks
        │             │                 │
        └─────────────┴─────────────────┘
                      │
                      ▼
          Platform Analytics Dashboard
```

---

# 🛠 Technologies Used

## Platform

- ServiceNow PDI (Australia Release)

## Development

- ServiceNow Studio
- Flow Designer

## Database

- ServiceNow Custom Tables

## Analytics

- Platform Analytics
- Reports
- Dashboards

## Version Control

- GitLab
- GitHub

---

# 📂 Application Modules

```
AeroFlow AI

├── Flight Management
├── Passenger Management
├── Booking Management
├── Flight Disruptions
├── Passenger Notifications
├── Recovery Requests
├── Ground Tasks
├── Reports
├── Dashboard
└── Flow Designer
```

---

# 🔄 End-to-End Process

### Step 1

Create Flight

↓

### Step 2

Create Passenger

↓

### Step 3

Create Booking

↓

### Step 4

Create Flight Disruption

↓

### Step 5

System automatically updates Flight Status

↓

### Step 6

Affected passengers are identified

↓

### Step 7

Passenger Notifications are generated

↓

### Step 8

Recovery Requests are created

↓

### Step 9

Ground Tasks are assigned

↓

### Step 10

Dashboard reflects updated operational data

---

# 📈 Business Benefits

- Faster disruption response
- Automated operational workflows
- Improved passenger communication
- Reduced manual effort
- Better coordination across airport teams
- Real-time operational monitoring
- Centralized disruption management
- Improved operational efficiency

---

# 🔮 Future Enhancements

Potential enhancements include:

- Airline API integration
- Live Flight Status API
- Weather API integration
- Email & SMS notifications
- WhatsApp integration
- AI-powered disruption prediction
- AI-based passenger recovery recommendations
- Mobile application
- Predictive maintenance
- Integration with airport operational systems

---

# 📸 Screenshots

Add screenshots of:

- Dashboard
- Flight Management
- Passenger Management
- Booking Management
- Flight Disruption
- Recovery Request
- Passenger Notification
- Ground Tasks
- Flow Designer
- Reports

Example structure:

```
images/
├── dashboard.png
├── flights.png
├── passengers.png
├── bookings.png
├── disruptions.png
├── recovery_requests.png
├── notifications.png
├── ground_tasks.png
├── flow_designer.png
└── reports.png
```

---

# 👩‍💻 Developer

**Pankti Parmar**

B.Tech – Computer Science Engineering (Artificial Intelligence)

Parul University

---

# 📄 License

This project was developed as a personal learning and portfolio project to explore real-world enterprise application development using the ServiceNow platform.
