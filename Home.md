- 구현목록

https://www.notion.so/Monster-In-Dungeon-2b33868819bd8054b73acf4cb7770dad?source=copy_link

- PM

https://docs.google.com/spreadsheets/d/1Pxx492ShtCMes-aSag2Kz1uVW0LkX-cJvCILTV1aCbY/edit?usp=sharing

- 노션

https://www.notion.so/IN-2ae78241b19b8075920bf27c94c423bc

- 발표자료

https://www.canva.com/design/DAG6cIfrjOM/aTlS-LNQFn96ElXskbCK1A/edit?ui=eyJBIjp7fX0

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