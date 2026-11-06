# Crimson Desert — ESDF Keybinding Mod (v0.2 for Game Version 2.04.08)

This package rebinds Crimson Desert's internal keyboard configuration (`ui/inputmap.xml` and `ui/inputmap_common.xml`) from the default **WASD** layout to **ESDF**, shifting surrounding action, interaction, and menu navigation keys ergonomically around the home position.

---

## Changelog (v0.2)

* **Fixed `F` (Move Right) triggering Melee / Kick Attack (`FistAttack`) and saved-keybind overrides:**
  * In v0.1, `FistAttack` (`Key_Skill_14*`, `Key_KickAttack*`, `Key_FistAttack`, `Key_BlackWolf_Seal`), `Skill_4` (`w mouseL`), and `Skill_17` (`w mouseR`) in `ui/inputmap.xml` — as well as `Interaction1` (`InteractionX`), `Interaction2` (`InteractionA`), `GimmickLeft` (`GimmickInput_LT*`), `GimmickRight` (`GimmickInput_RT*`), and `GimmickOperation1` (`GimmickInput_X*`) in `ui/inputmap_common.xml` — still carried the `Name="OverrideKey"` (and `UseCustomization="True"`) attributes on their `<KeyboardMouse>` definitions.
  * At runtime, Crimson Desert loads the player's saved keybindings / default preset (`miscellaneous/inputPresetA.save`) and overwrites any `<KeyboardMouse Name="OverrideKey" .../>` entry back to its vanilla key (`FistAttack = f`, `Interaction1 = e`, `Interaction2 = r`, `GimmickLeft = q`, `GimmickRight = e`, `GimmickOperation1 = r`), while non-customizable movement (`MoveRight = f`) kept `F`.
  * **Fix in v0.2:** Removed `Name="OverrideKey"` (and `UseCustomization="True"` on `Key_Skill_14`) from those remapped `<KeyboardMouse>` elements in `ui/inputmap.xml` and `ui/inputmap_common.xml` so saved profiles/presets cannot overwrite the ESDF bindings (`W`, `A`, `Q`, `R`) at runtime.

---

## Core Key Remapping Summary

| Category / Function | Vanilla (WASD) | ESDF Mod | Notes |
| :--- | :---: | :---: | :--- |
| **Move Forward / Up** | `W` | **`E`** | Character movement, camera, menus, minigames, D-Pad Up |
| **Move Left** | `A` | **`S`** | Character movement, camera, menus, minigames, D-Pad Left |
| **Move Backward / Down** | `S` | **`D`** | Character movement, camera, menus, minigames, D-Pad Down |
| **Move Right** | `D` | **`F`** | Character movement, camera, menus, minigames, D-Pad Right |
| **Primary Interaction / Confirm** | `E` | **`A`** | Talk, pick up, use, wall cover, UI select/equip, minigame/QTE confirm |
| **Secondary Action (Combat & World)** | `F` | **`W`** | Kick / Fist Attack, Grab combos (`W + LMB/RMB`), Hang On, Black Wolf Seal |
| **Secondary Action (Menus & Housing)** | `F` | **`A`** / **`W`** | `A` for Use Item (`UseItem*`) and in menus where `W/R` is used for tabs/rotation; `W` elsewhere |
| **Paired Left / Right Controls** | `Q` / `E` | **`W` / `R`** | Menu sub-tabs, World Map zoom in/out, Housing rotate/room switch, Gimmick LT/RT, Photo Mode FOV |
| **Secondary World Interaction & Menu Actions** | `R` | **`Q`** | Interaction 2 (`InteractionA`), Gimmick X, World Map teleport/pin, Craft/Register/Preview, Photo capture |
| **Ranged Aim / Climb Hold (`SubAttack`)** | `Q` | **`Q`** | Kept on `Q` to avoid conflict with `W` (Kick/Fist Attack) |
| **Cancel / Dismount / Climb Drop (`Cancel`)** | `R` | **`R`** | Kept on `R` in `inputmap.xml` so it does not conflict with `Q` (`SubAttack` / `Key_Climb_Hold`) |

---

## Detailed Changes by File

### 1. `ui/inputmap.xml` (112 modified lines)

#### In-Game Key Customization Whitelist (`<AllowCustomizeInputKey>`)
* Replaced `e` and `f` with `w` and `a` in the customizable key list (`q w r t y u i o p ...` and `a g h j k l ...`), locking `E, S, D, F` as dedicated movement keys while allowing `W` and `A` to be rebound in the in-game settings menu.

#### Character Movement & Camera (`CameraMove` & `CharacterAction`)
* **Character & Analog Movement (`MoveUp`, `MoveDown`, `MoveLeft`, `MoveRight`, `MoveAnalog`):** `W, A, S, D` → `E, S, D, F`
* **Free Camera (`CameraMoveW/A/S/D` & `CameraMoveQ/E`):**
  * `W, A, S, D` → `E, S, D, F`
  * `Q, E` → `W, R`
* **Housing Camera (`Camera_Housing_MoveAnalog*`, `RemoteCatch_Housing_ControlCamera_UI`, `RemoteCatch_Housing_ControlDeatil_UI`, `Key_Housing_Detail_*`):** `W, A, S, D` → `E, S, D, F`
* **D-Pad & Directional Helpers (`Key_PadUp/Down/Left/Right`, `RemoteCatchDPad*Press`, `SubInteraction_Pad*`):** `W, A, S, D` → `E, S, D, F`
* **Dial & Book Controls (`Key_DialTurnL/Stop`, `Key_DialTurnR/Stop`, `Key_TurnPageForward`, `Key_BookClose`):** `A, D` → `S, F`

#### Combat & Character Actions (`CharacterAction`)
* **Fist Attack / Kick (`Key_Skill_14`, `Key_Skill_14_Start`, `Key_KickAttack*`, `Key_FistAttack`):** `F` → `W` *(with `Name="OverrideKey"` and `UseCustomization="True"` removed so saved presets cannot revert `W` to `F`)*
* **Wrestling / Grab Skills (`Key_Skill_4`, `Key_Skill_4_Start`, `Key_Skill_17`, `Key_Skill_17_Start`):**
  * `F + MouseL` → `W + MouseL` *(with `Name="OverrideKey"` removed)*
  * `F + MouseR` → `W + MouseR` *(with `Name="OverrideKey"` removed)*
* **Black Wolf Seal (`Key_BlackWolf_Seal`) & Ledge Hang (`Key_HangOn`):** `F` → `W` *(with `Name="OverrideKey"` removed on `Key_BlackWolf_Seal`)*
* **Wall Hide / Cover (`Key_WallHide`):** `E` → `A`
* **Super Jump (`Key_SuperJump`) & Remote Catch Swing (`Key_RemoteCatchSwing_KeyBoard`):** `R` → `Q`
* **Ranged Aim / Climb Hold (`SubAttack` SubGroup: `Key_SubAttack*`, `Key_Climb_Hold*`, `Key_ATAG_Aim*`, `Key_JustGuard_SubAttack`):** Kept on `Q`
* **Cancel / Dismount / Climb Drop (`Cancel` SubGroup: `Key_Cancel*`, `Key_Climb_End`, `Key_Mabongpa_Cancel`, `Key_BlackWolf_Cancel`, `Key_Interaction*`, `Key_RideOnOff`):** Kept on `R` to prevent collision with `SubAttack` (`Q`) in the `Action` conflict check group and during climbing.

#### Housing & Minigame Controls (`VHousing` & `CharacterAction`)
* **Rotate Object Left / Right (`VHousing_Rotate_Left_Released`, `VHousing_Rotate_Right_Released`, `RemoteCatch_Housing_ControlRotation_UI/Left/Right`):** `Q / E` → `W / R`
* **Switch Housing Room (`Key_Housing_SwitchHousingRoom`) & Pad Left/Right (`Key_PadLeftRight`):** `Q / E` → `W / R`
* **Delete / Push to Inventory (`VHousing_Selected_Delete_Released`, `Key_Housing_PushInventory`):** `F` → `A`
* **Open Housing Menu / Pull (`Key_Housing_OpenMenu`, `Key_Housing_Pull`):** `R` → `Q`
* **Minigame Action Keys (`Key_MiniGame_A`, `Key_MiniGame_X`, `Key_MiniGame_Y`):**
  * `Key_MiniGame_A`: `F` → `W`
  * `Key_MiniGame_X`: `E` → `A`
  * `Key_MiniGame_Y`: `R` → `Q`

---

### 2. `ui/inputmap_common.xml` (1,007 modified lines)

#### World Interactions & HUD (`KeyGuidePanel` & `QuickSlot`)
* **Interaction 1 (`InteractionX` — Talk, Pick Up, Use):** `E` → `A` *(with `Name="OverrideKey"` removed)*
* **Interaction 2 (`InteractionA`):** `R` → `Q` *(with `Name="OverrideKey"` removed)*
* **Interaction 3 (`InteractionY`):** `T` (unchanged)
* **Interaction 4 (`InteractionB`):** `G` (unchanged)
* **Wait / Secondary HUD Prompts (`WaitY`, `UiCommonY2`, `InteractionB2`):** `F` → `W`
* **HUD Confirm (`UiCommonA2`):** `E` → `A`
* **QuickSlot & Radial Tab Switching (`QuickSlotTabbarLeft2/Right2`, `InteractionY2`):** `Q / E` → `W / R`, `R` → `Q`

#### Gimmicks, QTEs & Minigames (`GimmickInput`, `QTEPanel`, `ArmWrestlingInput`, `FishingInput`, `RodeoInput`, `RockPaperSci`, `MiniGameInput`, `CardMiniGamePanel*`, `MiniGamePanel3`, `RecitalPanel`)
* **Directional / Stick / Rod / Note Lanes (`FishingRod`, `RodeoWresling`, `GimmickInput_DPad*`, `GimmickInput_LeftStick`, `QTEDPad*`, `NoteLane0..3`, `RecitalNoteLane0..3`):** `W, A, S, D` → `E, S, D, F` *(musical scale keys `RecitalC3..C4` and `FreeRecitalC..B` are preserved as piano layout)*
* **Gimmick Previous / Next (`GimmickLeft` / `GimmickRight` — `GimmickInput_LT*`, `GimmickInput_RT*`, `GimmickInput_LTRT`):** `Q / E` → `W / R` *(with `Name="OverrideKey"` removed)*
* **Gimmick Operation 1 (`GimmickOperation1` — `GimmickInput_X*`):** `R` → `Q` *(with `Name="OverrideKey"` removed)*
* **QTE & Minigame Buttons:**
  * Primary Action (`ArmWrestlingIncreaseStrength`, `RockPaperSciAPress`, `MiniGameInput_A*`, `QTEPadADown`, `CardMiniGameButtonA*`, `MiniGameWithActionButtonA*`): `E` → `A`
  * Left / Right Bumpers & Triggers (`QTEPadLeftDown/RightDown`, `QTEPadRTDown/LTDown`, `CardMiniGamePressLB/ButtonRB`): `Q / E` (and `Q / W`) → `W / R`
  * Secondary / Y / B Buttons (`RockPaperSciYPress`, `MiniGameInput_YRelease`, `QTEPadBDown`, `ArmWrestling_QTEPadADown`): `R` → `Q`
  * QTE Y Button (`QTEPadYDown`): `F` → `W`

#### Menus, Inventory, Crafting, World Map & Photo Mode (`UIMenuPanel`, `UiInputGroup`, `UIModalMessage`, `Worldmap*`, `CookingPanel`, `ItemEnchantPanel`, `ItemExtractPanel`, `ItemSocketPanel`, `CraftTransferPanel`, `WareHousePanel`, `NpcStore*`, `HorseStablePanel`, `MercenaryManageMentPanel`, `OperationManagementPanel`, `FarmManageMentPanel`, `PondManagementPanel`, `DyeViewInput`, `Install*`, `UIPhotoMode`, etc.)
* **All Menu / Grid / Map / Photo Camera Directional Navigation (`*MoveItemAxis*`, `WorldMapMove`, `PhotoModeCameraMove`, `InstallActorMove*`, `VHousing_CameraMove_UI`, `UpDownScroll*`, `DialogListUp/Down`, `EquipMoveItem*`, etc.):** `W, A, S, D` → `E, S, D, F`
* **All Paired Tab, Category, Option, Scroll, Zoom & FOV Controls (`Q / E` → `W / R`):**
  * Sub-menu / Tab navigation (`SubMenuMoveLeft/Right*`, `MenuMoveLeft2/Right2`, `SettingViewSubMenuMoveLeft/Right`, `OperationFilterHeaderTabbarLeft/Right`, `CookingSubGroupPrev/Next`, `ChangeFocusToLeft/Right*`, `RadialListPrevPage/NextPage`)
  * World Map zoom & tooltip scrolling (`WorldMapZoomIn/Out*`, `WorldMapZoom`, `WorldMapMoveScroll`, `WorldMapMoveItemFocus`, `FixTooltipMoveScroll`, `FixTooltipMoveStepScroll`, `ScrollGuide`, `HorseSkillMoveScroll`, `HorseStableSkillMoveScroll`)
  * Character / Option cycling & Housing rotation (`DyeChangePreOption/NextOption`, `EnchantChangePrevCharacter/NextCharacter`, `EnchantChangePreOption/NextOption`, `ExtractChangePreOption/NextOption`, `ModalStatusPreOption/NextOption`, `TransferViewRightStick`, `HousingSwitchRoom`, `VHousing_Legacy_ObjectRotate_UI`)
  * Photo Mode FOV (`PhotoModeCameraFovDown/Up`)
* **Menu Confirm & Equip Actions (`E` → `A`):**
  * `UiSelect*`, `UiCommonA`, `EquipItem`, `EquipUseItem`, `WeaponQuickSlotEquip`, `UseArtifact*`, `Confirm12`, `StartGame*`, `SaveGameData`, `LoadGameData`, `Retry*`, `UnInstall*`, `MoveWareHouseToVehicle`, `HorseStableEquipOpen`, `MercenaryEquip`, `FactionResearchSelect`, `ModalMoveItemAllSelect`, `ChangeStockList`, `DyeViewEquipmentConditionSetRB`
* **Item Usage & Secondary Menu Actions (`F` → `A` or `W`):**
  * `UseItem`, `UseItem2`, `UseItem5`, `UseItem6`, `UseItemSocket`: `F` → `A`
  * In menus where `W/R` is used for tab/scroll/zoom (`UIMenuPanel`, `UIModalMessage`, `HorseStablePanel`, `OperationManagementPanel`, `DyeViewInput`, `ItemEnchantPanel`, `InstallSelectPanelNoBlockLayer`, `CraftTransferPanel`, `CookingPanel`, `WorldmapFixTooltipPopUp`): `F` → `A` (no conflict with primary confirm, which uses `Space`)
  * In all other menus without `W/R` pairs (`InstallModeInput`, `InstallModePanel`, `InstallSelectPanel`, `UITitleView`, `UIMenuSubSettingPanel`, `WareHousePanel`, `MercenaryManageMentPanel`, `FactionResearchPanel`, `CharacterListPanel`, `WorldmapFilterGroupPopUp`): `F` → `W`
* **Tertiary / Special Menu Actions (`R` → `Q`):**
  * World Map actions (`WorldMapPinMarking*`, `WorldMapGoToPlayer`, `WorldMapFixTooltip`, `WorldMapTeleport`, `FixObserveNodeTooltip`, `FixTooltipTeleport`)
  * Inventory, Crafting & Store actions (`RegistItem*`, `LookItem*`, `InventoryChangeCompare`, `OpenCraftModal`, `EnchantStart*`, `Manufacture4`, `ShowItemDetail`, `StoreChangeCamera`, `NpcStore*WorldMapTradeFilter`, `TradeManagementMoveItemAll`, `TradeManagementSetWorldMapFilter`)
  * Management, Camp & System actions (`FireMercenary`, `MercenaryManagementSkillDetailOpen`, `ResetShipCrewMercenary`, `OperationSkillDetailOpen`, `HorseStableToggleInventory`, `FarmButcher`, `PondButcher`, `ManagementRemoveMercenary`, `InstallOpenMenu_UI`, `PhotoModeCapture`, `ReviveTown*`, `StartGameNewGamePlus`, `SubSettingViewUiCommonY`, `SettingViewUiCommonY`, `CrossSaveRefresh`, `CrossSaveAppleLogin`)
* **Cursor Mode & Debug Input (`CursorModeBlockLayer` & `DebugInput`):**
  * Added `<KeyboardMouse Key="f" Method="press"/>` to `CursorModeOffKeyList` so moving right (`F`) exits cursor mode just like `E, S, D`.
  * Remapped `Debug_W/A/S/D` to `E, S, D, F` and `Debug_Q/E` to `W, R`.
