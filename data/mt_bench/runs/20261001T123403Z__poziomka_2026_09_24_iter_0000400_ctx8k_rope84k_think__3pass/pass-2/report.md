# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_24_iter_0000400_ctx8k_rope84k_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261001T123403Z__poziomka_2026_09_24_iter_0000400_ctx8k_rope84k_think__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.08**  (158 tur, 80 pytań; 95% CI [0.79, 1.42])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.41 (80 tur, 80 pytań)  95% CI [0.96, 1.93] |
| Tura 2 | 0.74 (78 tur, 78 pytań)  95% CI [0.51, 1.01] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.65 (20 tur, 10 pytań)  95% CI [0.00, 1.75] |
| Ekstrakcja | 0.50 (20 tur, 10 pytań)  95% CI [0.25, 0.75] |
| Humanistyka | 1.25 (20 tur, 10 pytań)  95% CI [0.35, 2.45] |
| Matematyka | 0.47 (19 tur, 10 pytań)  95% CI [0.10, 1.06] |
| Wnioskowanie | 0.60 (20 tur, 10 pytań)  95% CI [0.30, 0.95] |
| Odgrywanie ról | 2.32 (19 tur, 10 pytań)  95% CI [1.33, 3.47] |
| Nauki ścisłe | 0.65 (20 tur, 10 pytań)  95% CI [0.35, 0.95] |
| Piśmiennictwo | 2.25 (20 tur, 10 pytań)  95% CI [1.45, 3.05] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.62 (78 tur, 40 pytań)  95% CI [0.36, 0.96] |
| bez referencji | 1.54 (80 tur, 41 pytań)  95% CI [1.06, 2.05] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.39
- **task_completion**: 0.33
- **usefulness**: 0.12
- **polish**: 0.25

## Odsetek odpowiedzi w języku polskim

**72.8%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 115 | 72.8% |
| inny język | 2 | 1.3% |
| brak treści językowej (tabele, kod, liczby) | 5 | 3.2% |
| pusta odpowiedź (model nic nie wygenerował) | 24 | 15.2% |
| nierozstrzygnięte (pewność < 0.5) | 12 | 7.6% |

Wykryte inne języki — cmn_Hans: 1, cmn_Hant: 1.

## Tury bez oceny

- invalid_json: 2
