# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_run10_v4_gbs16_ctx16k_think_fp005 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261010T104511Z__poziomka_run10_v4_gbs16_ctx16k_think_fp005/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.19**  (159 tur, 80 pytań; 95% CI [0.91, 1.52])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.39 (79 tur, 79 pytań)  95% CI [0.97, 1.86] |
| Tura 2 | 1.00 (80 tur, 80 pytań)  95% CI [0.64, 1.40] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.90 (20 tur, 10 pytań)  95% CI [0.00, 2.55] |
| Ekstrakcja | 0.85 (20 tur, 10 pytań)  95% CI [0.45, 1.35] |
| Humanistyka | 1.15 (20 tur, 10 pytań)  95% CI [0.50, 1.85] |
| Matematyka | 1.53 (19 tur, 10 pytań)  95% CI [0.80, 2.47] |
| Wnioskowanie | 1.25 (20 tur, 10 pytań)  95% CI [0.50, 2.35] |
| Odgrywanie ról | 1.50 (20 tur, 10 pytań)  95% CI [0.70, 2.30] |
| Nauki ścisłe | 0.70 (20 tur, 10 pytań)  95% CI [0.30, 1.15] |
| Piśmiennictwo | 1.70 (20 tur, 10 pytań)  95% CI [0.95, 2.45] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.14 (78 tur, 40 pytań)  95% CI [0.68, 1.70] |
| bez referencji | 1.25 (81 tur, 41 pytań)  95% CI [0.90, 1.60] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.41
- **task_completion**: 0.33
- **usefulness**: 0.12
- **polish**: 0.33

## Odsetek odpowiedzi w języku polskim

**69.2%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 110 | 69.2% |
| inny język | 6 | 3.8% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 30 | 18.9% |
| nierozstrzygnięte (pewność < 0.5) | 10 | 6.3% |

Wykryte inne języki — cmn_Hans: 2, cmn_Hant: 1, hin_Deva: 3.

## Tury bez oceny

- invalid_json: 1
