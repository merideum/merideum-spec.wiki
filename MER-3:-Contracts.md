Contracts are immutable and reusable requests that are saved to the Merideum server. Contracts take in parameters and output a response.

# Parameters
Parameters can be passed to a contract and are a part of the request type declaration. Parameters can be any built-in type (`int`, `list`, `object`, etc.). Parameters are immutable and can be nullable.

```
contract(name: string, year: int) {
    output name
}
```
Parameter order matters. If the order is incorrect, then the contract request will fail with a syntax error.

Parameters are passed in the Request Body of the call to the contract in json:
```json
{
    "parameters": {
        "name": "Bob",
        "year": 2022
    }
}
```

# Steps
Each statement within a contract is a "step". The Merideum server enforces a configurable step limit to prevent infinite loops and keep contracts within reasonable sizes.

# Immutability
If a change must be pushed to a contract, then it is done with a new version. Consumers of the existing contract version will need to update to the new version.

`/merideum/contracts/a39decf3d34k9j3bd/versions/2`

If the contract is called without a version (`/merideum/contracts/a39decf3d34k9j3bd`) then the latest will be used.

# Federation
In a federated server, the `inject` declaration should include the group id to differentiate dependencies with the same name:
```
contract {
    inject helloWorldService: org.merideum.HelloWorldService
    // ...
}
```