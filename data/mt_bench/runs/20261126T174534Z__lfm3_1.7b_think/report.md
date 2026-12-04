# Łodyga — wyniki (Łodyga 0.1)

- Model: lfm3_1.7b_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261126T174534Z__lfm3_1.7b_think/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**5.92**  (159 tur, 80 pytań; 95% CI [5.33, 6.54])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 6.39 (79 tur, 79 pytań)  95% CI [5.75, 7.04] |
| Tura 2 | 5.46 (80 tur, 80 pytań)  95% CI [4.80, 6.16] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 7.80 (20 tur, 10 pytań)  95% CI [6.50, 8.85] |
| Ekstrakcja | 8.25 (20 tur, 10 pytań)  95% CI [7.05, 9.25] |
| Humanistyka | 3.75 (20 tur, 10 pytań)  95% CI [2.60, 4.95] |
| Matematyka | 9.79 (19 tur, 10 pytań)  95% CI [9.45, 10.00] |
| Wnioskowanie | 5.50 (20 tur, 10 pytań)  95% CI [4.05, 6.95] |
| Odgrywanie ról | 3.40 (20 tur, 10 pytań)  95% CI [2.40, 4.40] |
| Nauki ścisłe | 4.90 (20 tur, 10 pytań)  95% CI [4.00, 5.85] |
| Piśmiennictwo | 4.20 (20 tur, 10 pytań)  95% CI [3.40, 5.00] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 7.22 (78 tur, 40 pytań)  95% CI [6.35, 8.05] |
| bez referencji | 4.68 (81 tur, 41 pytań)  95% CI [4.01, 5.38] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 2.22
- **task_completion**: 2.06
- **usefulness**: 1.21
- **polish**: 0.44

## Odsetek odpowiedzi w języku polskim

**83.6%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 133 | 83.6% |
| inny język | 8 | 5.0% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 15 | 9.4% |

Wykryte inne języki — ces_Latn: 2, eng_Latn: 6.

## Tury bez oceny

- invalid_json: 1
