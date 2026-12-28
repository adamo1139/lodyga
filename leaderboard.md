# Wyniki

Skala 0–10, średnia ze wszystkich ocenionych tur. Protokół opisuje
[`custom_scoring.md`](custom_scoring.md).

**To nie są wyniki porównywalne z leaderboardem SpeakLeash** — inny sędzia, inna
rubryka, inne prompty. Porównuj tylko wiersze z tej tabeli między sobą.

| model | API | myślenie | przeb. | wynik | rozrzut | puste | pol. | piśm. | role | wnios. | mat. | kod. | ekstr. | ścisłe | human. |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| DeepSeek-V4.1-Flash (:nitro) | chat | low | 3 | **9,29** | 9,22–9,34 | 0 | 91% | 8,65 | 9,50 | 9,27 | 9,93 | 9,82 | 9,23 | 8,80 | 9,15 |
| GLM-5.3-Flash (OpenRouter) | chat | tak | 3 | **8,71** | 8,58–8,79 | 1 | 96% | 7,68 | 8,32 | 8,85 | 10,00 | 9,49 | 8,98 | 8,22 | 8,19 |
| Muse-Glimmer-30B | chat | low | 3 | **8,18** | 8,11–8,29 | 0 | 91% | 7,13 | 7,87 | 8,50 | 9,65 | 8,77 | 8,88 | 7,20 | 7,47 |
| Mistral-Small-4-2603 | chat | high | 3 | **7,94** | 7,86–8,06 | 5 | 91% | 6,93 | 7,33 | 8,47 | 9,73 | 8,50 | 8,97 | 6,58 | 6,95 |
| Mistral-Small-4-2603 (prompt: rozumuj po polsku) | chat | high | 3 | **7,88** | 7,81–7,95 | 0 | 93% | 7,12 | 7,10 | 8,13 | 9,75 | 8,15 | 8,93 | 6,90 | 6,97 |
| Ling-3.0-Flash | chat | tak* | 3 | **7,73** | 7,70–7,78 | 0 | 91% | 5,82 | 6,57 | 8,62 | 9,70 | 8,68 | 9,18 | 7,20 | 6,05 |
| gpt-oss-120b | chat | high | 3 | **7,64** | 7,54–7,75 | 0 | 89% | 7,02 | 6,42 | 7,60 | 9,90 | 8,47 | 8,68 | 6,30 | 6,75 |
| Bielik-11B-v3.1-Instruct (greedy) | chat | max | 3 | **7,64** | 7,58–7,74 | 0 | 92% | 7,42 | 7,63 | 8,11 | 8,64 | 6,03 | 9,22 | 6,75 | 7,37 |
| MiMo-v2.5 | chat | low | 3 | **7,56** | 7,48–7,71 | 2 | 88% | 5,79 | 6,59 | 8,48 | 9,89 | 8,14 | 8,85 | 6,67 | 6,07 |
| Bielik-11B-v3.1-Instruct (t0,3) | chat | max | 3 | **7,56** | 7,34–7,72 | 0 | 93% | 7,53 | 7,58 | 8,57 | 8,21 | 5,65 | 8,83 | 6,54 | 7,57 |
| Bielik-11B-v3-Instruct | chat | brak | 3 | **7,53** | 7,30–7,74 | 0 | 94% | 6,83 | 7,45 | 7,35 | 9,06 | 6,55 | 8,25 | 7,00 | 7,78 |
| Bielik-11B-v3.2-Instruct (t0,3) | chat | nie | 3 | **7,45** | 7,33–7,65 | 0 | 92% | 6,45 | 7,44 | 7,03 | 9,25 | 6,60 | 8,20 | 6,83 | 7,80 |
| Mistral-Small-4-2603 | chat | nie | 3 | **7,43** | 7,30–7,58 | 2 | 91% | 6,90 | 6,50 | 7,25 | 8,88 | 7,87 | 9,00 | 6,35 | 6,75 |
| Nemotron-3.5-Lightning | chat | low | 3 | **7,36** | 7,27–7,42 | 0 | 62% | 5,77 | 6,10 | 7,62 | 9,72 | 8,93 | 8,37 | 6,23 | 6,13 |
| Bielik-11B-v3.2-Instruct (t0,3, rep1,05) | chat | max | 1 | **7,35** | — | 3 | 87% | 6,10 | 6,35 | 7,65 | 9,55 | 7,50 | 8,95 | 6,35 | 6,35 |
| Qwen3.8-Flash-Next | chat | tak* | 2 | **7,27** | 6,79–7,75 | 59 | 73% | 6,60 | 7,15 | 6,95 | 8,45 | 8,39 | 6,97 | 6,92 | 6,72 |
| Bielik-PL-11B-v3.0-Instruct | chat | brak | 3 | **7,27** | 7,15–7,46 | 0 | 94% | 6,78 | 6,88 | 7,76 | 8,79 | 6,27 | 7,98 | 6,87 | 6,92 |
| gpt-oss-20b | chat | high | 3 | **7,26** | 7,21–7,33 | 1 | 89% | 6,20 | 5,32 | 8,00 | 9,86 | 9,05 | 8,47 | 5,75 | 5,50 |
| Bielik-11B-v3.1-Instruct (protokół) | chat | nie | 3 | **7,25** | 7,17–7,30 | 0 | 93% | 7,08 | 7,48 | 7,07 | 7,91 | 6,07 | 8,22 | 6,64 | 7,57 |
| Bielik-11B-v3.2-Instruct (t0,3) | chat | max | 3 | **7,20** | 6,96–7,33 | 44 | 82% | 6,08 | 7,12 | 7,02 | 8,81 | 6,63 | 8,00 | 6,72 | 7,23 |
| Bielik-11B-v3.1-Instruct (protokół, bez system promptu) | chat | nie | 3 | **7,08** | 6,88–7,26 | 0 | 93% | 6,63 | 7,12 | 6,92 | 8,13 | 5,58 | 8,03 | 6,85 | 7,50 |
| Bielik-11B-v3.1-Instruct (t0,3) | chat | nie | 3 | **7,00** | 6,87–7,12 | 0 | 94% | 6,88 | 7,53 | 5,95 | 7,82 | 5,87 | 7,82 | 6,53 | 7,65 |
| Bielik-11B-v3.2-Instruct (protokół) | chat | max | 1 | **6,86** | — | 0 | 91% | 5,30 | 5,35 | 8,05 | 9,47 | 7,15 | 9,00 | 5,50 | 5,20 |
| Bielik-PL-Minitron-7B-v3.0-Instruct | chat | brak | 3 | **6,41** | 6,29–6,58 | 0 | 94% | 6,25 | 5,99 | 5,77 | 8,66 | 5,00 | 7,07 | 6,10 | 6,50 |
| LFM3-1.7B | chat | tak | 3 | **6,02** | 5,90–6,24 | 1 | 84% | 4,13 | 3,77 | 6,10 | 9,43 | 8,12 | 8,30 | 4,55 | 3,95 |
| Bielik-4.5B-v3-Instruct | chat | brak | 3 | **5,69** | 5,60–5,86 | 0 | 97% | 4,77 | 5,73 | 5,35 | 8,54 | 4,87 | 5,85 | 5,03 | 5,55 |
| bielik-pl-minitron-7b-nauka-lotnictwa-2 | chat | nie | 3 | **5,29** | 5,23–5,33 | 0 | 94% | 6,27 | 5,68 | 4,77 | 6,89 | 2,85 | 5,62 | 4,78 | 5,48 |
| LFM3-1.7B | chat | nie | 3 | **4,96** | 4,87–5,02 | 0 | 93% | 3,43 | 3,38 | 4,13 | 8,24 | 6,30 | 6,15 | 3,83 | 4,30 |
| loopy-pica-1.7B-SFT-FTPO-21-12-2026 | chat | tak | 3 | **4,34** | 4,09–4,48 | 21 | 82% | 3,22 | 3,28 | 3,47 | 6,67 | 4,88 | 6,35 | 3,72 | 3,15 |
| Bielik-1.5B-v3-Instruct | chat | brak | 3 | **3,83** | 3,72–3,96 | 0 | 93% | 3,95 | 4,00 | 2,77 | 6,02 | 2,87 | 4,15 | 3,38 | 3,65 |
| bielik-1.5b-nauka-lotnictwa-1-pilot | chat | nie | 3 | **3,78** | 3,58–3,95 | 0 | 90% | 4,47 | 4,86 | 2,58 | 4,28 | 2,35 | 3,28 | 3,65 | 4,80 |
| bielik-pl-minitron-7b-nauka-lotnictwa-2 (fp0,05 rep1,01) | chat | tak | 1 | **3,50** | — | 30 | 76% | 3,30 | 4,20 | 3,75 | 4,74 | 1,15 | 5,20 | 3,26 | 2,45 |
| Qra-13B-chat | chat | brak | 3 | **3,30** | 3,12–3,40 | 0 | 90% | 3,90 | 4,03 | 3,87 | 2,05 | 1,53 | 3,32 | 3,57 | 4,12 |
| bielik-1.5b-nauka-lotnictwa-1-pilot | chat | tak | 3 | **2,77** | 2,71–2,87 | 38 | 87% | 2,78 | 3,29 | 2,13 | 4,05 | 1,38 | 3,17 | 2,30 | 3,13 |
| poziomka-run15-sft20k (run15 + SFT 20k, 313 kroków, 16k/640k) | chat | nie | 3 | **2,58** | 2,43–2,75 | 0 | 91% | 3,20 | 3,85 | 2,18 | 1,54 | 1,60 | 1,27 | 3,13 | 3,82 |
| poziomka-simopd-150-sft20k (simOPD-150 + SFT 20k, 313 kroków, 16k/640k) | chat | nie | 3 | **2,50** | 2,44–2,58 | 0 | 91% | 3,48 | 4,12 | 1,92 | 1,39 | 0,97 | 1,15 | 2,85 | 4,07 |
| poziomka-oprd-link-v03-sft20k (v03-1000 + SFT 20k, 313 kroków, 16k/640k) | chat | nie | 3 | **2,47** | 2,39–2,52 | 0 | 94% | 3,67 | 3,62 | 2,00 | 1,62 | 1,15 | 1,28 | 2,90 | 3,57 |
| cpral/Poziomka-Instruct-2026-10-20 (16k/640k) | chat | nie | 3 | **2,36** | 2,32–2,39 | 0 | 96% | 3,15 | 4,25 | 1,85 | 1,29 | 0,95 | 0,75 | 3,03 | 3,52 |
| poziomka-oprd-link-v04-var-50 (16k/640k) | chat | nie | 3 | **2,36** | 2,30–2,42 | 0 | 94% | 3,38 | 4,08 | 1,78 | 1,37 | 1,12 | 1,43 | 2,30 | 3,42 |
| poziomka sft run24/iter_0001717 (v8 + jakość50, gbs16, 16k/640k) | chat | nie | 3 | **2,30** | 2,21–2,44 | 0 | 91% | 3,22 | 3,82 | 2,20 | 1,50 | 1,08 | 0,92 | 2,50 | 3,12 |
| poziomka-run15-poweropd-a10 (run15 + PowerOPD 90, 16k/640k) | chat | nie | 3 | **2,27** | 2,24–2,29 | 0 | 96% | 3,13 | 4,20 | 1,92 | 1,17 | 0,82 | 1,15 | 2,53 | 3,15 |
| poziomka-oprd-link-v04-100 (16k/640k) | chat | nie | 3 | **2,27** | 2,00–2,42 | 0 | 91% | 3,38 | 3,92 | 1,73 | 1,33 | 0,63 | 1,25 | 2,46 | 3,47 |
| poziomka-oprd-link-v04-corr-50 (16k/640k) | chat | nie | 3 | **2,27** | 2,25–2,30 | 0 | 92% | 3,13 | 3,80 | 1,90 | 1,13 | 0,88 | 1,60 | 2,42 | 3,33 |
| poziomka sft run24/iter_0001717 (v8 + jakość50, gbs16, 16k/640k, t0,8) | chat | nie | 3 | **2,26** | 2,14–2,37 | 0 | 89% | 3,40 | 3,30 | 1,97 | 2,00 | 0,78 | 1,20 | 2,30 | 3,12 |
| poziomka-instruct-2026-12-24-experimental-OPRD-PowerOPD-a10 (OPRD-250 + PowerOPD 90, 16k/640k) | chat | nie | 3 | **2,26** | 2,18–2,32 | 0 | 97% | 3,33 | 4,33 | 1,65 | 1,43 | 0,42 | 1,17 | 2,56 | 3,22 |
| poziomka sft run15/iter_0005214 (v8, gbs16, 16k/640k) | chat | nie | 3 | **2,25** | 2,16–2,31 | 0 | 94% | 3,12 | 3,52 | 2,05 | 1,72 | 0,95 | 0,93 | 2,50 | 3,20 |
| poziomka sft run25/iter_0006865 (v8 + jakość50, gbs4, 16k/640k) | chat | nie | 3 | **2,25** | 2,21–2,28 | 0 | 88% | 3,21 | 3,69 | 2,42 | 1,46 | 0,85 | 0,94 | 2,38 | 3,03 |
| poziomka-link-v05-cov-400 (16k/640k) | chat | nie | 3 | **2,25** | 2,22–2,27 | 0 | 92% | 3,25 | 3,50 | 2,15 | 1,66 | 0,97 | 0,88 | 2,38 | 3,22 |
| poziomka-oprd-link-v04-var-1000 (16k/640k) | chat | nie | 3 | **2,24** | 2,09–2,40 | 0 | 90% | 3,25 | 3,57 | 2,00 | 1,68 | 0,62 | 0,90 | 2,65 | 3,27 |
| poziomka sft run23/iter_0003433 (v8 + jakość50, gbs8, 16k/640k) | chat | nie | 3 | **2,23** | 2,11–2,29 | 0 | 92% | 3,12 | 3,42 | 2,32 | 1,40 | 0,78 | 0,87 | 2,65 | 3,22 |
| poziomka-link-v05-cov-200 (16k/640k) | chat | nie | 3 | **2,22** | 2,08–2,31 | 0 | 92% | 3,50 | 3,52 | 1,98 | 1,49 | 1,02 | 0,73 | 2,28 | 3,17 |
| poziomka-oprd-link-v04-var-500 (16k/640k) | chat | nie | 3 | **2,21** | 2,09–2,29 | 1 | 88% | 3,27 | 3,57 | 2,00 | 1,48 | 0,65 | 0,88 | 2,71 | 3,17 |
| poziomka-oprd-link-v04-cov-50 (16k/640k) | chat | nie | 3 | **2,17** | 2,12–2,25 | 0 | 96% | 3,38 | 3,73 | 1,50 | 1,23 | 0,65 | 1,33 | 2,18 | 3,33 |
| poziomka sft run11/iter_0002756 (v6, gbs16, 16k/640k) | chat | nie | 3 | **2,15** | 2,12–2,16 | 0 | 88% | 3,05 | 3,14 | 2,38 | 1,85 | 0,85 | 0,95 | 1,87 | 3,12 |
| poziomka sft run26/iter_0013729 (v8 + jakość50, gbs2, 16k/640k) | chat | nie | 3 | **2,15** | 2,14–2,17 | 0 | 90% | 2,95 | 3,50 | 2,13 | 1,38 | 0,95 | 1,00 | 2,22 | 3,07 |
| Slayer1B-1.09-Instruct-26.11 | chat | brak | 3 | **2,14** | 2,13–2,15 | 0 | 92% | 3,30 | 3,22 | 2,03 | 1,03 | 0,32 | 0,83 | 2,77 | 3,63 |
| poziomka-instruct-2026-10-13-della (16k/640k) | chat | nie | 3 | **2,13** | 1,99–2,24 | 0 | 90% | 3,10 | 3,39 | 1,68 | 1,70 | 0,94 | 1,17 | 2,10 | 2,98 |
| oprd link opd 370 (16k/640k) | chat | nie | 3 | **2,13** | 2,04–2,23 | 0 | 97% | 3,03 | 3,90 | 1,83 | 0,81 | 0,43 | 0,87 | 2,55 | 3,53 |
| poziomka-instruct-2026-10-10-della (16k/640k) | chat | nie | 3 | **2,12** | 2,01–2,18 | 0 | 95% | 3,58 | 2,90 | 2,03 | 1,54 | 0,37 | 1,23 | 2,40 | 2,87 |
| cpral/poziomka-instruct-2026-10-10 (16k/640k) | chat | nie | 3 | **2,12** | 1,99–2,24 | 0 | 95% | 3,62 | 3,75 | 1,97 | 1,39 | 0,40 | 1,03 | 2,10 | 2,82 |
| poziomka-link50-poweropd-a10 (link-256d-50 + PowerOPD 90, 16k/640k) | chat | nie | 3 | **2,12** | 1,89–2,28 | 0 | 97% | 3,12 | 3,82 | 1,72 | 1,16 | 0,52 | 1,03 | 2,34 | 3,23 |
| poziomka sft run21/iter_0004094 (jakość50, gbs16, 16k/640k) | chat | nie | 3 | **2,11** | 1,96–2,21 | 0 | 94% | 3,15 | 3,50 | 2,12 | 1,46 | 0,53 | 0,90 | 2,35 | 2,82 |
| poziomka kd run14/iter_0000635 (destylacja RKL k40, 8k→16k, gbs64) | chat | nie | 3 | **2,09** | 1,98–2,16 | 0 | 90% | 2,85 | 3,40 | 1,77 | 1,68 | 1,17 | 0,72 | 2,30 | 2,85 |
| poziomka kd run18/iter_0000197 (destylacja RKL k10 + CEEOS z Bielik-v3-Instruct, v8, t0,8, concurrency 8) | chat | nie | 3 | **2,09** | 2,03–2,22 | 4 | 96% | 3,08 | 3,40 | 1,80 | 0,95 | 0,53 | 1,30 | 2,40 | 3,20 |
| poziomka sft run10/iter_0001525 (v4, gbs16, 16k/640k) | chat | nie | 3 | **2,05** | 2,03–2,07 | 0 | 91% | 3,15 | 2,85 | 1,90 | 1,82 | 0,64 | 0,98 | 1,93 | 3,10 |
| poziomka sft run27/iter_0027458 (v8 + jakość50, gbs1, 16k/640k) | chat | nie | 3 | **2,05** | 1,92–2,27 | 0 | 92% | 3,28 | 3,30 | 2,40 | 1,36 | 0,96 | 0,60 | 2,12 | 2,33 |
| poziomka-link-v05-spectrum-200 (16k/640k) | chat | nie | 3 | **2,05** | 1,95–2,12 | 0 | 90% | 3,07 | 3,48 | 1,87 | 1,52 | 0,50 | 0,87 | 1,97 | 3,13 |
| poziomka-link-v05-bw-200 (16k/640k) | chat | nie | 3 | **2,04** | 1,98–2,08 | 0 | 91% | 3,25 | 3,65 | 1,38 | 1,47 | 0,70 | 0,82 | 1,87 | 3,15 |
| poziomka-link-v05-var-200 (16k/640k) | chat | nie | 3 | **2,04** | 1,97–2,14 | 0 | 91% | 3,15 | 3,90 | 2,02 | 1,44 | 0,33 | 0,58 | 1,88 | 3,05 |
| poziomka-instruct-2026-10-10-stock (16k/640k) | chat | nie | 3 | **2,03** | 1,94–2,15 | 0 | 94% | 3,22 | 2,82 | 1,73 | 1,18 | 0,55 | 1,13 | 2,45 | 3,18 |
| poziomka-link-v05-corr-200 (16k/640k) | chat | nie | 3 | **2,01** | 1,98–2,07 | 0 | 91% | 2,93 | 3,20 | 2,25 | 1,15 | 0,57 | 0,88 | 2,08 | 3,03 |
| poziomka-instruct-2026-10-13-fusion (16k/640k) | chat | nie | 3 | **2,00** | 1,92–2,08 | 0 | 96% | 3,23 | 3,27 | 1,72 | 1,08 | 0,30 | 1,13 | 2,36 | 2,85 |
| poziomka sft run7/iter_0000846 (v13, gbs16, 16k/640k) | chat | nie | 3 | **1,99** | 1,91–2,13 | 0 | 93% | 3,08 | 3,04 | 1,77 | 1,11 | 0,23 | 1,02 | 2,32 | 3,30 |
| poziomka kd run16/iter_0005214 (destylacja RKL k10, v8, gbs16, 16k/640k) | chat | nie | 3 | **1,95** | 1,87–2,02 | 0 | 96% | 2,73 | 3,73 | 1,68 | 0,85 | 0,93 | 0,67 | 2,38 | 2,60 |
| poziomka-instruct-2026-10-07-sce (v13, 16k/640k) | chat | nie | 3 | **1,95** | 1,79–2,15 | 0 | 96% | 3,08 | 3,29 | 1,78 | 0,99 | 0,37 | 1,12 | 2,32 | 2,65 |
| poziomka sft run22/iter_0004094 (jakość50, start z bazy, gbs16, 16k/640k) | chat | nie | 3 | **1,89** | 1,82–2,01 | 0 | 96% | 2,68 | 3,85 | 1,73 | 1,28 | 0,32 | 0,67 | 1,90 | 2,62 |
| poziomka-oprd-link-v04-equal-250 (16k/640k) | chat | nie | 3 | **1,89** | 1,87–1,91 | 0 | 94% | 2,88 | 2,87 | 2,00 | 1,32 | 0,83 | 0,95 | 2,00 | 2,23 |
| poziomka-oprd-link-v04-balance-100 (16k/640k) | chat | nie | 3 | **1,85** | 1,79–1,89 | 0 | 93% | 2,97 | 3,17 | 1,65 | 1,14 | 0,55 | 0,98 | 1,73 | 2,57 |
| poziomka sft run13/iter_0001350 (uczeń lotnictwa, 6k, gbs64) | chat | nie | 3 | **1,82** | 1,64–2,03 | 0 | 95% | 2,87 | 2,78 | 1,33 | 0,84 | 0,68 | 0,93 | 2,12 | 2,93 |
| poziomka sft run5/iter_0000212 (16k/640k) | chat | nie | 3 | **1,73** | 1,65–1,89 | 0 | 97% | 2,92 | 2,66 | 1,93 | 0,63 | 0,23 | 0,98 | 1,92 | 2,60 |
| poziomka-instruct-2026-09-30-7 (16k/640k, t0,6 min_p) | chat | nie | 3 | **1,66** | 1,56–1,78 | 0 | 94% | 2,85 | 2,72 | 1,43 | 0,89 | 0,25 | 0,97 | 1,72 | 2,38 |
| poziomka-instruct-2026-09-30-1 (8k/84k, t0,8) | chat | nie | 3 | **1,65** | 1,52–1,85 | 0 | 95% | 2,52 | 2,66 | 1,72 | 1,43 | 0,32 | 0,83 | 1,38 | 2,42 |
| poziomka-instruct-2026-09-30-5 (8k/84k, t0,8) | chat | nie | 3 | **1,64** | 1,58–1,70 | 0 | 94% | 2,72 | 2,24 | 1,53 | 1,13 | 0,45 | 0,67 | 1,83 | 2,55 |
| poziomka-oprd-link-nopca-100 (16k/640k) | chat | nie | 3 | **1,64** | 1,53–1,72 | 0 | 95% | 2,62 | 2,58 | 1,67 | 0,79 | 0,23 | 0,90 | 1,64 | 2,62 |
| poziomka-instruct-2026-09-30-6 (8k/84k) | chat | nie | 3 | **1,61** | 1,44–1,83 | 0 | 95% | 2,00 | 2,58 | 1,78 | 1,42 | 0,80 | 1,13 | 1,55 | 1,63 |
| poziomka-instruct-2026-09-30-4 (8k/84k, t0,8) | chat | nie | 3 | **1,58** | 1,44–1,70 | 0 | 92% | 2,55 | 2,57 | 1,60 | 0,91 | 0,32 | 0,77 | 1,50 | 2,38 |
| poziomka-instruct-2026-09-30-6 (8k/84k, t0,8) | chat | nie | 3 | **1,58** | 1,49–1,62 | 0 | 96% | 2,43 | 2,45 | 1,65 | 0,98 | 0,58 | 0,97 | 1,50 | 2,02 |
| poziomka-instruct-2026-09-30-7 (8k/84k) | chat | nie | 3 | **1,57** | 1,28–1,88 | 0 | 93% | 2,33 | 2,23 | 1,77 | 1,35 | 0,38 | 0,97 | 1,48 | 2,05 |
| poziomka-instruct-2026-12-24-experimental-OPRD (run15 + OPRD-Bridge 250, 16k/640k) | chat | nie | 3 | **1,56** | 1,52–1,60 | 0 | 97% | 2,40 | 2,67 | 1,23 | 0,71 | 0,97 | 1,13 | 1,27 | 2,05 |
| poziomka-oprd-link-v02-100 (16k/640k) | chat | nie | 3 | **1,55** | 1,53–1,59 | 0 | 96% | 2,50 | 2,53 | 1,22 | 0,94 | 0,27 | 0,92 | 1,55 | 2,43 |
| poziomka-instruct-2026-09-30-5 (8k/84k) | chat | nie | 3 | **1,54** | 1,49–1,61 | 0 | 94% | 2,15 | 2,27 | 1,25 | 1,46 | 0,58 | 1,23 | 1,40 | 1,95 |
| poziomka kd run17/iter_0000788 (destylacja RKL k10 z Bielik-v3-Instruct, v8, t0,8) | chat | nie | 3 | **1,54** | 1,48–1,59 | 1 | 96% | 2,18 | 2,36 | 1,63 | 0,66 | 0,20 | 0,72 | 1,72 | 2,87 |
| poziomka-instruct-2026-09-30-7 (16k/640k, sampler ucznia) | chat | nie | 3 | **1,54** | 1,38–1,62 | 1 | 95% | 2,88 | 1,98 | 1,20 | 1,02 | 0,37 | 0,75 | 1,52 | 2,58 |
| poziomka-instruct-2026-09-30-7 (8k/84k, t0,8) | chat | nie | 3 | **1,54** | 1,49–1,62 | 0 | 94% | 2,55 | 2,37 | 1,45 | 0,88 | 0,38 | 0,77 | 1,58 | 2,35 |
| poziomka-instruct-2026-09-30-1 (8k/84k) | chat | nie | 3 | **1,51** | 1,41–1,67 | 0 | 92% | 2,22 | 2,38 | 1,52 | 1,50 | 0,47 | 0,93 | 1,53 | 1,52 |
| poziomka-instruct-2026-09-30-3 (8k/84k) | chat | nie | 3 | **1,50** | 1,41–1,60 | 0 | 93% | 2,50 | 2,30 | 1,43 | 1,65 | 0,17 | 0,85 | 1,43 | 1,68 |
| poziomka sft 2026-09-24/iter_0000100 (8k/84k) | chat | nie | 3 | **1,48** | 1,39–1,60 | 0 | 94% | 2,02 | 2,07 | 1,17 | 1,58 | 0,30 | 0,98 | 1,92 | 1,82 |
| poziomka-instruct-2026-09-30-1 (16k/640k, t0,8) | chat | nie | 3 | **1,47** | 1,42–1,52 | 0 | 95% | 2,62 | 2,47 | 1,18 | 0,84 | 0,22 | 0,87 | 1,34 | 2,25 |
| poziomka sft 2026-09-24/iter_0000498 (8k/84k) | chat | nie | 3 | **1,45** | 1,40–1,49 | 0 | 95% | 2,55 | 2,33 | 1,53 | 1,08 | 0,38 | 0,51 | 1,27 | 1,91 |
| poziomka sft 2026-09-24/iter_0000498 (8k/84k, t0,8) | chat | nie | 3 | **1,44** | 1,36–1,54 | 0 | 94% | 2,55 | 2,25 | 1,10 | 1,49 | 0,28 | 0,55 | 1,22 | 2,10 |
| poziomka sft 2026-09-24/iter_0000498 | chat | nie | 3 | **1,42** | 1,30–1,50 | 0 | 95% | 2,32 | 2,33 | 1,13 | 1,24 | 0,22 | 0,77 | 1,73 | 1,62 |
| poziomka-instruct-2026-09-30-7 (8k/84k) | chat | tak | 3 | **1,41** | 1,26–1,54 | 42 | 84% | 2,43 | 2,25 | 1,00 | 1,35 | 0,30 | 1,13 | 1,37 | 1,42 |
| poziomka sft 2026-09-14/iter_0001718 | chat | nie | 3 | **1,40** | 1,31–1,51 | 0 | 93% | 2,28 | 2,09 | 1,75 | 0,95 | 0,05 | 0,77 | 1,25 | 2,12 |
| poziomka sft 2026-09-24/iter_0000100 | chat | nie | 3 | **1,40** | 1,27–1,49 | 0 | 94% | 2,05 | 1,84 | 1,72 | 1,00 | 0,43 | 0,92 | 1,38 | 1,85 |
| poziomka sft 2026-09-14/iter_0001200 | chat | nie | 3 | **1,40** | 1,30–1,46 | 0 | 90% | 2,50 | 2,01 | 1,62 | 1,25 | 0,17 | 0,57 | 0,83 | 2,27 |
| poziomka-instruct-2026-09-30-1 (16k/640k) | chat | nie | 3 | **1,37** | 1,36–1,41 | 0 | 95% | 2,27 | 2,20 | 1,50 | 1,31 | 0,37 | 0,85 | 1,22 | 1,28 |
| poziomka-instruct-2026-09-30-4 (8k/84k) | chat | nie | 3 | **1,37** | 1,27–1,52 | 0 | 94% | 2,00 | 2,43 | 1,42 | 1,15 | 0,30 | 0,98 | 1,13 | 1,50 |
| poziomka sft 2026-09-24/iter_0000400 (8k/84k) | chat | nie | 3 | **1,36** | 1,32–1,42 | 0 | 92% | 2,42 | 2,13 | 1,83 | 1,16 | 0,25 | 0,93 | 1,02 | 1,10 |
| polanka-3.7B-exp-260922 (t0,8) | chat | nie | 3 | **1,34** | 1,26–1,45 | 3 | 90% | 1,50 | 2,21 | 1,67 | 1,20 | 0,68 | 0,75 | 1,00 | 1,70 |
| poziomka-instruct-2026-09-30-3 (8k/84k, t0,8) | chat | nie | 3 | **1,30** | 1,28–1,32 | 0 | 94% | 2,38 | 2,10 | 1,05 | 0,77 | 0,32 | 0,70 | 1,38 | 1,65 |
| poziomka-instruct-2026-09-30-5 (8k/84k) | chat | tak | 3 | **1,28** | 1,24–1,34 | 49 | 82% | 2,50 | 2,11 | 0,72 | 1,37 | 0,34 | 0,77 | 1,23 | 1,23 |
| poziomka sft 2026-09-24/iter_0000400 (8k/84k, t0,8) | chat | nie | 3 | **1,27** | 1,19–1,40 | 0 | 91% | 2,32 | 1,90 | 1,15 | 1,26 | 0,13 | 0,47 | 1,22 | 1,72 |
| poziomka sft 2026-09-24/iter_0000100 (8k/84k) | chat | tak | 3 | **1,24** | 1,11–1,44 | 51 | 83% | 2,27 | 2,35 | 0,90 | 0,87 | 0,07 | 0,95 | 0,98 | 1,53 |
| poziomka-instruct-2026-09-30-5 (8k/84k, t0,8) | chat | tak | 3 | **1,22** | 1,14–1,35 | 19 | 90% | 2,60 | 1,73 | 1,10 | 0,91 | 0,12 | 0,78 | 0,87 | 1,63 |
| poziomka-instruct-2026-09-30-1 (8k/84k) | chat | tak | 3 | **1,21** | 1,16–1,27 | 51 | 82% | 2,23 | 1,92 | 0,92 | 1,05 | 0,48 | 0,85 | 0,98 | 1,28 |
| poziomka sft 2026-09-24/iter_0000498 | chat | tak | 3 | **1,21** | 1,10–1,27 | 23 | 86% | 2,65 | 1,93 | 0,68 | 1,22 | 0,15 | 0,67 | 1,12 | 1,23 |
| poziomka-instruct-2026-09-30-6 (8k/84k) | chat | tak | 3 | **1,21** | 1,11–1,29 | 47 | 80% | 2,32 | 1,90 | 0,75 | 1,22 | 0,28 | 0,75 | 1,23 | 1,25 |
| poziomka-instruct-2026-09-30-7 (8k/84k, t0,8) | chat | tak | 3 | **1,20** | 1,11–1,28 | 30 | 88% | 2,72 | 1,80 | 1,15 | 0,85 | 0,12 | 0,65 | 0,83 | 1,47 |
| poziomka-instruct-2026-09-30-7 (16k/640k, t0,6 min_p) | chat | tak | 3 | **1,20** | 1,16–1,22 | 32 | 87% | 2,55 | 1,78 | 0,82 | 0,85 | 0,40 | 0,70 | 1,13 | 1,32 |
| poziomka-simopd-150 (16k/640k) | chat | nie | 3 | **1,19** | 1,00–1,40 | 0 | 91% | 1,63 | 1,47 | 1,23 | 1,50 | 0,30 | 0,95 | 0,92 | 1,55 |
| poziomka-instruct-2026-09-30-6 (8k/84k, t0,8) | chat | tak | 3 | **1,18** | 1,10–1,25 | 27 | 88% | 2,63 | 1,94 | 0,55 | 1,00 | 0,15 | 0,78 | 0,75 | 1,65 |
| poziomka sft 2026-09-24/iter_0000498 (8k/84k) | chat | tak | 3 | **1,17** | 1,08–1,25 | 42 | 85% | 2,38 | 1,85 | 0,67 | 1,15 | 0,19 | 0,70 | 0,97 | 1,43 |
| cpral/poziomka-instruct-2026-10-10 (8k/84k, t0,3 fp0,05) | chat | tak | 1 | **1,15** | — | 37 | 71% | 2,30 | 1,10 | 1,15 | 1,26 | 0,55 | 0,55 | 1,15 | 1,15 |
| cpral/poziomka-instruct-2026-10-10 (16k/640k, t1,0 min_p 0,25 fp0,05) | chat | tak | 3 | **1,13** | 1,05–1,18 | 130 | 67% | 2,32 | 1,39 | 1,17 | 1,63 | 0,07 | 0,55 | 1,03 | 0,90 |
| poziomka sft run10/iter_0001525 (v4, gbs16, 16k/640k, fp0,05) | chat | tak | 3 | **1,12** | 1,03–1,19 | 89 | 70% | 2,15 | 1,20 | 1,02 | 1,38 | 0,59 | 0,83 | 0,77 | 1,03 |
| poziomka sft 2026-09-14/iter_0000800 | chat | nie | 3 | **1,12** | 1,08–1,15 | 0 | 94% | 2,24 | 1,88 | 0,82 | 0,50 | 0,18 | 0,28 | 0,81 | 2,22 |
| poziomka-instruct-2026-09-30-1 (16k/640k, t0,8) | chat | tak | 3 | **1,11** | 1,03–1,15 | 39 | 88% | 2,52 | 1,85 | 0,52 | 0,84 | 0,45 | 0,48 | 0,65 | 1,52 |
| poziomka sft 2026-09-24/iter_0000100 | chat | tak | 3 | **1,10** | 0,97–1,21 | 33 | 86% | 2,02 | 1,53 | 0,82 | 1,10 | 0,42 | 0,77 | 1,05 | 1,12 |
| poziomka sft run11/iter_0002756 (v6, gbs16, 16k/640k, rep1,10) | chat | tak | 1 | **1,09** | — | 19 | 81% | 2,00 | 1,05 | 0,90 | 1,21 | 0,35 | 0,50 | 1,05 | 1,74 |
| poziomka-instruct-2026-09-30-1 (8k/84k, t0,8) | chat | tak | 3 | **1,08** | 1,06–1,10 | 33 | 86% | 2,80 | 1,65 | 0,47 | 0,43 | 0,28 | 0,73 | 0,80 | 1,42 |
| poziomka sft 2026-09-24/iter_0000498 (8k/84k, t0,8) | chat | tak | 3 | **1,08** | 0,96–1,22 | 45 | 85% | 2,23 | 1,87 | 0,37 | 1,05 | 0,47 | 0,73 | 0,67 | 1,28 |
| cpral/poziomka-instruct-2026-10-10 (8k/84k, t1,0 min_p 0,25 fp0,05) | chat | tak | 3 | **1,07** | 1,00–1,14 | 109 | 72% | 2,03 | 1,74 | 0,80 | 0,51 | 0,47 | 0,58 | 1,17 | 1,27 |
| poziomka sft 2026-09-24/iter_0000200 (8k/84k) | chat | nie | 3 | **1,07** | 1,02–1,12 | 0 | 93% | 2,08 | 1,35 | 1,40 | 1,22 | 0,20 | 0,65 | 0,72 | 0,97 |
| poziomka-link-256d-50 (16k/640k) | chat | nie | 3 | **1,07** | 0,96–1,16 | 0 | 98% | 2,07 | 1,97 | 0,98 | 0,28 | 0,15 | 0,73 | 0,82 | 1,55 |
| poziomka sft run21/iter_0004094 (jakość50, gbs16, 16k/640k, fp0,05) | chat | tak | 1 | **1,06** | — | 58 | 58% | 2,10 | 1,50 | 0,85 | 0,90 | 0,55 | 0,25 | 0,70 | 1,65 |
| poziomka sft 2026-09-14/iter_0001718 | compl. | tak | 3 | **1,06** | 0,92–1,16 | 12 | 87% | 2,07 | 1,86 | 0,97 | 1,22 | 0,05 | 0,58 | 0,55 | 1,22 |
| poziomka sft 2026-09-24/iter_0000400 (8k/84k, t0,8) | chat | tak | 3 | **1,05** | 0,94–1,18 | 36 | 84% | 2,25 | 1,40 | 0,95 | 0,76 | 0,32 | 0,57 | 0,82 | 1,32 |
| poziomka-instruct-2026-09-30-1 (16k/640k) | chat | tak | 3 | **1,04** | 0,87–1,16 | 34 | 85% | 1,73 | 1,83 | 0,60 | 1,43 | 0,28 | 0,68 | 0,48 | 1,25 |
| poziomka sft 2026-09-14/iter_0000400 | chat | nie | 3 | **1,04** | 0,95–1,13 | 0 | 90% | 2,12 | 1,62 | 0,95 | 0,60 | 0,05 | 0,53 | 0,80 | 1,60 |
| poziomka sft 2026-09-24/iter_0000400 (8k/84k) | chat | tak | 3 | **1,04** | 0,97–1,08 | 56 | 80% | 2,27 | 1,67 | 0,97 | 0,69 | 0,27 | 0,67 | 0,88 | 0,88 |
| polanka-3.7B-exp-260922 (t0,8) | chat | tak | 3 | **1,01** | 0,89–1,13 | 4 | 85% | 1,58 | 1,68 | 0,87 | 1,56 | 0,02 | 0,65 | 0,38 | 1,43 |
| poziomka-instruct-2026-09-30-3 (8k/84k, t0,8) | chat | tak | 3 | **1,01** | 1,00–1,03 | 21 | 90% | 2,18 | 1,53 | 0,90 | 0,71 | 0,13 | 0,62 | 0,82 | 1,22 |
| poziomka-instruct-2026-09-30-3 (8k/84k) | chat | tak | 3 | **1,00** | 0,87–1,09 | 55 | 81% | 1,97 | 1,50 | 0,75 | 1,11 | 0,08 | 0,53 | 0,69 | 1,42 |
| GoLLeM-v6-250M-Instruct-v1 | chat | brak | 3 | **1,00** | 0,87–1,09 | 0 | 90% | 1,52 | 0,87 | 1,22 | 0,75 | 0,83 | 0,66 | 0,92 | 1,27 |
| poziomka sft 2026-09-24/iter_0000200 (8k/84k, t0,8) | chat | nie | 3 | **0,98** | 0,91–1,03 | 0 | 96% | 1,63 | 1,25 | 1,12 | 1,30 | 0,18 | 0,30 | 0,89 | 1,15 |
| polanka-3.7B-exp | compl. | tak | 3 | **0,97** | 0,81–1,19 | 0 | 88% | 1,60 | 1,53 | 1,07 | 1,10 | 0,45 | 0,57 | 0,40 | 1,08 |
| poziomka-instruct-2026-09-30-4 (8k/84k, t0,8) | chat | tak | 3 | **0,97** | 0,91–1,02 | 39 | 86% | 2,27 | 1,28 | 0,40 | 1,12 | 0,08 | 0,52 | 0,62 | 1,45 |
| polanka-3.7B-exp | chat | brak | 3 | **0,95** | 0,87–1,00 | 8 | 87% | 1,50 | 1,27 | 1,02 | 1,29 | 0,47 | 0,55 | 0,37 | 1,13 |
| poziomka-instruct-2026-09-30-4 (8k/84k) | chat | tak | 3 | **0,94** | 0,89–0,99 | 70 | 79% | 2,05 | 1,73 | 0,55 | 0,80 | 0,22 | 0,63 | 0,58 | 0,93 |
| poziomka-instruct-2026-10-07-sce (v13, 16k/640k, fp0,05) | chat | tak | 3 | **0,93** | 0,86–1,03 | 137 | 67% | 1,68 | 1,53 | 0,60 | 0,84 | 0,24 | 0,78 | 0,80 | 0,93 |
| poziomka sft run5/iter_0000212 (16k/640k, prefill, t1,0 fp0,05) | chat | prefill | 1 | **0,90** | — | 32 | 79% | 2,10 | 1,40 | 0,65 | 1,05 | 0,05 | 0,50 | 0,45 | 1,00 |
| polka-1.1b-chat | chat | brak | 3 | **0,88** | 0,80–1,01 | 0 | 97% | 1,28 | 1,63 | 0,81 | 0,57 | 0,45 | 0,38 | 0,47 | 1,45 |
| poziomka sft 2026-09-24/iter_0000300 (8k/84k) | chat | nie | 3 | **0,87** | 0,83–0,89 | 0 | 91% | 1,80 | 0,85 | 1,35 | 1,22 | 0,30 | 0,42 | 0,47 | 0,53 |
| poziomka sft run12/iter_0001022 (v6-reasoning, gbs16, 16k/640k, fp0,05) | chat | tylko | 1 | **0,86** | — | 21 | 77% | 1,16 | 0,90 | 0,90 | 1,45 | 0,15 | 0,50 | 0,50 | 1,30 |
| poziomka sft 2026-09-24/iter_0000300 (8k/84k) | chat | tak | 3 | **0,84** | 0,76–0,92 | 53 | 80% | 1,77 | 1,17 | 0,98 | 0,64 | 0,43 | 0,75 | 0,43 | 0,57 |
| poziomka sft 2026-09-24/iter_0000300 (8k/84k, t0,8) | chat | nie | 3 | **0,82** | 0,76–0,87 | 0 | 95% | 1,85 | 0,90 | 1,32 | 0,58 | 0,13 | 0,33 | 0,62 | 0,82 |
| poziomka sft 2026-09-24/iter_0000200 (8k/84k) | chat | tak | 3 | **0,81** | 0,70–1,04 | 66 | 78% | 1,72 | 1,30 | 0,75 | 0,90 | 0,18 | 0,42 | 0,67 | 0,58 |
| poziomka sft 2026-09-24/iter_0000200 (8k/84k, t0,8) | chat | tak | 3 | **0,80** | 0,73–0,89 | 55 | 79% | 1,68 | 0,95 | 0,72 | 0,85 | 0,32 | 0,23 | 0,53 | 1,08 |
| poziomka sft 2026-09-21/iter_0000100 | chat | nie* | 3 | **0,79** | 0,75–0,85 | 48 | 82% | 1,43 | 1,31 | 0,60 | 0,61 | 0,30 | 0,77 | 0,73 | 0,55 |
| poziomka sft 2026-09-24/iter_0000300 (16k/640k, t0,6 min_p) | chat | nie | 3 | **0,71** | 0,61–0,81 | 2 | 92% | 1,62 | 0,97 | 1,02 | 0,73 | 0,12 | 0,43 | 0,38 | 0,44 |
| poziomka sft 2026-09-24/iter_0000300 (8k/84k, t0,8) | chat | tak | 3 | **0,70** | 0,66–0,73 | 55 | 80% | 1,55 | 0,76 | 0,83 | 0,71 | 0,25 | 0,42 | 0,30 | 0,78 |
| poziomka sft 2026-09-14/iter_0000800 | chat | tak | 3 | **0,68** | 0,62–0,71 | 42 | 70% | 1,17 | 0,51 | 0,37 | 0,99 | 0,23 | 0,33 | 0,38 | 1,42 |
| poziomka sft 2026-09-09/iter_0000400 | compl. | mixed 53% | 3 | **0,66** | 0,62–0,72 | 0 | 94% | 1,35 | 0,85 | 0,68 | 0,63 | 0,15 | 0,22 | 0,53 | 0,92 |
| poziomka sft 2026-09-09/iter_0000400 | compl. | tak | 3 | **0,66** | 0,61–0,71 | 22 | 80% | 1,33 | 0,98 | 0,85 | 0,46 | 0,07 | 0,27 | 0,28 | 1,03 |
| poziomka sft 2026-09-14/iter_0001718 | chat | tak | 3 | **0,59** | 0,55–0,63 | 45 | 69% | 1,08 | 0,41 | 0,37 | 0,79 | 0,02 | 0,45 | 0,53 | 1,08 |
| poziomka sft 2026-09-24/iter_0000300 (16k/640k, t0,6 min_p) | chat | tak | 3 | **0,52** | 0,51–0,54 | 82 | 75% | 1,38 | 0,88 | 0,32 | 0,59 | 0,18 | 0,33 | 0,18 | 0,32 |
| poziomka sft 2026-09-14/iter_0000400 | chat | tak | 3 | **0,50** | 0,45–0,57 | 50 | 65% | 1,07 | 0,38 | 0,33 | 0,51 | 0,40 | 0,40 | 0,10 | 0,83 |
| poziomka sft 2026-09-14/iter_0001200 | chat | tak | 3 | **0,41** | 0,29–0,47 | 62 | 57% | 0,75 | 0,52 | 0,17 | 0,48 | 0,02 | 0,25 | 0,30 | 0,77 |
| APT3-1B-Instruct-v1 | compl. | brak | 3 | **0,38** | 0,34–0,44 | 0 | 94% | 0,53 | 0,53 | 0,45 | 0,48 | 0,17 | 0,30 | 0,13 | 0,47 |
| poziomka sft 2026-09-21/iter_0000100 | chat | tak | 3 | **0,37** | 0,29–0,41 | 245 | 43% | 0,55 | 0,81 | 0,48 | 0,45 | 0,07 | 0,15 | 0,19 | 0,25 |
| poziomka sft 2026-09-21/iter_0000535 | chat | nie | 3 | **0,21** | 0,20–0,21 | 21 | 59% | 0,48 | 0,29 | 0,29 | 0,52 | 0,00 | 0,00 | 0,02 | 0,07 |
| poziomka sft 2026-09-21/iter_0000535 | chat | tak | 3 | **0,09** | 0,04–0,11 | 335 | 17% | 0,03 | 0,08 | 0,28 | 0,08 | 0,22 | 0,00 | 0,00 | 0,00 |

Kolumny kategorii: piśmiennictwo, odgrywanie ról, wnioskowanie, matematyka,
kodowanie, ekstrakcja, nauki ścisłe, humanistyka. „Puste" to tury, w których
model nie wygenerował odpowiedzi (na 160). „Pol." to odsetek odpowiedzi
rozpoznanych jako polskie — statystyka opisowa, nie składnik wyniku. „Rozrzut"
to zakres wyników z kolejnych przebiegów. API: `chat` to `/chat/completions`,
`compl.` to `/completions` z szablonem renderowanym lokalnie. „Myślenie: brak"
oznacza, że model nie generuje rozumowania w tej konfiguracji. „Myślenie:
tylko" przy `run12`: model trenowany wyłącznie na rozmowach z rozumowaniem, nie
ma trybu nothink — przy `enable_thinking = false` zapętla się, więc wiersza bez
rozumowania nie da się dla niego zmierzyć. `tak*` przy
Lingu: model rozumuje w każdej turze (480/480), ale dostawca nie wystawia
`reasoning_effort`, więc siły rozumowania nie da się przypiąć. `nie*` przy
`2026-09-21/iter_0000100`: szablon dostał `enable_thinking = false`, ale model
i tak rozumuje w większości tur — ta wersja serii jeszcze nie respektuje
przełącznika.

**Okno kontekstu, RoPE i temperatura.** Wiersze Poziomki bez adnotacji
zmierzono w oknie 16384 z `max_tokens = 7800`. Dopisek `(8k/84k)` oznacza serwer
postawiony z oknem 8192 i RoPE 84000; tam `max_tokens = 3500`, bo tura 2 liczy
budżet podwójnie i więcej nie mieści się w oknie. Dopisek `t0,8` oznacza
`temperature = 0,8` zamiast 0,3 — reszta samplingu bez zmian. Dopisek
`(16k/640k)` przy `poziomka-instruct-2026-09-30-1` to okno 16384 i RoPE 640000
z `max_tokens = 7800`; ten model zmierzono w obu konfiguracjach, więc obie są
oznaczone jawnie. Ta sama liczba kroków treningu
w dwóch konfiguracjach serwera daje więc dwa osobne wiersze — nie są to dwa
modele.

**Dla serii `2026-09-24` okno 8192 z RoPE 84000 jest neutralne.** Cztery pomiary
na dwóch checkpointach dają +0,08 i +0,14 przy `iter_0000100`, ale +0,03 i −0,04
przy `iter_0000498` — a rozrzut między przebiegami tego samego ustawienia sięga
0,09. Pozorny przyrost przy setnej iteracji był więc szumem. Wniosek praktyczny:
model działa tak samo przy o połowę mniejszym oknie i o połowę mniejszym
budżecie tokenów, czyli da się go serwować taniej bez straty jakości. Krótszy
budżet zmniejsza za to zapętlenia (9% wobec 13% w wariancie `nie`), bo model ma
mniej miejsca na dryf w powtórzenia; w wariancie `tak` kosztuje jednak więcej
pustych tur (42 wobec 23), bo ślad rozumowania częściej nie zdąża się domknąć.

**Temperatura działa przeciwnie w obu wariantach.** Wartość 0,3 dobrano na
wczesnym checkpoincie, gdzie przy wyższej temperaturze model tracił spójność;
po pełnej epoce na wyczyszczonym korpusie ten kompromis przestał być potrzebny —
ale tylko bez rozumowania:

| `iter_0000498` (8k/84k) | t0,3 | t0,8 |
|---|---|---|
| `nie` | 1,45 | 1,44 |
| `tak` | 1,17 | 1,08 |

Bez rozumowania 0,8 jest darmowe: wynik ten sam, a zapętlenia spadają z 9% do
2% tur, bez kosztu w polszczyźnie (94% wobec 95%) ani w pustych turach (0
w obu). Z rozumowaniem zapętlenia też spadają (11% → 4%), lecz wynik traci 0,09,
i to w kategoriach, w których rozumowanie ma pomagać: wnioskowanie 0,67 → 0,37,
nauki ścisłe 0,97 → 0,67. Liczba pustych tur prawie się nie zmienia (42 → 45),
więc nie chodzi o to, że ślad przestaje się domykać — wyższa temperatura
rozprasza samo rozumowanie. Zalecenie dla tej serii: 0,8 dla `nie`, 0,3 dla
`tak`. W obu przypadkach różnice mieszczą się w rozrzucie między przebiegami,
więc mocniejszy jest argument z zapętleń niż z samego wyniku.

Inaczej wypada seria `2026-09-21`: `iter_0000535` przy przejściu na okno 16384
traci połowę wyniku (0,53 → 0,24), i to na krótkich promptach, gdzie długość
okna nie powinna mieć znaczenia. Skoro `2026-09-24` przenosi się między tymi
konfiguracjami bez szkody, wskazuje to na błędną konfigurację RoPE w tamtym
checkpoincie, a nie na wadę samego mechanizmu; wyniki `2026-09-21/iter_0000535`
z obu konfiguracji zostały do czasu wyjaśnienia poza tabelą.

**`poziomka-instruct-2026-09-30-1` to merge kilku checkpointów**, nie pojedynczy
krok treningu — stąd nazwa bez numeru iteracji. Jest to najwyżej oceniona
Poziomka w tabeli (1,65 wobec 1,48 poprzedniego lidera), przy zerze pustych tur
i 95% polszczyzny. Zmierzono go w obu konfiguracjach serwera i przy obu
temperaturach, osiem wierszy łącznie:

| `poziomka-instruct-2026-09-30-1` | 8k/84k | 16k/640k |
|---|---|---|
| `nie`, t0,3 | 1,51 | 1,37 |
| `nie`, t0,8 | **1,65** | 1,47 |
| `tak`, t0,3 | 1,21 | 1,04 |
| `tak`, t0,8 | 1,08 | 1,11 |

**Dla tego modelu okno 8192 z RoPE 84000 jest wyraźnie lepsze** — o 0,14 do 0,18
w trzech z czterech kombinacji, a przy `nie`/t0,8 przedziały rozrzutu nawet się
nie dotykają (1,52–1,85 wobec 1,42–1,52). Reakcja na konfigurację RoPE okazuje
się więc zależna od modelu: seria `2026-09-24` jest na tę zmianę obojętna,
`2026-09-21/iter_0000535` traci połowę wyniku, a merge traci spójnie, ale
umiarkowanie. Każdy model trzeba zmierzyć osobno.

**Temperatury nie da się ustalić raz dla wszystkich Poziomek** — zależy od tego,
w czym dany model jest mocny. Trzy merge'y na oknie 8192, wariant bez
rozumowania:

| merge | t0,3 | t0,8 | zmiana | matematyka przy t0,3 |
|---|---|---|---|---|
| `-1` | 1,51 | **1,65** | +0,14 | 1,50 |
| `-3` | **1,50** | 1,30 | −0,20 | 1,65 |
| `-4` | 1,37 | **1,58** | +0,21 | 1,15 |
| `-5` | 1,54 | **1,64** | +0,10 | 1,46 |
| `-6` | **1,61** | 1,58 | −0,03 | 1,42 |
| `-7` | **1,57** | 1,54 | −0,03 | 1,35 |

Wyższa temperatura pomaga modelom mocnym w tekstach otwartych, a szkodzi tym
mocnym w matematyce: `-3` ma najlepszą matematykę wśród Poziomek (1,65)
i traci 0,20, natomiast `-1` i `-4` mają ją słabszą i zyskują po ok. 0,2. Wzorzec
widać też w kategoriach — przy t0,8 `-4` rośnie w humanistyce (1,50 → 2,38)
i odgrywaniu ról (2,43 → 2,57), a matematyka spada (1,15 → 0,91).

Zapętlenia spadają przy wyższej temperaturze zawsze, we wszystkich merge'ach
(14% → 6% u `-4`, 11% → 3% u `-3`), ale u `-3` ta poprawa nie kompensuje strat
w treści. Wielkość zysku idzie w parze z tym, ile jest do ugaszenia: `-4` miał
14% zapętleń przy t0,3 i zyskuje 0,21, a `-5` tylko 10% i zyskuje 0,10.

**Udział wczesnych checkpointów w merge'u działa przeciwnie w obu wariantach.**
`-5` i `-7` składają się z tych samych dziewięciu checkpointów i różnią się
wyłącznie wagą grupy run2 (korpus v11, okno 8192): 25,5% wobec 9,6%.

| | `-5` (run2 25,5%) | `-7` (run2 9,6%) |
|---|---|---|
| `nie`, t0,8 | **1,64** | 1,54 |
| `tak`, t0,3 | 1,28 | **1,41** |

Odchudzenie run2 kosztuje 0,10 bez rozumowania, a daje 0,13 z rozumowaniem.
Wczesne checkpointy wnoszą więc coś, co pomaga w trybie bezpośrednim,
a przeszkadza przy rozumowaniu. `-7` ma najlepszy wariant `tak` w całej tabeli
(1,41), a także najwyższą ekstrakcję (1,13) i wnioskowanie (1,00) w tym
wariancie.

**Seria `2026-09-24` ma dołek w środku treningu, nie plateau.** Przez długi czas
mieliśmy z run4 tylko `iter_0000100` i `iter_0000498` — dwa punkty oddalone
o cztery miliardy tokenów, między którymi krzywa wyglądała na płaską. Pomiar
`iter_0000200` pokazuje co innego:

| checkpoint | tokeny SFT | `nie` | `tak` |
|---|---|---|---|
| `iter_0000100` | 3,90 mld | 1,48 | 1,24 |
| `iter_0000200` | 4,89 mld | 1,07 | 0,81 |
| `iter_0000300` | 5,88 mld | **0,87** | **0,84** |
| `iter_0000400` | 6,88 mld | 1,36 | 1,04 |
| `iter_0000498` | 7,85 mld | 1,45 | 1,17 |

To wyraźne **V z dnem przy trzysetce**, a nie plateau. Model traci 0,61 przez
200 kroków, a potem odrabia 0,49 w ciągu samych stu — odcinek 300→400 odpowiada
za 80% odbudowy, ostatnie 98 kroków dokłada już tylko 0,09. Wniosek:
**nie wolno interpolować między odległymi checkpointami**; dwa punkty oddalone
o cztery miliardy tokenów rysowały tu spokojne plateau, pod którym kryło się
czterdziestoprocentowe załamanie.

W kategoriach widać, co się psuje. Między `iter_0000100` a `iter_0000300` bez
rozumowania nauki ścisłe spadają z 1,92 do 0,47, humanistyka z 1,82 do 0,53,
ekstrakcja z 0,98 do 0,42, a piśmiennictwo trzyma się najlepiej (2,02 → 1,80).
Model traci więc wiedzę i precyzję, zachowując płynność. Przy `iter_0000300`
oba warianty prawie się zrównują (0,87 wobec 0,84), bo spada głównie ten bez
rozumowania.

Odbudowa jest nierównomierna. Do `iter_0000400` umiejętności konwersacyjne
wracają w całości (odgrywanie ról 0,85 → 2,13, piśmiennictwo 1,80 → 2,42,
wnioskowanie 1,35 → 1,83), ale wiedza tylko do połowy poziomu z setki: nauki
ścisłe 0,47 → 1,02 wobec 1,92, humanistyka 0,53 → 1,10 wobec 1,82.

Uwagi przy czytaniu: wiersz `iter_0000200`/`tak` ma szeroki rozrzut
(0,70–1,04) i 66 pustych tur na 480 (14%). Warianty `tak` dla `iter_0000300`
mierzono dwukrotnie — pierwszy pomiar unieważniła awaria GPU, która dała
160/160 nieudanych zapytań w kilku przebiegach; w tabeli jest powtórka
z zerem błędów.

**Korzyść z 16k/640k należy do konkretnego modelu, nie do konfiguracji.**
Ten sam serwer i ten sam sampler (`t0,6`, `min_p 0,05`, `fp 0,15`) dają
przeciwne wyniki na merge'u i na zwykłym checkpoincie tej samej serii:

| | 8k/84k | 16k/640k, t0,6 min_p | różnica |
|---|---|---|---|
| merge `-7`, `nie` | 1,57 | **1,66** | +0,09 |
| merge `-7`, `tak` | **1,41** | 1,20 | −0,21 |
| `iter_0000300`, `nie` | **0,87** | 0,71 | −0,16 |
| `iter_0000300`, `tak` | **0,84** | 0,52 | −0,32 |

U `iter_0000300` traci się w obu trybach, choć zapętlenia spadają do 4% i 2%.
To kolejny przypadek, w którym **czystsza generacja idzie w parze z gorszym
wynikiem**: straty są w treści (wnioskowanie 1,35 → 1,02, matematyka
1,22 → 0,73), a w wariancie `tak` dochodzi 82 pustych tur wobec 53. Razem
z serią `2026-09-21` i merge'ami `-1`/`-5` to czwarty model o innej reakcji na
tę zmianę — konfiguracji RoPE nie da się więc ustalić raz dla rodziny.

**Sampler trzeba dobierać pod konfigurację RoPE, bo kierunek się odwraca.**
Wiersz `-7 (16k/640k, t0,6 min_p)` to `temperature = 0,6`, `top_p = 0,9`,
`min_p = 0,05`, `frequency_penalty = 0,15`. Na RoPE 84000 najlepsza dla
rozumowania była temperatura 0,9 (1 pusta tura na 48 prób), a 0,3 najgorsza
(5/48); na RoPE 640000 jest odwrotnie — przy 0,9 wychodzi 4–9/48, a najlepiej
wypada 0,5–0,6. Odrzucone na tej konfiguracji: `top_k` 20/40 i
`repetition_penalty` z zakresem dawały więcej pustych i urwanych tur, samo
`min_p` bez obniżenia temperatury schodziło tylko do 6/48.

Ten wiersz pokazuje też, że **czystsza generacja nie znaczy lepszy wynik**.
Wobec `-7 (8k/84k)` puste tury spadły z 42 do 32, a zapętlone z 11% do 1%, ale
wariant z rozumowaniem stracił 0,21 (1,41 → 1,20) — na wnioskowaniu, ekstrakcji
i naukach ścisłych. Bez rozumowania ta sama zmiana dała najwyższy wynik Poziomki
w tabeli (1,66). RoPE 640000 psuje więc samo rozumowanie, a sampler sprząta
wyłącznie objawy. Budżet nie jest tu winny: zero urwanych zapytań na 480 tur,
a w sondzie `max_tokens` 12000 i brak limitu dawały tyle samo pustych tur co
7800.

**Ostrożnie z wierszami `nie`/t0,3 u `-6` i `-7`.** Mają rozrzut 1,44–1,83
i 1,28–1,88 (odchylenie 0,20 i 0,30) — najszersze w tabeli. Przy takich
przedziałach różnice rzędu 0,05 między merge'ami nic nie znaczą i nie należy
na nich budować rankingu.

**`-5` jest najrówniejszym merge'em.** Wygrywa w trzech z czterech kombinacji,
a w czwartej remisuje z `-1` (1,64 wobec 1,65, przedziały 1,58–1,70 i 1,52–1,85
zachodzą). Ma najlepszy wynik z rozumowaniem wśród wszystkich Poziomek (1,28)
oraz najlepsze kodowanie (0,58) i ekstrakcję (1,23). Jest też najstabilniejszy:
rozrzut 0,06 w trzech kombinacjach, wobec 0,13–0,18 u `-1` i `-4`. Z rozumowaniem wyższa temperatura psuje kategorie analityczne
u wszystkich trzech — u `-1` matematyka 1,05 → 0,43 i wnioskowanie 0,92 → 0,47 —
choć zmniejsza puste tury (u `-4` z 70 do 39).

**`GoLLeM-v6-250M-Instruct-v1`** ([SlayerLab](https://huggingface.co/SlayerLab/GoLLeM-v6-250M-Instruct-v1),
Fabryka AI) nie jest modelem w formacie transformers: `config.json` nie ma pól
`architectures`, `model_type` ani `auto_map`, a warstwy siedzą we własnym
`modeling_gollem_v6.py`. Do tego architektura ma residual na wartościach
(`v + λ·v₀` z pierwszej warstwy), którego nie ma żadna architektura HF — i nie
jest to ozdobnik, bo λ w warstwach 14, 17 i 18 wynosi −1,44, −1,08 i −2,73.
Dlatego nie wstanie ani na vLLM, ani na SGLangu; mierzyliśmy go przez własny
serwer zgodny z OpenAI (`serwer_gollem.py` poza tym repozytorium).

Jego `max_tokens = 400` łamie regułę podwójnego budżetu świadomie: okno modelu
to 1024 tokeny, więc ścisłe jej trzymanie dawałoby 200 i ucinało turę 1
w połowie zdania. Ceną jest to, że przy długiej odpowiedzi prompt tury 2 bywa
obcinany od lewej. Nie zaszkodziło: zero pustych tur, zero zapętleń i 90%
polszczyzny na 480 tur.

**`Slayer1B-1.09-Instruct-26.11`** ([SlayerLab](https://huggingface.co/SlayerLab/Slayer1B-1.09-Instruct-26.11))
to ta sama rodzina architektur co GoLLeM v6, więc mierzyliśmy go tym samym
serwerem. Wymagał czterech dostosowań: brak biasów w `qkv` i `proj`, głowa
zapisana tylko jako `tok.weight`, `<|endoftext|>` na początku rozmowy oraz koniec
tury także na `<|endoftext|>` i `<|im_start|>`. Forward sprawdziliśmy wobec
referencyjnego `slayer_model.py` autorów: logity zgodne do 4·10⁻⁵, argmax na 100%
pozycji. Sampler to ustawienie autorów (`T 0,3 / top_p 0,9 /
repetition_penalty 1,1`), `max_tokens 1834` z reguły podwójnego budżetu przy
oknie 4096. Model nie rozumuje, więc wiersz jest tylko jeden.

Jeden przebieg odrzuciliśmy: na wsadzie 6 serwer wyczerpał 16 GB GPU i 12 zapytań
o turę 2 skończyło się błędem, który harness zapisał jako pustą odpowiedź.
Wiersz to trzy czyste przebiegi na wsadzie 4.

**`LFM3-1.7B`** ([Liquid AI](https://huggingface.co/LiquidAI/LFM3-1.7B)) mierzony na
własnym endpoincie vLLM (`--reasoning-parser qwen3`), oba warianty na tym samym
serwerze i samplerze autorów (`T 0,1 / top_k 50 / repetition_penalty 1,1`).
OpenRouter (`liquid/lfm-3-1.7b`) wymusza rozumowanie i odrzuca jego wyłączenie,
dlatego nie z niego. Przy `enable_thinking = false` model nie rozumował w żadnej
turze sondy. Ślad, gdy jest, prowadzi po angielsku.

**`loopy-pica-1.7B-SFT-FTPO-21-12-2026`** ([RockTheBoat](https://huggingface.co/RockTheBoat/loopy-pica-1.7B-SFT-FTPO-21-12-2026))
to architektura LFM3, mierzona na endpoincie vLLM autorów (`--reasoning-parser
qwen3`) z ich samplerem: `t0,7 / top_p 0,95 / top_k 40 / repetition_penalty
1,05`, `max_tokens 40000`, `enable_thinking = true`, `preserve_thinking = false`.
Model jest przeznaczony do pracy z rozumowaniem, więc wiersz jest tylko jeden.
Puste tury (7 na przebieg, 21 na 480) to głównie pętle w śladzie rozumowania:
16 z nich ma 80–130 tys. znaków i 71–98% powtórzonych 8-gramów, dwie to długie
rozumowania bez pętli, które przekroczyły budżet, a trzy kończą się po krótkim
śladzie bez odpowiedzi. Pętle występują mimo `repetition_penalty 1,05`,
najczęściej w turze 2 matematyki, rozumowania i programowania. Niski udział
polszczyzny wynika z pustych i nierozstrzygniętych tur; odpowiedzi w innym
języku to 5 na przebieg.

**`Bielik-11B-v3.1-Instruct`** ([cpral](https://huggingface.co/cpral/Bielik-11B-v3.1-Instruct-ungated))
na vLLM 0.34 z parserem `bielik` z `speakleash/bielik-tools`. Rozumowanie steruje
`reasoning_effort` w `chat_template_kwargs` (domyślnie `none`), a szablon
domyślnie wstrzykuje angielski system prompt (~1000 tokenów). Wiersze rozkładają
różnicę do v3.0 (7,53): sampler zalecany przez autorów (`t0,3`) zamiast
protokolarnego kosztuje 0,25, a wycięcie system promptu (`provider_system_prompt
= false`) nie pomaga (7,08 wobec 7,25). Po wyrównaniu obu v3.1 zostaje
słabszy od v3.0, głównie w matematyce (7,9–8,1 wobec 9,06).

**`poziomka-instruct-2026-12-24-experimental-OPRD`** ([RockTheBoat](https://huggingface.co/RockTheBoat/poziomka-instruct-2026-12-24-experimental-OPRD))
to run15 (iter 5214, 2,25) po 250 krokach OPRD-Bridge: destylacji reprezentacji
pośrednich z `instruktor-lotnictwa-7B-2` przez most rangi 8, bez straty KL na
tokenach, z limitem 256 tokenów odpowiedzi. Mierzony tym samym klasycznym
samplerem co run15, na sglang. Traci 0,69 (1,56 wobec 2,25) przy rozrzucie
0,08, w obu turach podobnie (T1 −0,71, T2 −0,67), najmocniej w matematyce,
naukach ścisłych i humanistyce. Pustych tur brak, polszczyzny więcej (97%
wobec 94%), więc spadek to jakość odpowiedzi, nie pętle.

**`poziomka-instruct-2026-12-24-experimental-OPRD-PowerOPD-a10`** ([RockTheBoat](https://huggingface.co/RockTheBoat/poziomka-instruct-2026-12-24-experimental-OPRD-PowerOPD-a10))
to OPRD-250 po 90 krokach PowerOPD (alpha 10, KL na próbkowanych tokenach
świeżych odpowiedzi ucznia, nauczyciel `instruktor-lotnictwa-7B-2`). Odrabia
całą stratę po OPRD (1,56 → 2,26) i wraca do poziomu run15 (2,25), ale profil
jest inny: tura 1 rośnie (2,56 wobec 2,46; role +1,07, piśmiennictwo +0,66),
tura 2 zostaje lekko poniżej (1,96 wobec 2,03), a rozumowanie, matematyka
i kod są słabsze w obu turach. Role to jedyna kategoria lepsza w obu turach.

**`poziomka-link-256d-50`** to lokalny checkpoint po 50 krokach treningu
„link” 256d (`poziomka_link/runs/link-256d-50steps-20261224-190203/step_00050`),
mierzony tym samym klasycznym samplerem co run15, OPRD i PowerOPD. Odpowiedzi
są płynne i polskie (98%, bez pustych tur), ale ogólnikowe i często omijają
zadanie (np. łamigłówkę odsyłają do „profesjonalisty”); najmocniej tracą
matematyka i kod.

**`poziomka-link50-poweropd-a10`** to link-256d-50 po 90 krokach PowerOPD
(alpha 10, pp6), tym samym przepisem co OPRD-PowerOPD-a10. Łańcuch: run15
(2,25) → link 50 (1,07) → PowerOPD 90 (2,12). PowerOPD odrabia prawie całą
stratę po link (+1,05), ale nie przebija run15 ani OPRD-PowerOPD (2,26). Tura 1
jest na poziomie OPRD-PowerOPD (2,55), różnica leży w turze 2 (1,69 wobec 1,96
i 2,03 u run15). Rozrzut przebiegów jest większy niż zwykle (1,89–2,28).

**`oprd link opd 370`** to lokalny checkpoint
`poziomka_link/runs/link-top16-370steps-20261225-014638/step_00370` (w API jako
`poziomka-link-256d-370`), mierzony tym samym klasycznym samplerem. Wynik
równy Final (2,13 wobec 2,12) przy połowie rozrzutu, tura 2 lepsza niż w Final
(1,80 wobec 1,69), ale nadal poniżej run15 (2,03). Najwyższa w serii
humanistyka (3,53), najniższa po naprawie matematyka (0,81).

**Seria link / PowerOPD (2026-12-25/26), uzupełnienie.** Wszystkie modele
mierzone klasycznym samplerem Poziomki (t0,6), punktem odniesienia jest run15
(2,25).

- **`poziomka-run15-poweropd-a10`** (`runs/run15-poweropd-a10-90steps-20261225-202331/step_00090`)
  to run15 po 90 krokach PowerOPD a10 bez OPRD i bez link: 2,27, tyle co
  OPRD-PowerOPD (2,26). Cały efekt serii OPRD/link + PowerOPD daje więc sam
  PowerOPD; wcześniejsze etapy niczego nie dokładają. Tura 1 rośnie (2,64),
  tura 2 spada (1,89 wobec 2,03).
- **`poziomka-oprd-link-v02-100`** i **`poziomka-oprd-link-nopca-100`**
  (`runs/link-v02-100steps-…`, `runs/link-nopca-100steps-…`, po 100 kroków):
  1,55 i 1,64, czyli poziom OPRD-250 przed naprawą. nopca zyskuje nad v02
  tylko w turze 2 (1,53 wobec 1,35).
- **`poziomka-oprd-link-v03-sft20k`** (`runs/wc1000-sft-pp8-train-20261226-152831/step_00313`)
  to SFT na 20 tys. przykładów (313 kroków) z checkpointu
  `white-power-1000steps/step_01000` (v03-1000). Ten checkpoint był zapadnięty:
  przy greedy generował same `\n`, a przy próbkowaniu ciągi „ i U+2000 z
  U+FFFD; nie był mierzony. Po SFT: 2,47, najlepsza Poziomka na tablicy, jedyna
  w serii z poprawą obu tur (T1 2,66, T2 2,28). Brak kontroli: nie wiadomo, ile
  daje sam SFT 20k na czystym run15.
- **`poziomka-oprd-link-v04-100`** (`runs/link-v04-train-*/rolling/step_00100`):
  2,27, pierwszy link, który bez naprawy PowerOPD trzyma poziom run15 (v02 i
  nopca po 100 krokach spadały do 1,55–1,64); tura 2 też bez straty (2,02).
  Rozrzut duży (2,00–2,42): przebieg 1 przegrywa szeroko, bez pustych tur
  i bez nadmiaru pętli, więc to szum próbkowania, nie awaria.
- **`poziomka-oprd-link-v04-equal-250`** (`runs/link-v04-balance250-equal-20261226-223628/step_00250`):
  1,89 przy bardzo małym rozrzucie (1,87–1,91), czyli −0,38 wobec v04-100.
  Traci w kategoriach tekstowych (humanistyka −1,24, role −1,05), rozumowanie
  i kod lekko rosną. Krok 100 tego samego treningu
  (**`poziomka-oprd-link-v04-balance-100`**, katalog `link-v04-balance200-20261226-193839/step_00100`)
  ma 1,85, więc spadek wobec v04-100 to skutek wariantu balance, nie dalszych
  kroków; między krokiem 100 a 250 wynik ogólny prawie stoi (+0,04).
- **`poziomka-oprd-link-v04-{corr,var,cov}-50`** (`runs/link-v04-<wariant>-sft50-*/step_00050`):
  trzy warianty po 50 krokach, mierzone równolegle na osobnych kartach.
  var 2,36 (jedyny z wyraźną poprawą tury 2: 2,15 wobec 2,03 u run15; kod
  1,12, najwięcej w serii link), corr 2,27 (najlepsza tura 1, 2,59), cov 2,17
  (jedyny ze stratą w turze 1). Wszystkie wyraźnie powyżej balance.
- **`poziomka-oprd-link-v04-var-500`** i **`-var-1000`** (`runs/link-v04-var-sft1000-20261227-024654/step_00500`, `step_01000`):
  dłuższy trening wariantu var, 2,21 i 2,24, czyli powrót do poziomu run15.
  Znikają zyski var-50 (kod 1,12 → 0,62–0,65, ekstrakcja 1,43 → 0,88–0,90,
  tura 2 2,15 → 1,95–2,01), rosną nauki ścisłe i matematyka; polszczyzna
  spada do 88–90%. Najlepszy punkt var to krótki trening (~50 kroków).
- **`poziomka-simopd-150`** (`poziomka_simopd/runs/d26-train-20261227-164441/step_00150`):
  1,19. simOPD psuje model jak OPRD-250 i link-256d-50 przed naprawą: 9–14
  zapętlonych tur na przebieg, odpowiedzi omijają zadanie, najmocniej tracą
  kategorie tekstowe.
- **`poziomka-simopd-150-sft20k`** (`runs/simopd150-sft-pp8-train-20261227-223200/step_00313`):
  to samo SFT 20k co v03-sft20k, ze startu simOPD-150. 2,50, najlepsza
  Poziomka na tablicy (humanistyka 4,07, role 4,12). Z zapadniętego v03-1000
  to samo SFT dało 2,47, więc wynik ok. 2,5 wyznacza SFT 20k prawie niezależnie
  od punktu startu. Kontrola na czystym run15 — patrz `poziomka-run15-sft20k`.
- **`poziomka-link-v05-{spectrum,corr,cov,bw,var}-200`** (`serve_v05.sh`,
  po 200 kroków): cov 2,22, reszta 2,01–2,05 (nierozróżnialne). Wszystkie
  poniżej v04 po 50 krokach i tracą w turze 2 (1,69–1,97). Ranking odwrócony
  wobec v04 (tam var najlepszy, cov najsłabszy). Nie rozdzielono wpływu
  wersji v05 od liczby kroków.
- **`poziomka-link-v05-cov-400`** (`runs/link-v05-cov-400-20261228-154824/step_00400`):
  2,25, cov nie traci na dłuższym treningu jak var (50 → 200 → 400 kroków:
  2,17 → 2,22 → 2,25), ale tylko wraca do run15. Tury się rozjeżdżają: tura 1
  rośnie do 2,67, tura 2 spada do 1,84.
- **`poziomka-run15-sft20k`** (`runs/run15-sft-pp8-train-20261228-185015/step_00313`):
  KONTROLA — to samo SFT 20k na czystym run15 daje 2,58 (2,43–2,75), najlepsza
  Poziomka na tablicy, co najmniej tyle co łańcuchy v03-1000 + SFT (2,47)
  i simOPD-150 + SFT (2,50). Cały zysk serii daje więc SFT 20k; etapy OPRD,
  link, PowerOPD i simOPD przed nim są zbędne. Tura 2 we wszystkich trzech
  wariantach SFT taka sama (2,27–2,28); czysty start ma najlepszą turę 1
  (2,87), kod (1,60) i nauki ścisłe (3,13).

Serie Poziomki nazwane są datą publikacji repozytorium:
`sft 2026-09-14` to [`cpral/poziomka_sft_2026_09_14_hf`](https://huggingface.co/cpral/poziomka_sft_2026_09_14_hf),
a `sft 2026-09-09` to `cpral/poziomka_sft_2026_09_09_hf` (lokalnie katalogi
`poziomka_sft_run2_v11_8192_hf` i `poziomka_sft_run2_09_09_hf`), a
`sft 2026-09-21` to `cpral/poziomka_sft_2026_09_21_hf` (lokalnie
`poziomka_sft_run3_v11_16384_hf`), a `sft 2026-09-24` to
`cpral/poziomka_sft_2026_09_24_hf` (lokalnie `poziomka_sft_run4_v12_16384_hf`).
Obie ostatnie serie mają okno kontekstu 16384 zamiast 8192.

**Wiersze `myślenie: tak` Poziomki poza `2026-09-24` są zaniżone.** Mierzono je
kodem, który przy otwartym bloku `<think>` kasował odpowiedzi modeli
odpowiadających bez rozumowania: pusty `reasoning_content` z serwera brano za
brak parsera i całą treść traktowano jako niezamknięty ślad. Po poprawce liczba
pustych tur w `2026-09-24` spadła z 132 do 33, a wynik wzrósł z 0,73 do 1,10.
Wiersze `2026-09-14`, `2026-09-09` oraz `2026-09-21/iter_0000535` czekają na
ponowny pomiar; do tego czasu traktuj je jako dolne oszacowanie. Oba wiersze
`2026-09-21/iter_0000100` i `2026-09-24` zmierzono już poprawionym kodem. Wiersze `nie`/`brak` oraz
modele z OpenRoutera są nietknięte, bo tam prompt nie zostawia otwartego bloku.

Sampling protokolarny to `temperature = 0,9`, `top_p = 0,9`, `top_k = 40`,
`repetition_penalty = 1,05`; sędzia wszędzie ten sam (`openai/gpt-5.6-luna`,
`reasoning_effort = none`, `seed = 42`). Odstępstwa, dopuszczone przez protokół:

- **Muse-Glimmer**: sampling zalecany przez kartę modelu (1,0 / 0,95 / top_k 64,
  bez repetition penalty).
- **GLM 5.3 Flash**: sampling zalecany przez kartę (1,0 / 0,95, bez top_k
  i bez repetition penalty).
- **MiMo v2.5**: sampling protokolarny bez repetition penalty,
  `reasoning_effort = low`.
- **Ling 3.0 Flash**: sampling protokolarny bez repetition penalty; siły
  rozumowania nie da się ustawić, bo dostawca nie obsługuje `reasoning_effort`.
- **DeepSeek V4.1 Flash i Nemotron 3.5 Lightning**: sampling protokolarny bez
  repetition penalty, `reasoning_effort = low`. Nemotron nie obsługuje `top_k`
  ani repetition penalty, więc idzie tylko na `temperature` i `top_p`. DeepSeek
  używa wariantu `:nitro`, który sortuje endpointy po przepustowości.
- **gpt-oss 20B i 120B**: sampling protokolarny, ale bez repetition penalty —
  kara za powtórzenia jest nie na miejscu przy modelu, który powtarza wątki
  w śladzie rozumowania.
- **Poziomka `sft 2026-09-24` i `sft 2026-09-21/iter_0000100`**:
  `temperature = 0,3`, `top_p = 0,9`,
  `frequency_penalty = 0,05`, bez `top_k` i bez repetition penalty. Checkpoint
  zapętla się przy samplingu protokolarnym — na 16 próbach trzy tury urywały
  się na limicie tokenów, a jedna linia powtarzała się 223 razy.
  `repetition_penalty = 1,10` też gasi pętle, ale wycina konkrety (zamiast
  Giżycka i Węgorzewa zostają „wędrówki i szlaki"), bo karze jednakowo
  wszystko, co już padło. `frequency_penalty` skaluje karę liczbą wystąpień
  tokenu; wartość 0,05 wybrana pomiarem na 24 pytaniach × 2 ziarna, przy
  którym żadna tura się nie urwała (0/48).
- **`max_tokens`** musi zmieścić się w oknie kontekstu, liczonym podwójnie ze
  względu na turę 2: 3500 przy oknie 32768 i większym, 1600 dla Qry i Polki
  (okno 4096), 600 dla APT3 (okno 2048). U modeli rozumujących ślad wchodzi do
  tego samego budżetu co odpowiedź, stąd 40000 dla GLM-a i obu gpt-oss.

## Gromada modeli rozumujących

Cztery modele mieszczą się w 7,36–7,73: Nemotron 3.5 Lightning, MiMo v2.5,
gpt-oss-120b i Ling 3.0 Flash. Dzielące je różnice są rzędu rozrzutu między
przebiegami tego samego modelu, a profile mają niemal identyczne — matematyka
9,7–9,9, piśmiennictwo 5,8–7,0, czyli rozstrzał około czterech punktów między
najlepszą a najgorszą kategorią.

Od gromady odstają dwa modele: DeepSeek V4.1 Flash (9,29), jedyny bez słabszej
strony językowej, i GLM 5.3 Flash (8,71). Czoła tabeli nie wyznacza więc ani
skala, ani sama obecność rozumowania — rozumują wszystkie cztery modele
z gromady.

