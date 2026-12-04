# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_10_07_ctx16k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261007T114700Z__poziomka_instruct_2026_10_07_ctx16k/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 157 · Tury bez oceny: 3

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.83**  (157 tur, 79 pytań; 95% CI [1.47, 2.22])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 2.14 (78 tur, 78 pytań)  95% CI [1.62, 2.68] |
| Tura 2 | 1.53 (79 tur, 79 pytań)  95% CI [1.14, 1.99] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.10 (20 tur, 10 pytań)  95% CI [0.00, 0.25] |
| Ekstrakcja | 0.90 (20 tur, 10 pytań)  95% CI [0.60, 1.15] |
| Humanistyka | 2.45 (20 tur, 10 pytań)  95% CI [1.50, 3.55] |
| Matematyka | 1.15 (20 tur, 10 pytań)  95% CI [0.20, 2.20] |
| Wnioskowanie | 2.35 (20 tur, 10 pytań)  95% CI [1.25, 3.80] |
| Odgrywanie ról | 2.67 (18 tur, 9 pytań)  95% CI [2.06, 3.28] |
| Nauki ścisłe | 2.16 (19 tur, 10 pytań)  95% CI [1.18, 3.21] |
| Piśmiennictwo | 3.00 (20 tur, 10 pytań)  95% CI [2.15, 3.95] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.15 (78 tur, 40 pytań)  95% CI [0.70, 1.71] |
| bez referencji | 2.51 (79 tur, 40 pytań)  95% CI [2.05, 2.99] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.57
- **task_completion**: 0.52
- **usefulness**: 0.27
- **polish**: 0.47

## Odsetek odpowiedzi w języku polskim

**93.0%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 146 | 93.0% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 6 | 3.8% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 5 | 3.2% |

## Tury bez oceny

- invalid_json: 3
