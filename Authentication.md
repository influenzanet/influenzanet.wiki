When a user wants access Influenzanet via the mobile app, three possibilities are offered to the user. 
* Sign up
* Login
* Take a look

## Sign Up
The Influenzanet website, as well as the Influenzanet mobile application come with a sign up form. When signing up, the user is asked to enter the login credentials. The User Management System will then create a new user account with these login credentials and storesthis account in the User DB.
## Login
The Influenzanet website, as well as the Influenzanet mobile application come with a login form. The login can be performed via providing the login credentials in the login form or via token based-authentication. 
## Take a Look
In case the user chooses this option, a temporary token will generated and passed to the client. In order to access Influenzanet, the client will then pass this token to the system. The system then checks wether the token is valid and grants the user access. This token will be deleted, once the user logges off. (For more detail, see: https://influenzanet.github.io/news/2019-05-17-temporary-tokens/)
Login Credentials
The login credentials used to access Influenzanet are email address and password.
