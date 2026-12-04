# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_run16_kd_v8_rkl_k10_ctx16k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261019T120314Z__poziomka_run16_kd_v8_rkl_k10_ctx16k/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 157 · Tury bez oceny: 3

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.96**  (157 tur, 80 pytań; 95% CI [1.55, 2.39])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 2.38 (78 tur, 78 pytań)  95% CI [1.86, 2.94] |
| Tura 2 | 1.54 (79 tur, 79 pytań)  95% CI [1.15, 1.96] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.95 (20 tur, 10 pytań)  95% CI [0.10, 2.20] |
| Ekstrakcja | 0.45 (20 tur, 10 pytań)  95% CI [0.15, 0.80] |
| Humanistyka | 3.10 (20 tur, 10 pytań)  95% CI [1.90, 4.30] |
| Matematyka | 0.95 (19 tur, 10 pytań)  95% CI [0.28, 1.75] |
| Wnioskowanie | 1.35 (20 tur, 10 pytań)  95% CI [0.60, 2.25] |
| Odgrywanie ról | 4.05 (19 tur, 10 pytań)  95% CI [2.81, 5.15] |
| Nauki ścisłe | 2.58 (19 tur, 10 pytań)  95% CI [1.75, 3.35] |
| Piśmiennictwo | 2.35 (20 tur, 10 pytań)  95% CI [1.50, 3.30] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.00 (77 tur, 40 pytań)  95% CI [0.61, 1.44] |
| bez referencji | 2.89 (80 tur, 41 pytań)  95% CI [2.31, 3.46] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.64
- **task_completion**: 0.57
- **usefulness**: 0.26
- **polish**: 0.48

## Odsetek odpowiedzi w języku polskim

**95.5%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 150 | 95.5% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 1 | 0.6% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 5 | 3.2% |

Wykryte inne języki — ace_Arab: 1.

## Tury bez oceny

- invalid_json: 3
