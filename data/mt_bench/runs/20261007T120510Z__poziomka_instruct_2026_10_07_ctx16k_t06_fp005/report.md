# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_10_07_ctx16k_t06_fp005 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261007T120510Z__poziomka_instruct_2026_10_07_ctx16k_t06_fp005/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.81**  (158 tur, 79 pytań; 95% CI [1.47, 2.16])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 2.14 (79 tur, 79 pytań)  95% CI [1.63, 2.68] |
| Tura 2 | 1.48 (79 tur, 79 pytań)  95% CI [1.13, 1.85] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.15 (20 tur, 10 pytań)  95% CI [0.00, 0.35] |
| Ekstrakcja | 1.30 (20 tur, 10 pytań)  95% CI [0.70, 1.90] |
| Humanistyka | 2.80 (20 tur, 10 pytań)  95% CI [1.90, 3.65] |
| Matematyka | 0.72 (18 tur, 9 pytań)  95% CI [0.17, 1.44] |
| Wnioskowanie | 1.60 (20 tur, 10 pytań)  95% CI [0.90, 2.45] |
| Odgrywanie ról | 2.70 (20 tur, 10 pytań)  95% CI [1.70, 3.75] |
| Nauki ścisłe | 2.20 (20 tur, 10 pytań)  95% CI [1.30, 3.15] |
| Piśmiennictwo | 2.90 (20 tur, 10 pytań)  95% CI [2.15, 3.80] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.81 (77 tur, 39 pytań)  95% CI [0.51, 1.15] |
| bez referencji | 2.77 (81 tur, 41 pytań)  95% CI [2.33, 3.20] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.62
- **task_completion**: 0.52
- **usefulness**: 0.22
- **polish**: 0.46

## Odsetek odpowiedzi w języku polskim

**93.0%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 147 | 93.0% |
| inny język | 2 | 1.3% |
| brak treści językowej (tabele, kod, liczby) | 4 | 2.5% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 5 | 3.2% |

Wykryte inne języki — jpn_Jpan: 2.

## Tury bez oceny

- invalid_json: 2
