FOM
===

These requirements are driven by the FOM application, which is the first client of the forest client API. Note: FOM does not need the status code, but does need a boolean value representing whether or not the forest client is active.

**Required forest client data:**
* Client number (identifier)
* Client name
* Client type code
* Whether or not the client is active
* FOM only requires records where the forest client is NOT an individual

**Scenarios**

_Get Forest Client by ID:_ Given a specific forest client ID, return the forest client data. Note: FOM does not need the status code, but does need a boolean value representing whether or not the forest client is active.

_Get all non-individual Forest Clients:_ Read the full list of forest clients. This operation will support paging. Note: FOM does not need the status code, but does need a boolean value representing whether or not the forest client is active.

