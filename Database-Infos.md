# Database Names and Structures

todo: describe DB naming conventions, what DB stores what information

Currently, data will be stored on a central MongoDB cluster. Technically, as long as no additional requirements apply, one cluster can host multiple instances/country data.

In general, database names are structured as follows:

`INF_<instance_id>_<db_name>`

The prefix `INF`, is used to be able to host different applications, or versions of influenaznet on the same cluster. 

Of course, proper security rules has to be set, to limit access to each DBs data by different applications. 


# Databases used in Influenzanet
## User DB 
Only personalized [user-related](https://github.com/influenzanet/influenzanet/wiki/Global-naming-conventions#User) data (e.g. email address, system preferences, etc.) are stored in this database.

## Survey DB 
This database holds only research [study](https://github.com/influenzanet/influenzanet/wiki/Global-naming-conventions#Study) related information provided by the [participants](https://github.com/influenzanet/influenzanet/wiki/Global-naming-conventions#User) (e.g. [survey](https://github.com/influenzanet/influenzanet/wiki/Global-naming-conventions#survey) answers, sensor data, etc.) or third party sources (e.g. weather data). All data points here are anonymized and once a user is deleted from the User DB, the entries cannot be linked to a person anymore.

## Content DB 
High-level analytics and other content that was generated specifically for an Instance can be stored and accessed in the content DB.