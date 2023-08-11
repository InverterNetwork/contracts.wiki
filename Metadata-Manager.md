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