# One prompt per image

Open a file, copy the part under the PROMPT line, generate, save the result under the name on the first line.

| # | Prompt file | Save as | Aspect | Reference |
|---|---|---|---|---|
| 01 | `01-C1-rin-reference.txt` | `C1-rin-reference.png` | 3:4 portrait | - |
| 02 | `02-C2-sigma-reference.txt` | `C2-sigma-reference.png` | 4:3 landscape | - |
| 03 | `03-C3-ghost-reference.txt` | `C3-ghost-reference.png` | 3:4 portrait | - |
| 04 | `04-R1-rin-rooftop.txt` | `R1-rin-rooftop.png` | 3:4 portrait | Attach C1-rin-reference.png as a character reference and match face, hair, eye, outfit and proportions exactly. |
| 05 | `05-R2-rin-hunt-den.txt` | `R2-rin-hunt-den.png` | 3:4 portrait | Attach C1-rin-reference.png as a character reference and match face, hair, eye, outfit and proportions exactly. |
| 06 | `06-R3-rin-diving.txt` | `R3-rin-diving.png` | 4:3 landscape | Attach C1-rin-reference.png as a character reference and match face, hair, eye, outfit and proportions exactly. |
| 07 | `07-R4-rin-action.txt` | `R4-rin-action.png` | 3:4 portrait | Attach C1-rin-reference.png as a character reference and match face, hair, eye, outfit and proportions exactly. |
| 08 | `08-R5-rin-closeup.txt` | `R5-rin-closeup.png` | 1:1 square | Attach C1-rin-reference.png as a character reference and match face, hair, eye, outfit and proportions exactly. |
| 09 | `09-R6-rin-eye-macro.txt` | `R6-rin-eye-macro.png` | 16:9 landscape | Attach C1-rin-reference.png as a character reference and match face, hair, eye, outfit and proportions exactly. |
| 10 | `10-S1-sigma-neutral.txt` | `S1-sigma-neutral.png` | 4:3 landscape | Attach C2-sigma-reference.png as a character reference and match design exactly. |
| 11 | `11-S2-sigma-alert.txt` | `S2-sigma-alert.png` | 4:3 landscape | Attach C2-sigma-reference.png as a character reference and match design exactly. |
| 12 | `12-G1-ghost-silhouette.txt` | `G1-ghost-silhouette.png` | 3:4 portrait | Attach C3-ghost-reference.png as a character reference and match design exactly. |
| 13 | `13-G2-ghost-eyes.txt` | `G2-ghost-eyes.png` | 16:9 landscape | Attach C3-ghost-reference.png as a character reference and match design exactly. |
| 14 | `14-B1-arcology-night.txt` | `B1-arcology-night.png` | 16:9 landscape (min 1920x1080) | - |
| 15 | `15-B2-arcology-dawn.txt` | `B2-arcology-dawn.png` | 16:9 landscape (min 1920x1080) | Attach B1-arcology-night.png and keep the SAME camera and layout. |
| 16 | `16-B3-hunt-den.txt` | `B3-hunt-den.png` | 16:9 landscape (min 1920x1080) | - |
| 17 | `17-B4-market-level.txt` | `B4-market-level.png` | 16:9 landscape (min 1920x1080) | - |
| 18 | `18-B5-undercity.txt` | `B5-undercity.png` | 16:9 landscape (min 1920x1080) | - |
| 19 | `19-B6-core-spire-vault.txt` | `B6-core-spire-vault.png` | 16:9 landscape (min 1920x1080) | - |
| 20 | `20-B7-data-tunnel.txt` | `B7-data-tunnel.png` | 16:9 landscape (min 1920x1080) | - |
| 21 | `21-X1-corkboard.txt` | `X1-corkboard.png` | 16:9 landscape | - |
| 22 | `22-X2-turnstile-sentry.txt` | `X2-turnstile-sentry.png` | 1:1 square | - |
| 23 | `23-X3-vault-closed.txt` | `X3-vault-closed.png` | 16:9 landscape | Attach B6-core-spire-vault.png and keep the SAME camera and layout. |
