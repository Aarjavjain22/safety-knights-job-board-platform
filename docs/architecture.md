# Architecture Overview

The Safety Knights job board feature was developed across three connected parts of the platform.

## 1. Frontend Application

The frontend application handles the public-facing user experience. This includes the site pages where users can view available jobs and open job detail pages.

Main responsibilities:

- Display job listings
- Display job detail information
- Connect user-facing screens with backend APIs
- Provide a clean public experience for job-related workflows

## 2. Admin Console

The admin console supports internal job management workflows. Authorized users can manage job postings through the admin side of the platform.

Main responsibilities:

- Create job postings
- View and manage existing postings
- Update job-related information
- Support admin-side platform operations

## 3. Backend API

The backend connects the frontend and admin console with the database. It supports job-related data flow and application-related workflows.

Main responsibilities:

- Expose APIs for job data
- Support job creation and retrieval
- Connect platform features with MongoDB
- Maintain backend structure for full-stack integration

## High-Level Flow

Admin Console → Backend API → MongoDB  
Frontend App → Backend API → MongoDB  
User → Public Job Board → Job Details / Application Flow

## Why this structure was useful

The project was split into separate frontend, backend, and admin console repositories. This made it easier for the team to work on different parts of the platform while still integrating the final job board feature into one complete workflow.
