# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_4_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260930T214101Z__poziomka_instruct_2026_09_30_4_think__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 157 · Tury bez oceny: 3

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.89**  (157 tur, 80 pytań; 95% CI [0.64, 1.17])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.05 (79 tur, 79 pytań)  95% CI [0.72, 1.41] |
| Tura 2 | 0.73 (78 tur, 78 pytań)  95% CI [0.45, 1.08] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.00 (20 tur, 10 pytań)  95% CI [0.00, 0.00] |
| Ekstrakcja | 0.65 (20 tur, 10 pytań)  95% CI [0.25, 1.10] |
| Humanistyka | 0.50 (20 tur, 10 pytań)  95% CI [0.20, 0.85] |
| Matematyka | 1.24 (17 tur, 10 pytań)  95% CI [0.38, 2.47] |
| Wnioskowanie | 0.40 (20 tur, 10 pytań)  95% CI [0.15, 0.65] |
| Odgrywanie ról | 1.75 (20 tur, 10 pytań)  95% CI [0.80, 2.75] |
| Nauki ścisłe | 0.60 (20 tur, 10 pytań)  95% CI [0.20, 1.00] |
| Piśmiennictwo | 2.05 (20 tur, 10 pytań)  95% CI [1.35, 2.95] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.49 (76 tur, 40 pytań)  95% CI [0.23, 0.83] |
| bez referencji | 1.27 (81 tur, 41 pytań)  95% CI [0.89, 1.68] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.32
- **task_completion**: 0.29
- **usefulness**: 0.07
- **polish**: 0.21

## Odsetek odpowiedzi w języku polskim

**77.7%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 122 | 77.7% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 25 | 15.9% |
| nierozstrzygnięte (pewność < 0.5) | 6 | 3.8% |

Wykryte inne języki — cmn_Hant: 1.

## Tury bez oceny

- invalid_json: 3
