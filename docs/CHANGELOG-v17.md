# Center Defense v17 | December 23, 2026

## Changelog

- The Fault Line now has a continuous animated meter and numeric HP display in Wave 5. The ARMORED and CRACK OPEN indicators remain.
- The boss starts at 100 HP. A successful crack hit removes 20 HP. Five separate openings are required, up from three hits.
- Fixed a second hit being accepted as the boss crossed the corner apex. The hit limit now resets on the armored straight. Movement speed and opening timing are unchanged.
- Per-hit and clear rewards are unchanged. Without multipliers, the boss alone now awards 500 points and 350 credits including the clear bonus, up from 300 points and 250 credits.
- No changes to player hull, controls, waves 1–4, sidecar, or save format. Builds served from the same origin still share the same save key.

## Test results

Headless Microsoft Edge ran an instrumented copy in a separate browser profile. The test advanced the boss through corner phases and placed bullets at its position to exercise collision handling. Each viewport passed all 34 assertions.

| CSS viewport | Passed |
| --- | --- |
| 1440 × 900 | 34/34 |
| 390 × 844 | 34/34 |
| 320 × 568 | 34/34 |

Verified the meter stays hidden on the menu and waves 1–4, appears full on Wave 5, fits the stage and viewport horizontally, and ignores pointer input. Verified armor blocks damage, the bar follows HP through 80, 60, 40 and 20, and repeat shots cannot damage the boss across the same turn. The fifth hit triggered victory with the expected rewards. Restart, refill and game-over visibility passed.

Physical iPhone controls, Safari rendering and a full human playthrough remain untested. For a pacing check, try holding fire through one corner, then land one hit per opening and judge whether five turns feels right.

## Baseline verification

The v16 SHA-256 matched before and after development.

E658B0F599FEE8454BB49E39821616840191231ED8BFD20C36EB5B29237144B9

Tested v17 SHA-256

416A47B40D3F149A2D6CB05DE6E935CEF09C738F1A008BFEC60F8B121BB0B40C
