File: [StreamingPaymentProcessor.sol](https://github.com/InverterNetwork/inverter-contracts/blob/main/src/modules/paymentProcessor/StreamingPaymentProcessor.sol)

# Things to know

1. This is another type of payment processor, that is used to process pre-existing payment orders.
2. It enables **Linear Vesting Curve**.
3. The payment module handles the money flow to the paymentReceivers (e.g. how many tokens are sent to which paymentReceiver at what time).
4. Concurrent streaming allows for several active vestings per destination address.

# Modifiers

1. **onlyModule**

```solidity
modifier onlyModule()
```

Checks whether the caller is an active module or not.

2. **validClient**

```solidity
modifier validClient(IERC20PaymentClient client)
```

Checks whether the client is calling for itself. The PaymentManager cannot call on other client's orders.

3. **activePaymentReceiver**

```solidity
modifier activePaymentReceiver(address client, address paymentReceiver) 
```

Checks whether the `paymentReceiver` actually has something remaining to be claimed or not.

# View Functions

## 1. **isActivePaymentReceiver**

```solidity
 function isActivePaymentReceiver(address client, address paymentReceiver)
        external
        view
        returns (bool);
```

Tells whether a paymentReceiver has any pending payments for a particular client. This function is for convenience and can be easily figured out by other means in the codebase.

### Parameters

1. address client: Address of the payment client
2. address paymentReceiver: Address of the paymentReceiver

### Return Data 

1. bool: Whether paymentReceiver has pending payments or not.

## 2. **startForSpecificWalletId**

```solidity
function startForSpecificWalletId(
        address client,
        address paymentReceiver,
        uint walletId
    ) external view returns (uint);
```

Getter for the start timestamp of a particular payment order with id = walletId associated with a particular paymentReceiver. 

### Parameters

1. address client: address of the payment client
2. address paymentReceiver: PaymentReceiver's address.
3. uint walletId: Id of the wallet for which start is fetched

## 3. **dueToForSpecificWalletId**

```solidity
function dueToForSpecificWalletId(
        address client,
        address paymentReceiver,
        uint walletId
    ) external view returns (uint);

```

Getter for the vesting dueTo timestamp of a particular payment order with id = walletId associated with a particular paymentReceiver

### Parameters

1. address client: address of the payment client
2. address paymentReceiver: PaymentReceiver's address.
3. uint walletId: Id of the wallet for which start is fetched

## 4. **releasedForSpecificWalletId**

```solidity
function releasedForSpecificWalletId(
        address client,
        address paymentReceiver,
        uint walletId
    ) external view returns (uint);
```

Getter for the number of tokens already released for a particular payment order with id = walletId associated with a particular paymentReceiver

### Parameters

1. address client: address of the payment client
2. address paymentReceiver: PaymentReceiver's address.
3. uint walletId: Id of the wallet for which start is fetched

## 5. **vestedAmountForSpecificWalletId**

```solidity
function vestedAmountForSpecificWalletId(
        address client,
        address paymentReceiver,
        uint timestamp,
        uint walletId
    ) external view returns (uint);
```

Calculates the number of tokens that have already vested for a particular payment order with id = walletId associated with a particular paymentReceiver.

### Parameters

1. address client: address of the payment client
2. address paymentReceiver: PaymentReceiver's address.
3. uint timestamp: the time upto which we want the vested amount
4. uint walletId: Id of the wallet for which start is fetched

## 6. **releasableForSpecificWalletId**

```solidity
function releasableForSpecificWalletId(
        address client,
        address paymentReceiver,
        uint walletId
    ) external view returns (uint);

```

Getter for the amount of releasable tokens for a particular payment order with id = walletId associated with a particular paymentReceiver.

### Parameters

1. address client: address of the payment client
2. address paymentReceiver: PaymentReceiver's address.
3. uint walletId: Id of the wallet for which start is fetched

## 7. **unclaimable**

```solidity
function unclaimable(address client, address paymentReceiver)
        external
        view
        returns (uint);

```

Getter for the amount of tokens that could not be claimed.

### Parameters

1. address client: address of the payment client
2. address paymentReceiver: PaymentReceiver's address.

## 8. **viewAllPaymentOrders**

```solidity
function viewAllPaymentOrders(address client, address paymentReceiver)
        external
        view
        returns (VestingWallet[] memory);
```

See all active payment orders for a paymentClient associated with a particular paymentReceiver. The paymentReceiver must be an active paymentReceiver for the particular payment client

### Parameters

1. address client: address of the payment client
2. address paymentReceiver: PaymentReceiver's address.

# Write Functions

## 1. **init**

```solidity
function init(
        IOrchestrator orchestrator_,
        Metadata memory metadata,
        bytes memor
    ) external override(Module) initializer
```

## 2. **claimAll**

```solidity
function claimAll(IERC20PaymentClient client) external;
```

## 3. **claimForSpecificWalletId**

```solidity
function claimForSpecificWalletId(
        IERC20PaymentClient client,
        uint walletId,
        bool retryForUnclaimableAmounts
    ) external;
```

## 4. **processPayments**

```solidity
function processPayments(IERC20PaymentClient client) external;
```

Processes all payments from an {IERC20PaymentClient} instance.

### Parameters

1. IERC20PaymentClient client: The {IERC20PaymentClient} instance to process its to payments

## 5. **cancelRunningPayments**

```solidity
function cancelRunningPayments(IERC20PaymentClient client) external;
```

### Parameters

1. IERC20PaymentClient client: The {IERC20PaymentClient} instance to process its to payments

Cancels all unfinished payments from an {IERC20PaymentClient} instance.

## 6. **removeAllPaymentReceiverPayments**

```solidity
function removeAllPaymentReceiverPayments(
        IERC20PaymentClient client,
        address paymentReceiver
    ) external;
```

## 7. **removePaymentForSpecificWalletId**

```solidity
function removePaymentForSpecificWalletId(
        IERC20PaymentClient client,
        address paymentReceiver,
        uint walletId,
        bool retryForUnclaimableAmounts
    ) external;
```