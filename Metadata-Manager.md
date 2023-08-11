File: [MetadataManager.sol](https://github.com/InverterNetwork/inverter-contracts/blob/main/src/modules/MetadataManager.sol)

# Things to know

1. This module is used to manage(set and get) the metadata of three different entities:
  + Manager
  + Orchestrator
  + Member
2. The metadata is additional information about these entities used for initialization or for other auxiliary functionalities.
3. The metadata are defined as following:
  + ```solidity
    struct ManagerMetadata {
        string name;
        address account;
        string twitterHandle;
    }
    ```
  + ```solidity
    struct OrchestratorMetadata {
        string title;
        string descriptionShort;
        string descriptionLong;
        string[] externalMedias;
        string[] categories;
    }
    ```
  + ```solidity
    struct MemberMetadata {
        string name;
        address account;
        string url;
    }
    ```

# View Function(s)

## 1. **getManagerMetadata**

```solidity
function getManagerMetadata()
        external
        view
        returns (ManagerMetadata memory)
```

## 2. **getOrchestratorMetadata**

```solidity
function getOrchestratorMetadata()
        external
        view
        returns (OrchestratorMetadata memory)
```

## 3. **getTeamMetadata**

```solidity
function getTeamMetadata()
        external
        view
        returns (MemberMetadata[] memory)
```

# Write Function(s)

## 1. **init**

```solidity
function init(
        IOrchestrator orchestrator_,
        Metadata memory metadata,
        bytes memory configData
    ) external override(Module) initializer
```

## 2. **setManagerMetadata**

```solidity
function setManagerMetadata(ManagerMetadata calldata managerMetadata_)
        external
```

## 3. **setOrchestratorMetadata**

```solidity
function setOrchestratorMetadata(
        OrchestratorMetadata calldata orchestratorMetadata_
    ) public
```

## 4. **setTeamMetadata**

```solidity
function setTeamMetadata(MemberMetadata[] calldata teamMetadata_)
        external
```