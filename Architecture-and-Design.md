# The Webapp Architecture
![image](https://github.com/mosa-salman/robotics-program-portal/assets/55544612/4f91682c-db2d-49b8-bd98-6dee0e61d5a2)
NOTE: the Strip service is under decision whether we can use it or use something else.
### Overview
This document provides a detailed overview of the diagram, which outlines the key components of the system and their relationships. The diagram is divided into several packages and three layers containing related components.

### Layers

* View Layer:
  * This layer contains the components related to the user interface, such as login, password reset, study material management, events management, user management, category management, and payment management.
  * Components in this layer:
    * Login
    * Password Reset
    * Forget Password
    * Study Material Container
    * Events Container
    * User Management
    * Category Management
    * Payment Management

* Repositories Layer and Firebase Services:
  * This layer contains the various repository services responsible for managing different types of data, such as user, study material, category, and event-related data.
  * This layer also provides services related to Firebase functionalities, including storage, authentication, payments, and email.
  * Components in this layer:
    * UserRepository
    * StudyMaterialRepository
    * CategoryRepository
    * EventRepository
    * StorageService
    * AuthService
    * PaymentServices
    * MailService

* Firebase Layer:
  * This layer includes the specific Firebase components, such as Firestore, Authentication, Storage Bucket, Stripe, and MailerSend.
  * Components in this layer:
    * Firestore
    * Authentication
    * Storage Bucket
    * Stripe
    * MailerSend

notes: 
 * The Repositories and Firebase Services Layer contains the application-specific services, while the Firebase Layer contains the specific Firebase components in the backend.

# Class Diagram Desgin
Notes some of these are not classes like React components,
![image](https://github.com/mosa-salman/robotics-program-portal/assets/55544612/a79ae68e-83a1-4745-87c0-526b4bef6d66)
this diagram could be read from the top to the bottom,
We tried to put the react component at the top,
and the middle providers for services,
At the bottom repositories and services classes.


# Database
### Database Collection
Notes roles are three owner, admin, student, and guest.
and the owner is different from the admin, the owner can take dangerous actions like deleting admins, adding admins, delete the logs.
![image](https://github.com/mosa-salman/robotics-program-portal/assets/55544612/e89f1fbd-2be2-491e-948e-e221dc4b4f42)