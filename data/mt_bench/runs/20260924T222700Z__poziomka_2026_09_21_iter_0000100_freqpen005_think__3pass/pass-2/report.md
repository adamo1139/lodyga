# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_21_iter_0000100_freqpen005_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260924T222700Z__poziomka_2026_09_21_iter_0000100_freqpen005_think__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.41**  (158 tur, 80 pytań; 95% CI [0.26, 0.57])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 0.53 (79 tur, 79 pytań)  95% CI [0.29, 0.80] |
| Tura 2 | 0.28 (79 tur, 79 pytań)  95% CI [0.14, 0.46] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.10 (20 tur, 10 pytań)  95% CI [0.00, 0.30] |
| Ekstrakcja | 0.10 (20 tur, 10 pytań)  95% CI [0.00, 0.30] |
| Humanistyka | 0.30 (20 tur, 10 pytań)  95% CI [0.00, 0.70] |
| Matematyka | 0.67 (18 tur, 10 pytań)  95% CI [0.16, 1.28] |
| Wnioskowanie | 0.45 (20 tur, 10 pytań)  95% CI [0.15, 0.85] |
| Odgrywanie ról | 0.85 (20 tur, 10 pytań)  95% CI [0.30, 1.50] |
| Nauki ścisłe | 0.20 (20 tur, 10 pytań)  95% CI [0.00, 0.40] |
| Piśmiennictwo | 0.60 (20 tur, 10 pytań)  95% CI [0.20, 1.10] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.36 (77 tur, 40 pytań)  95% CI [0.18, 0.57] |
| bez referencji | 0.44 (81 tur, 41 pytań)  95% CI [0.23, 0.69] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.16
- **task_completion**: 0.15
- **usefulness**: 0.03
- **polish**: 0.08

## Odsetek odpowiedzi w języku polskim

**43.0%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 68 | 43.0% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 81 | 51.3% |
| nierozstrzygnięte (pewność < 0.5) | 5 | 3.2% |

Wykryte inne języki — cmn_Hant: 1.

## Tury bez oceny

- invalid_json: 2
