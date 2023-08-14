This contains documentation about contracts related to the modules.

## Contents

- **[Module](https://github.com/InverterNetwork/inverter-contracts/wiki/Module)**
  - The base contract for modules
- **[MilestoneManager](https://github.com/InverterNetwork/inverter-contracts/wiki/MilestoneManager)**
  - A module to manage milestones for a proposal
- **[PaymentClient](https://github.com/InverterNetwork/inverter-contracts/wiki/PaymentClient)**
  - A mixin that enables modules to create payment orders that are processable by the `IPaymentProcessor`
- **[SimplePaymentProcessor](https://github.com/InverterNetwork/inverter-contracts/wiki/SimplePaymentProcessor)**
  - A module to process payment orders from other modules
- **[SingleVoteGovernance](https://github.com/InverterNetwork/inverter-contracts/wiki/SingleVoteGovernance)**
  - An implementation of a governance module with a single-vote system
- **[RoleAuthorizer](https://github.com/InverterNetwork/inverter-contracts/wiki/Role-Authorizer)**
  - The Role Authorizer module is a governance module that provides the option to modules to use self-governance and define custom roles or use the role structure of the orchestrator itself.
- **[TokenGatedRoleAuthorizer](https://github.com/InverterNetwork/inverter-contracts/wiki/Token-Gated-Role-Authorizer)**
  - This Module expands on the RoleAuthorizer by adding the possibility to set a role as "Token-Gated". Instead of whitelisting a user address, the whitelisted addresses will correspond to a token address, and on authorization the contract will check on ownership of one of the specified tokens.
- **[RebasingFundingManager](https://github.com/InverterNetwork/inverter-contracts/wiki/Rebasing-Funding-Manager)**
  - The Rebasing Funding Manager is a module in the form of a Rebasing ERC20 token, that accepts deposits of the Orchestrator tokens and maintains internal accounting while syncing it with the orchestrator token supply.
- **[BountyManager](https://github.com/InverterNetwork/inverter-contracts/wiki/Bounty-Manager)**
  - A module to manage bounties. This includes being able to add and edit bounties, and to be able to claim those bounties by valid contributors after verification by the `VerifyAdmin`. 
- **[RecurringPaymentManager](https://github.com/InverterNetwork/inverter-contracts/wiki/Recurring-Payment-Manager)**
  - A logic module to create recurring payment orders and process them using the payment processor of choice. Enables epoch-based payment order vesting, where all previously valid vested payment orders can be triggered entirely or selectively.
- **[StreamingPaymentProcessor](https://github.com/InverterNetwork/inverter-contracts/wiki/Streaming-Payment-Processor)**
  - A module to process payment orders from other modules. This module enables the linear vesting curve. 
- **[MetadataManager](https://github.com/InverterNetwork/inverter-contracts/wiki/Metadata-Manager)**
  - The `MetadataManager` is used to set the metadata for the `orchestrator`, `team`, and `manager`.
