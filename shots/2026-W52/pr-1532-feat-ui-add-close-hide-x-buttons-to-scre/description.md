Adds an X close or hide button to screen popups, notices, banners, and status HUD cards so players can dismiss or tuck them away.

##### Dismissible popups & notices
- `UpdatePrompt`: `onClose` X button on the update card
- `ReloadBoundary`: `onClose` X button when `onContinue` is provided
- `CityEventPopup`: top-right X button alongside **Not now**
- `CityNews`: X button to hide the headline ticker (enables pointer events)
- `ConnectionNote`: X button (resets when message text changes)
- `App.tsx` notices: X button on transient notices and the visiting-apartment notice
- `StreakPanel`: top-right X button on the milestone celebration card alongside **Keep it burning**
- `SneezeArgHud`: `onClose` X button on the panel header
- `BandPanel`: X button to close the park band card until leaving earshot
- `FoodHud`: X buttons on the toast, stamina/energy card, and held-food card (food-needs already had one)

##### Hideable ongoing HUDs (with restore chip)
- `ColdHud`, `InjuryHud`, `JailHud`, `CourierHud`, `WantedHud`: `onClose` / X button hides the card to a compact pill button so players can reopen it anytime (and `WantedHud` automatically re-shows if stars increase).
- `RestorationPanel`: `onClose` X button for both the shop find and apartment workbench.
- `CarMeetPanel`: `onClose` X button on the Panel header (keeps **Hide meet board**).

##### Styling
- Shared `.popup-close`, `.popup-head`, and `.hud-restore-chip` classes in `src/client/ui/styles/panels.css`.
- Kept existing `aria-label` / button labels intact for tests.

Screenshots: [README.md](https://github.com/dpologdvinity/daydaze/tree/screenshots/1532-feat-popup-dismiss-x/README.md)