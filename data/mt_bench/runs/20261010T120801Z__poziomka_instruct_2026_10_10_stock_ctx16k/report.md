# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_10_10_stock_ctx16k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261010T120801Z__poziomka_instruct_2026_10_10_stock_ctx16k/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**2.00**  (159 tur, 80 pytań; 95% CI [1.62, 2.39])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 2.30 (79 tur, 79 pytań)  95% CI [1.77, 2.86] |
| Tura 2 | 1.70 (80 tur, 80 pytań)  95% CI [1.29, 2.14] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.60 (20 tur, 10 pytań)  95% CI [0.20, 1.10] |
| Ekstrakcja | 1.00 (20 tur, 10 pytań)  95% CI [0.65, 1.35] |
| Humanistyka | 2.95 (20 tur, 10 pytań)  95% CI [1.95, 4.00] |
| Matematyka | 0.60 (20 tur, 10 pytań)  95% CI [0.05, 1.40] |
| Wnioskowanie | 1.95 (20 tur, 10 pytań)  95% CI [1.00, 3.15] |
| Odgrywanie ról | 3.16 (19 tur, 10 pytań)  95% CI [2.29, 4.05] |
| Nauki ścisłe | 2.75 (20 tur, 10 pytań)  95% CI [1.75, 3.80] |
| Piśmiennictwo | 3.05 (20 tur, 10 pytań)  95% CI [2.10, 3.90] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.10 (79 tur, 40 pytań)  95% CI [0.71, 1.57] |
| bez referencji | 2.89 (80 tur, 41 pytań)  95% CI [2.39, 3.37] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.64
- **task_completion**: 0.56
- **usefulness**: 0.24
- **polish**: 0.57

## Odsetek odpowiedzi w języku polskim

**93.1%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 148 | 93.1% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 4 | 2.5% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 7 | 4.4% |

## Tury bez oceny

- invalid_json: 1
