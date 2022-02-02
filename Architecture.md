High-level Architecture
===

Still in the "formative" stage, but here are our current assumptions:

* Running on OpenShift
* Use the FOM back-end tech stack (Nest.JS on Node)
* Read-only encrypted listener into FOREST_CLIENT table
* GitHub actions for CI/CD (based on Greenfield pipeline project)
* Set it up through the API Gateway

![Forest Client API Architecture Diagram](../../wiki-assets/ForestClientAPI.png)

Data Integration Details
===