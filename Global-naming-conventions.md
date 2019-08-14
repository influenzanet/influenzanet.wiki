This page describes naming conventions in programs for common objects/concepts in InfluenzaNet project

# User
Influenzanet is open to the general population. However only citizens located in one of the Influenzanet member countries can participate in a study. 

## Account
An account is created by the User Management System and stored in the [User DB](https://github.com/influenzanet/influenzanet/wiki/Database-Infos#user-db) for every Influenzanet member. Each Influenzanet account gets roles assigned.
Note that a user does not have to provide login credentials to get an account created.

## Roles
Multiple roles can be assigned to one user.

### User
The role “User” is the default role and is assigned to every user that is not a researcher or admin and is not assigned to a study.

### Researcher
The role “Researcher” is assigned to users that can create and manage studies, as well as [surveys](https://github.com/influenzanet/influenzanet/wiki/Global-naming-conventions#survey) within a specific instance.

### Admin
The role “Admin” is assigned to users that can manage all the functionality of  Influenzanet.

# Study
Studies are managed via the Study Management System. A study can be created and managed by a [researcher](https://github.com/influenzanet/influenzanet/wiki/Global-naming-conventions#researcher) and is run over a certain period that can be individually defined. [User](https://github.com/influenzanet/influenzanet/wiki/Global-naming-conventions#user) can participate in a study, by filling out surveys and providing data over the phone sensors, via the Influenzanet mobile app. In a study, multiple triggers can be defined.

## Participant
An individual for whom a data has been provided in a Survey (for a User or by a User for another individual in his household - his child for example)

## Trigger
A trigger consists of a condition and an action. Once a condition is fulfilled, an action will be performed.

### Condition
A condition is a state.
Conditions can be time-based or event-based.
* time-based: a predefined time is reached, e.g. the last survey was sent a week ago.
* event-based: a predefined event occurred, e.g. the user is sick.

### Action
An action is a process to be performed.


## Survey
A survey is a data collection tool to perform survey research.
Surveys can be created, managed and deleted by a researcher. In a survey, several questions are asked. Users of Influenzanet that participate in a study, in which the particular survey is used, can fill out these surveys.
Surveys have an optional title and an optional description and can consist of multiple pages with multiple elements. An element can either be a question type or an additional element.

### Questions
A question is a request for information. Questions can be defined by a researcher and are given to participants to answer, via surveys. A question has a question-text and can be Yes/No questions, Open-end question, Closed-end question, Ranking, Table/Matrix or Polarity Profile.
#### Yes/No question
This question type can be answered with yes or no.
#### Open-end question
With this type of question, no answer options are given to the participant. 
Open-end questions answer options are:
* Single line input box
* Multiple line input box
* Single line input box with text in front and/or after the input box.
* Multiple single line input box with text in front and/or after the input box.
#### Closed-end question
Answer options are given. The participant can select from these options.
Closed-end questions answer options are:
* Single choice dropdown
* Single choice listed
* Single choice listed with optional text field
* Multiple choice
* Multiple choice with optional text field
#### Ranking
Allows the participant to rank different options.
#### Table/Matrix
* Rating table
* Rating table with weighting table
* Table with multiple choice
* Table with open text field
#### Polarity Profile
* Graphical rating scale with
* Polarity profile with or without column caption



### Additional Element
An additional element can be placed anywhere in a survey. Three types of additional elements can be distinguished: text, picture, file.
#### Text
Text that can be used to provide additional information to the participant.
#### Picture
JPG or PNG file.
#### File
A file that can be downloaded by the participant.

## Phone Sensors
Phone sensor data is provided by users that have the Influenzanet mobile app installed and are logged in.

*ToDo:* 
* What phone sensors are we accessing?
* What information are we interested in?
* How does it work?