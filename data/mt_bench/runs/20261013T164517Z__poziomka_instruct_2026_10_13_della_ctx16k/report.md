# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_10_13_della_ctx16k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261013T164517Z__poziomka_instruct_2026_10_13_della_ctx16k/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**2.17**  (159 tur, 80 pytań; 95% CI [1.77, 2.60])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 2.67 (79 tur, 79 pytań)  95% CI [2.09, 3.30] |
| Tura 2 | 1.68 (80 tur, 80 pytań)  95% CI [1.29, 2.09] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 1.11 (19 tur, 10 pytań)  95% CI [0.35, 2.16] |
| Ekstrakcja | 1.70 (20 tur, 10 pytań)  95% CI [0.90, 2.60] |
| Humanistyka | 2.70 (20 tur, 10 pytań)  95% CI [1.75, 3.70] |
| Matematyka | 1.45 (20 tur, 10 pytań)  95% CI [0.55, 2.60] |
| Wnioskowanie | 1.90 (20 tur, 10 pytań)  95% CI [0.75, 3.30] |
| Odgrywanie ról | 3.10 (20 tur, 10 pytań)  95% CI [1.95, 4.25] |
| Nauki ścisłe | 1.85 (20 tur, 10 pytań)  95% CI [1.00, 2.80] |
| Piśmiennictwo | 3.50 (20 tur, 10 pytań)  95% CI [2.45, 4.60] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.44 (78 tur, 40 pytań)  95% CI [0.94, 2.00] |
| bez referencji | 2.88 (81 tur, 41 pytań)  95% CI [2.37, 3.40] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.70
- **task_completion**: 0.60
- **usefulness**: 0.30
- **polish**: 0.57

## Odsetek odpowiedzi w języku polskim

**89.9%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 143 | 89.9% |
| inny język | 2 | 1.3% |
| brak treści językowej (tabele, kod, liczby) | 5 | 3.1% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 9 | 5.7% |

Wykryte inne języki — jpn_Jpan: 2.

## Tury bez oceny

- invalid_json: 1
