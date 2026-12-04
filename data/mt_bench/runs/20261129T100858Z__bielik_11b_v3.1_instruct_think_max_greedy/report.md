# Łodyga — wyniki (Łodyga 0.1)

- Model: bielik_11b_v3.1_instruct_think_max_greedy · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261129T100858Z__bielik_11b_v3.1_instruct_think_max_greedy/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**7.58**  (158 tur, 80 pytań; 95% CI [7.08, 8.04])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 8.22 (80 tur, 80 pytań)  95% CI [7.67, 8.74] |
| Tura 2 | 6.91 (78 tur, 78 pytań)  95% CI [6.27, 7.54] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 6.30 (20 tur, 10 pytań)  95% CI [4.60, 7.90] |
| Ekstrakcja | 9.50 (20 tur, 10 pytań)  95% CI [9.00, 9.95] |
| Humanistyka | 6.95 (20 tur, 10 pytań)  95% CI [5.55, 8.40] |
| Matematyka | 8.16 (19 tur, 10 pytań)  95% CI [6.83, 9.30] |
| Wnioskowanie | 8.35 (20 tur, 10 pytań)  95% CI [6.60, 9.65] |
| Odgrywanie ról | 7.74 (19 tur, 10 pytań)  95% CI [6.83, 8.58] |
| Nauki ścisłe | 6.80 (20 tur, 10 pytań)  95% CI [6.00, 7.65] |
| Piśmiennictwo | 6.85 (20 tur, 10 pytań)  95% CI [6.00, 7.75] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 7.56 (78 tur, 40 pytań)  95% CI [6.77, 8.31] |
| bez referencji | 7.59 (80 tur, 41 pytań)  95% CI [7.03, 8.13] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 2.79
- **task_completion**: 2.34
- **usefulness**: 1.49
- **polish**: 0.96

## Odsetek odpowiedzi w języku polskim

**90.5%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 143 | 90.5% |
| inny język | 2 | 1.3% |
| brak treści językowej (tabele, kod, liczby) | 4 | 2.5% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 9 | 5.7% |

Wykryte inne języki — eus_Latn: 1, fao_Latn: 1.

## Tury bez oceny

- invalid_json: 2
