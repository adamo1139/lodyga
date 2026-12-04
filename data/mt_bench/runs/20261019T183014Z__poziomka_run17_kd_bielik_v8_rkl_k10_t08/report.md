# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_run17_kd_bielik_v8_rkl_k10_t08 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261019T183014Z__poziomka_run17_kd_bielik_v8_rkl_k10_t08/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.59**  (160 tur, 80 pytań; 95% CI [1.25, 1.95])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.76 (80 tur, 80 pytań)  95% CI [1.34, 2.21] |
| Tura 2 | 1.43 (80 tur, 80 pytań)  95% CI [1.05, 1.84] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.35 (20 tur, 10 pytań)  95% CI [0.00, 0.85] |
| Ekstrakcja | 0.75 (20 tur, 10 pytań)  95% CI [0.35, 1.20] |
| Humanistyka | 2.80 (20 tur, 10 pytań)  95% CI [1.80, 3.85] |
| Matematyka | 0.90 (20 tur, 10 pytań)  95% CI [0.15, 1.80] |
| Wnioskowanie | 1.80 (20 tur, 10 pytań)  95% CI [0.85, 2.85] |
| Odgrywanie ról | 2.05 (20 tur, 10 pytań)  95% CI [1.00, 3.15] |
| Nauki ścisłe | 2.05 (20 tur, 10 pytań)  95% CI [1.25, 2.85] |
| Piśmiennictwo | 2.05 (20 tur, 10 pytań)  95% CI [1.25, 2.80] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.03 (79 tur, 40 pytań)  95% CI [0.63, 1.46] |
| bez referencji | 2.15 (81 tur, 41 pytań)  95% CI [1.68, 2.63] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.52
- **task_completion**: 0.51
- **usefulness**: 0.21
- **polish**: 0.36

## Odsetek odpowiedzi w języku polskim

**95.0%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 152 | 95.0% |
| inny język | 2 | 1.2% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 3 | 1.9% |

Wykryte inne języki — cmn_Hant: 1, yue_Hant: 1.

## Tury bez oceny

Brak.
