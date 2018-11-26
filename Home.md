Welcome to the corda-playground wiki!

This page contains stuff to document and anything experienced when playing around.

### References

- https://www.hl7.org/fhir/consent.html

### Cordapp

- contract id's must be fully qualified class names
- persisting Party objects in a contract might take a whole lot of disk space (250k a piece)

### Persistency

Persisting data to a local DB can help in integration with local services. Data is also stored in the vault. We'll have to find out if querying the vault directly (for the REST services on the node) has a negative effect on performance.

#### Shell commands

`flow start GiveAccess bsn: "1", agbCode: "2", customerCode: "NE0001", parties: [ "O=PartyA, L=London, C=GB", "O=PartyB, L=New York, C=US" ]`

`run vaultQuery contractStateType: nl.nuts.consent.state.ConsentState`
