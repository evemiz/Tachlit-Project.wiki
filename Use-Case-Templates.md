# Sign Up

| Field            | Description                                                                                     |
|------------------|-------------------------------------------------------------------------------------------------|
| Description      | Registration process for a new admin                                                            |
| Actors           | Admin                                                                                           |
| Preconditions    | The admin is logged into the system                                                             |
| Basic Flow       | 1. The admin clicks on the Sign-Up button. <br> 2. The system checks the admin's permissions. <br> 3. If the appropriate permissions for adding a new admin exist, the system grants access to the admin registration page. <br> 4. The admin fills in the details for the new user and assigns the appropriate permissions. <br> 5. The system verifies the entered details. |
| Exception Flow   | Case 1 - The admin does not have the appropriate permissions: <br> 1. The system displays an error message. <br> 2. Return to the admin's home page. <br> Case 2 - Missing details in the registration form: <br> 1. The system displays a message indicating missing details. <br> 2. Return to step 4 of the basic flow. <br> Case 3 - The user already exists in the system: <br> 1. The system displays an error message. <br> 2. Return to step 4 of the basic flow. |
| Post Condition   | The new admin is created in the system.                                                         |


# Viewing Lists

| Field           | Description                                                                                     |
|-----------------|-------------------------------------------------------------------------------------------------|
| Description     | Viewing records of volunteers aid seekers and aid requests with filtering by categories         |
| Actors          | Admin                                                                                        |
| Preconditions   | The admin has logged into the website                                                         |
| Basic Flow      | 1. The admin navigates to the "View Lists" page. <br> 2. The admin selects the list they want to view. <br> 3. The system displays the relevant list. <br> 4. The admin filters the list by categories. |
| Exception Flow  | No results to display - the system shows an error message.                                       |
| Post Condition  | The appropriate list is displayed to the admin.                                               |

# Editing Lists

| Field           | Description                                                                                     |
|-----------------|-------------------------------------------------------------------------------------------------|
| Description     | Editing a row in the list                                                                       |
| Actors          | Admin                                                                                         |
| Preconditions   | 1. The admin has logged into the website. <br> 2. The admin is viewing the relevant list.   |
| Basic Flow      | 1. The admin selects the row they want to edit. <br> 2. The admin selects the "Edit" option. <br> 3. The system opens the relevant row for editing. <br> 4. The admin edits the row. <br> 5. The admin confirms the edit. <br> 6. The system verifies the edited row details. <br> 7. The system updates the relevant list. |
| Exception Flow  | Illegal edit: <br> 1. The system shows an error message. <br> 2. Return to step 3 in the basic flow. |
| Post Condition  | The row is updated in the database.                                                             |

# Adding a New Record

| Field           | Description                                                                                     |
|-----------------|-------------------------------------------------------------------------------------------------|
| Description     | Adding a new record to the database by the system admin                                       |
| Actors          | Admin                                                                                         |
| Preconditions   | 1. The admin has logged into the website. <br> 2. The admin is viewing the relevant list.   |
| Basic Flow      | 1. The admin selects the "Add" option. <br> 2. The system opens a window for adding a record. <br> 3. The admin fills in the new record details. <br> 4. The admin confirms the addition. <br> 5. The system verifies the record details. <br> 6. The system updates the relevant list. |
| Exception Flow  | Case 1 - Missing details in the form: <br> 1. The system requests the missing details. <br> 2. Return to step 3 in the basic flow. <br> Case 2 - Incorrect details entry: <br> 1. The system shows an error message. <br> 2. Return to step 3 in the basic flow. |
| Post Condition  | The record is added to the relevant list.                                                       |

# Editing Forms

| Field           | Description                                                                                     |
|-----------------|-------------------------------------------------------------------------------------------------|
| Description     | Editing the fields of volunteer registration forms and aid request forms                        |
| Actors          | Admin                                                                                         |
| Preconditions   | The admin has logged into the website                                                         |
| Basic Flow      | 1. The admin navigates to the form editing option. <br> 2. The admin makes the changes. <br> 3. The admin confirms the changes. <br> 4. The system verifies the changes. |
| Exception Flow  | Illegal edit - the system shows an error message.                                               |
| Post Condition  | The updated forms are in the database.                                                         |

# Login

| Field           | Description                                                                                     |
|-----------------|-------------------------------------------------------------------------------------------------|
| Description     | User login process to the organization's website                                                |
| Actors          | Admin                                                                                        |
| Preconditions   | The user is registered to the system                                                          |
| Basic Flow      | 1. The user navigates to the login page. <br> 2. The user enters their username and password. <br> 3. The user clicks the "Login" button. <br> 4. The system verifies the credentials. <br> 5. If the credentials are valid the system grants access to the home page customized for admin. |
| Alternate Flow | Missing username or password: <br> 1. Asking for a username and password. <br> 2. Back to the first step in - basic flow. |
| Exception Flow  | Case 1 - Invalid credentials (username and/or password): <br> 1. The system shows an error message. <br> 2. Return to the first step in the basic flow. <br> Case 2 - Three incorrect attempts: <br> 1. The system shows an error message. <br> 2. The system requests the user to answer a security question and enter the username and password. <br> 3. The system verifies the credentials. <br> 4. If the credentials are valid the system grants access to the home page customized for admin. |
| Post Condition  | The user successfully logs into the system.                                                     |

# Filling Volunteer Form

| Field           | Description                                                                                     |
|-----------------|-------------------------------------------------------------------------------------------------|
| Description     | Registering a volunteer in the organization's volunteer database by filling out a personal details form |
| Actors          | Volunteers                                                                                      |
| Preconditions   | The user has entered the "Register as a New Volunteer" option                                   |
| Basic Flow      | 1. The user fills out the personal details form. <br> 2. The volunteers approves the terms of use. <br> 3. The volunteer submits the form. <br> 4. The system verifies the form details. <br> 5. The system verifies the volunteer's identity using a verification code sent to their mobile. <br> 6. The system adds the new volunteer to the volunteer database. |
| Alternate flow  | Case 1 - details are missing in the registration form: <br> 1. The system asks for the missing details. <br> 2. Back to the first step in basic flow. <br> Case 2 - Sending code one more time. <br> 1. The user requests to send a new code by pressing a button. <br> 2. The system sends a new identification code to the user's mobile phone. |
| Exception Flow  | Case 1 - The user is already in the database - the system shows an error message. <br> Case 2 - The user did not approve the terms: <br> 1. The system shows an error message. <br> 2. Return to step 2 in the basic flow. |
| Post Condition  | The user is in the volunteer database and can receive aid requests.   |

# Choosing to Assist with a Request

| Field           | Description                                                                                     |
|-----------------|-------------------------------------------------------------------------------------------------|
| Description     | The volunteer chooses to assist with a relevant request                                         |
| Actors          | Volunteers                                                                                      |
| Preconditions   | 1. The volunteer received a notification on their phone about a relevant aid request. <br> 2. The volunteer is registered in the volunteer database. <br> 3. The volunteer views the notification. |
| Basic Flow      | 1. The volunteer enters the link through the SMS notification sent to them. <br> 2. The volunteer views the aid request. <br> 3. The volunteer clicks the "Confirm Assistance" button. <br> 4. The system changes the request status to "In Progress". <br> 5. The system sends a notification to the volunteer with a link to update the request. <br> 6. The system sends a notification to the aid seeker about finding a volunteer. |
| Exception Flow  | The request is in progress: <br> 2. The system shows an error message. |
| Post Condition  | The volunteer has taken on the task and it is now in the "In Progress" request database.        |

# Closing an Aid Request and Providing Feedback

| Field           | Description                                                                                     |
|-----------------|-------------------------------------------------------------------------------------------------|
| Description     | The volunteer finished handling the request and needs to update it                              |
| Actors          | Volunteers                                                                                      |
| Preconditions   | 1. The user has an open task. <br> 2. The user received a notification with a link to update the request. |
| Basic Flow      | 1. The user clicks on the "Update Request" link received in the SMS when they chose to assist with the request. <br> 2. The user clicks the "Request Completed" button. <br> 3. The user provides feedback. <br> 4. The system deletes the request from the "In Progress" request database. <br> 5. The system adds the request to the "Completed Requests" database. |
| Exception Flow  | The request is closed - the system shows an error message.                                      |
| Post Condition  | The request is listed in the "Completed Requests" database.                                     |

# Contacting the Organization

| Field           | Description                                                                                     |
|-----------------|-------------------------------------------------------------------------------------------------|
| Description     | Contacting the organization while handling a request                                            |
| Actors          | Volunteers                                                                                      |
| Preconditions   | 1. The user has an open task. <br> 2. The user received a notification with a link to update the request. |
| Basic Flow      | 1. The user clicks on the "Update Request" link received in the SMS when they chose to assist with the request. <br> 2. The user clicks the "Contact Us" button. <br> 3. The system directs to a chat with the organization on WhatsApp. |
| Exception Flow  |                                                                                                |
| Post Condition  | A WhatsApp chat opens between the user and the organization.                                    |

# Filling an Aid Request Form

| Field           | Description                                                                                     |
|-----------------|-------------------------------------------------------------------------------------------------|
| Description     | Creating a new aid request by filling in the request and applicant details                      |
| Actors          | Aid seekers                                                                                     |
| Preconditions   | The user is on the Website                                                                                                |
| Basic Flow      | 1. The aid seeker fills in the request details and their personal details. <br> 2. The aid seeker approves the terms of use. <br> 3. The aid seeker submits the request. <br> 4. The system sends a verification code to his phone number. <br> 5. The aid seeker enters the verification code received via SMS. <br> 6. The system adds the applicant's details to the aid seekers database. <br> 7. The system adds the request to the list of aid requests. <br> 8. The system sends a link to track the request via SMS to the applicant. |
| Alternate flow | Case 1 - The applicant's details are already stored in the database: <br> 1. The system associates the request with the applicant's details. <br> 2. Go to step 6 in basic flow. <br> Case 2 - details are missing in the registration form. <br> 1. The system asks for the missing details. <br> 2. Back to step 1 in Basic flow. |
| Exception Flow  | Case 1 - The verification code is incorrect : <br> 1. The system issues an error message. <br> 2. Back to step 4 in Basic flow. <br> Case 2 - The user did not approve the regulations : <br> 1. The system issues an error message. <br> 2. Back to step 2 in Basic flow |
| Post Condition  | The aid request appears in the list of aid requests in progress.                                |

# Providing Feedback on an Aid Request

| Field           | Description                                                                                     |
|-----------------|-------------------------------------------------------------------------------------------------|
| Description     | Providing feedback on the received aid                                                          |
| Actors          | Aid seekers                                                                                     |
| Preconditions   | An existing aid request is marked as "Completed" by a volunteer                                 |
| Basic Flow      | 1. The system sends a link to provide feedback to the aid seeker. <br> 2. The aid seeker clicks the link received via SMS. <br> 3. The aid seeker fills in the feedback and submits it. |
| Exception Flow  |  The feedback has already been sent - the system shows an error message.                                                                                              |
| Post Condition  | The request is closed and the feedback is saved in the system.                                  |

# Sending Aid Requests to Volunteers

| Field           | Description                                                                                     |
|-----------------|-------------------------------------------------------------------------------------------------|
| Description     | Sending an SMS notification with the details of an aid request to relevant volunteers           |
| Actors          | System                                                                                          |
| Preconditions   | A new aid request is received in the system                                                     |
| Basic Flow      | 1. The system filters the volunteers by categories according to the request. <br> 2. The system sends an SMS notification to all relevant volunteers. |
| Exception Flow  | No match found - the system sends a notification to the system manager.                         |
| Post Condition  | The aid request appears in the list of aid requests in progress.                                |



