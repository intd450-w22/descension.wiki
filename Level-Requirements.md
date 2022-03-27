### Scene Requirements 
Each level (scene) requires the ManagersPrefab which contains the follow managers:
- GameMangerPrefab
- SoundManagerPrefab
- FactManagerPrefab
- InventoryManagerPrefab
- DialogueManagerPrefab
- PickupSpawnerPrefab

These are located in `Assets/Prefab/GameManagers`

Additionally, for certain features to work the following must be added: 
- [NavigationMesh](https://github.com/intd450-w22/descension/wiki/AI-Navmesh-Setup-Steps-for-each-scene.) for Enemy pathfinding.
- an EventSystem to interact with any UI elements