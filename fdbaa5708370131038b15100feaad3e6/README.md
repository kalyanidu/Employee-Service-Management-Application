# Employee Service Management Application

## Project Overview

The **Employee Service Management Application** is a centralized ServiceNow application designed to provide employees with a single place to request IT, HR, and Facilities services.

The application streamlines the request lifecycle by enabling employees to submit and track requests while allowing support teams to manage assignments, approvals, SLAs, and fulfillment through a structured workflow.

## Objectives

- Provide a single portal for employees to request services.
- Simplify and standardize service request management.
- Automate request assignment to the appropriate support teams.
- Implement manager approval workflows where required.
- Track request progress and fulfillment status.
- Monitor SLA performance.
- Improve visibility through reports and dashboards.

## Features

### 1. Employee Service Portal
- Centralized portal for submitting service requests.
- User-friendly request forms.
- Request status tracking.
- View submitted requests and their progress.

### 2. Employee Request Management
- Centralized table to manage employee requests.
- Unique request numbers.
- Track request details, requester, category, priority, status, and assigned team.
- Manage requests throughout their lifecycle.

### 3. IT Services
Employees can request:
- Laptop and hardware provisioning.
- Software installation.
- Application access.
- IT-related support.

### 4. HR Services
Employees can submit:
- Payroll queries.
- Employment verification letters.
- HR-related inquiries and requests.

### 5. Facilities Services
Employees can request:
- Desk moves and seating changes.
- Office maintenance.
- Workplace and facility-related support.

### 6. Manager Approval
- Approval workflow for requests requiring managerial authorization.
- Approval and rejection handling.
- Request progression based on approval outcome.

### 7. Automatic Assignment
- Automatically route requests to the appropriate support group.
- Assign requests based on service category.
- Support agent assignment and reassignment.

### 8. SLA Management
- Configure SLAs to track request fulfillment timelines.
- Monitor elapsed time and SLA status.
- Identify overdue requests.

### 9. Email Notifications
- Notifications for request submission.
- Approval and rejection updates.
- Assignment notifications.
- Status changes and request completion.

### 10. Reports and Dashboards
- Total requests submitted.
- Requests by category.
- Requests by status.
- Requests assigned to support teams.
- SLA compliance and breached requests.
- Team workload and fulfillment trends.

## Application Modules

| Module | Description |
|---|---|
| Employee Portal | Interface for submitting and tracking employee requests |
| Employee Requests | Central request management |
| IT Services | IT support and provisioning requests |
| HR Services | HR inquiries and employee services |
| Facilities Services | Workplace and facilities requests |
| Approvals | Manager approval processing |
| Assignment Management | Routing requests to support teams |
| SLA Management | Request fulfillment time monitoring |
| Notifications | Email communication and updates |
| Reports & Dashboards | Operational reporting and performance visibility |

## Request Lifecycle

1. Employee submits a service request through the portal.
2. Request record is created.
3. Approval is triggered if required.
4. Request is routed to the appropriate support group.
5. Support team reviews and works on the request.
6. SLA tracks fulfillment time.
7. Employee receives status notifications.
8. Support team fulfills and closes the request.

## Technology Stack

- **Platform:** ServiceNow
- **Application Scope:** Employee Service Management
- **Tables:** Custom application tables and platform reference tables
- **Automation:** Flow Designer
- **Client-side configuration:** Client Scripts and UI Policies (where required)
- **Server-side logic:** Business Rules (where required)
- **Access Control:** Roles and ACLs
- **Data Management:** Import Sets and Transform Maps
- **Reporting:** ServiceNow Reports and Dashboards
- **Notifications:** Email Notifications

## Development Areas

This project is being developed to practice and strengthen ServiceNow skills, including:

- Custom application development
- Table creation and relationships
- Form design and layout
- Reference fields and related lists
- Import Sets and Transform Maps
- Flow Designer and approvals
