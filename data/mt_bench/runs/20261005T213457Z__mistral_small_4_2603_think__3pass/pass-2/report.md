# Łodyga — wyniki (Łodyga 0.1)

- Model: mistral_small_4_2603_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261005T213457Z__mistral_small_4_2603_think__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**8.06**  (160 tur, 80 pytań; 95% CI [7.64, 8.46])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 8.65 (80 tur, 80 pytań)  95% CI [8.24, 9.04] |
| Tura 2 | 7.47 (80 tur, 80 pytań)  95% CI [6.92, 8.01] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 8.75 (20 tur, 10 pytań)  95% CI [8.05, 9.40] |
| Ekstrakcja | 9.05 (20 tur, 10 pytań)  95% CI [7.80, 10.00] |
| Humanistyka | 7.00 (20 tur, 10 pytań)  95% CI [6.05, 8.00] |
| Matematyka | 10.00 (20 tur, 10 pytań)  95% CI [10.00, 10.00] |
| Wnioskowanie | 8.65 (20 tur, 10 pytań)  95% CI [7.10, 9.75] |
| Odgrywanie ról | 7.10 (20 tur, 10 pytań)  95% CI [6.30, 7.80] |
| Nauki ścisłe | 6.80 (20 tur, 10 pytań)  95% CI [6.00, 7.55] |
| Piśmiennictwo | 7.15 (20 tur, 10 pytań)  95% CI [6.20, 8.15] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 8.78 (79 tur, 40 pytań)  95% CI [8.18, 9.29] |
| bez referencji | 7.36 (81 tur, 41 pytań)  95% CI [6.85, 7.86] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 2.94
- **task_completion**: 2.56
- **usefulness**: 1.62
- **polish**: 0.93

## Odsetek odpowiedzi w języku polskim

**92.5%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 148 | 92.5% |
| inny język | 2 | 1.2% |
| brak treści językowej (tabele, kod, liczby) | 4 | 2.5% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 6 | 3.8% |

Wykryte inne języki — cmn_Hant: 1, eus_Latn: 1.

## Tury bez oceny

Brak.
