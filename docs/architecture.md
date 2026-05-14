# 🏗️ Recruitment Management System Architecture

## 📌 Project Overview

The Recruitment Management System is built on Salesforce to manage the end-to-end hiring process. It enables recruiters to track candidates, manage job applications, automate status updates, and generate insights using reports and dashboards.

The system is designed using a **declarative-first approach**, leveraging Salesforce Flows instead of Apex wherever possible.

## 🗂️ Data Model

### Objects Used:

- Candidate__c  
  Stores candidate details like Name, Email, Phone

- Job__c  
  Contains job openings and requirements

- Application__c  
  Links Candidate and Job, tracks application status

- Interview__c 
  Stores interview schedule and feedback

### Relationships
- Candidate → Application (1:M)
  One candidate can have multiple applications.
- Job → Application (1:M)

## ⚙️ Business Logic

### 1️⃣ Prevent Duplicate Applications
- **Type:** Record-Triggered Flow (Before Save)
- **Object:** Application__c  
- **Logic:**
  - Checks if a candidate already applied
  - Prevents duplicate entries
- **Purpose:** Ensures data integrity

### 2️⃣ Application Status Email Notification
- **Type:** Record-Triggered Flow (After Save)
- **Trigger:** When Status changes  
- **Logic:**
  - Sends email to candidate
  - Notifies about application progress

### 3️⃣ Interview Scheduling Logic
- **Type:** Record-Triggered Flow
- **Trigger:** Status = "Interview Scheduled"
- **Logic:**
  - Captures Interview Date
  - Sends notification (if configured)

### 4️⃣ Status Path Guidance (UI Enhancement)
- Provides visual guidance for:
  - Shortlisted
  - Rejected
  - Hired
- Helps recruiters follow structured process

## 🔐 Security
- Profiles: Admin, Recruiter
- Role hierarchy implemented
- Field-level security applied

## 📊 Reports

### Reports Created:
- Applications by Status
- Recruiter Performance (Grouped by Owner & Status)
- Interview Scheduled Records (using Application__c)

### Dashboard Components:
- 📈 Hiring Funnel (Funnel Chart)
- 📊 Recruiter Performance (Stacked Bar)
- 🔢 Open Positions / Applications (Metric)
- 🍩 Status Distribution (Donut Chart)

## 🚀 Features

- End-to-end recruitment tracking
- Duplicate application prevention
- Automated email notifications using Flow
- Interview scheduling support (within Application object)
- Real-time dashboards for HR insights

## ⚠️ Design Decisions

- Chose **single-object design (Application__c)** instead of multiple objects (Interview, Offer)
  - Simplifies data model
  - Faster implementation using declarative tools

- Used **Flows instead of Apex**
  - Reduces code complexity
  - Aligns with Salesforce best practices

## 🔮 Future Enhancements

- Resume upload & parsing
- Integration with job portals (LinkedIn, Naukri)
- Automated candidate scoring system
- Email templates with dynamic content
- AI-based resume screening
- External job portal integration

## 🧠 Architecture Summary

- **Frontend:** Salesforce Lightning UI  
- **Backend:** Salesforce Objects (Application__c)  
- **Automation:** Record-Triggered Flows  
- **Reporting Layer:** Reports & Dashboards  
- **Security Layer:** Profiles, Roles, Field-Level Security  