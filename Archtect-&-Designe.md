## Layers of the web app
Note categories there are only for study materials
- There are two main layers:
  1. View, high view react component.
  2. Repositories communicate to Firestore and general services: Stripe for payment, firebase authentication, firebase mailing service, and Firebase storage. each one of these communicates with the Firebase backend.
  3. Firebase backend services.

![image](https://github.com/mosa-salman/robotics-program-portal/assets/55544612/c6c72e6e-8c62-461f-9cb4-522ef6209d69)

## Class Diagram
Notes some of these are not classes like React components
![image](https://github.com/mosa-salman/robotics-program-portal/assets/55544612/b6681558-e083-4db8-be84-f4d9d2943a65)

## Database
### Database Collection
Notes roles are three owner, admin, student, and guest.
and the owner is different from the admin, the owner can take dangerous actions like deleting admins, adding admins, delete the logs.
![image](https://github.com/mosa-salman/robotics-program-portal/assets/55544612/82a100be-4c98-463f-bc72-fb14564abf8b)
