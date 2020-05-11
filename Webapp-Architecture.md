# Webapp Architecture

## App Overview

- Overall Goals
  - Support viewing and editing admins, coordinators, mentors, students.
  - Support register accompaniments
  - Support digital signature
  - Support viewing users, users information and stats, stats of the knowledge areas.
  - Manage User claims, subscription, and edit user information using a sudo mode.
  - Manage the landing page, and it's information
  - Support for sending notifications.
  - Secure creation, updates and deletion of information, with forms, and validation.
 
- Key Requirements
  - Support Filtering, sorting, and paging of information
  - CRUDs
  - Fetch UTPL Rank API
  - Support login/logout

## App Features

<!--TODO: add features-->

## Domain Security

- User Firebase authentication
  - Microsoft with UTPL provider

## Domain Rules

- User must log in, and have the `isAdmin`, `isMentor`, `isCordinator`, `isStudent` claim, secure dashboard with guard
- All CRUDS operation use transactions
- Forms are validated before submitting

## Logging

- Log events using firebase analytics
- Log performance
- No logger for errors will be used 

## Services/Communication

- Use Firebase and UTPL Rank API for the backend
- Angular Services
  - Service for each feature
  - Sorting service
  - Filtering service
  - Notification Service
  - Mediator/EventBus if needed
  - Resolvers

## Data Models

- All data is defined in the **High Level Architecture Design**.
- Use **Models Library** a js library which includes interfaces for each entities.
- Create class if manipulating data. extend any firestore/function model? Keep in mind the bundle size...

## Feature Modules

- Core module with core functionality of the app.
- Shared module to share functionality between other modules
- Each big feature in the app will contain its feature module, with routing. and will be lazy loaded

## Shared Functionality

- Modal dialog
- Grid/list component
- Toast Growl
- Icons/svg component

## Sitemap

Define all the routes, and sub-routes the app will support, checkout the sitemap in the frontend assets.

## Accessibility

- No accessibility

## i18n

- No i18n

## Environments

- Develop
- Production

## CI/CD

- Github actions
  - Pull request
  - Merge to the master

## CDN/Hosting

- Firebase hosting

## Unit Testing

- Not included 

## End-to-end testing

- Not included

## APIs

- Firebase functions, checkout the functions architecture