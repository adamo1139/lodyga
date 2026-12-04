# Łodyga — wyniki (Łodyga 0.1)

- Model: bielik_pl_11b_v3_instruct · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260916T230023Z__bielik_pl_11b_v3_instruct__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**7.22**  (160 tur, 80 pytań; 95% CI [6.76, 7.67])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 7.84 (80 tur, 80 pytań)  95% CI [7.24, 8.39] |
| Tura 2 | 6.60 (80 tur, 80 pytań)  95% CI [6.01, 7.17] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 6.55 (20 tur, 10 pytań)  95% CI [5.30, 7.95] |
| Ekstrakcja | 7.65 (20 tur, 10 pytań)  95% CI [6.10, 9.05] |
| Humanistyka | 6.85 (20 tur, 10 pytań)  95% CI [5.80, 8.00] |
| Matematyka | 8.85 (20 tur, 10 pytań)  95% CI [7.90, 9.75] |
| Wnioskowanie | 7.35 (20 tur, 10 pytań)  95% CI [6.00, 8.65] |
| Odgrywanie ról | 7.15 (20 tur, 10 pytań)  95% CI [5.95, 8.35] |
| Nauki ścisłe | 6.70 (20 tur, 10 pytań)  95% CI [5.45, 7.85] |
| Piśmiennictwo | 6.65 (20 tur, 10 pytań)  95% CI [5.45, 7.80] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 7.35 (79 tur, 40 pytań)  95% CI [6.65, 8.04] |
| bez referencji | 7.09 (81 tur, 41 pytań)  95% CI [6.47, 7.67] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 2.64
- **task_completion**: 2.26
- **usefulness**: 1.42
- **polish**: 0.91

## Odsetek odpowiedzi w języku polskim

**94.4%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 151 | 94.4% |
| inny język | 2 | 1.2% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 4 | 2.5% |

Wykryte inne języki — eus_Latn: 1, fao_Latn: 1.

## Tury bez oceny

Brak.
