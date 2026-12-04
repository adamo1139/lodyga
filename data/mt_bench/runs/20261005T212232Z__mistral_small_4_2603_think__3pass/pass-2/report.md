# Łodyga — wyniki (Łodyga 0.1)

- Model: mistral_small_4_2603_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261005T212232Z__mistral_small_4_2603_think__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**6.88**  (160 tur, 80 pytań; 95% CI [6.33, 7.43])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 8.49 (80 tur, 80 pytań)  95% CI [8.00, 8.94] |
| Tura 2 | 5.28 (80 tur, 80 pytań)  95% CI [4.38, 6.15] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 6.60 (20 tur, 10 pytań)  95% CI [5.75, 7.40] |
| Ekstrakcja | 9.05 (20 tur, 10 pytań)  95% CI [7.70, 10.00] |
| Humanistyka | 4.95 (20 tur, 10 pytań)  95% CI [4.05, 5.90] |
| Matematyka | 9.50 (20 tur, 10 pytań)  95% CI [8.50, 10.00] |
| Wnioskowanie | 8.35 (20 tur, 10 pytań)  95% CI [6.85, 9.45] |
| Odgrywanie ról | 5.60 (20 tur, 10 pytań)  95% CI [4.10, 7.20] |
| Nauki ścisłe | 5.30 (20 tur, 10 pytań)  95% CI [4.40, 6.15] |
| Piśmiennictwo | 5.70 (20 tur, 10 pytań)  95% CI [4.60, 6.85] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 7.94 (79 tur, 40 pytań)  95% CI [7.19, 8.63] |
| bez referencji | 5.85 (81 tur, 41 pytań)  95% CI [5.20, 6.51] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 2.52
- **task_completion**: 2.19
- **usefulness**: 1.37
- **polish**: 0.81

## Odsetek odpowiedzi w języku polskim

**76.2%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 122 | 76.2% |
| inny język | 2 | 1.2% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 25 | 15.6% |
| nierozstrzygnięte (pewność < 0.5) | 8 | 5.0% |

Wykryte inne języki — cmn_Hant: 1, eus_Latn: 1.

## Tury bez oceny

Brak.
