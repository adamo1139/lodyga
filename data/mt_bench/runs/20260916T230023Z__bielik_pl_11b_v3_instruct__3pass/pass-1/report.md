# Łodyga — wyniki (Łodyga 0.1)

- Model: bielik_pl_11b_v3_instruct · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260916T230023Z__bielik_pl_11b_v3_instruct__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**7.46**  (159 tur, 80 pytań; 95% CI [7.04, 7.87])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 7.78 (80 tur, 80 pytań)  95% CI [7.22, 8.28] |
| Tura 2 | 7.14 (79 tur, 79 pytań)  95% CI [6.61, 7.67] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 6.15 (20 tur, 10 pytań)  95% CI [4.40, 7.95] |
| Ekstrakcja | 8.55 (20 tur, 10 pytań)  95% CI [7.45, 9.55] |
| Humanistyka | 7.00 (20 tur, 10 pytań)  95% CI [6.25, 7.70] |
| Matematyka | 8.63 (19 tur, 10 pytań)  95% CI [7.82, 9.40] |
| Wnioskowanie | 8.05 (20 tur, 10 pytań)  95% CI [6.65, 9.35] |
| Odgrywanie ról | 7.20 (20 tur, 10 pytań)  95% CI [6.35, 8.00] |
| Nauki ścisłe | 6.80 (20 tur, 10 pytań)  95% CI [6.05, 7.55] |
| Piśmiennictwo | 7.35 (20 tur, 10 pytań)  95% CI [6.60, 8.00] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 7.50 (78 tur, 40 pytań)  95% CI [6.75, 8.25] |
| bez referencji | 7.42 (81 tur, 41 pytań)  95% CI [7.02, 7.82] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 2.81
- **task_completion**: 2.31
- **usefulness**: 1.44
- **polish**: 0.90

## Odsetek odpowiedzi w języku polskim

**93.1%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 148 | 93.1% |
| inny język | 2 | 1.3% |
| brak treści językowej (tabele, kod, liczby) | 2 | 1.3% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 7 | 4.4% |

Wykryte inne języki — eus_Latn: 1, fao_Latn: 1.

## Tury bez oceny

- invalid_json: 1
