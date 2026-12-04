# Łodyga — wyniki (Łodyga 0.1)

- Model: bielik_11b_v3.1_instruct · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261126T183407Z__bielik_11b_v3.1_instruct/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**7.01**  (159 tur, 80 pytań; 95% CI [6.47, 7.53])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 7.66 (80 tur, 80 pytań)  95% CI [7.00, 8.28] |
| Tura 2 | 6.35 (79 tur, 79 pytań)  95% CI [5.70, 7.01] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 5.30 (20 tur, 10 pytań)  95% CI [3.45, 7.25] |
| Ekstrakcja | 7.75 (20 tur, 10 pytań)  95% CI [6.15, 9.10] |
| Humanistyka | 7.80 (20 tur, 10 pytań)  95% CI [6.65, 8.85] |
| Matematyka | 8.37 (19 tur, 10 pytań)  95% CI [6.95, 9.60] |
| Wnioskowanie | 5.80 (20 tur, 10 pytań)  95% CI [4.35, 7.15] |
| Odgrywanie ról | 7.70 (20 tur, 10 pytań)  95% CI [6.75, 8.65] |
| Nauki ścisłe | 6.25 (20 tur, 10 pytań)  95% CI [4.95, 7.50] |
| Piśmiennictwo | 7.20 (20 tur, 10 pytań)  95% CI [6.15, 8.15] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 6.40 (78 tur, 40 pytań)  95% CI [5.55, 7.24] |
| bez referencji | 7.60 (81 tur, 41 pytań)  95% CI [7.05, 8.15] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 2.57
- **task_completion**: 2.16
- **usefulness**: 1.37
- **polish**: 0.91

## Odsetek odpowiedzi w języku polskim

**93.7%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 149 | 93.7% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 7 | 4.4% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 2 | 1.3% |

Wykryte inne języki — eus_Latn: 1.

## Tury bez oceny

- invalid_json: 1
