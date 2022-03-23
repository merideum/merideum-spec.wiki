Contracts are immutable and reusable requests that are saved to the Merideum server. Contracts take in parameters and output a response.

# Parameters
Parameters can be passed to a contract and are a part of the request type declaration. Parameters can be any primitive type or `object`. Parameters are immutable.

```
contract(name: String, year: Int) {

}
```
Parameter order matters. If the order is incorrect, then the contract request will be rejected.

# Immutability
If a change must be pushed to a contract, then it is done with a new version. Consumers of the existing contract version will need to update to the new version.

`/merideum/contracts/a39decf3d34k9j3bd/versions/2`

# Federation
In a federated server, the `inject` declaration should include the group id to differentiate injectables with the same name:
```
contract {
    inject helloWorldService: org.merideum.HelloWorldService
    // ...
}
```