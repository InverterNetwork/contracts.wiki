File: [BountyManager.sol](https://github.com/InverterNetwork/inverter-contracts/blob/main/src/modules/logicModule/BountyManager.sol)

# Things to know

1. This is a module to manage bounties. 
2. This includes being able to add and edit bounties, and to be able to claim those bounties by valid contributors after verification by the `VerifyAdmin`.

# Modifiers

1. **onlyRole(uint8 roleId)**

```solidity
modifier onlyRole(uint8 roleId)
```

Uses the `IRoleAuthorizer` module's `isAuthorized` function to check if the caller is authorized.

2. **onlyClaimContributor(uint claimId)** 

```solidity
modifier onlyClaimContributor(uint claimId)
```

Only a valid claim contributor could call.

3. **validPayoutAmounts**

```solidity
modifier validPayoutAmounts(
        uint minimumPayoutAmount,
        uint maximumPayoutAmount
    )
```

Checks if the `minimumPayoutAmount` is non-zero and lesser than the `maximumPayoutAmount`.

4. **validBountyId**

```solidity
modifier validBountyId(uint bountyId)
```

Checks if `bountyId` already exists.

5. **validClaimId**

```solidity
modifier validClaimId(uint claimId)
```

Checks if `claimId` already exists.

# View Functions**

# Write Functions