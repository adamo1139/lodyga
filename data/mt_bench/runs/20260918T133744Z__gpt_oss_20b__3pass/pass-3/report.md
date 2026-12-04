# Łodyga — wyniki (Łodyga 0.1)

- Model: gpt_oss_20b · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260918T133744Z__gpt_oss_20b__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**7.33**  (160 tur, 80 pytań; 95% CI [6.80, 7.83])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 7.75 (80 tur, 80 pytań)  95% CI [7.21, 8.28] |
| Tura 2 | 6.90 (80 tur, 80 pytań)  95% CI [6.31, 7.47] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 8.70 (20 tur, 10 pytań)  95% CI [8.10, 9.30] |
| Ekstrakcja | 8.80 (20 tur, 10 pytań)  95% CI [7.35, 9.85] |
| Humanistyka | 5.25 (20 tur, 10 pytań)  95% CI [4.60, 6.10] |
| Matematyka | 9.95 (20 tur, 10 pytań)  95% CI [9.85, 10.00] |
| Wnioskowanie | 8.40 (20 tur, 10 pytań)  95% CI [7.40, 9.30] |
| Odgrywanie ról | 5.50 (20 tur, 10 pytań)  95% CI [4.35, 6.65] |
| Nauki ścisłe | 5.75 (20 tur, 10 pytań)  95% CI [4.55, 6.95] |
| Piśmiennictwo | 6.25 (20 tur, 10 pytań)  95% CI [5.00, 7.45] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 8.51 (79 tur, 40 pytań)  95% CI [7.85, 9.08] |
| bez referencji | 6.17 (81 tur, 41 pytań)  95% CI [5.52, 6.81] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 2.72
- **task_completion**: 2.48
- **usefulness**: 1.49
- **polish**: 0.64

## Odsetek odpowiedzi w języku polskim

**87.5%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 140 | 87.5% |
| inny język | 3 | 1.9% |
| brak treści językowej (tabele, kod, liczby) | 4 | 2.5% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 13 | 8.1% |

Wykryte inne języki — eng_Latn: 1, eus_Latn: 1, fao_Latn: 1.

## Tury bez oceny

Brak.
