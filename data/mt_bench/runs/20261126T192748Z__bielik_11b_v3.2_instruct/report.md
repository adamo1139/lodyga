# Łodyga — wyniki (Łodyga 0.1)

- Model: bielik_11b_v3.2_instruct · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261126T192748Z__bielik_11b_v3.2_instruct/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**7.65**  (159 tur, 80 pytań; 95% CI [7.20, 8.09])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 8.45 (80 tur, 80 pytań)  95% CI [7.91, 8.93] |
| Tura 2 | 6.84 (79 tur, 79 pytań)  95% CI [6.18, 7.46] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 7.10 (20 tur, 10 pytań)  95% CI [5.45, 8.70] |
| Ekstrakcja | 8.25 (20 tur, 10 pytań)  95% CI [7.25, 9.10] |
| Humanistyka | 8.05 (20 tur, 10 pytań)  95% CI [7.20, 8.85] |
| Matematyka | 9.35 (20 tur, 10 pytań)  95% CI [8.40, 10.00] |
| Wnioskowanie | 7.90 (20 tur, 10 pytań)  95% CI [6.90, 8.90] |
| Odgrywanie ról | 7.37 (19 tur, 10 pytań)  95% CI [5.74, 8.78] |
| Nauki ścisłe | 6.80 (20 tur, 10 pytań)  95% CI [6.00, 7.60] |
| Piśmiennictwo | 6.35 (20 tur, 10 pytań)  95% CI [5.25, 7.45] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 7.77 (79 tur, 40 pytań)  95% CI [7.06, 8.44] |
| bez referencji | 7.53 (80 tur, 41 pytań)  95% CI [6.97, 8.06] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 2.83
- **task_completion**: 2.36
- **usefulness**: 1.48
- **polish**: 0.97

## Odsetek odpowiedzi w języku polskim

**91.8%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 146 | 91.8% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 8 | 5.0% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 4 | 2.5% |

Wykryte inne języki — eus_Latn: 1.

## Tury bez oceny

- invalid_json: 1
