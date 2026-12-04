# Łodyga — wyniki (Łodyga 0.1)

- Model: bielik_minitron_7b_lotnictwo_2 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261011T233445Z__bielik_minitron_7b_lotnictwo_2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**5.23**  (159 tur, 80 pytań; 95% CI [4.66, 5.78])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 5.63 (79 tur, 79 pytań)  95% CI [4.92, 6.35] |
| Tura 2 | 4.83 (80 tur, 80 pytań)  95% CI [4.20, 5.44] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 2.65 (20 tur, 10 pytań)  95% CI [1.20, 4.30] |
| Ekstrakcja | 4.60 (20 tur, 10 pytań)  95% CI [3.50, 5.80] |
| Humanistyka | 5.25 (20 tur, 10 pytań)  95% CI [4.15, 6.35] |
| Matematyka | 7.37 (19 tur, 10 pytań)  95% CI [5.83, 8.65] |
| Wnioskowanie | 5.60 (20 tur, 10 pytań)  95% CI [4.40, 6.65] |
| Odgrywanie ról | 5.85 (20 tur, 10 pytań)  95% CI [4.05, 7.50] |
| Nauki ścisłe | 4.40 (20 tur, 10 pytań)  95% CI [3.10, 5.60] |
| Piśmiennictwo | 6.20 (20 tur, 10 pytań)  95% CI [5.35, 7.10] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 4.77 (78 tur, 40 pytań)  95% CI [3.85, 5.67] |
| bez referencji | 5.67 (81 tur, 41 pytań)  95% CI [5.07, 6.24] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 1.83
- **task_completion**: 1.68
- **usefulness**: 0.95
- **polish**: 0.77

## Odsetek odpowiedzi w języku polskim

**94.3%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 150 | 94.3% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 5 | 3.1% |

Wykryte inne języki — fao_Latn: 1.

## Tury bez oceny

- invalid_json: 1
