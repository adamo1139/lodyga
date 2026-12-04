# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_21_iter_0000535_ctx16k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260924T231229Z__poziomka_2026_09_21_iter_0000535_ctx16k__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.21**  (159 tur, 80 pytań; 95% CI [0.11, 0.32])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 0.30 (80 tur, 80 pytań)  95% CI [0.14, 0.49] |
| Tura 2 | 0.11 (79 tur, 79 pytań)  95% CI [0.04, 0.20] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.00 (20 tur, 10 pytań)  95% CI [0.00, 0.00] |
| Ekstrakcja | 0.05 (20 tur, 10 pytań)  95% CI [0.00, 0.15] |
| Humanistyka | 0.10 (20 tur, 10 pytań)  95% CI [0.00, 0.30] |
| Matematyka | 0.05 (19 tur, 10 pytań)  95% CI [0.00, 0.16] |
| Wnioskowanie | 0.60 (20 tur, 10 pytań)  95% CI [0.15, 1.20] |
| Odgrywanie ról | 0.40 (20 tur, 10 pytań)  95% CI [0.05, 0.85] |
| Nauki ścisłe | 0.00 (20 tur, 10 pytań)  95% CI [0.00, 0.00] |
| Piśmiennictwo | 0.45 (20 tur, 10 pytań)  95% CI [0.20, 0.75] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.21 (78 tur, 40 pytań)  95% CI [0.06, 0.39] |
| bez referencji | 0.21 (81 tur, 41 pytań)  95% CI [0.09, 0.35] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.11
- **task_completion**: 0.06
- **usefulness**: 0.01
- **polish**: 0.03

## Odsetek odpowiedzi w języku polskim

**77.4%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 123 | 77.4% |
| inny język | 10 | 6.3% |
| brak treści językowej (tabele, kod, liczby) | 9 | 5.7% |
| pusta odpowiedź (model nic nie wygenerował) | 1 | 0.6% |
| nierozstrzygnięte (pewność < 0.5) | 16 | 10.1% |

Wykryte inne języki — bjn_Latn: 1, cmn_Hans: 3, cmn_Hant: 2, eng_Latn: 1, kas_Deva: 1, lim_Latn: 1, lmo_Latn: 1.

## Tury bez oceny

- invalid_json: 1
