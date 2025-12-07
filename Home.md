```
03_Scripts/
├── Core/
│   ├── ItemData/
│   │   └── ItemData.cs
│   ├── UI/
│   │   ├── BaseUI.cs
│   │   ├── ConfirmUI.cs
│   │   └── UIManager.cs
│   ├── UserData/
│   │   ├── IUserData.cs
│   │   ├── ItemDatabase.cs
│   │   ├── UserGoodsData.cs
│   │   ├── UserInventoryData.cs
│   │   ├── UserPlayerStatusData.cs
│   │   └── UserSettingsData.cs
│   ├── AudioManager.cs
│   ├── BootLoader.cs
│   ├── CSVReader.cs
│   ├── Enums.cs
│   ├── Logger.cs
│   ├── SingletonBehaviour.cs
│   ├── Structs.cs
│   ├── TutorialBehaviour.cs
│   └── Utils.cs
├── Managers/
│   ├── BattleManager.cs
│   ├── GameManager.cs
│   ├── InventoryManager.cs
│   ├── LobbyManager.cs
│   ├── TextManager.cs
│   ├── TitleManager.cs
│   └── UserDataManager.cs
└── Systems/
    ├── Battle/
    │   ├── Unit/
    │   │   ├── Enemy.cs
    │   │   ├── Player.cs
    │   │   └── Unit.cs
    │   ├── BattleFlowController.cs
    │   ├── BattleStateMachine.cs
    │   ├── Elements.cs
    │   ├── ITurnExecutor.cs
    │   ├── Skills.cs
    │   └── TurnExecutor.cs
    ├── Entities/
    │   ├── Camera/
    │   │   └── CameraController.cs
    │   ├── Items/
    │   │   └── Item.cs
    │   └── Player/
    │       ├── PlayerController.cs
    │       ├── PlayerInputLogger.cs
    │       └── PlayerInteraction.cs
    ├── Map/
    │   ├── BridgeTrigger.cs
    │   ├── MapData.cs
    │   ├── MapManager.cs
    │   ├── ObstacleTrigger.cs
    │   ├── PoisonArea.cs
    │   └── TownTrigger.cs
    └── Ui/
        ├── Controllers/
        │   ├── JoyStickController.cs
        │   ├── OptionController.cs
        │   └── ScreenFlash.cs
        ├── Screens/
        │   ├── BattleUIController.cs
        │   ├── TownUIManager.cs
        │   └── TutorialCanvas.cs
        └── Widgets/
            ├── HealthBar.cs
            ├── ItemSlot.cs
            └── Quest.cs
```