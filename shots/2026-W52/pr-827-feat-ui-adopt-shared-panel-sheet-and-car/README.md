# [#827 feat(ui): adopt shared panel, sheet and card frames](https://github.com/dpologdvinity/daydaze/pull/827)

https://github.com/dpologdvinity/daydaze/pull/827

Merged 2026-12-21 07:22 UTC as `e380cad`. [All weeks](../../../README.md)

Issues: [#790](https://github.com/dpologdvinity/daydaze/issues/790)

Previous: [#979 feat(avatar): save and restore named character looks](../../2026-W52/pr-979-feat-avatar-save-and-restore-named-chara/README.md) | Next: [#1110 fix(avatar): hold the dressing-room doll still](../../2026-W52/pr-1110-fix-avatar-hold-the-dressing-room-doll-s/README.md)

## What this PR did

Closes [#790](https://github.com/dpologdvinity/daydaze/issues/790). Phase 4 of [#786](https://github.com/dpologdvinity/daydaze/issues/786): migrate game and home frames to Panel, Collections and Daily streak to Sheet, and prize, update and reload notices to Card. Shared token surfaces, serif titles and scrolling bodies retain the existing actions, accessible names, age gates and game/network behavior.

The shared Panel preserves refs, title focus and explicit accessible names. Concurrent notices stack; narrow recovery actions wrap; Garden tabs reserve their own row; selected Farm/Garden tabs retain readable contrast. Game boards retain their geometry. The later integration fixes preserve the food vendor and smoking anchors, keep onboarding reachable on short landscape phones, and migrate the newer Patrol and Vending frames. The vending capture stands at the machine rather than showing an unrelated room view.

## Screenshots

![city-day](city-day.jpg)

*city-day*

![cook-off-invite](cook-off-invite.jpg)

*cook-off-invite*

![duel-invite](duel-invite.jpg)

*duel-invite*

![friends-panel](friends-panel.jpg)

*friends-panel*

![party-invite](party-invite.jpg)

*party-invite*

![weed-shop-panel](weed-shop-panel.jpg)

*weed-shop-panel*
