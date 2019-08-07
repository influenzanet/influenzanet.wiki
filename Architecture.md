The architecture is based on a facade pattern, where clients communicate with the system via an API Gateway.

# Clients
Influenzanet will come with a default client application, but also allows member institutions to have their own applications for specific user groups. Client applications can be developed as a web application, native mobile apps or any thinkable future platform which supports standard [HTTP communication](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol).
The user interface (UI) is loaded according to the [role](https://github.com/influenzanet/influenzanet/wiki/Global-naming-conventions#roles) of the user. Three different UIs can be distinguished: User UI, Researcher UI, and Admin UI. 

## Web application
The Web application is a user interface for participants and researchers.
[Here](https://github.com/influenzanet/web-client/tree/master), the repository can be found.
The [frontend](https://en.wikipedia.org/wiki/Front_and_back_ends) of the web application is developed with [React.js](https://reactjs.org/).

## Mobile Application
The mobile application is available both in [IOS](https://en.wikipedia.org/wiki/IOS) and [Android](https://en.wikipedia.org/wiki/Android_(operating_system)). The frontend of the mobile app is developed with [flutter](https://flutter.dev/).


# Public API
This flexibility is achieved by a well-defined interface to the cloud services based on standard communication protocols. Currently, we support a [REST](https://en.wikipedia.org/wiki/Representational_state_transfer)-like [HTTP](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol) interface but it is already planned to add [gRPC](https://grpc.io/) support for more advanced features. More details will be available soon.


# Cloud Services
On the [backend side](https://en.wikipedia.org/wiki/Front_and_back_ends), we designed a [microservice architecture](https://en.wikipedia.org/wiki/Microservices) based system for better scalability and a more flexible development process. We are leveraging state of the art design concepts, programming languages and communication standards to create a performant and well maintainable service. The backend will be offered as [Software as a Service (Saas)](https://en.wikipedia.org/wiki/Software_as_a_service) but can also be downloaded as a self-hosted version.


# Instances
Influenzanet will be used in [multiple European countries](https://github.com/influenzanet/influenzanet/wiki/Influenzanet-History-&-Members). Due to different legislation in these countries, each country will have a unique instance, separated from the other instances. An instance is a single backend installation that supports the connection of multiple [database](https://github.com/influenzanet/influenzanet/wiki/Database-Infos) instances, for example, to store data of different regions separately. Each instance consists of their own separate [user](https://github.com/influenzanet/influenzanet/wiki/Database-Infos#user-db), [survey](https://github.com/influenzanet/influenzanet/wiki/Database-Infos#survey-db) and [content](https://github.com/influenzanet/influenzanet/wiki/Database-Infos#content-db) database.


## Instance Manager
Every instance has its own instance managers. Usually, these are admins and researcher from a particular instance.