# Crimson Desert — ESDF Keybinding Mod (v0.8 for Game Version 2.07.03)

This package rebinds Crimson Desert's internal keyboard configuration (`ui/inputmap.xml` and `ui/inputmap_common.xml`) from the default **WASD** layout to **ESDF**, shifting surrounding action, interaction, and menu navigation keys ergonomically around the home position.

---

## Changelog

### v0.8 (Game Version 2.07.03)
* **Remapped Axiom Force Kuku Container storage (`Key_BlackWolf_Seal`) from `F` / `W` to `A` (`ui/inputmap.xml`):**
  * Changed `<Input Name="Key_BlackWolf_Seal">` (`봉인술` — storing storable objects grabbed via Axiom Force into the Kuku container) from `Key="w"` (vanilla `Key="f"`) to **`Key="a"`**.
  * Decoupled `Key_BlackWolf_Seal` from `<SubGroup Name="FistAttack">` by commenting out `<Input Name="Key_BlackWolf_Seal"/>` and adding an unused `<Input Name="Key_FistAttack_Dummy"/>` placeholder so `<SubGroup Name="FistAttack">` remains valid and non-empty without allowing saved presets (`miscellaneous/inputPresetA.save`, where `FistAttack` is stored as `F`) to overwrite `Key_BlackWolf_Seal` back to `F` (Move Right) at runtime.

### v0.7 (Game Version 2.07.03)
* **Updated for Game Version `2.07.03`:**
  * Verified no vanilla changes in `ui/inputmap.xml` or `ui/inputmap_common.xml` compared to `2.07.00`.
* **Inverted Y-axis for Axiom Force object manipulation (`ui/inputmap.xml`):**
  * Changed `AnalogScaleY` on `<Input Name="RemoteCatch_ControlPosition">` (`mouseDelta`) from `"-1.000000"` to `"1.000000"`, since the game's global Invert Y Axis option does not apply to Axiom Force (`섭리의 힘`) object control.
  * Left `<GamePad Key="rightstick" Method="analog"/>` unchanged (no `AnalogScaleY` override).

### v0.6 (Game Version 2.07.00)
* **Updated for Game Version `2.07.00`:**
  * Merged `2.07.00` updates in `ui/inputmap.xml`:
    * Added `<InputGroup Name="IslandHousing">` (`mouseL`, `mouseM`, `1`, `2`, `3`, `tab`, `escape` — no ESDF remapping needed).
    * Added `VHousing_FillPath_DownOnce` (`buttonX`): remapped `E` → `Q` (avoids conflicts with `E` camera movement, `A` delete, and `W`/`R` rotation in Housing mode).
    * Removed `Key_Housing_FillPath` (replaced by `VHousing_FillPath_UI` in `inputmap_common.xml`).
    * Moved underwater swimming inputs (`Key_SwimUnderWater_Accelerate*`, `Key_SwimUnderWater_MoveUp`, `Key_SwimUnderWater_MoveDown`) into `<SubGroupForPad Name="Run">`, `<SubGroupForPad Name="Jump">`, and `<SubGroupForPad Name="Evade">`.
    * Updated commented-out `SwimUnderWater` subgroup blocks (`UIName`/`UIDesc` `하강` → `잠수/하강`).
  * Merged `2.07.00` updates in `ui/inputmap_common.xml`:
    * Added `<IslandHousing/>` layer.
    * Added `MiniGameInput_APress`, `MiniGameInput_ARelease` to `Key_ButtonA_SubGroup_Common`, `MiniGameInput_BRelease` to `Key_ButtonB_SubGroup_Common`, and `Name="OverridePadKey"` on their `<GamePad>` entries (keeping mod keyboard `A` / `escape` bindings).
    * Updated `UIHudPanelOpenMenu` layer (`UIHud_3` → `UIHud_2`).
    * Removed `<InputGroup Name="DialogKnowledgeShortCut">`.
    * Added `VHousing_FillPath_UI` (`lshift mouseL` / `buttonLB buttonA`, `downonce`).
* **Restored UTF-8 BOM (`\xef\xbb\xbf`)** on both `ui/inputmap.xml` and `ui/inputmap_common.xml` (was missing in `2.06.00`).

### v0.6 (Game Version 2.06.00)
* **Updated for Game Version `2.06.00`:**
  * Merged `2.06.00` updates in `ui/inputmap.xml`:
    * Added `Key_SwimUnderWater_Accelerate_Once` and `Key_SwimUnderWater_Accelerate_Press` to `<SubGroup Name="Run">`.
    * Added `VHousing_EditAction_Undo` (`Ctrl+Z`), `VHousing_EditAction_Redo` (`Ctrl+Y`), `VHousing_PaintFillModeChange` (`End`), `Key_Housing_FillPath` (`LShift + LMB`), `Key_Housing_ChangeBrushSize` (`End`), and updated `Key_Housing_DemolishPath` gamepad binding (`padR` → `padL`).
    * Added `Key_MiniGame_Press_X` and `Key_MiniGame_Release_X`: remapped `E` → `A` (matching `Key_MiniGame_X`).
  * Merged `2.06.00` updates in `ui/inputmap_common.xml`:
    * Updated `KeyGuidePanel` layer (`LayerName="UIHud_4"` → `LayerName="UIHud_3"`), added `InteractionDpadDown` press/release bindings (`B`), and added `InspectorModeMove`, `InspectorModeChangeAxis` (`Shift`), and `InteractionInspectorDummy`.
    * Added `Interaction1..4` in `KeyGuidePanel`: remapped `Interaction1` (`E` → `A`), kept `Interaction2` (`T`), `Interaction3` (`R`, matching `InteractionA` to avoid `SubAttack` on `Q`), and `Interaction4` (`G`).
    * Added `OperationComplete` and `FixTooltipOperationComplete` (`buttonY`): remapped `R` → `Q`.
    * Added `HousingRegisterObject` (`U`), `VHousing_PaintFillModeChange_UI` (`End`), `HousingDemolishPath_RBPressed`, updated `HousingDemolishPath` (`padR` → `padL`), and added `Debug_Space` / `Debug_RightTriggerDown`.

### v0.6 (Game Version 2.05.01)
* **Updated for Game Version `2.05.01`:**
  * Merged `2.05.01` underwater swimming bindings in `ui/inputmap.xml`: `Key_SwimUnderWater_MoveUp` (`Space`), `Key_SwimUnderWater_MoveDown` (`Alt` / `MouseX2`), and `Key_SwimUnderWater_Accelerate*` (`LShift`) inside `<SubGroup Name="Jump">`, `<SubGroup Name="Evade">`, and `<SubGroup Name="Run">`.
  * Updated `UIModalMessage` in `ui/inputmap_common.xml` for `2.05.01` item inspection changes:
    * `ModalItemDetailToggle` (moved from `F` to `R` in vanilla `2.05.01`): remapped `R` → `Q`
    * `ModalShowItemInspect` / `ModalShowItemInspectRelease` (newly added on `F` in vanilla `2.05.01`): remapped `F` → `A`
    * `ModalInspectItemMove` (newly added on `A / D` in vanilla `2.05.01`): remapped `A / D` → `S / F`
  * Merged `InspectPanel` layer update (`LayerName="UIPopUp1"`).

### v0.6 (Game Version 2.05.00)
* **Replaced `Z` directly with `Y` (instead of `Z + Y` dual binding) for QWERTZ category / tab switching:**
  * Having both `<KeyboardMouse Key="z" .../>` and `<KeyboardMouse Key="y" .../>` bound simultaneously in v0.5 caused the in-game UI to display `Y/Z` in key prompts, shifting the HUD/menu layout.
  * Removed the duplicate `Key="z"` entries across all 30 category/tab/menu/minigame `<Input>` blocks in `ui/inputmap_common.xml` (59 entries) and `ui/inputmap.xml` (`Key_LeftStick` and `LeftStickDownOnce`, 2 entries), keeping only `Key="y"` (`Y + C`) for clean single-key UI prompts on German (QWERTZ) keyboards.

### v0.5 (Game Version 2.05.00)
* **Updated for Game Version `2.05.00`:**
  * Merged all `2.05.00` `<SubGroupForPad>` additions (`Key_ButtonA_SubGroup_Cd`, `Key_ButtonB_SubGroup_Cd`, `Key_ButtonA_SubGroup_Common`, `Key_ButtonB_SubGroup_Common`) and `Name="OverridePadKey"` attributes on `<GamePad>` elements across `ui/inputmap.xml` and `ui/inputmap_common.xml` (`Retry2`, `Retry3`, `UiCommonA2`, `QuickSlotTabbarRight2`, `UseItem6`, `UiSelect4`, etc.).
  * Integrated `2.05.00` vanilla updates: `<Input Name="RetryDecreaseDifficulty">` (`Key="t"`, replacing `GameOverMoveItemAxis` in `GameOverPanel`), `<Input Name="HousingModeChange">` (`Key="x"` in `InstallSelectPanel`, no longer conflicting with `F`), `<Input Name="VHousing_RoomCeiling_UI">` (`Key="c"` in `InstallSelectPanelNoBlockLayer`), and removal of `Key_Climb_End` from `Cancel`.
* **Added QWERTZ `Y + C` support alongside `Z + C` for category / tab switching and UI actions:**
  * On German (QWERTZ) keyboards, the physical bottom-left key next to `X` and `C` is `Y` (which Crimson Desert's HUD also displays as `Y` + `C` for category switching, e.g., in Cooking / Store / Menu tabbars via `MenuAndStoreTabbar`, `UIMenuPanel`, `UiInputGroup`, etc.), whereas the input map only listened for `Key="z"`.
  * Added `<KeyboardMouse Key="y" .../>` alongside `<KeyboardMouse Key="z" .../>` across all 30 category/tab/menu/minigame `<Input>` blocks in `ui/inputmap_common.xml` (59 entries, including `SubMenuMoveLeft8`, `SubMenuMoveLeft2`, `SubMenuMoveLeft6/7`, `UiMenuMovePrev*`, `MenuMoveLeft*`, `HousingCategoryPrev`, `EnchantChangePrevInventory`, `TradeManagementMovePrevInventory`, `OperationFilterTabbarLeft`, `SelectIngredient`, `PhotoModeSelectPrev`, `QuickSlotLeft2`, `InstallActorRotate*`, `CursorModeOffKeyList`, etc.) as well as `Key_LeftStick` and `LeftStickDownOnce` in `ui/inputmap.xml` (2 entries), so **both `Y + C` and `Z + C`** work seamlessly.

### v0.4
* **Fixed Shopkeeper / Secondary World Interaction (`Interaction2` / `InteractionA`) conflicting with `SubAttack` / Force Push on `Q`:**
  * Reverted `<Input Name="InteractionA">` (`<SubGroup Name="Interaction2">` inside `<InputGroup Name="KeyGuidePanel" LayerName="UIHud_4">` in `ui/inputmap_common.xml`) from `Key="q"` back to its vanilla key **`Key="r"`**.
  * This prevents pressing `Q` at an NPC/shopkeeper from simultaneously triggering `SubAttack` / Force Push (`Key="q"` in `ui/inputmap.xml`), while keeping `Interaction2` on `R` alongside `Cancel` / `Dismount` (just as in vanilla).

### v0.3
* **Fixed `CursorModeOffKeyList` / initial movement failure introduced in v0.2:**
  * Restored the required 3-byte UTF-8 BOM (`\xef\xbb\xbf`) and CRLF (`\r\n`) line endings on both `ui/inputmap.xml` and `ui/inputmap_common.xml`.
  * Restored `Name="OverrideKey"` on all `<KeyboardMouse>` elements inside `<Input>` blocks referenced by `<SubGroup>` (such as `Interaction1`, `Interaction2`, `GimmickLeft`, `GimmickRight`, `GimmickOperation1`, `FistAttack`, `Skill_4`, and `Skill_17`). Removing `Name="OverrideKey"` from inputs that remained inside `<SubGroup>` caused `<SubGroup>` initialization to fail when loading the XML files.
* **Properly decoupled `FistAttack` (Melee / Kick) from `F` (Move Right) without breaking `<SubGroup>` validation:**
  * Inside `<SubGroup Name="FistAttack">` (`ui/inputmap.xml`), commented out `Key_Skill_14`, `Key_Skill_14_Start`, `Key_KickAttack_Start`, `Key_KickAttack_PressStart`, `Key_KickAttack`, `Key_FistAttack`, and `Key_KickAttack_DownOnce` (matching Pearl Abyss's own pattern in `<SubGroupForPad Name="Cancel">` and `<SubGroupForPad Name="Skill_10">`), while keeping `<Input Name="Key_BlackWolf_Seal"/>` in `<SubGroup Name="FistAttack">` so the subgroup remains valid and non-empty.
  * Removed `UseCustomization="True"` from `<Input Name="Key_Skill_14">` while keeping `Name="OverrideKey" Key="w"` on all melee/kick inputs, preventing saved presets (`miscellaneous/inputPresetA.save`) from overwriting `W` back to `F`.

### v0.2
* Attempted to prevent `FistAttack` from being overwritten back to `F` by removing `Name="OverrideKey"` directly from `<Input>` elements inside `<SubGroup>`s (superseded by v0.3).

---

## Core Key Remapping Summary

| Category / Function | Vanilla (WASD) | ESDF Mod | Notes |
| :--- | :---: | :---: | :--- |
| **Move Forward / Up** | `W` | **`E`** | Character movement, camera, menus, minigames, D-Pad Up |
| **Move Left** | `A` | **`S`** | Character movement, camera, menus, minigames, D-Pad Left |
| **Move Backward / Down** | `S` | **`D`** | Character movement, camera, menus, minigames, D-Pad Down |
| **Move Right** | `D` | **`F`** | Character movement, camera, menus, minigames, D-Pad Right |
| **Primary Interaction / Confirm** | `E` | **`A`** | Talk, pick up, use, wall cover, UI select/equip, minigame/QTE confirm |
| **Secondary World Interaction (`Interaction2`)** | `R` | **`R`** | Shopkeeper / secondary NPC interaction (`InteractionA`), kept on `R` to avoid conflict with `Q` (`SubAttack` / Force Push) |
| **Axiom Force — Store in Kuku Container** | `F` | **`A`** | `Key_BlackWolf_Seal` (`봉인술`), decoupled from `FistAttack` subgroup so saved presets cannot revert it to `F` |
| **Secondary Action (Combat & World)** | `F` | **`W`** | Kick / Fist Attack, Grab combos (`W + LMB/RMB`), Hang On |
| **Secondary Action (Menus & Housing)** | `F` | **`A`** / **`W`** | `A` for Use Item (`UseItem*`) and in menus where `W/R` is used for tabs/rotation; `W` elsewhere |
| **Paired Left / Right Controls** | `Q` / `E` | **`W` / `R`** | Menu sub-tabs, World Map zoom in/out, Housing rotate/room switch, Gimmick LT/RT, Photo Mode FOV |
| **Category / Tab Switching (QWERTZ)** | `Z` / `C` | **`Y` / `C`** | Replaced `Z` with `Y` so QWERTZ users can use `Y + C` without `Y/Z` dual prompts shifting the UI layout |
| **Tertiary Menu & Gimmick Actions** | `R` | **`Q`** | Gimmick X, World Map teleport/pin, Craft/Register/Preview, Photo capture |
| **Ranged Aim / Climb Hold (`SubAttack`)** | `Q` | **`Q`** | Kept on `Q` to avoid conflict with `W` (Kick/Fist Attack) |
| **Cancel / Dismount / Climb Drop (`Cancel`)** | `R` | **`R`** | Kept on `R` in `inputmap.xml` so it does not conflict with `Q` (`SubAttack` / `Key_Climb_Hold`) |

---

## Detailed Changes by File

### 1. `ui/inputmap.xml` (116 modified lines)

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
* **Fist Attack / Kick (`Key_Skill_14`, `Key_Skill_14_Start`, `Key_KickAttack*`, `Key_FistAttack`):** `F` → `W` *(decoupled from `<SubGroup Name="FistAttack">` and `UseCustomization="True"` removed so saved presets cannot revert `W` to `F`)*
* **Wrestling / Grab Skills (`Key_Skill_4`, `Key_Skill_4_Start`, `Key_Skill_17`, `Key_Skill_17_Start`):**
  * `F + MouseL` → `W + MouseL`
  * `F + MouseR` → `W + MouseR`
* **Axiom Force — Store in Kuku Container (`Key_BlackWolf_Seal`):** `F` → `A` *(decoupled from `<SubGroup Name="FistAttack">` via `Key_FistAttack_Dummy` so saved presets cannot revert `A` back to `F`)*
* **Ledge Hang (`Key_HangOn`):** `F` → `W`
* **Wall Hide / Cover (`Key_WallHide`):** `E` → `A`
* **Super Jump (`Key_SuperJump`) & Remote Catch Swing (`Key_RemoteCatchSwing_KeyBoard`):** `R` → `Q`
* **Ranged Aim / Climb Hold (`SubAttack` SubGroup: `Key_SubAttack*`, `Key_Climb_Hold*`, `Key_ATAG_Aim*`, `Key_JustGuard_SubAttack`):** Kept on `Q`
* **Cancel / Dismount (`Cancel` SubGroup: `Key_Cancel*`, `Key_Mabongpa_Cancel`, `Key_BlackWolf_Cancel`, `Key_Interaction*`, `Key_RideOnOff`):** Kept on `R` to prevent collision with `SubAttack` (`Q`) in the `Action` conflict check group.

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

### 2. `ui/inputmap_common.xml` (1,043 modified lines)

#### World Interactions & HUD (`KeyGuidePanel` & `QuickSlot`)
* **Interaction 1 (`InteractionX` — Talk, Pick Up, Use):** `E` → `A`
* **Interaction 2 (`InteractionA` — Shopkeeper / Secondary Interaction):** `R` (unchanged, kept on `R` to avoid conflict with `SubAttack` / Force Push on `Q`)
* **Interaction 3 (`InteractionY`):** `T` (unchanged)
* **Interaction 4 (`InteractionB`):** `G` (unchanged)
* **Wait / Secondary HUD Prompts (`WaitY`, `UiCommonY2`, `InteractionB2`):** `F` → `W`
* **HUD Confirm (`UiCommonA2`):** `E` → `A`
* **QuickSlot & Radial Tab Switching (`QuickSlotTabbarLeft2/Right2`, `InteractionY2`):** `Q / E` → `W / R`, `R` → `Q`

#### Gimmicks, QTEs & Minigames (`GimmickInput`, `QTEPanel`, `ArmWrestlingInput`, `FishingInput`, `RodeoInput`, `RockPaperSci`, `MiniGameInput`, `CardMiniGamePanel*`, `MiniGamePanel3`, `RecitalPanel`)
* **Directional / Stick / Rod / Note Lanes (`FishingRod`, `RodeoWresling`, `GimmickInput_DPad*`, `GimmickInput_LeftStick`, `QTEDPad*`, `NoteLane0..3`, `RecitalNoteLane0..3`):** `W, A, S, D` → `E, S, D, F` *(musical scale keys `RecitalC3..C4` and `FreeRecitalC..B` are preserved as piano layout)*
* **Gimmick Previous / Next (`GimmickLeft` / `GimmickRight` — `GimmickInput_LT*`, `GimmickInput_RT*`, `GimmickInput_LTRT`):** `Q / E` → `W / R`
* **Gimmick Operation 1 (`GimmickOperation1` — `GimmickInput_X*`):** `R` → `Q`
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
  * In all other menus without `W/R` pairs (`InstallModeInput`, `InstallModePanel`, `UITitleView`, `UIMenuSubSettingPanel`, `WareHousePanel`, `MercenaryManageMentPanel`, `FactionResearchPanel`, `CharacterListPanel`, `WorldmapFilterGroupPopUp`): `F` → `W`
* **Tertiary / Special Menu Actions (`R` → `Q`):**
  * World Map actions (`WorldMapPinMarking*`, `WorldMapGoToPlayer`, `WorldMapFixTooltip`, `WorldMapTeleport`, `FixObserveNodeTooltip`, `FixTooltipTeleport`)
  * Inventory, Crafting & Store actions (`RegistItem*`, `LookItem*`, `InventoryChangeCompare`, `OpenCraftModal`, `EnchantStart*`, `Manufacture4`, `ShowItemDetail`, `StoreChangeCamera`, `NpcStore*WorldMapTradeFilter`, `TradeManagementMoveItemAll`, `TradeManagementSetWorldMapFilter`)
  * Management, Camp & System actions (`FireMercenary`, `MercenaryManagementSkillDetailOpen`, `ResetShipCrewMercenary`, `OperationSkillDetailOpen`, `HorseStableToggleInventory`, `FarmButcher`, `PondButcher`, `ManagementRemoveMercenary`, `InstallOpenMenu_UI`, `PhotoModeCapture`, `ReviveTown*`, `StartGameNewGamePlus`, `SubSettingViewUiCommonY`, `SettingViewUiCommonY`, `CrossSaveRefresh`, `CrossSaveAppleLogin`)
* **Cursor Mode & Debug Input (`CursorModeBlockLayer` & `DebugInput`):**
  * Added `<KeyboardMouse Key="f" Method="press"/>` to `CursorModeOffKeyList` so moving right (`F`) exits cursor mode just like `E, S, D`.
  * Remapped `Debug_W/A/S/D` to `E, S, D, F` and `Debug_Q/E` to `W, R`.
