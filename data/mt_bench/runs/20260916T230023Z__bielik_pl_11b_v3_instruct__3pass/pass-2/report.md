# Łodyga — wyniki (Łodyga 0.1)

- Model: bielik_pl_11b_v3_instruct · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260916T230023Z__bielik_pl_11b_v3_instruct__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**7.15**  (158 tur, 80 pytań; 95% CI [6.67, 7.62])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 7.75 (79 tur, 79 pytań)  95% CI [7.18, 8.28] |
| Tura 2 | 6.54 (79 tur, 79 pytań)  95% CI [5.90, 7.18] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 6.10 (20 tur, 10 pytań)  95% CI [4.30, 7.90] |
| Ekstrakcja | 7.75 (20 tur, 10 pytań)  95% CI [6.20, 9.15] |
| Humanistyka | 6.90 (20 tur, 10 pytań)  95% CI [6.00, 7.85] |
| Matematyka | 8.89 (19 tur, 10 pytań)  95% CI [7.85, 9.84] |
| Wnioskowanie | 7.89 (19 tur, 10 pytań)  95% CI [6.67, 9.00] |
| Odgrywanie ról | 6.30 (20 tur, 10 pytań)  95% CI [4.85, 7.65] |
| Nauki ścisłe | 7.10 (20 tur, 10 pytań)  95% CI [6.45, 7.75] |
| Piśmiennictwo | 6.35 (20 tur, 10 pytań)  95% CI [5.70, 7.05] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 7.45 (77 tur, 40 pytań)  95% CI [6.66, 8.22] |
| bez referencji | 6.85 (81 tur, 41 pytań)  95% CI [6.34, 7.36] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 2.71
- **task_completion**: 2.18
- **usefulness**: 1.39
- **polish**: 0.87

## Odsetek odpowiedzi w języku polskim

**94.9%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 150 | 94.9% |
| inny język | 3 | 1.9% |
| brak treści językowej (tabele, kod, liczby) | 2 | 1.3% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 3 | 1.9% |

Wykryte inne języki — eus_Latn: 1, fao_Latn: 1, lus_Latn: 1.

## Tury bez oceny

- invalid_json: 2
