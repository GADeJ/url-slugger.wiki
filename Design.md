Design considerations and assumptions:

* The scope of this project only accounts for URL shortner public API (back-End).
* Front-end or UI omitted.
* Selected RDBMS due to a continuous log of accessed slugs.

### Database
![Database diagram](https://github.com/GADeJ/url-slugger/blob/master/documentation/schema.png)

### Infrastructure

AWS will host this service.

The service will be accessed through Nginx (reverse proxy) through HTTP (port 80). Nginx will load balance the incoming traffic with a simple round robin scheme to microservices hosted in Docker. For now this is static but we could potentially dynamically scale horizontally by using Docker swarm, Kubernetes or AWS. We could also easily scale vertically but using AWS infrastructures and services.

### Application

Nodejs with Espressjs will host the public IP. It will only respond to GET and POST requests. There will be no encryption and security; this could be handled in future releases (ie: accept these requests only from specific webservers). The data will be stored in a Mysql database with a table to store the slug and long url and a table to long each time a slug's url is requested. The slugs will be handled by an open source library and it will be a random alpha numeric string from 6 to 9 characters.

The public API will allow anyone will access to it to:
1. [POST] Create a slug from a long url
2. [GET]  Redirect to the long url when accessing the slug
3. [GET]  Retrieve statics about the slug