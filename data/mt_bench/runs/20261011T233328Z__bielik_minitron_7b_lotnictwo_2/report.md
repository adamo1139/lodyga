# Łodyga — wyniki (Łodyga 0.1)

- Model: bielik_minitron_7b_lotnictwo_2 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261011T233328Z__bielik_minitron_7b_lotnictwo_2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**5.31**  (160 tur, 80 pytań; 95% CI [4.76, 5.84])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 5.79 (80 tur, 80 pytań)  95% CI [5.06, 6.49] |
| Tura 2 | 4.83 (80 tur, 80 pytań)  95% CI [4.21, 5.42] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 3.00 (20 tur, 10 pytań)  95% CI [1.40, 4.70] |
| Ekstrakcja | 6.15 (20 tur, 10 pytań)  95% CI [4.45, 7.75] |
| Humanistyka | 5.80 (20 tur, 10 pytań)  95% CI [4.70, 6.95] |
| Matematyka | 6.35 (20 tur, 10 pytań)  95% CI [4.80, 7.95] |
| Wnioskowanie | 4.60 (20 tur, 10 pytań)  95% CI [3.50, 5.75] |
| Odgrywanie ról | 5.45 (20 tur, 10 pytań)  95% CI [3.95, 6.80] |
| Nauki ścisłe | 4.85 (20 tur, 10 pytań)  95% CI [4.05, 5.80] |
| Piśmiennictwo | 6.25 (20 tur, 10 pytań)  95% CI [4.90, 7.45] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 4.48 (79 tur, 40 pytań)  95% CI [3.70, 5.29] |
| bez referencji | 6.11 (81 tur, 41 pytań)  95% CI [5.48, 6.74] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 1.86
- **task_completion**: 1.69
- **usefulness**: 0.96
- **polish**: 0.79

## Odsetek odpowiedzi w języku polskim

**94.4%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 151 | 94.4% |
| inny język | 2 | 1.2% |
| brak treści językowej (tabele, kod, liczby) | 2 | 1.2% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 5 | 3.1% |

Wykryte inne języki — eus_Latn: 1, fao_Latn: 1.

## Tury bez oceny

Brak.
