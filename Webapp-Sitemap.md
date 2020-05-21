**Description**

Describe each route in the application, and its main function.

**Routes**

```yaml
#=================================
# landing feature
#=================================

- name: Landing Home
  route: /
  description: Home page for the mentorship project

- name: Article
  route: /articulo/:articleId
  description: Show an article

#=================================
# dashboard feature
#=================================

- route: /panel-control
  redirect: /panel-control/:periodId 

- name: Dashboard Landing
  route: /panel-control/:periodId
  description: Landing page where users go when they enter the dashboard

#=================================
# Sign in feature
#=================================

- name: Sign in
  route: /panel-control/ingresar
  description: Page were users are redirected when they hasn't sign in, and them redirected to the correct page

#=================================
# Upload feature
#=================================

- name: Upload Mentors Information
  route: /panel-control/:periodId/subir-informacion/mentores
  description: Upload mentors information from a csv

- name: Upload Coordinators Information
  route: /panel-control/:periodId/subir-informacion/coordinadores
  description: Upload information of the coordinators from a csv

- name: Upload Students Information
  route: /panel-control/:periodId/subir-informacion/estudiantes
  description: Upload information of the students from a csv

- name: Upload academic degrees
  route: /panel-control/:periodId/subir-informacion/carreras
  description: Upload academic degrees information from a csv

#=================================
# Mentors feature
#=================================

- name: List Mentors
  route: /panel-control/:periodId/mentores
  description: View all mentors registered in the platform of an specific period

- name: View Mentor
  route: /panel-control/:periodId/mentores/:mentorId
  description: View the information of a mentor, stats, and assigned students

- name: View Mentor History
  route: /panel-control/:periodId/mentores/:mentorId/acompañamientos
  description: View the history of the mentor, accompaniments registered

- name: Update Mentor
  route: /panel-control/:periodId/mentores/:mentorId/actualizar
  description: Update mentor information, transfer coordinator, disable mentor, and delete mentor.

#=================================
# Students feature
#=================================

- name: List Students
  route: /panel-control/:periodId/estudiantes
  description: List all students registered in a specific academic period.

- name: View Student
  route: /panel-control/:periodId/estudiantes/:studentId
  description: View the information of a student, and mentor

- name: View student history
  route: /panel-control/:periodId/estudiantes/:studentId/acompañamientos
  description: View student accompaniment history

- name: Update student
  route: /panel-control/:periodId/estudiantes/:studentId/actualizar
  description: Update mentor information, transfer coordinator, disable mentor, and delete mentor

#=================================
# Accompaniments feature
#=================================

- name: List Accompaniments
  route: /panel-control/:periodId/acompañamientos
  description: List latest accompaniments registered in the platform

- name: View accompaniment
  route: /panel-control/:periodId/acompañamientos/:accompanimetId
  description: List accompaniments registered in the platform of an academic period

- name: Update accompaniment
  route: /panel-control/:periodId/acompañamientos/:accompanimetId/actualizar
  description: Update accompaniment information, or delete accompaniment

#=================================
# Accompaniments feature
#=================================

- name:
  route:
  description:

- name:
  route:
  description:

- name:
  route:
  description:

- name:
  route:
  description:

- name:
  route:
  description:
```


