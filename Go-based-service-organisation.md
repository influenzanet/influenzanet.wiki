This page describes expected names & conventions in go based common services 

# Dependency management
Dependecy management uses dep

# package organization

## Go files
We expect go declarations to be organized in several files

* endpoints[_*].go : functions & declarations for the API logic implementation (request/response)
* db[_*].go : functions & declarations for the DB related logic
* models[_*] : Data structures definitions of the service 

# Dependencies
Base choices for dependencies to be considered in first place 
- Webserver : gin v1.3.0
- JWT : github.com/dgrijalva/jwt-go v3.2.0
- Yaml: "gopkg.in/yaml.v2" v2.2.2

