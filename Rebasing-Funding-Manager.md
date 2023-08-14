File: [RebasingFundingManager.sol](https://github.com/InverterNetwork/inverter-contracts/blob/main/src/modules/fundingManager/RebasingFundingManager.sol)

# Things to know

1. The `RebasingFundingManager` is a `Module` contract that also extends the `ElasticReceiptToken`(Upgradable) contract.
2. The *Elastic Receipt Token* is a rebase token that continuously syncs the token supply with a supply target.
3. The downstream contract can mint and burn tokens to addresses with the assumption that the supply target changes precisely by the number of tokens minted/burned.

# Modifiers

## 1. **validAddress**

```solidity
modifier validAddress(address to)
```

This modifier checks if the given address is valid or not. The definition of valid is that the given address should neither be `address(0)` nor the address of the `RebasingFundingManager` itself.

# View Functions

## 1. **token**

```solidity
function token() public view returns (IERC20)
```

Returns the ERC20 token being used as the orchestrator token. This token will be used for the funding in the entire workflow managed by the particular orchestrator.

### Return Data

1. IERC20: {IERC20} Instance of the token being used as the orchestrator token.

# Write Functions

## 1. **init**

```solidity
function init(
        IOrchestrator orchestrator_,
        Metadata memory metadata,
        bytes memory configData
    ) external override(Module)
```

### Parameters

1. IOrchestrator orchestrator_:
2. Metadata metadata:
3. bytes configData:

## 2. **deposit**

```solidity
function deposit(uint amount) external;
```

### Parameters

1. uint amount:

## 3. **depositFor**

```solidity
function depositFor(address to, uint amount) external;
```

### Parameters

1. address to:
2. uint amount:

## 4. **withdraw**

```solidity
function withdraw(uint amount) external;
```

### Parameters:

1. uint amount:

## 5. **withdrawTo**

```solidity
function withdrawTo(address to, uint amount) external;
```

### Parameters:

1. address to:
2. uint amount:

## 6. **transferOrchestratorToken**

```solidity
function transferOrchestratorToken(address to, uint amount) external;
```

### Parameters

1. address to:
2. uint amount: