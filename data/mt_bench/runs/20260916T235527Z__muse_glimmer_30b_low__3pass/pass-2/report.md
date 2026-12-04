# Łodyga — wyniki (Łodyga 0.1)

- Model: muse_glimmer_30b_low · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260916T235527Z__muse_glimmer_30b_low__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**8.11**  (160 tur, 80 pytań; 95% CI [7.69, 8.49])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 8.59 (80 tur, 80 pytań)  95% CI [8.14, 9.01] |
| Tura 2 | 7.62 (80 tur, 80 pytań)  95% CI [7.08, 8.15] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 8.95 (20 tur, 10 pytań)  95% CI [8.40, 9.50] |
| Ekstrakcja | 8.70 (20 tur, 10 pytań)  95% CI [7.45, 9.70] |
| Humanistyka | 7.25 (20 tur, 10 pytań)  95% CI [6.15, 8.45] |
| Matematyka | 9.45 (20 tur, 10 pytań)  95% CI [8.60, 10.00] |
| Wnioskowanie | 8.35 (20 tur, 10 pytań)  95% CI [6.70, 9.60] |
| Odgrywanie ról | 8.10 (20 tur, 10 pytań)  95% CI [7.35, 8.85] |
| Nauki ścisłe | 7.05 (20 tur, 10 pytań)  95% CI [6.40, 7.80] |
| Piśmiennictwo | 7.00 (20 tur, 10 pytań)  95% CI [5.85, 8.10] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 8.49 (79 tur, 40 pytań)  95% CI [7.87, 9.04] |
| bez referencji | 7.73 (81 tur, 41 pytań)  95% CI [7.18, 8.26] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 2.99
- **task_completion**: 2.54
- **usefulness**: 1.64
- **polish**: 0.93

## Odsetek odpowiedzi w języku polskim

**90.6%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 145 | 90.6% |
| inny język | 2 | 1.2% |
| brak treści językowej (tabele, kod, liczby) | 4 | 2.5% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 9 | 5.6% |

Wykryte inne języki — eus_Latn: 1, fao_Latn: 1.

## Tury bez oceny

Brak.
