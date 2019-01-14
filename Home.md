Welcome to the corda-playground wiki!

This page contains stuff to document and anything experienced when playing around.

## Design
A ContractState is the triangle >> patient, professional, custodian.
Multiple signing parties would suggest more than 1 piece of software per patient/professional

### Connecting Nuts to your Infra
Any updates to Nuts should not require any immediate updates from anybody running a Nuts node, this means a loose coupling is needed somewhere. Users of Nuts should not have to build Java Corda code! According to the corda docs, the webserver will be removed from the 'official' node. Any interaction must go through the RPC api. This means that the web api/event handling has to be done by a separate Java process. We will call it the bridge for now. The bridge will be deployed as part of the Nuts node. To get events out of the Nuts node to other backend services will start off with an ZeroMQ connection using the [Node-Coordination](http://zguide.zeromq.org/page:all#Node-Coordination) pattern. The REQ-REP part is for setting the start timestamp to start events from.

The bridge is a Java process (like Corda), eliminating the http REST server and using the ZeroMQ REQ-REP pattern saves us ~20mb of memory.

### PGO's

Although a patient may access its data, the PGO may not. So the PGO must also be added to the Consent record.

### States

Version Consent classes: ConsentV1, then make state and contract sub-classes. This is to make the classes sort of immutable so the serialised object will not break anywhere. (only adding with default values may work, but will it be functionally correct?)

### Transactions and multiple output states. 
In Corda, it is possible for a single flow/transaction to have multiple commands. Does this mean we can have a PGO command and a HC command and only synchronise these with the correct parties or have the PGO party ignore the HC command which has the BSN? It's worth to check since this would mean the PGO party really isn't storing any BSN's!

### Questions

- we have identities and nodes. When is a node part of a contract? Or do we only know the relationship between the two using the address book? Does Nuts automatically assign the correct Corda Party when the address book updates? So no new contract is needed? (just new signatures). Does a patient need to know the Parties behind the user? Explore using just identities in the contract, linking the identities to the node is part of the validation step of a node. Querying consent records does not give you the software-user link.
- some people will need more protection from random care providers gaining access. For example; politicians, TV personalities, singers, people charged with a crime, other famous people. In our model where doctors and nurses can add consent to give themselves access to a patient's medical data, it would only take one reporter with a medical license or one bribed nurse to leak a person's information. Suggestion: add a "mode" where someone can whitelist the people who can add consent (for example: only myself and my GP), with maybe an exception for emergency services.
- how to deal with unique constraints in a decentralised environment

## other

### References

- https://www.hl7.org/fhir/consent.html

### Cordapp

- contract id's must be fully qualified class names
- persisting Party objects in a contract might take a whole lot of disk space (250k a piece)

### Persistency

Persisting data to a local DB can help in integration with local services. Data is also stored in the vault. We'll have to find out if querying the vault directly (for the REST services on the node) has a negative effect on performance.

You can only query the vault on specific stuff present in the different interfaces (LinearState and such). This means that any user Identity must be persisted and can not be queried through a standard Vault query. Listing all states for a node can be queried through a standard VaultQuery. But this is of no use since the Vault will be multi-tenant. Only the custom persisted state variables give access to a specific tenant!

#### Shell commands

`flow start GiveAccess bsn: "1", agbCode: "2", customerCode: "NE0001", parties: [ "O=PartyA, L=London, C=GB", "O=PartyB, L=New York, C=US" ]`

`run vaultQuery contractStateType: nl.nuts.consent.state.ConsentState`

http://www.crashub.org/
http://www.crashub.org/1.3/reference.html#commands_as_script

In the future we can provide a couple of scripts so custom criteria queries can be used!
