# Database Names and Structures

todo: describe DB naming conventions, what DB stores what information

Currently, data will be stored on a central MongoDB cluster. Technically, as long as no additional requirements apply, one cluster can host multiple instances/country data.

In general, database names are structured as follows:

`INF_<instance_id>_<db_name>`

The prefix `INF`, is used to be able to host different applications, or versions of influenaznet on the same cluster. 

Of course, proper security rules has to be set, to limit access to each DBs data by different applications. 