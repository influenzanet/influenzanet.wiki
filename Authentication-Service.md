Authentication service for the InfluenzaNet backend. The repository can be found [here](https://github.com/influenzanet/authentication-service/tree/master).

## General Description
*ToDo:*
* What is this service responsible for

## Endpoints
### Types
* userCredentials
  * Email
  * Password
  * Role


* UserLoginResponse

   Holds id and role the user is authenticated for
  * ID
  * Roles
  * AuthenticatedRole


* userSignupResponse
  * ID
  * Roles
  * AuthenticatedRole


* errorResponse 
  * Error


* tokenMessage
  * Token
  * Roles
  * AuthenticatedRole 


### Functions
* checkTokenAgeMaturity
* loginHandl
* signupHandl
* validateTokenHandl
* renewTokenHandl




