# ✈️ AeroFlow AI

### Intelligent Flight Disruption Recovery & Passenger Operations Management System

> An end-to-end ServiceNow application that automates airline disruption recovery by intelligently managing flight delays, passenger communication, recovery requests, ground operations, and real-time operational analytics through workflow automation.

![ServiceNow](https://img.shields.io/badge/Platform-ServiceNow-blue)
![Flow Designer](https://img.shields.io/badge/Automation-Flow%20Designer-green)
![Platform Analytics](https://img.shields.io/badge/Analytics-Platform%20Analytics-orange)
![GitHub](https://img.shields.io/badge/Version%20Control-GitHub-black)
![GitLab](https://img.shields.io/badge/Repository-GitLab-red)

---

# 🎥 Project Demonstration

🎬 **Watch the complete project demo here**

**Demo Video:** *(Add your YouTube / Google Drive / LinkedIn video link here)*

The demonstration covers:

- Flight Management
- Passenger & Booking Management
- Flight Disruption Creation
- Automated Workflow Execution
- Passenger Notification Generation
- Recovery Request Creation
- Ground Task Assignment
- Platform Analytics Dashboard

---

# 📖 Overview

AeroFlow AI is a production-inspired ServiceNow application designed to streamline airline disruption management through intelligent workflow automation.

Whenever a flight is delayed or disrupted due to weather, technical failures, crew shortages, or operational issues, airlines must coordinate multiple teams to manage passenger communication, recovery services, and airport operations. Performing these tasks manually often results in delayed responses, inconsistent processes, and increased operational overhead.

AeroFlow AI automates this entire recovery lifecycle by leveraging ServiceNow's low-code platform. The application updates flight information, identifies affected passengers, creates recovery requests, generates passenger notifications, assigns operational ground tasks, and provides real-time dashboards for monitoring recovery activities.

This project demonstrates how ServiceNow can be used to build enterprise-grade workflow applications using custom tables, Flow Designer, reports, dashboards, and workflow automation.

---

# ⭐ Project Highlights

- End-to-End ServiceNow Application
- Enterprise-Style Airline Operations Management
- Automated Flight Disruption Recovery Workflow
- Custom Data Model with Multiple Related Tables
- Flow Designer Automation
- Platform Analytics Dashboard
- GitLab & GitHub Source Control Integration
- Production-Inspired Business Process Design

---

# 🎯 Business Problem

Flight disruptions require multiple airline departments to coordinate simultaneously.

Typical manual processes involve:

- Updating flight information
- Identifying affected passengers
- Managing passenger recovery
- Coordinating airport ground operations
- Monitoring recovery progress

These manual processes often result in:

- Delayed passenger communication
- Slow recovery request processing
- Operational inefficiencies
- Increased manual effort
- Limited visibility into recovery activities
- Reduced passenger satisfaction

---

# 💡 Solution

AeroFlow AI automates the disruption recovery lifecycle.

When a new flight disruption is reported, the application automatically:

- Updates the affected flight status
- Identifies impacted passengers
- Creates passenger notification records
- Generates recovery requests
- Assigns airport ground operation tasks
- Updates operational dashboards in real time

This significantly reduces manual effort while improving operational efficiency and passenger experience.

---

# ✨ Features

## ✈ Flight Management

Manage airline flight operations including flight schedules, airline details, airports, terminals, gates, aircraft information, delays, and flight status.

---

## ⚠ Flight Disruption Management

Capture and manage operational disruptions such as:

- Weather Delays
- Technical Issues
- Crew Availability
- Security Incidents
- Medical Emergencies

---

## 👤 Passenger Management

Maintain passenger profiles including contact information, passport details, nationality, loyalty tier, and travel information.

---

## 🎫 Booking Management

Manage passenger bookings, travel class, seat allocation, booking status, and flight mapping.

---

## 🔔 Passenger Notification Management

Automatically generate passenger notification records whenever a flight disruption affects booked passengers.

---

## 📋 Recovery Request Management

Automatically create passenger recovery requests for services including:

- Flight Rebooking
- Hotel Accommodation
- Meal Voucher
- Refund Request
- Lounge Access

---

## 🛠 Ground Operations Management

Automatically assign operational tasks to airport teams including:

- Aircraft Cleaning
- Cabin Inspection
- Catering
- Refuelling
- Security Checks
- Baggage Operations
- Maintenance Inspection

---

# ⚙ Workflow Automation

The core business process is implemented using **ServiceNow Flow Designer**.

### Trigger

```
Flight Disruption Created
(Status = Open)
```

### Automated Workflow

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
Identify Affected Passengers
        │
        ▼
Create Passenger Notifications
        │
        ▼
Generate Recovery Requests
        │
        ▼
Assign Ground Operation Tasks
        │
        ▼
Update Operational Dashboard
```

---

# 🗄 Database Design

The application consists of multiple related custom tables.

| Table | Description |
|--------|-------------|
| Flight | Stores airline flight information |
| Passenger | Stores passenger profiles |
| Booking | Maps passengers with flights |
| Flight Disruption | Stores disruption records |
| Passenger Notification | Tracks passenger communication |
| Recovery Request | Stores recovery actions |
| Ground Task | Stores operational tasks |

---

# 📊 Reports & Platform Analytics

The application includes multiple reports and an operational dashboard for monitoring airline activities.

Dashboard includes:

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

| Category | Technology |
|----------|------------|
| Platform | ServiceNow Platform (Australia Release) |
| Development | ServiceNow Studio |
| Workflow Automation | Flow Designer |
| Database | Custom Tables |
| Reporting | Reports |
| Analytics | Platform Analytics Dashboard |
| Version Control | GitLab |
| Repository | GitHub |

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
├── Platform Analytics Dashboard
└── Flow Designer
```

---

# 🔄 End-to-End Business Flow

```
Create Flight
      │
      ▼
Create Passenger
      │
      ▼
Create Booking
      │
      ▼
Report Flight Disruption
      │
      ▼
Flight Status Updated
      │
      ▼
Affected Passengers Identified
      │
      ▼
Passenger Notifications Generated
      │
      ▼
Recovery Requests Created
      │
      ▼
Ground Tasks Assigned
      │
      ▼
Dashboard Updated
```

---

# 💼 Skills Demonstrated

- Enterprise Application Development
- Business Process Automation
- Workflow Design
- ServiceNow Studio
- Flow Designer
- Custom Table Design
- Data Modeling
- Platform Analytics
- Report Development
- Dashboard Design
- Source Control Integration
- GitLab & GitHub Collaboration

---

# 📈 Business Benefits

- Faster disruption response
- Automated passenger recovery
- Improved operational efficiency
- Reduced manual effort
- Better coordination across airport teams
- Centralized airline operations
- Real-time operational visibility
- Enhanced passenger experience

---

# 🔮 Future Enhancements

- Live Flight Status API Integration
- Weather API Integration
- Email & SMS Notifications
- WhatsApp Integration
- AI-based Disruption Prediction
- AI-powered Recovery Recommendations
- Passenger Self-Service Portal
- Mobile Application
- Predictive Maintenance
- Airport Operations Integration

---

# 📁 Repository Structure

```
AeroFlow-AI/
│
├── README.md
├── demo/
│   └── AeroFlowAI_Demo.mp4
└── ServiceNow_Source/
```

---

# 👩‍💻 Developer

**Pankti Parmar**

B.Tech – Computer Science Engineering (Artificial Intelligence)

Parul University

---

# 📄 License

This project was developed as a personal portfolio project to explore enterprise application development and workflow automation using the ServiceNow platform.
