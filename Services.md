## Authentication Service

Authentication service for the InfluenzaNet backend. The repository can be found [here](https://github.com/influenzanet/authentication-service/tree/master).

### General Description

Authentication service manages authentication of the user and the (creation, validation) tokens used by the other services to identify the user session.

### Functions
* Login
  * Login with login credentials
  * Login with Facebook
  * Login with Google
* Handling of failed login attempts
  * Tracking number of failed login attempts
  * Reset after a successful attempt
  * Slow down login if more than x attempts
  * Block after more than x tries
* Sign-up
  * Upon signing up, a new user should type their desired password twice. 
Validator checks whether the two passwords are the same.
* Remove all temporary tokens from a user (e.g. when a user gets deleted)
  


## Messaging Service

The Messaging Service is the backend service responsible to manage to send out messages.
The Messaging Service repository can be found [here](https://github.com/influenzanet).

### General Description

This service manages the way(s) to communicate messages to the user
His goal is to route messages using the *best* way for the user (from his preferences, usage) 

### Functions
* Send Emails
* Send SMS
* Push Notifications

## User Management Service

### Overview

The User Management Service is responsible for handling any user-related requests.
The repository can be found [here](https://github.com/influenzanet/user-management-service/tree/master).

### API-Methods

#### Signup 

Register a new user account with the given email address and password, if they match the validation criteria (valid email format and password at least 6 characters including letters and numbers).
Click [here](https://github.com/influenzanet/user-management-service/blob/dev/docs/api-methods/signup.md) for more details.

#### Login

Check email and password for a user, check if the user has the required role, and return the user ID if credentials are correct.
Click [here](https://github.com/influenzanet/user-management-service/blob/dev/docs/api-methods/login.md) for more details.

#### Change Password

Change the password of the user to the new one after checking that all credentials are correct.
Click [here](https://github.com/influenzanet/user-management-service/blob/dev/docs/api-methods/change-password.md) for more details.

## Study Management Service
This service is responsible for the management of [studies](https://github.com/influenzanet/influenzanet/wiki/Global-naming-conventions#study). Studies can be created, managed and deleted by [researchers](https://github.com/influenzanet/influenzanet/wiki/Global-naming-conventions#researcher) and [admins](https://github.com/influenzanet/influenzanet/wiki/Global-naming-conventions#admin).
Allows defining the duration of a study.  
[User](https://github.com/influenzanet/influenzanet/wiki/Global-naming-conventions#user-1) can subscribe and unsubscribe to a study. 

[Surveys](https://github.com/influenzanet/influenzanet/wiki/Global-naming-conventions#survey) can be sent out time-triggered and event-triggered. 
In the case of time-triggered sending out of surveys, the surveys will be sent out, after a defined period has passed, or once a specific date and time are reached.
In the case of event-triggered sending out of surveys, surveys can be sent out, once an event has occurred. 
Once a user is subscribed, event-triggered and time-triggered surveys are sent.
 

## Survey Management Service
This service is responsible for creating, editing and deleting of surveys.
It is accessible by [researchers](https://github.com/influenzanet/influenzanet/wiki/Global-naming-conventions#researcher) and [admins](https://github.com/influenzanet/influenzanet/wiki/Global-naming-conventions#admin).

