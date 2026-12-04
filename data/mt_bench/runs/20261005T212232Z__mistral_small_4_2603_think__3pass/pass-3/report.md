# Łodyga — wyniki (Łodyga 0.1)

- Model: mistral_small_4_2603_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261005T212232Z__mistral_small_4_2603_think__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**7.71**  (160 tur, 80 pytań; 95% CI [7.22, 8.17])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 8.51 (80 tur, 80 pytań)  95% CI [8.00, 8.97] |
| Tura 2 | 6.90 (80 tur, 80 pytań)  95% CI [6.20, 7.56] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 8.10 (20 tur, 10 pytań)  95% CI [6.10, 9.60] |
| Ekstrakcja | 8.10 (20 tur, 10 pytań)  95% CI [6.70, 9.40] |
| Humanistyka | 7.35 (20 tur, 10 pytań)  95% CI [6.30, 8.35] |
| Matematyka | 9.30 (20 tur, 10 pytań)  95% CI [8.30, 10.00] |
| Wnioskowanie | 8.00 (20 tur, 10 pytań)  95% CI [6.35, 9.35] |
| Odgrywanie ról | 7.80 (20 tur, 10 pytań)  95% CI [7.15, 8.50] |
| Nauki ścisłe | 6.05 (20 tur, 10 pytań)  95% CI [5.20, 6.85] |
| Piśmiennictwo | 6.95 (20 tur, 10 pytań)  95% CI [6.00, 8.00] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 8.15 (79 tur, 40 pytań)  95% CI [7.36, 8.87] |
| bez referencji | 7.27 (81 tur, 41 pytań)  95% CI [6.74, 7.80] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 2.83
- **task_completion**: 2.45
- **usefulness**: 1.54
- **polish**: 0.89

## Odsetek odpowiedzi w języku polskim

**85.6%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 137 | 85.6% |
| inny język | 2 | 1.2% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 8 | 5.0% |
| nierozstrzygnięte (pewność < 0.5) | 10 | 6.2% |

Wykryte inne języki — eng_Latn: 1, eus_Latn: 1.

## Tury bez oceny

Brak.
