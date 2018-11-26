Welcome to the corda-playground wiki!

This page contains stuff to document and anything experienced when playing around.

### References

- https://www.hl7.org/fhir/consent.html

### Cordapp

- contract id's must be fully qualified class names

#### Shell commands

`flow start GiveAccess bsn: "1", agbCode: "2", customerCode: "NE0001", parties: [ "O=PartyA, L=London, C=GB", "O=PartyB, L=New York, C=US" ]`
`run vaultQuery contractStateType: nl.nuts.consent.state.ConsentState`
