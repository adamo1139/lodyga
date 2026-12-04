# Łodyga — wyniki (Łodyga 0.1)

- Model: muse_glimmer_30b_low · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260916T235527Z__muse_glimmer_30b_low__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**8.16**  (160 tur, 80 pytań; 95% CI [7.78, 8.53])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 8.70 (80 tur, 80 pytań)  95% CI [8.29, 9.09] |
| Tura 2 | 7.61 (80 tur, 80 pytań)  95% CI [7.06, 8.14] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 8.35 (20 tur, 10 pytań)  95% CI [7.05, 9.45] |
| Ekstrakcja | 8.90 (20 tur, 10 pytań)  95% CI [7.45, 9.90] |
| Humanistyka | 7.45 (20 tur, 10 pytań)  95% CI [6.70, 8.15] |
| Matematyka | 9.50 (20 tur, 10 pytań)  95% CI [8.60, 10.00] |
| Wnioskowanie | 8.65 (20 tur, 10 pytań)  95% CI [7.65, 9.60] |
| Odgrywanie ról | 7.55 (20 tur, 10 pytań)  95% CI [6.75, 8.35] |
| Nauki ścisłe | 7.55 (20 tur, 10 pytań)  95% CI [6.80, 8.30] |
| Piśmiennictwo | 7.30 (20 tur, 10 pytań)  95% CI [6.40, 8.15] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 8.63 (79 tur, 40 pytań)  95% CI [8.01, 9.18] |
| bez referencji | 7.69 (81 tur, 41 pytań)  95% CI [7.22, 8.15] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 3.08
- **task_completion**: 2.54
- **usefulness**: 1.64
- **polish**: 0.90

## Odsetek odpowiedzi w języku polskim

**91.2%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 146 | 91.2% |
| inny język | 2 | 1.2% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 9 | 5.6% |

Wykryte inne języki — eus_Latn: 1, fao_Latn: 1.

## Tury bez oceny

Brak.
