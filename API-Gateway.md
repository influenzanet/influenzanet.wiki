The API Gateway is the service implementation for the API entry point of the backend services.

## General Description
*ToDo:*
* Add general description

## Endpoints
### User
#### Functions
* connectToUserManagementServer
* InitUserEndpoints

   Creates all API routes on the supplied RouterGroup
* userLoginHandl
* userSignupHandl
* userPasswordChangeHandl
* updateNameHandl
* getUserHandl
* deleteAccountHandl
* parseSubProfileRequest
* addSubProfileHandl
* updateSubProfileHandl
* removeSubProfileHandl
* userEmailVerifyHandl

### Token
#### Functions
* connectToAuthServiceServer
* InitTokenEndpoints

   Creates all API routes on the supplied RouterGroup
* tokenRenewHandl

### Survey
#### Functions
* InitSurveyEndpoints

   Creates all API routes on the supplied RouterGroup
* surveySubmitHandl
* surveyUpdateHandl
* surveyGetHandl
* surveyGetAllHandl






