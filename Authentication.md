When a [user](https://github.com/influenzanet/influenzanet/wiki/User) wants access Influenzanet via the [mobile app](https://github.com/influenzanet/influenzanet/wiki/Clients#mobile-application), three possibilities are offered to the user. 
* Sign up
* Login
* Take a look

## Sign Up
The [Influenzanet website](https://github.com/influenzanet/influenzanet/wiki/Clients#web-application), as well as the Influenzanet mobile application, comes with a sign-up form. When signing up, the user is asked to enter the login credentials. The User Management System will then create a new user account with these login credentials and stores this account in the [User DB](https://github.com/influenzanet/influenzanet/wiki/Database-Infos#user-db).
## Login
The Influenzanet website, as well as the Influenzanet mobile application,  come with a login form. The login can be performed via providing the login credentials in the login form or via token based-authentication. 
## Take a Look
In case the user chooses this option, a temporary token will be generated and passed to the client. In order to access Influenzanet, the client will then pass this token to the system. The system then checks whether the token is valid and grants the user access. This token will be deleted, once the user logs off. [Here] (https://influenzanet.github.io/news/2019-05-17-temporary-tokens/) a more in-depth description of the token-based authentication in Influenzanet can be found.
## Login Credentials
The login credentials used to access Influenzanet are email address and password.
