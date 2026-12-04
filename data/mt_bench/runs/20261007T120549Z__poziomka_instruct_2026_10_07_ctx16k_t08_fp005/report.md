# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_10_07_ctx16k_t08_fp005 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261007T120549Z__poziomka_instruct_2026_10_07_ctx16k_t08_fp005/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.86**  (158 tur, 80 pytań; 95% CI [1.51, 2.23])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 2.16 (80 tur, 80 pytań)  95% CI [1.66, 2.69] |
| Tura 2 | 1.55 (78 tur, 78 pytań)  95% CI [1.21, 1.94] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.40 (20 tur, 10 pytań)  95% CI [0.05, 0.90] |
| Ekstrakcja | 1.00 (20 tur, 10 pytań)  95% CI [0.55, 1.50] |
| Humanistyka | 2.25 (20 tur, 10 pytań)  95% CI [1.45, 3.05] |
| Matematyka | 1.47 (19 tur, 10 pytań)  95% CI [0.37, 2.75] |
| Wnioskowanie | 1.20 (20 tur, 10 pytań)  95% CI [0.65, 1.85] |
| Odgrywanie ról | 3.21 (19 tur, 10 pytań)  95% CI [2.16, 4.20] |
| Nauki ścisłe | 2.55 (20 tur, 10 pytań)  95% CI [1.60, 3.50] |
| Piśmiennictwo | 2.85 (20 tur, 10 pytań)  95% CI [2.25, 3.40] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.01 (78 tur, 40 pytań)  95% CI [0.66, 1.43] |
| bez referencji | 2.69 (80 tur, 41 pytań)  95% CI [2.24, 3.13] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.61
- **task_completion**: 0.51
- **usefulness**: 0.23
- **polish**: 0.51

## Odsetek odpowiedzi w języku polskim

**96.8%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 153 | 96.8% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 1 | 0.6% |

Wykryte inne języki — cmn_Hant: 1.

## Tury bez oceny

- invalid_json: 2
