## Administrator Account Management
|Name| Login|
|-|-|
|Brief Description| Access a secure login page requiring username and password authentication to gain access to the admin panel for managing website content and functionality.|
|Actors| Administrator|
|Preconditions| None|
|Basic Flow|<ol><li>Administrator navigates to the admin panel login page.</li><li>Administrator enters their username and password.</li><li>System validates the credentials.</li><li> The administrator is granted access to the admin panel.</li></ol>|
|Alternate Flows| If the administrator forgets their password, they can request a password reset link via email.|
|Exception Flows|<ul><li>If the provided credentials are incorrect, an error message is displayed, and access is denied.</li><li>After multiple failed login attempts, the account may be temporarily locked for security purposes.</li></ul>|
|Post Conditions| Successful authentication grants access to the admin panel.|

|Name| Change Email|
|-|-|
|Brief Description| Request to change the email associated with their account.|
|Actors| Administrator|
|Preconditions| Authenticated administrator|
|Basic Flow|<ol><li>Administrator navigates to the settings/profile section of their account.</li><li>Administrator selects the option to change their email address.</li><li>Administrator enters the new email address.</li><li>Administrator re-enter their current password for security purposes.</li><li>Administrator submits the change request.</li><li>System verifies the new email address for validity and uniqueness.</li><li>confirmation email is sent to the new email address containing a verification link.</li><li>Administrator clicks on the verification link to confirm the change.</li><li>The system updates the user's email address in the database.</li></ol>|
|Alternate Flows|<ul><li>If the Administrator entered an invalid or already used email address, an error message is displayed, and the Administrator is prompted to enter a different email address.</li><li>If the Administrator fails to click the verification link within a specified time frame the change request will be canceled.</li></ul>|
|Exception Flows|<ul><li>If the email is not applicable then the change request is not processed</li><li>If there are technical issues with sending the confirmation email, the Administrator prompts you to try again later or contact customer support for assistance.</li><li>If the Administrator's current password is entered incorrectly, an error message is displayed, and the change request is not processed</li></ul>|
|Post Conditions|<ul><li>The user's email address is updated in the system.</li><li>An email confirmation was sent to the new email address for verification.</li></ul>|

|Name|  Reset Password|
|-|-|
|Brief Description| This use case describes the process of initiating a password reset request by an Administrator. Upon providing a registered email address associated with the admin account, the system sends an email containing instructions and a unique link to reset the password securely.|
|Actors| Administrator|
|Preconditions| None|
|Basic Flow|<ol><li>The Administrator navigates to the "Reset Password" section.</li><li>The Administrator provides the registered email address associated with their admin account.</li><li>The system verifies the provided email address.</li><li>If the email address is valid and associated with an existing admin account, the system generates a unique password reset link.</li><li>The system sends an email to the provided email address containing instructions on how to reset the password along with the unique reset link.</li><li>The Administrator receives the email and follows the instructions.</li><li>The Administrator clicks on the provided unique link to reset the password.</li><li>The system securely prompts the Administrator to create a new password.</li><li>The Administrator enters a new password and confirms it.</li><li>The system updates the password associated with the Administrator's admin account.</li><li>The system confirms successful password reset to the Administrator.</li></ol>|
|Alternate Flows| None|
|Exception Flows| </li><li><b>Email Sending Failure:</b> If the system fails to send the email containing the password reset instructions and link, the system logs the error and notifies the Administrator to try again later.</li><li><b>Password Reset Link Expired:</b> If the Administrator attempts to use the password reset link after it has expired, the system displays an error message and prompts the Administrator to initiate a new password reset request.</li></ul>|
|Post Conditions| The Administrator successfully resets their password and can log in to the system using the new password.|

## Campaign Registration Use Cases Related
|Name| Create Registration Form|
|-|-|
|Brief Description| This use case outlines the process by which a creates a registration form for a program.|
|Actors| Administrator|
|Preconditions| Authenticated Administrator|
|Basic Flow|<ol><li>Administrator logs into the registration management system.</li><li>The system presents options for form creation or management.</li><li>Administrator selects to create a new registration form.</li><li>Administrator defines the fields to be included in the registration form, such as:</li><li>Personal information (ID, name, contact details).<br>a.	Demographic information (age, gender).<br>b.	Specific program-related questions (e.g., dietary restrictions, emergency contact).<br>c.	Waivers or agreements (e.g., terms and conditions, liability waivers).</li><li>Administrator previews the registration form to ensure accuracy and completeness.</li><li>Administrator saves the registration form.</li><li>The system generates a unique link for the registration form.</li><li>Administrator distributes the registration form link it among the students.</li></ol>|
|Alternate Flows|<ul><li><b>Template Selection:</b> Instead of creating a form from scratch, the administrator may choose from pre-defined templates for common registration scenarios (e.g., conference registration, workshop sign-up).</li><li><b>Multi-Step Form:</b> For complex registration processes, the form creation tool may support multi-step or wizard-style forms to guide users through the registration process in stages.</li></ul>|
|Exception Flows|<ul><li><b>Error in Form Creation:</b> If there is an error with the system during the form creation process, such as technical issues or validation errors, the administrator receives an error message and is advised to correct the issue before saving.</li><li><b>Incomplete Form:</b> If mandatory fields or essential settings are missing from the form configuration, the system prompts the administrator to complete all required elements before saving.</li></ul>|
|Post Conditions| The registration form is successfully created and stored in the system. Data collected through the registration form is captured and stored in the system database for further processing.|

|Name| Register for Campaign|
|-|-|
|Brief Description| This use case outlines the process by which a user registers to participate in a campaign or event hosted by an organization or group.|
|Actors| Student|
|Preconditions| None|
|Basic Flow|<ol><li>Student navigates to the campaign registration page.</li><li>User fills out the registration form, providing required information such as name, contact details, and any other necessary details specified by the organizer.</li><li>User submits the registration form.</li><li>The system validates the submitted information.</li><li>User receives a confirmation message indicating successful registration.</li><li>User may receive a confirmation email with further details regarding the campaign.</li></ol>|
|Alternate Flows| None|
|Exception Flows|<ul><li><b>System Error:</b> If there is an error with the system during registration, such as server issues or database errors, the user receives an error message and is advised to try again later.</li><li><b>Duplicate Registration:</b> If the user attempts to register multiple times with the same information, the system detects duplicate entries and prompts the user to confirm if they want to proceed with the registration or if they already registered.</li></ul>|
|Post Conditions| The User's registration information is stored securely in the system database. The student receives notification of the new registration.|

|Name| Approve Student Registration|
|-|-|
|Brief Description| This use case outlines the process by which an administrator or authorized personnel approves student registrations for a program.|
|Actors| Administrator|
|Preconditions| </li><li>Authenticated Administrator</li><li>New student registrations are stored in a pending state awaiting approval.</li></ul>|
|Basic Flow|<ol><li>Administrator logs into the registration approval system.</li><li>The system presents a list of pending student registrations.</li><li>The administrator reviews the details of each registration, including student information and any accompanying documents or forms.</li><li>Administrator selects a registration to approve.</li><li>Administrator approves the selected registration.</li><li>The system updates the registration status to "Approved."</li><li>If necessary, the administrator may notify the student of their approved registration via email or other means.</li></ol>|
|Alternate Flows|<ul><li><b>Reject Registration:</b> Instead of approving a registration, the administrator may choose to reject it, providing a reason for rejection as optional.</li><li><b>Batch Approval:</b> If there are many registrations to process, the administrator may have the option to approve multiple registrations simultaneously.</li></ul>|
|Exception Flows|<ul><li><b>Incomplete Information:</b> If a registration contains incomplete or insufficient information, the administrator may request additional details from the student or reject the registration until the required information is provided.</li><li><b>System Error:</b> If there is an error with the system during the approval process, such as server issues or database errors, the administrator receives an error message and is advised to try again later.</li></ul>|
|Post Conditions| Approved student registrations are marked as such in the system and are eligible to participate in the program.|

|Name|  Pay for campaign Registration|
|-|-|
|Brief Description| This use case describes the process where the User, after filling out the registration form for a campaign event, proceeds to the payment section to securely make a payment of 1000 shekels to confirm their participation. Payment methods may include credit/debit cards, bank transfers, or other online payment options.|
|Actors| Student|
|Preconditions| Student is registered for the campaign.|
|Basic Flow|<ol><li>After completing the registration form, the user proceeds to the payment section.</li><li>The system presents available payment methods, including credit/debit cards, bank transfers, or other online payment options.</li><li>The user selects their preferred payment method.</li><li>The system securely processes the payment of 1000 shekels.</li><li>Upon successful payment processing, the system confirms the user's participation in the campaign event.</li><li>The system provides payment confirmation to the parents. </li></ol>|
|Alternate Flows| Fill in a form for the bank transfer manual.|
|Exception Flows| If the system detects an issue during payment processing, it immediately halts the transaction and notifies the Users about the issue. The system may provide instructions on how to contact support for further assistance and ensure the safety of their financial information.|
|Post Conditions| The user has successfully made the payment of 1000 shekels to confirm their participation in the campaign event.|

|Name|  Approve Students Payment|
|-|-|
|Brief Description| This use case describes the process where the administrator directly grants payment exemptions to students for a program. The administrator evaluates students' eligibility and decides to exempt them from payment based on predefined criteria.|
|Actors| Administrator|
|Preconditions| </li><li>Authenticated administrator.</li><li>Students are registered for the campaign.</li></ul>|
|Basic Flow|<ol><li>The administrator logs into the system.</li><li>The administrator navigates to the "Students List" section.</li><li>The system presents a list of registered students for the program.</li><li>The administrator selects the student as paid.</li><li>The system updates the status of each student's payment exemption accordingly.</li><li>The student receives a notification of the invoice.</li></ol>|
|Alternate Flows| None|
|Exception Flows| If the system fails to give exemptions for students for any reason the system displays an error message.|
|Post Conditions| The status of student payment exemptions for the program is updated based on the administrator's decisions. Students receive a notification of the invoice.|

|Name| Unregister Student|
|-|-|
|Brief Description| This use case outlines the process by which an administrator deletes a student's registration from a program.|
|Actors| Administrator|
|Preconditions| </li><li>Authenticated Administrator.</li><li>The student's registration exists in the system.</li></ul>|
|Basic Flow|<ol><li>Administrator logs into the registration management system.</li><li>The system presents a list of registered students or registrations.</li><li>Administrator locates the registration associated with the student to be deleted.</li><li>Administrator selects the registration to be deleted.</li><li> The Administrator confirms the decision to delete the registration.</li><li>The system removes the selected registration from the database.</li><li>If necessary, the administrator may notify the student of their registration deletion via email or other means.</li></ol>|
|Alternate Flows| If there are multiple registrations to be deleted, the administrator may have the option to delete them in bulk.|
|Exception Flows| If there is an error with the system during the deletion process, such as server issues or database errors, the administrator receives an error message and is advised to try again later.|
|Post Conditions| The student's registration is removed from the system database.|

|Name| Send automated email notification|
|-|-|
|Brief Description| Automatically send email notifications to parents as reminders to complete and submit necessary documents for their child's participation in the robotics program.<br>Actor: System|
|Preconditions|<ul><li>Parent's email addresses are stored in the system.</li><li> Document submission deadline is approaching or three days passed and still no documents filled.</li></ul>|
|Basic Flow|<ol><li>System identifies parents associated with students enrolled in the robotics program.</li><li>System generates personalized email reminders containing information about the required documents and submission deadline.</li><li>Emails are automatically sent to the respective parents' email addresses.</li></ol>|
|Alternate Flows| None.|
|Exception Flows| If there are technical issues with the email system, the admin should be notified.|
|Post Conditions| Email notifications are sent to parents reminding them to submit necessary documents.|

## Event Use Cases Related
|Name|  Register for event|
|-|-|
|Brief Description| This use case involves parents registering participants for upcoming events by selecting an event, completing a registration form with participant details, and submitting the form.|
|Actors| Student|
|Preconditions| Authenticated Student|
|Basic Flow|<ol><li>The student accesses the website and navigates to the event registration section.</li><li>The student selects the upcoming event.</li><li>The system presents a registration form to the user.</li><li>The student fills out the registration form with the required participant details, such as name, age, contact information, and any additional information required by the event.</li><li>The user submits the registration form.</li><li>The system validates the form data and confirms successful registration.</li></ol>|
|Alternate Flows| None|
|Exception Flows| If the registration form is incomplete or contains errors, The system may display error messages indicating missing or incorrect information.|
|Post Conditions| Upon successful completion of the use case, the parent has registered the participant for the selected event, and the system has recorded the registration details. The users may receive a confirmation email with event details and instructions.|

|Name| Manage Event|
|-|-|
|Brief Description| This use case outlines the process by which an authenticated administrator can manage events on the website, including adding, editing, and deleting events from the "Upcoming Events" section.|
|Actors| Administrator|
|Basic Flow|<ol><li>Administrator logs in to the admin panel using valid credentials.</li><li>Within the admin panel, the administrator navigates to the "Events" section.</li><li>In the "Events" section, the administrator can view a list of upcoming events.</li><li> The Administrator clicks on "Add Event" to create a new event or selects an existing event to edit/delete.</li><li>Administrator enters/modifies event details (title, date/time, location, description) or confirms deletion.</li><li>Administrator previews changes (for additions/edits) and saves.</li><li>For new events, a confirmation message indicates a successful addition. For edits, the system updates the event in the database, and a confirmation message appears. For deletions, the event is removed, and a confirmation message is displayed.</li></ol>|
|Alternate Flows| At any point before saving changes or confirming deletion, the administrator can cancel the action and return to the event management section.|
|Exception Flows|<ul><li><b>Incomplete Event Details:</b> If mandatory event details are missing during addition or editing, the system prompts the administrator to complete all required fields before saving.</li><li><b>Error Saving Changes/Deletion:</b> If there is an error while saving changes or deleting an event (e.g., database errors), the system displays an error message, and the administrator is advised to try again.</li></ul>|
|Post Conditions| The event management actions (addition, editing, deletion) are successfully performed, and the events are accurately reflected in the "Upcoming Events" section of the website.|

## Study Materials Use Cases Related
|Name| Upload Study Materials|
|-|-|
|Brief Description| This use case involves administrators uploading new study materials in PDF or PowerPoint format, assigning relevant tags or categories, and making them accessible to the students on the website.|
|Actors| Administrator.|
|Preconditions| Authenticated Administrator|
|Basic Flow|<ol><li>The administrators navigate to the study materials management section.</li><li>The system presents options to upload new study materials.</li><li>The administrators select the option to upload new materials.</li><li>The system prompts the administrators to choose the file(s) to upload from their local storage.</li><li>The administrators select the study materials file(s) (in PDF, PowerPoint format or zip) to upload.</li><li>The system validates the file format and checks for any errors or inconsistencies.</li><li>The administrators provide relevant information about the study materials, such as title, description, author, tags, or categories.</li><li>The administrators submit the upload form.</li><li>The system processes the uploaded study materials, which may include converting files to a suitable format, extracting metadata, and storing the materials in a designated location.</li><li>The system associates the provided information (title, description, categories) with the uploaded study materials for easy organization and searchability.</li><li>The system makes the uploaded study materials accessible to all Users on the website, typically by displaying them in the study materials section or making them available for download.</li><li>The system confirms successful upload and notifies the administrators.</li></ol>|
|Alternate Flows| None.|
|Exception Flows| If the administrators encounter an error while uploading the study materials, The system may display an error message indicating the cause of the issue (e.g., file format not supported, file size limit exceeded).|
|Post Conditions| </li><li>The study materials are uploaded and stored in a designated location on the website.</li><li>The study materials are associated with relevant information (title, description, categories) for organization and searchability.</li><li>The study materials are accessible to all Users on the website, allowing them to view or download the materials as needed.</li></ul>|


|Name| Delete Study Materials|
|-|-|
|Brief Description| This use case involves administrators, locating and selecting specific study materials, and deleting them from the system to remove them from the website's available resources.|
|Actors| Administrators|
|Preconditions| Authenticated Administrator|
|Basic Flow|<ol><li>The administrator navigates to the study materials management section.</li><li>The system displays a list or grid view of the available study materials.</li><li>The administrators locate and select the specific study materials they want to delete.</li><li>The administrators initiate the deletion process, usually by selecting a "Delete" or similar option.</li><li>The system prompts the administrators to confirm the deletion.</li><li>The administrators confirm the deletion.</li><li>The system removes the selected study materials from the system and deletes associated files and metadata.</li><li>The system updates the website's resources, removing the deleted study materials from the available resources.</li><li>The system confirms the successful deletion and notifies the administrators.</li></ol>|
|Alternate Flows| None|
|Exception Flows| If the administrators encounter an error while deleting the study materials:<br>The system may display an error message indicating the cause of the issue.|
|Post Conditions|<ul><li>The selected study materials are deleted from the system, including associated files and metadata.</li><li>The deleted study materials are removed from the website's available resources, making them inaccessible to students.</li><li>The system confirms the successful deletion and notifies the administrators.</li></ul>|

|Name| Download Study Materials.|
|-|-|
|Brief Description| Allows Users to download available study materials, such as PDFs and PowerPoint presentations, directly from the study materials section of the website without the need for authentication.|
|Actors| Student, Administrator.|
|Preconditions| Authenticated student or administrator|
|Basic Flow|<ol><li>The User locates and selects the "Study Materials" section from the website's navigation menu.</li><li>Upon entering the study materials section, the User is presented with various categories or subjects to help them find relevant materials more efficiently.</li><li>The User uses a search bar to quickly find specific materials.</li><li>The User browses through the list of materials. Each entry includes a brief description, publication date, and format icon (PDF or PowerPoint). The User selects a material by clicking on its title or the "Download" button.</li><li>Once the download is complete, the system displays a message confirming the successful download.</li></ol>|
|Alternate Flows| None|
|Exception Flows| If the download fails, the system displays an error message, and the User is prompted to retry the download.|
|Post Conditions| The User successfully downloads the selected study materials.|

|Name| Search for Study Materials|
|-|-|
|Brief Description| This use case involves Users utilizing a search feature on the website to enter keywords or tags related to the desired study materials. The system then generates relevant search results, allowing users to easily navigate and access the study materials they are looking for.|
|Actors| Student, Administrator.|
|Preconditions| Authenticated student or administrator|
|Basic Flow|<ol><li>Users access the website and navigate to the search section or utilize the search feature available on the homepage or study materials section.</li><li>The system presents a search interface or search bar where users can enter keywords or tags related to the desired study materials.</li><li>Users enter relevant keywords or tags into the search interface.</li><li>The system processes the search query and matches it against the available study materials.</li><li>The system generates a list of search results based on the relevance of the study materials to the entered keywords or tags.</li><li>Users review the search results page, which typically includes titles, descriptions, authors, and other relevant information.</li><li>Users select a specific study material from the search results to access detailed information or download the material.</li><li>The system presents the selected study material to the user, either displaying it directly on the website or providing a download link.</li><li>Users can then navigate through the study material, read, or download it according to their preference.</li></ol>|
|Alternate Flows| Utilize the usage of Ctrl + F.|
|Exception Flows| None.|
|Post Conditions|<ul><li>Users can easily search for study materials by entering keywords or tags relevant to their desired content.</li><li>The system generates accurate search results based on the entered query, providing Users with relevant study materials.</li><li>Users can access detailed information or download the selected study material from the search results.</li><li>Users can navigate through the study material, and read or download it as per their requirements.</li></ul>|