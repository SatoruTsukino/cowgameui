# Functional UI Parity & Consolidation Plan

> **Source Mockup:** [`index.html`](index.html) / [`UI_ELEMENTS_MAP.md`](UI_ELEMENTS_MAP.md)
> **Live Target:** `POV You Are A Cow Simulator` (PlaceId `82507849398215`), inspected at `Players.LinkMMMM.PlayerGui` (124 raw instances → pruned to functional units below)

---

## 1. Functional Parity Matrix (`index.html` ↔ Live `PlayerGui`)

| Mockup `data-rbx` | Live Functional Equivalent | Status | Notes |
| :--- | :--- | :--- | :--- |
| `HUD/TopLeft/Profile` | `CowProfileSetup`, `CowPetSlots`, `DailyStampCard`, `CowUnlockBanner` | **Parity (Mockup)** | Click `TopLeft/Profile` → centered `#profileModal` (`Profile`, `Pets`, `Stamps & Unlocks` tabs). |
| `HUD/TopLeft/Profile/HerdBadge` | — | **Mockup-only** | Compact-mode herd badge. |
| `HUD/TopLeft/Profile/RebirthChip` | `HUDLayer.Root.ResourceWallet.Content.RebirthChip` | **Parity** | Live nests in `ResourceWallet.Content`. |
| `HUD/TopLeft/Vitals/Grazing` | `HUDLayer.Root.PastureGoal` (`FieldProgressMeter`) | **Parity** | Tracks grazing/field progress. |
| `HUD/TopLeft/Vitals/HealthBar` | `HUDLayer.Root.HealthChip` | **Parity** | Health bar/chip. |
| `HUD/TopRight/Economy/Calories` | `HUDLayer.Root.ResourceWallet.Content.CaloriesChip` | **Parity** | Calories counter + `BarnBookSection`. |
| `HUD/TopRight/Economy/Upgrades` | `HUDLayer.Root.RankButton`, `LeaderboardDrawer` | **Parity (Mockup)** | Option C: `#rankBtn` (`#3 RANK`) at top of `RightSidebar` toggles `#leaderboardDrawer`. |
| `HUD/TopRight/Settings` | `MenuLayer` + `MusicButton` + notices/feedback | **Parity (Mockup)** | Click `SET` / `MENU` → centered `#settingsModal` (`General` sliders+mute+feedback, `Music` tracklist, `Updates` patch notes). |
| `HUD/TopRight/More` | — | **Mockup-only** | Compact-mode `MENU` cowbell. |
| `HUD/Bulletin/Full/Card` | `HUDLayer.Root.ContestStripShadow.ContestStrip` (`RoundTimer`, `BarnyardBonusBar`) + `ChaosForecast` | **Parity** | Day cycle + world event progress; click `#eventColumn` to cycle `Clover Bloom`, `Caravan Raid`, `Lucky Skies`, `Moof Voyage`. |
| `HUD/Bulletin/Full/Boost` | `HUDLayer.Root.RumenRush` | **Parity** | Single centered boost chip under `Bulletin`. |
| `HUD/Bulletin/Compact` | `HUDLayer.Root.ChaosForecast.EventPill` (`PhonePillScale`) | **Partial** | Compact pill exists on `ChaosForecast`; unify with `Bulletin/Compact`. |
| `HUD/LeftSidebar/Standard/Inventory` | `CowCrafting.InventoryButton` | **Parity** | Inventory & crafting modal trigger. |
| `HUD/LeftSidebar/Standard/Closet` | `HUDLayer.Root.ClosetButton` + `MenuLayer.Root.CosmeticIndexBook` | **Parity** | Closet / cosmetics index. |
| `HUD/LeftSidebar/Bag` | — | **Mockup-only** | Compact single `BAG` button. |
| `HUD/RightSidebar/Herd` | `HUDLayer.Root.HerdButton` + `MailButton` | **Parity** | Herd + invites/mail consolidated. |
| `HUD/RightSidebar/Trade` | `LocalShopBoard` / auction triggers | **Mockup-only / Needs Nesting** | Trade/shop entry. |
| `HUD/AreaActions` | `BuildInArea` + contextual area/minigame actions | **Parity (Mockup)** | `#areaActionsBar` separates `Pasture` (`Tap to Graze`), `Cow Town (Build)` (`Enter Build`), `Fishing`, `Rafting`, `Catapult`, `Hide & Seek`, `Mystery & Toys`. |
| `ActionArc` (`Sprint`, `Moo`, `Kick`, `Emote`) | `TouchControlLayer.Root.ActionCluster` (`SprintAction`, `MooAction`, `KickAction`, `EmoteAction`) + `EmotesButton` | **Parity** | Live `ActionCluster` also has `GrazeAction`, `BunnyAction`. |
| `ActionArc/EmoteHeart`, `EmoteCheer`, `EmoteSnooze` | `EmoteLayer.Root.EmoteWheel` | **Partial** | Live uses full `EmoteWheel` rather than 3 inline arc swaps. |
| `Building` | `HUDLayer.Root.BuildInArea` + `CowConstructionAreas.SafeContent.AreaBanner` | **Partial** | Entry trigger + banner exist live; `ExitBuild`, `PartsLimit`, `BuildRight/*`, `BuildTools/*`, `CatalogDock/*` are mockup-only. |

---

## 2. Consolidated Functions & Nesting Plan

### A. Inside Existing `index.html` HUD Regions
1. **`HUD/TopLeft/Profile` (Click → Profile Drawer/Modal)**
   - `CowProfileSetup` (cow identity/customization)
   - `CowPetSlots` (equipped pets)
   - `DailyStampCard` & `CowUnlockBanner` (daily login stamps & unlock milestones)
2. **`HUD/TopRight/Settings` (Cowbell `SET` / `MENU`)**
   - `MusicButton` + audio mute controls (`Music`, `Sounds`, `Ambient`)
   - `CowFeedbackPrompt` (Feedback tab)
   - `CowStartupUpdates`, `CowDevAnnouncements`, `CowRestartNotice`, `CowPersistenceNotice` (Notices / Changelog tab)
3. **`HUD/TopRight` (`Economy` / `Upgrades` / `Rank`)**
   - `RankButton` + `LeaderboardDrawer` (nest beside/under `Calories` or inside `TopRight` cluster)
4. **`HUD/Bulletin` (World State & Events)**
   - `ContestStrip` + `ChaosForecast` + `RumenRush` (already mapped)
   - Active world event banners: `CaravanBanner` + `CaravanTracker`, `MoofVoyage`, `RaftHost`, `CowPastureEntry`, `CowConstructionAreas.AreaBanner`
5. **`HUD/LeftSidebar` (`Inventory` & `Closet`)**
   - `Inventory` → `CowCrafting` (combined bag + crafting)
   - `Closet` → `MenuLayer.Root.CosmeticIndexBook`
6. **`HUD/RightSidebar` (`Herd` & `Trade`)**
   - `Herd` → `HerdButton` + `MailButton` + invites (`CowFishingInvitation`, `CowBirdNestInvitation`)
   - `Trade` → Player trade / shop access
7. **`HUD/AreaActions` (Bottom-Center Contextual Bar)**
   - `BuildInArea` (enter `Building` mode when in build zone)
   - Contextual interactions: `CowContextInteraction`, `AnimalToyActions`, `PastureMysteryActions`
   - Activity / minigame controls: `FishermanReturnToSurface`, `CowCatapult`, `HideSeekSafeControls` + `HideSeekCountingGui`, `RaftYard`, `CowKickProgress`
8. **`ActionArc` (Mobile / Action Cluster)**
   - Add/map `GrazeAction` and `BunnyAction` alongside `Sprint`, `Moo`, `Kick`, `Emote`
   - `YodelMenu` → nest under `ActionArc/Emote` (or `AreaActions` when in yodel zone)

### B. Unified Shared Overlays (1 ScreenGui / Modal Each, Replacing Multi-Instance Live GUIs)
1. **Quest & Mystery Modal** ← `QuestModal` (×6), `PastureMysteryClue`, `PastureMysteryDirection`
2. **NPC Dialogue Modal** ← `NPCDialogue` (×13), `MountainsideStory`
3. **Toast / Results / Rewards Overlay** ← `NotificationLayer`, `CriticalAlertLayer`, `ResultsLayer`, `RewardBoxReveal`, `CowFishingResult`, `CowFishingLeaderboardGui`
4. **Onboarding / World Prompt Layer** ← `TutorialLayer`, `WorldPromptLayer`
5. **System Safety Modal** ← `CowVoteKick`, `CowBotCheckUI` (system-triggered only)

---

## 3. Pruned from Parity List (Redundant / Non-HUD)

- **Duplicate ScreenGuis:** `CowMenuBackdrop` (×7), `QuestModal` (×6), `QuestModalBackdrop` (×6), `NPCDialogue` (×13)
- **Pure Backdrops & Visual FX:** `MenuLayerBackdrop`, `CowProfileBackdrop`, `YodelMenuBackdrop`, `PastureMysteryClueBackdrop`, `CowVoteKickBackdrop`, `CowFeedbackPromptBackdrop`, `CowStartupUpdatesBackdrop`, `RaftYardBackdrop`, `RewardBoxRevealBackdrop`, `CowLoading`, `CowDamageHaze`, `CowCavernFeedback`, `CowSunLensFlare`
- **World-Space `BillboardGui` / `SurfaceGui`:** `CowNametag` (×11), `CowAuctionLotSign` (×4), `CowAuctionHeader` (×2), `LocalShopBoard` (×2), `FoodTutorialGuide`, `MoofTreasureGuide`, `CowCatapultActivityCue`, `HayPortions`, `CowBiteProgress`, `SpringLeapStatus`
- **Engine / Redundant Hints & Glue:** `ProximityPrompts`, `CowAdminOpenMonitor` (`BindableEvent`), `InventoryHUDSlot`, `EmotesHintPointer`, `ControlHints`, `ControllerHUDHint`, `GrazeHint`, `FriendBackHint`, `UIScale`, `MusicMuteTooltip`, `SoundsMuteTooltip`, `AmbientMuteTooltip`
