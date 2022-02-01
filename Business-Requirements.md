FOM
===

These requirements are driven by the FOM application, which is the first client of the forest client API.

**Required forest client data:**
* CLIENT_NUMBER
* CLIENT_NAME
* CLIENT_TYPE_CODE
* CLIENT_STATUS_CODE
* Dataset to be restricted by type code (list of type codes TBD)

**Required code table data:**
* CLIENT_TYPE_CODE (CODE_VALUE, CODE_DESCRIPTION, EFFECTIVE_DATE, EXPIRY_DATE)
* CLIENT_STATUS_CODE (CODE_VALUE, CODE_DESCRIPTION, EFFECTIVE_DATE, EXPIRY_DATE)

**Scenarios**

_Look up a single Forest Client by ID:_ Given a specific forest client ID, return the forest client data. Note: FOM does not need the status code, but does need a boolean value representing whether or not the forest client is active.

_Look up multiple Forest Clients by ID:_ Given a list of forest client IDs, return the forest client data for each of them. Note: FOM does not need the status code, but does need a boolean value representing whether or not the forest client is active.

_Search for Forest Client by Name:_ Given a partial string, return a list of forest client IDs that match the search criteria.




