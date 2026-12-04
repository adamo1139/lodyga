# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_21_iter_0000535_freqpen005 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260924T224938Z__poziomka_2026_09_21_iter_0000535_freqpen005__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.51**  (158 tur, 80 pytań; 95% CI [0.34, 0.71])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 0.61 (79 tur, 79 pytań)  95% CI [0.34, 0.92] |
| Tura 2 | 0.42 (79 tur, 79 pytań)  95% CI [0.24, 0.61] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.15 (20 tur, 10 pytań)  95% CI [0.00, 0.40] |
| Ekstrakcja | 0.55 (20 tur, 10 pytań)  95% CI [0.05, 1.15] |
| Humanistyka | 0.21 (19 tur, 10 pytań)  95% CI [0.00, 0.50] |
| Matematyka | 0.50 (20 tur, 10 pytań)  95% CI [0.15, 0.90] |
| Wnioskowanie | 0.70 (20 tur, 10 pytań)  95% CI [0.25, 1.20] |
| Odgrywanie ról | 0.85 (20 tur, 10 pytań)  95% CI [0.30, 1.75] |
| Nauki ścisłe | 0.26 (19 tur, 10 pytań)  95% CI [0.00, 0.55] |
| Piśmiennictwo | 0.85 (20 tur, 10 pytań)  95% CI [0.25, 1.55] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.43 (79 tur, 40 pytań)  95% CI [0.23, 0.65] |
| bez referencji | 0.59 (79 tur, 41 pytań)  95% CI [0.33, 0.92] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.19
- **task_completion**: 0.15
- **usefulness**: 0.03
- **polish**: 0.15

## Odsetek odpowiedzi w języku polskim

**86.7%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 137 | 86.7% |
| inny język | 3 | 1.9% |
| brak treści językowej (tabele, kod, liczby) | 6 | 3.8% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 12 | 7.6% |

Wykryte inne języki — ace_Latn: 1, bos_Latn: 1, hne_Deva: 1.

## Tury bez oceny

- invalid_json: 2
