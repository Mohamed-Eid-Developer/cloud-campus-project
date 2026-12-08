# 🎓 Cloud-Based University Helpdesk

---

<p align="center">
  A Cloud-Based Service Request Management Concept for Universities
</p>

---

## 📌 Project Overview

The Cloud-Based University Helpdesk is a proposed cloud-based service designed to improve communication between university students and administrative or technical departments.

The idea provides a centralized platform where students can submit service requests, while university staff can receive, organize, manage, and track these requests efficiently.

By using cloud technology, the proposed solution aims to make university support services more accessible, organized, and transparent.

## 🚨 Problem Statement

University students frequently encounter difficulties when requesting administrative or technical assistance.

Traditional communication methods, such as visiting departments in person, sending emails, or relying on informal communication channels, can lead to:

- Delays in processing student requests.
- Lost or forgotten requests.
- Difficulty following up on request progress.
- Poor communication between students and university departments.
- Lack of transparency regarding request status.

These challenges create an inefficient support experience for both students and university staff.

## 💡 Proposed Solution

We propose a Cloud-Based University Helpdesk that provides a centralized environment for submitting and managing university service requests.

The proposed service will allow students to:

- Submit administrative and technical support requests online.
- Provide request details and select the appropriate category.
- Store submitted requests in a centralized cloud-based environment.
- Track request progress and receive status updates.
- Communicate more effectively with university departments.

University staff will be able to review incoming requests, update their statuses, and manage the requests assigned to their departments.

## 🔄 System Workflow

The following diagram illustrates the proposed workflow of the university helpdesk service:

```mermaid
flowchart LR

    subgraph USERS["University Users"]
        direction TB

        S["🎓 Students"]
        T["👨‍🏫 Teaching Staff"]
        A["🏢 Administration"]

        S1["Submit Requests"]
        S2["Track Request Status"]

        T1["Submit Technical Requests"]
        T2["Request Academic Services"]

        A1["Manage Administrative Requests"]
        A2["Manage University Services"]

        S --> S1
        S --> S2

        T --> T1
        T --> T2

        A --> A1
        A --> A2
    end

    subgraph CLOUD["Cloud-Based University Helpdesk"]
        direction TB

        P["Helpdesk Platform"]
        C["Request Categorization"]
        V{"Request Type?"}

        P --> C
        C --> V
    end

    subgraph STORAGE["Cloud Infrastructure"]
        direction TB

        DB[("Cloud Database")]
        KB["Knowledge Base"]
        AUTH["User Access Management"]
    end

    subgraph SUPPORT["Support Departments"]
        direction TB

        IT["IT Support Team"]
        ADMIN["Administrative Support Team"]

        TICKET["Ticket Management"]
        PROBLEM["Problem Resolution"]
        STATUS["Update Request Status"]
    end

    S1 --> P
    T1 --> P
    T2 --> P
    A1 --> P
    A2 --> P

    V -->|Technical| IT
    V -->|Administrative| ADMIN

    P <--> DB
    P <--> AUTH

    IT <--> KB
    ADMIN <--> KB

    IT --> TICKET
    ADMIN --> TICKET

    TICKET --> PROBLEM
    PROBLEM --> STATUS

    STATUS --> DB
    DB --> NOTIFY["Student / Staff Notifications"]

    NOTIFY --> S2
    NOTIFY --> T
    NOTIFY --> A
```

Workflow Explanation

1. Student Access: The student accesses the proposed helpdesk service.
2. Request Submission: The student submits a new administrative or technical request.
3. Request Categorization: The request is classified according to its type.
4. Cloud Storage: Request information is stored in a centralized cloud-based environment.
5. Staff Review: University staff review incoming requests.
6. Request Processing: Valid requests are processed, while incomplete requests may require additional information.
7. Status Updates: Staff update the request status as it progresses.
8. Student Notification: The student receives an update and can track the request until completion.

## 👥 Target Users

- University Students: Submit service requests and track their progress.
- Administrative Staff: Handle administrative requests and provide student support.
- IT Support Teams: Review and resolve technical issues.
- University Departments: Manage requests related to their respective services.

## ⭐ Key Benefits

- Centralized Management: Keeps student requests organized in one shared environment.
- Improved Communication: Creates a clearer communication channel between students and university departments.
- Better Tracking: Allows students to follow the progress of their requests.
- Time Efficiency: Reduces dependence on traditional manual communication methods.
- Accessibility: Makes support services accessible through an online service.

## ☁️ Role of Cloud Computing

Cloud computing is the foundation of the proposed service.

It can provide:
- Centralized storage for service request information.
- Access to the service from different locations.
- Shared access for authorized university staff.
- Scalability to support increasing numbers of students and requests.

Note: This repository describes a proposed cloud-based service. It is a GitHub collaboration practice project and does not include actual application development or cloud deployment.

## 👨‍💻 Team Contributions

Team Member| Contribution
Student 1| Project problem statement and proposed solution
Student 2| Target users and key benefits

## 🎯 Project Objectives

- Demonstrate a practical university-related use case for cloud computing.
- Understand how cloud services can improve information accessibility and collaboration.
- Practise GitHub repository management and teamwork.
- Apply GitHub Issues, Branches, Commits, and Pull Requests.

## 🛠️ Tools & Technologies

- GitHub: Repository management and team collaboration.
- Markdown: Project documentation.
- Mermaid: System workflow visualization.
- Cloud Computing: Proposed technology context.

---

Academic Mini Project – Advanced Information Systems | Cloud Computing Module
