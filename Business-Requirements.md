FOM
===

These requirements are driven by the FOM application, which is the first client of the forest client API. Note: FOM does not need the status code, but does need a boolean value representing whether or not the forest client is active.

**Required forest client data:**
* CLIENT_NUMBER
* CLIENT_NAME
* CLIENT_TYPE_CODE
* CLIENT_STATUS_CODE
* UPDATE_TIMESTAMP
* Dataset to be restricted by type code (list of type codes TBD)

**Required code table data:**
* CLIENT_TYPE_CODE (CODE_VALUE, CODE_DESCRIPTION, EFFECTIVE_DATE, EXPIRY_DATE)
* CLIENT_STATUS_CODE (CODE_VALUE, CODE_DESCRIPTION, EFFECTIVE_DATE, EXPIRY_DATE)

**Scenarios**

_Look up a single Forest Client by ID:_ Given a specific forest client ID, return the forest client data. Note: FOM does not need the status code, but does need a boolean value representing whether or not the forest client is active.

_Search Forest Clients by ID:_ Given a list of forest client IDs, return the forest client data for each of them. 

_Search Forest Clients that have been updated since a datetime:_ Pass in a datetime and retrieve a list of forest clients that have been changed since that date. Optional parameter: list of forest client IDs to narrow down on.
