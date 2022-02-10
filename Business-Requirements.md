FOM
===

These requirements are driven by the FOM application, which is the first client of the forest client API. Note: FOM does not need the status code, but does need a boolean value representing whether or not the forest client is active.

**Required forest client data:**
* CLIENT_NUMBER
* CLIENT_NAME
* CLIENT_TYPE_CODE
* CLIENT_STATUS_CODE
* Dataset MAY be restricted by type code (Chantelle thinks that the ultimate requirements for FOM will require all the forest client entities in some way.)

**Scenarios**

_Get Forest Client by ID:_ Given a specific forest client ID, return the forest client data. Note: FOM does not need the status code, but does need a boolean value representing whether or not the forest client is active.

_Get Forest Clients by ID:_ Read the full list of forest clients. This operation will support paging. Note: FOM does not need the status code, but does need a boolean value representing whether or not the forest client is active.

