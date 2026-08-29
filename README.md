# Music Resource Management Platform

A full-stack music resource management system built with **Vue 3, Spring Boot, MyBatis, and MySQL**, supporting music upload, categorization, playback, search, content moderation, account management, and role-based access control.

## Overview

Main features include:

- Music upload and management
- Categorization and tagging
- Music playback
- Search and filtering
- User account management
- Content moderation
- Role-Based Access Control (RBAC)
- JWT-based authentication
- RESTful frontend-backend communication

The system uses a separated frontend/backend architecture, with Vue 3 on the frontend and Spring Boot + MyBatis + MySQL on the backend.

## RBAC Access Control

My main contribution to the project was the design and implementation of the **Role-Based Access Control (RBAC)** module.

The system defines three permission levels:

- **Regular User** – manages personal music resources and playback
- **Administrator** – manages users and reviews music content
- **Super Administrator** – manages administrator accounts and system-level permissions

The RBAC module includes frontend visibility control, backend permission verification, and database-level protection.

A protected `is_fixed` field and database triggers are used to prevent the built-in Super Administrator account from being modified or deleted.

## Tech Stack

- Vue 3
- Spring Boot
- MyBatis
- MySQL
- RESTful API
- JWT
- Java
- JavaScript
- RBAC
- Scrum

## Project Structure

```text
music-resource-management-platform/
│
├── code/
├── report/
├── presentation/
└── README.md
```

## Presentation Video

A presentation and system demonstration video will be added here:

**[Watch Presentation Video](VIDEO_LINK_HERE)**(Waiting for upload)

## My Contributions

- Designed the RBAC permission model
- Implemented frontend and backend permission control
- Designed role-related database fields
- Added protection for the immutable Super Administrator account
- Defined PBIs, user stories, and acceptance criteria
- Collaborated on authentication, user management, and music-resource integration

## Team Project

This project was developed as a CPT202 Software Engineering group project using the Scrum development framework.
