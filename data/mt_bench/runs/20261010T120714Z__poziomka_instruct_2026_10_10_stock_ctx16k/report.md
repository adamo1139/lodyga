# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_10_10_stock_ctx16k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261010T120714Z__poziomka_instruct_2026_10_10_stock_ctx16k/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.94**  (159 tur, 80 pytań; 95% CI [1.60, 2.30])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 2.23 (80 tur, 80 pytań)  95% CI [1.71, 2.76] |
| Tura 2 | 1.66 (79 tur, 79 pytań)  95% CI [1.34, 2.01] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.50 (20 tur, 10 pytań)  95% CI [0.20, 0.85] |
| Ekstrakcja | 0.95 (20 tur, 10 pytań)  95% CI [0.50, 1.50] |
| Humanistyka | 3.50 (20 tur, 10 pytań)  95% CI [2.55, 4.30] |
| Matematyka | 1.15 (20 tur, 10 pytań)  95% CI [0.60, 1.75] |
| Wnioskowanie | 1.30 (20 tur, 10 pytań)  95% CI [0.75, 1.85] |
| Odgrywanie ról | 2.16 (19 tur, 10 pytań)  95% CI [1.37, 3.05] |
| Nauki ścisłe | 2.45 (20 tur, 10 pytań)  95% CI [1.60, 3.40] |
| Piśmiennictwo | 3.55 (20 tur, 10 pytań)  95% CI [2.80, 4.30] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.96 (79 tur, 40 pytań)  95% CI [0.71, 1.22] |
| bez referencji | 2.91 (80 tur, 41 pytań)  95% CI [2.44, 3.37] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.62
- **task_completion**: 0.56
- **usefulness**: 0.23
- **polish**: 0.54

## Odsetek odpowiedzi w języku polskim

**95.6%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 152 | 95.6% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 2 | 1.3% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 5 | 3.1% |

## Tury bez oceny

- invalid_json: 1
