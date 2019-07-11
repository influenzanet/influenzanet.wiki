## Overview
The User Management Service is responsible for handling any user related requests.
The repository can be found [here](https://github.com/influenzanet/user-management-service/tree/master).
## API-Methods
### Signup 
Register a new user account with the given email address and password, if they match the validation criteria (valid email format and password at least 6 characters including letters and numbers).
Click [here](https://github.com/influenzanet/user-management-service/blob/dev/docs/api-methods/signup.md) for more details.
### Login
Check email and password for a user, check if the user has the required role, and return the user ID if credentials are correct.
Click [here](https://github.com/influenzanet/user-management-service/blob/dev/docs/api-methods/login.md) for more details.
### Change Password
Change the password of the user to the new one after checking that all credentials are correct.
Click [here](https://github.com/influenzanet/user-management-service/blob/dev/docs/api-methods/change-password.md) for more details.

## Models

### User
Describes the user as saved in the DB.
* ID
* Account
* Roles
* ObjectInfos
* Profile
* SubProfiles
#### ObjectInfos
* LastTokenRefresh
* LastLogin
* CreatedAt
* UpdatedAt

### Account
Holds information about user authentication methods.
* Type
* Email
* Password
* EmailConfirmed
* RefreshTokens
* Name
#### Name
Holds name properties of a user.
* Gender
* Title
* FirstName
* LastName

### Profile
Describes personal profile information for a User.
* BirthYear
* BirthMonth
* BirthDay
* BirthDateUpdatedAt
* Children
* ChildrenUpdatedAt
#### Children 
Is a slice of Child objects.
#### Child
* BirthYear
* Gender

### Subprofile
Defines other persons the user can add reports about.
* ID
* Name
* BirthYear
#### Subprofiles
Is a slice of SubProfile objects.
