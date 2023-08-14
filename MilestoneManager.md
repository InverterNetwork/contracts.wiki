File: [MilestoneManager.sol](https://github.com/InverterNetwork/inverter-contracts/blob/main/src/modules/logicModule/MilestoneManager.sol)

## Things to know

1. This is a module to manage milestones for an orchestrator.
2. A milestone can exist in 4 different states:
   - `added`:
     The milestone got added to the contract.
   - `active`:
     When a milestone is started, it initiates payment orders to pay
     the orchestrator's contributors.
     A milestone is active, until either its duration is over or it's
     marked as completed.
   - `submitted`:
     An orchestrator contributor marks a milestone as submitted by
     submitting non-empty data that can be interpreted and evaluated
     by off-chain systems.
   - `completed`:
     After a milestone was submitted, it can be marked as completed.
     This marks the end of the milestone.

## Modifier(s)

**1. onlyContributor**

Modifier to ensure that the `msg.sender` is a valid contributor or not.

<br>

**2. validDuration(uint duration)**

Modifier to ensure that the duration is non-zero.

<br>

**3. validBudget(uint budget)**

This is a skeleton modifier and does not implement any checks. Added for ease of implementation for future contraints regarding the budget field.

<br>

**4. validTitle(string memory title\_)**

Modifier to ensure that the `title_` string is non-empty.

<br>

**5. validDetails(string memory details)**

Modifier to ensure that the `details` string is non-empty.

<br>

**6. validSubmissionData(bytes calldata submissionData)**

Modifier to ensure that the `submissionData` is non-empty

<br>

**7. validId(uint id)**

Modifier to ensure that the given `id` is valid and not already taken up.

<br>

**8. onlyConsecutiveMilestones(uint prevId, uint id)**

Modifier to ensure provided IDs are of consecutive milestones in the list of milestones

## View Function(s)

**1. getMilestoneInformation**

```solidity
function getMilestoneInformation(uint id) external view returns (Milestone memory);
```

This function returns the milestone instance with id `id`. Function reverts in case `id` is invalid.

**Parameters**

`uint id` -> The id of the milestone to return.

**Return Data**

1. Milestone with id `id`.

<br>

**2. listMilestoneIds**

```solidity
function listMilestoneIds() external view returns (uint[] memory);
```

This function returns total list of milestone ids. The list is in ascending order.

**Return Data**

1. List of milestone ids.

<br>

**3. getActiveMilestoneId**

```solidity
function getActiveMilestoneId() external view returns (unit);
```

This function returns the current active milestone's id. It will revert in case there is no active milestone.

**Return Data**

Current active milestone id.

<br>

**4. hasActiveMilestone**

```solidity
function hasActiveMilestone() external view returns (bool);
```

This function returns whether there exists a current active milestone.

**Return Data**

True if the current active milestone exists, false otherwise.

<br>

**5. isNextMilestoneActivatable**

```solidity
function isNextMilestoneActivatable() external view returns (bool);
```

This function returns whether the next milestone is activatable.

**Return Data**

True if the next milestone is activatable, false otherwise.

<br>

**6. isExisitingMilestoneId**

```solidity
function isExistingMilestoneId(uint id) external view returns (bool);
```

This function returns whether a milestone with id `id` exists.

**Return Data**

True if milestone with id `id` exists, false otherwise.

<br>

**7. getPreviousMilestoneId**

```solidity
function getPreviousMilestoneId(uint id) external view returns (uint prevId);
```

This function fetches the id of the previous milestone in the list and reverts if `id` invalid.
This function should ideally be called from the front-end or from any off-chain source since running this on-chain would result in a lot of gas consumption owing to O(n) runtime.

**Parameters**

1. `uint id` -> The id of which the previous element in the list should be found.

**Return Data**

1. The id of the previous milestone.

## Write Function(s)

**1. addMilestone**

```solidity
function addMilestone(uint duration,uint budget,string memory title,string memory details) external returns (unit);
```

This function adds a new milestone and is only callable by authorized addresses. Reverts if an argument invalid.

**Parameters**

1. `uint duration` -> duration The duration of the milestone.
2. `uint budget` -> budget The budget for the milestone.
3. `string title` -> title The milestone's title.
4. `string details` -> details The milestone's details.

**Return Data**

The newly added milestone's id.

<br>

**2. removeMilestone**

```solidity
function removeMilestone(uint prevId, uint id) external;
```

This function removes a milestone. Only callable by authorized addresses and reverts if id invalid, milestone is active, milestone already completed or milestone ids not consecutive in list.

**Parameters**

`uint prevId` -> The previous milestone's id in the milestone list
`uint id` -> The milestone's id to remove.

## 3. **startNextMilestone**

```solidity
function startNextMilestone() external;
```

The function starts the next milestones and creates the payment orders to pay contributors. It reverts if next milestone is not activatable or orchestrator's contributor list is empty or in case the token amount to pay the contributors can not be fetched from the orchestrator. Only callable by authorized addresses.

<br>

**4. updateMilestone**

```solidity
function updateMilestone(uint id,uint duration,uint budget,string memory details) external;
```

This function updates a milestone's informations. Only callable by authorized addresses and reverts if an argument invalid or milestone already started.

> NOTE: The manager can also update the milestone.

**Parameters**

1. `uint id` -> The milestone's id.
2. `uint duration` -> The duration of the milestone.
3. `uint budget` -> The budget for the milestone.
4. `string details` -> The milestone's details.

<br>

**5. submitMilestone**

```solidity
function submitMilestone(uint id, bytes calldata submissionData) external;
```

This function submits a milestone. Only callable by addresses holding the contributor role and everts if id invalid, milestone not yet started, or milestone is already completed.

**Parameters**

1. `uint id` -> The milestone's id.
2. `bytes submissionData` -> Represents the data that is accompanied when a milestone is submitted. A Milestone is interpreted as being submitted when the submissionData bytes array is not empty. Note that only accounts holding the `{CONTRIBUTOR_ROLE()}` can set submittedData and therefore submit milestones.

<br>

**6. completeMilestone**

```solidity
function completeMilestone(uint id) external;
```

This function helps complete a milestone. Only callable by authorized addresses. Reverts if `id` is invalid or milestone not yet submitted.

**Parameters**

1. `uint id` -> The milestone's id.

<br>

**7. declineMilestone**

```solidity
function declineMilestone(uint id) external;
```

This function is used to decline a submitted milestone. Only callable by authorized addresses. Reverts if id invalid, milestone not yet submitted, or milestone already completed.

> NOTE: This function deletes the existing submission and marks the milestone as `unsubmitted` again

**Parameters**

1. `uint id` -> The milestone's id.

<br>

**8. updateMilestoneUpdateTimelock**

```solidity
function updateMilestoneUpdateTimelock(uint _newTimelock) external onlyAuthorized()
```

This function is used to update the `_milestoneUpdateTimelock` which is set to `3 days` by default. The `_milestoneUpdateTimelock` is the allowed time gap between updating a milestone and starting it.

This function can only be called by authorized addresses.

**Parameters**

1. `uint _newTimelock` -> The new value for `_milestoneUpdateTimelock`