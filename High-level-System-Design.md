# SGMentores (Mentorship project) 

**High Level System Design**

## Content index

- [Change Log](#change-log)
- [Definitions and Acronyms](#definitions-and-acronyms)
- [Abstract](#abstract)
   - [Problem](#problem)
   - [Vision](#vision)
- [Goal/Objectives](#goal\/objectives)
   - [Stakeholders](#stakeholders)
- [Assumptions](#assumptions)
- [Limitations & Unknowns](#limitations-&-unknowns)
- [Supported use-cases](#supported-use-cases)
- [Out of scope](#out-of-scope)
- [Proposal](#proposal)
   - [Architecture](#architecture)
   - [External components](#external-components)
   - [Data Structures](#data-structures)
- [Costs](#costs)

## Change Log

**Since version 1**
- Added support for data analysis.
- Added functions for degrees coordinators.

## Definitions and Acronyms

- **Mentorship Project**: Proyecto Mentores
- **SGM**: Sistema de Gestión de Mentores
- **UTPL**: Universidad Técnica Particular de Loja
- **Truly**: A value that is true
- **managers**: Mentorship project managers
- **Mentor**: Mentor Student, Peer Mentor
- **SendGrid**: Service to send emails
- **Webapp**: Wep page that works as an application
- **API**: Application Programing Interface

## Abstract

The UTPL Mentorship Project is about accompanying students in their early years at the university. The Peer Mentor's activities include following up with the students on meetings, helping them with questions and any kind of problems. Currently, currently the follow-up is done manually, a form that is signed by the mentor student and the new student.

### Problem
The problem of filling out the follow-up forms using a manual process affects student mentors, and managers of the mentorship project. The impact associated is the waste of paper and time for the mentores to write on the forms, and form the managers that have to validate the information provided is valid and truly. A valid solution is a software that allows for the same follow-up process to be registered digitally, and keep the information consistent.  

### Vision

For mentorship project who register the follow-ups the SGM is a web application that helps mentors to register and manage their assigned student digitally, while providing the managers of the project with valid information, unlike the traditional form product helps coordinators, mentors, students is a digital extension of the mentorship project, interactive and will keep the information consistent and Truly.

## Goal/Objectives

 ### Goal

Create a digital platform for the mentorship project

### Objectives

1. Mentors will be able to use the platform through a web browser
1. Provide realtime information
1. Generate documents with the respective format proposed by UTPL


### Stakeholders 

- **Project owner**: Paola Salome Andrade Abarca, 
- **Users**: 
    - **Admins**: Managers of the Mentorship Project
    - **Coordinators**: Degrees coordinators who can help mentor students solve specific problems, and see information about their mentors and students.  
    - **Mentors**: Student who registers accompanies, check assigned students, and complete the final form.  
    - **Students**: Who qualify the accompaniment and give feedback for improvements.

## Assumptions

- Users will use their UTPL email account
- Al the information will be available through the platform

## Limitations & Unknowns

- Mentor will make the accompaniments outside the platform

## Supported use-cases

- Support Upload information of mentors, users and degree coordinators.
- Support update information of the Administrators, coordinators, mentors and students.
- Register accompaniment
- Validate accompaniment
- Generate mentors report
- View history of accompaniments
- Upload academic information of the students
- Support data analysis and statistics
- Support notifications to users

## Out of scope

- Information of previous academic periods will not be uploaded to the platform

## Proposal

**Note**: This is a high level design, is not meant to hold specifics of implementation of the presented components on this system. Check each application architecture.

### Architecture

- **Webapp**: A web page that will provide a landing with information relevant about the project. And will be used as a dashboard were users will interact with the platform, depending on the user role, each user will have access to limited functions inside the platform. Checkout the **Webapp Architecture** for more information.
<!-- TODO: Add link to architecture -->

- **API**: An API composed of serverless functions, that will be triggered in certain operations to keep consistency of the information, or secure communication with external services. Checkout the **API Architecture** for more information.
<!-- TODO: Add link to architecture -->

### External components

- **SendGrid**: Service to send emails on specific actions, using templates

### Data Structures

Check out each entity of the platform in their own file.

<!-- TODO: add models, and entities -->

## Costs

No cost have been calculated yes, spectate to se a billing for the next revision.
<!-- TODO: add billing -->