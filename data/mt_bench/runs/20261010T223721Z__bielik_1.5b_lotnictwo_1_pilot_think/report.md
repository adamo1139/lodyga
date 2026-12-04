# Łodyga — wyniki (Łodyga 0.1)

- Model: bielik_1.5b_lotnictwo_1_pilot_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261010T223721Z__bielik_1.5b_lotnictwo_1_pilot_think/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**2.71**  (158 tur, 80 pytań; 95% CI [2.21, 3.24])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 3.37 (79 tur, 79 pytań)  95% CI [2.67, 4.09] |
| Tura 2 | 2.05 (79 tur, 79 pytań)  95% CI [1.59, 2.53] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 1.65 (20 tur, 10 pytań)  95% CI [0.35, 3.05] |
| Ekstrakcja | 2.70 (20 tur, 10 pytań)  95% CI [1.25, 4.30] |
| Humanistyka | 3.15 (20 tur, 10 pytań)  95% CI [2.00, 4.40] |
| Matematyka | 4.05 (19 tur, 10 pytań)  95% CI [2.21, 6.05] |
| Wnioskowanie | 1.60 (20 tur, 10 pytań)  95% CI [1.05, 2.15] |
| Odgrywanie ról | 3.45 (20 tur, 10 pytań)  95% CI [2.05, 4.90] |
| Nauki ścisłe | 2.21 (19 tur, 10 pytań)  95% CI [1.50, 2.94] |
| Piśmiennictwo | 2.90 (20 tur, 10 pytań)  95% CI [1.50, 4.55] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 2.21 (77 tur, 40 pytań)  95% CI [1.49, 2.99] |
| bez referencji | 3.19 (81 tur, 41 pytań)  95% CI [2.56, 3.83] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.91
- **task_completion**: 0.91
- **usefulness**: 0.46
- **polish**: 0.43

## Odsetek odpowiedzi w języku polskim

**86.1%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 136 | 86.1% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 1 | 0.6% |
| pusta odpowiedź (model nic nie wygenerował) | 15 | 9.5% |
| nierozstrzygnięte (pewność < 0.5) | 6 | 3.8% |

## Tury bez oceny

- invalid_json: 2
