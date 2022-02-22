Still in the "formative" stage, but here are our current assumptions:

* Running on OpenShift
* Use the FOM back-end tech stack (Nest.JS on Node)
* Read-only encrypted listener into FOREST_CLIENT table
* GitHub actions for CI/CD (based on Greenfield pipeline project)
* All requests must be made through the API gateway, which only allows known clients
* In order to authenticate to the API gateway, a client credentials grant token must be retrieved from Keycloak and passed as a bearer token along with the request


[[images/ForestClientArchitecture.png]]
