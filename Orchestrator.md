File: [Orchestrator.sol](https://github.com/InverterNetwork/inverter-contracts/blob/main/src/orchestrator/Orchestrator.sol)

# Things to know

1. An orchestrator contract, orchestrates the logic, interactions and fundings between different inverter modules to run your customized workflows.
2. An orchestrator is composed of a funding mechanism ([FundingManager.sol](https://github.com/InverterNetwork/inverter-contracts/blob/main/src/modules/fundingManager/RebasingFundingManager.sol)) and a set of modules ([ModuleManager.sol](https://github.com/InverterNetwork/inverter-contracts/blob/main/src/proposal/base/ModuleManager.sol)).
3. Each orchestrator has a unique ID, assigned to it by the `OrchestratorFactory`.
4. The token being accepted for funding cannot be changed and is set during initialization.
5. Authorizations are done via an `IAuthorizer` instance. This is also static and cannot be changed, once set.
6. Payments, which will be initiated by modules, are processed via a non-changeable `{IPaymentProcessor}` instance.

# Modifier(s)

## 1. **onlyAuthorized**

```solidity
modifier onlyAuthorized()
```

1. Modifier to guarantee function is only callable by authorized address.

## 2. **onlyAuthorizedOrManager**

```solidity
modifier onlyAuthorizedOrManager()
```

1. Modifier to guarantee function is only callable by authorized addresses.
2. Uses the IAuthorizer module to check authorized addresses.

> **NOTE:** In the future, the `Ownable` import may be removed and we can rely on `IAuthorizer` to validate owners.

# View Function(s)

## 1. **version**

`function version() external pure returns (string memory)`

Returns the version of the proposal instance.

### Return Data:

1. string: Returned string represents the current version of the `Orchestrator`.

> **NOTE:** Default Orchestrator returns a hardcoded `1` for this function.

## 2. **manager**

`function manager() public view override (OwnableUpgradeable, IOrchestrator) returns (address)`

Returns the manager of the Proposal.

### Return data:

1. address: Address of the manager of the Orchestrator. Currently returns the owner only.

## 3. **owner**

## 4. **token**

## 5. **orchestratorId**

## 6. **fundingManger**

## 7. **authorizer**

## 8. **paymentProcessor**

## 9. **findModuleAddressInOrchestrator**

## 10. **verifyAddressIsPaymentProcessor**

## 11. **verifyAddressIsRecurringPaymentManager**

## 12. **verifyAddressIsMilestoneManager**

## 13. **verifyAddressIsFundingManager**

## 14. **verifyAddressIsAuthorizerModule**

# Write Function(s)

**1. init**

```solidity
function init( uint proposalId_, address manager_, IERC20 token_, address[] calldata modules, IAuthorizer authorizer_, IPaymentProcessor paymentProcessor_ ) external override (IProposal) initializer
```

1. This function is used to initialize a proposal including the manager, Module Manager, Contribution Manager and Funding Vault.
2. The `proposalID` and `token` is set.
3. The Authorizer and the Payment Processor modules are added to the Proposal.

**Parameters**

1. `uint proposalId_` -> An unsigned integer that will be used as the ID of the proposal being created
2. `address manager_` -> Address of the manager of the proposal
3. `IERC20 token_` -> `IERC20` instance of the token which will be used for funding
4. `address[] modules` -> Array of addresses of modules which will be used in the proposal being created
5. `IAuthorizer authorizer_` -> `IAuthorizer` instance of the authorizer module which will be used for access control in the Proposal being created
6. `IPaymentProcessor paymentProcessor_` -> `IPaymentProcessor` instance of the payment processor module which will be used to handle all aspects of payments in the proposal being created.

<br>

**2. executeTx**

```solidity
function executeTx(address target, bytes memory data) external onlyManagerOrAuthorized returns (bytes memory)
```

Executes a call on target `target` with call data `data`. This function is only callable by authorized caller and **will revert** if the transaction fails.

**Parameters**

1. `address target` -> The address to call
2. `bytes data` -> Calldata that will be used in the call

**Return Data**

1. `bytes` -> The return data of the call made in the function `executeTx`.