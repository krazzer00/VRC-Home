# VRC Home

Data for the VRChat world: VIP/patron list, tiers and group roles.

- `databaseEncoded.txt` — the encoded database the world downloads at start
  (`https://krazzer00.github.io/VRC-Home/databaseEncoded.txt`).
- `groupImages/` — optional group images (`LogoN.png`, `BannerN.jpg`, `FrontDeskN.jpg`, `EntranceLN.jpg`,
  `EntranceRN.jpg`, `ClubTallN.jpg`, `ClubWideN.jpg`, `BillboardN.jpg`, where N is the group's ContentId 1-200).
- `ads/` — screen adverts: `ads.txt` (`count=N`, `builtin=0|1`) and `Ad1.jpg` … `AdN.jpg` (512×1024, up to 30).

Do not edit `databaseEncoded.txt` by hand: it is written by the **VRC Home** editor window in the Unity project
(menu `Tools/VRC Home/Roles & Patrons`) or by **VRCHomeManager.exe** (people, groups, gallery, adverts), which encode it and push it here.
