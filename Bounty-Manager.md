File: [BountyManager.sol](https://github.com/InverterNetwork/inverter-contracts/blob/main/src/modules/logicModule/BountyManager.sol)

# Things to know

1. This is a module to manage bounties. 
2. This includes being able to add and edit bounties, and to be able to claim those bounties by valid contributors after verification by the `VerifyAdmin`.
3. Here are valid roles in this module: `BountyAdmin`, `ClaimAdmin` and `VerifyAdmin`.
4. Also, here are some important structs, that you should know:
   
  + ```solidity
    struct Bounty {
        /// @dev Minimum amount of tokens that can be paid out upon fulfillment of the bounty
        uint minimumPayoutAmount;
        /// @dev Maximum amount of tokens that can be paid out upon fulfillment of the bounty
        uint maximumPayoutAmount;
        /// @dev Arbitrary data to store Bounty details if necessary.
        ///      CAN be empty.
        bytes details;
        /// @dev Id that claimed the bounty
        ///      A Bounty is claimed if a Claim got acknowledged by a Verifier
        uint claimedBy;
    }
    ```
  
+ 
  ```solidity
     struct Contributor {
        /// @dev The contributor's address.
        address addr;
        /// @dev The amount of tokens the Contributor gets upon claimng the bounty
        uint claimAmount;
    }
   ```
  
+ 
   ```solidity
     struct Claim {
        uint bountyId;
        /// @dev The contributors of the claim
        ///      MUST not be empty
        Contributor[] contributors;
        /// @dev Arbitrary data to store Claim details if necessary.
        ///      CAN be empty.
        bytes details;
    }
   ```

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

# View Functions

# Write Functions