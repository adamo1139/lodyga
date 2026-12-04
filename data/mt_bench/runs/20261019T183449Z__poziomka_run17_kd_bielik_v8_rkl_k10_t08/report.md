# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_run17_kd_bielik_v8_rkl_k10_t08 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261019T183449Z__poziomka_run17_kd_bielik_v8_rkl_k10_t08/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.48**  (158 tur, 80 pytań; 95% CI [1.15, 1.83])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.71 (79 tur, 79 pytań)  95% CI [1.27, 2.19] |
| Tura 2 | 1.25 (79 tur, 79 pytań)  95% CI [0.87, 1.68] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.10 (20 tur, 10 pytań)  95% CI [0.00, 0.25] |
| Ekstrakcja | 0.75 (20 tur, 10 pytań)  95% CI [0.25, 1.30] |
| Humanistyka | 2.80 (20 tur, 10 pytań)  95% CI [1.80, 3.85] |
| Matematyka | 0.42 (19 tur, 10 pytań)  95% CI [0.00, 0.90] |
| Wnioskowanie | 1.25 (20 tur, 10 pytań)  95% CI [0.40, 2.40] |
| Odgrywanie ról | 2.32 (19 tur, 10 pytań)  95% CI [1.44, 3.20] |
| Nauki ścisłe | 1.85 (20 tur, 10 pytań)  95% CI [1.05, 2.70] |
| Piśmiennictwo | 2.35 (20 tur, 10 pytań)  95% CI [1.55, 3.10] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.65 (78 tur, 40 pytań)  95% CI [0.33, 1.05] |
| bez referencji | 2.29 (80 tur, 41 pytań)  95% CI [1.85, 2.73] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.53
- **task_completion**: 0.46
- **usefulness**: 0.18
- **polish**: 0.31

## Odsetek odpowiedzi w języku polskim

**98.1%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 155 | 98.1% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 0 | 0.0% |

## Tury bez oceny

- invalid_json: 2
