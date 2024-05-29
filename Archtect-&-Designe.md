# The Webapp Architecture
![image](https://github.com/mosa-salman/robotics-program-portal/assets/55544612/4f91682c-db2d-49b8-bd98-6dee0e61d5a2)

### Overview
This document provides a detailed overview of the diagram, which outlines the key components of the system and their relationships. The diagram is divided into several packages, each containing related components. Dependencies between components are also documented to show how they interact.

### Layers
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

* Firebase Layer:
  * This layer includes the specific Firebase components, such as Firestore, Authentication, Storage Bucket, Stripe, and MailerSend.
  * Components in this layer:
    * Firestore
    * Authentication
    * Storage Bucket
    * Stripe
    * MailerSend

notes: 
 * The Repositories and Firebase Services Layer contains the application-specific services, while the Firebase Services Layer contains the specific Firebase components.

# Class Diagram Desgin
Notes some of these are not classes like React components
![image](https://github.com/mosa-salman/robotics-program-portal/assets/55544612/b6681558-e083-4db8-be84-f4d9d2943a65)

# Database
### Database Collection
Notes roles are three owner, admin, student, and guest.
and the owner is different from the admin, the owner can take dangerous actions like deleting admins, adding admins, delete the logs.
![image](https://github.com/mosa-salman/robotics-program-portal/assets/55544612/82a100be-4c98-463f-bc72-fb14564abf8b)
