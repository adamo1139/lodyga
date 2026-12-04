# Łodyga — wyniki (Łodyga 0.1)

- Model: bielik_11b_v3.2_instruct_think_max · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261126T195134Z__bielik_11b_v3.2_instruct_think_max/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**7.33**  (159 tur, 80 pytań; 95% CI [6.78, 7.86])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 7.91 (80 tur, 80 pytań)  95% CI [7.21, 8.55] |
| Tura 2 | 6.75 (79 tur, 79 pytań)  95% CI [5.99, 7.49] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 6.35 (20 tur, 10 pytań)  95% CI [4.40, 8.15] |
| Ekstrakcja | 7.35 (20 tur, 10 pytań)  95% CI [5.25, 9.15] |
| Humanistyka | 7.15 (20 tur, 10 pytań)  95% CI [5.85, 8.35] |
| Matematyka | 9.10 (20 tur, 10 pytań)  95% CI [7.70, 10.00] |
| Wnioskowanie | 7.30 (20 tur, 10 pytań)  95% CI [5.75, 8.75] |
| Odgrywanie ról | 7.95 (19 tur, 10 pytań)  95% CI [6.50, 9.00] |
| Nauki ścisłe | 7.15 (20 tur, 10 pytań)  95% CI [6.20, 7.85] |
| Piśmiennictwo | 6.35 (20 tur, 10 pytań)  95% CI [5.45, 7.40] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 7.27 (79 tur, 40 pytań)  95% CI [6.33, 8.15] |
| bez referencji | 7.40 (80 tur, 41 pytań)  95% CI [6.81, 7.96] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 2.72
- **task_completion**: 2.28
- **usefulness**: 1.46
- **polish**: 0.87

## Odsetek odpowiedzi w języku polskim

**79.9%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 127 | 79.9% |
| inny język | 2 | 1.3% |
| brak treści językowej (tabele, kod, liczby) | 6 | 3.8% |
| pusta odpowiedź (model nic nie wygenerował) | 16 | 10.1% |
| nierozstrzygnięte (pewność < 0.5) | 8 | 5.0% |

Wykryte inne języki — eus_Latn: 1, fao_Latn: 1.

## Tury bez oceny

- invalid_json: 1
