This page describes expected names & conventions in go based common services 

# Dependency management
Dependecy management uses dep

# package organization

## Go files
We expect go declarations to be organized in several files

* endpoints[_*].go : functions & declarations for the API logic implementation (request/response)
* db[_*].go : functions & declarations for the DB related logic
* models[_*] : Data structures definitions of the service 

## Configuration
configuration of the service is provided by a Yaml configuration file, by default *configs.yml* or in the env variable `CONFIG_FILE`

Common configuration entries:
```yaml   
listen_port: <binding port>
service_urls:
   <service_id>: <service_address> 
db:
   address: <db dsn path>
   credentials_path: <secret file path>
   timeout: 10
``` 
<service_id> is the name of the [service](https://github.com/influenzanet/influenzanet/wiki/Services), <service_address> the internal address of the service
Current service names are:
- user_management   
- authentication  
- messaging

# Dependencies
Base choices for dependencies to be considered in first place 
- Webserver : gin v1.3.0
- JWT : github.com/dgrijalva/jwt-go v3.2.0
- Yaml: "gopkg.in/yaml.v2" v2.2.2

