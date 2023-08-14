File: [RoleAuthorizer.sol](https://github.com/InverterNetwork/inverter-contracts/blob/main/src/modules/authorizer/RoleAuthorizer.sol)

# Things to know

1. Core roles for a orchestrator are `OWNER` and `MANAGER`. 
2. They correspond to uint8(0) and uint(1) respectively.
3. Orchestrator owner can register more global roles using numbers after uint(1). They'll need to go through the DEFAULT_ADMIN_ROLE for this.

# Modifiers

## 1. **onlyModule**

```solidity
modifier onlyModule(address module)
```

Verifies that the caller is an active module

## 2. **onlySelfManaged**

```solidity
modifier onlySelfManaged()
```

Verifies that the calling module has turned on self-management

## 3. **notLastOwner**

```solidity
modifier notLastOwner(bytes32 role)
```

Verifies that the owner being removed is not the last one.

# View Functions

## 1. **isAuthorized**

```solidity
function isAuthorized(uint8 role, address who)
        external
        view
        returns (bool);
```

# Write Functions

## 1. **init**

```solidity
function init(
        IOrchestrator orchestrator_,
        Metadata memory metadata,
        bytes memory configData
    ) external override initializer
```

## 2. **generateRoleId**

```solidity
function generateRoleId(address module, uint8 role)
        external
        returns (bytes32);
```

## 3. **toggleModuleSelfManagement**

```solidity
function toggleModuleSelfManagement() external;
```

## 4. **grantRoleFromModule**

```solidity
function grantRoleFromModule(uint8 role, address target) external;
```

## 5. **revokeRoleFromModule**

```solidity
function revokeRoleFromModule(uint8 role, address target) external;
```

## 6. **transferAdminRole**

```solidity
function transferAdminRole(bytes32 roleId, bytes32 newAdmin) external;
```

## 7. **burnAdminRole**

```solidity
function burnAdminRole(uint8 role) external;
```