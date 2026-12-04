# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_run17_kd_bielik_v8_rkl_k10_t08 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261019T183322Z__poziomka_run17_kd_bielik_v8_rkl_k10_t08/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.55**  (160 tur, 80 pytań; 95% CI [1.19, 1.93])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.55 (80 tur, 80 pytań)  95% CI [1.12, 2.01] |
| Tura 2 | 1.55 (80 tur, 80 pytań)  95% CI [1.14, 2.01] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.15 (20 tur, 10 pytań)  95% CI [0.00, 0.40] |
| Ekstrakcja | 0.65 (20 tur, 10 pytań)  95% CI [0.25, 1.25] |
| Humanistyka | 3.00 (20 tur, 10 pytań)  95% CI [2.45, 3.50] |
| Matematyka | 0.65 (20 tur, 10 pytań)  95% CI [0.20, 1.20] |
| Wnioskowanie | 1.85 (20 tur, 10 pytań)  95% CI [0.65, 3.30] |
| Odgrywanie ról | 2.70 (20 tur, 10 pytań)  95% CI [1.60, 3.80] |
| Nauki ścisłe | 1.25 (20 tur, 10 pytań)  95% CI [0.45, 2.20] |
| Piśmiennictwo | 2.15 (20 tur, 10 pytań)  95% CI [1.25, 3.15] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.81 (79 tur, 40 pytań)  95% CI [0.43, 1.28] |
| bez referencji | 2.27 (81 tur, 41 pytań)  95% CI [1.80, 2.75] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.55
- **task_completion**: 0.52
- **usefulness**: 0.19
- **polish**: 0.29

## Odsetek odpowiedzi w języku polskim

**96.2%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 154 | 96.2% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 1 | 0.6% |
| nierozstrzygnięte (pewność < 0.5) | 2 | 1.2% |

## Tury bez oceny

Brak.
