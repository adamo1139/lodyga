# Łodyga — wyniki (Łodyga 0.1)

- Model: bielik_11b_v3.1_instruct_protokol · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261126T190050Z__bielik_11b_v3.1_instruct_protokol/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**7.28**  (159 tur, 80 pytań; 95% CI [6.83, 7.72])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 8.13 (79 tur, 79 pytań)  95% CI [7.61, 8.62] |
| Tura 2 | 6.45 (80 tur, 80 pytań)  95% CI [5.83, 7.05] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 6.90 (20 tur, 10 pytań)  95% CI [5.20, 8.55] |
| Ekstrakcja | 8.25 (20 tur, 10 pytań)  95% CI [6.90, 9.35] |
| Humanistyka | 7.25 (20 tur, 10 pytań)  95% CI [6.20, 8.35] |
| Matematyka | 7.37 (19 tur, 10 pytań)  95% CI [5.94, 8.79] |
| Wnioskowanie | 7.35 (20 tur, 10 pytań)  95% CI [6.25, 8.35] |
| Odgrywanie ról | 7.00 (20 tur, 10 pytań)  95% CI [5.80, 8.20] |
| Nauki ścisłe | 6.50 (20 tur, 10 pytań)  95% CI [5.55, 7.40] |
| Piśmiennictwo | 7.65 (20 tur, 10 pytań)  95% CI [6.60, 8.70] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 7.08 (78 tur, 40 pytań)  95% CI [6.37, 7.77] |
| bez referencji | 7.48 (81 tur, 41 pytań)  95% CI [6.92, 8.04] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 2.67
- **task_completion**: 2.27
- **usefulness**: 1.40
- **polish**: 0.95

## Odsetek odpowiedzi w języku polskim

**93.1%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 148 | 93.1% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 6 | 3.8% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 4 | 2.5% |

Wykryte inne języki — eus_Latn: 1.

## Tury bez oceny

- invalid_json: 1
