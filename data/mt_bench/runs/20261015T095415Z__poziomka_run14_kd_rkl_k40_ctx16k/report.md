# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_run14_kd_rkl_k40_ctx16k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261015T095415Z__poziomka_run14_kd_rkl_k40_ctx16k/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**2.16**  (160 tur, 80 pytań; 95% CI [1.79, 2.56])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 2.46 (80 tur, 80 pytań)  95% CI [1.94, 3.04] |
| Tura 2 | 1.86 (80 tur, 80 pytań)  95% CI [1.48, 2.29] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 1.40 (20 tur, 10 pytań)  95% CI [0.70, 2.35] |
| Ekstrakcja | 0.85 (20 tur, 10 pytań)  95% CI [0.50, 1.25] |
| Humanistyka | 3.00 (20 tur, 10 pytań)  95% CI [2.20, 3.75] |
| Matematyka | 1.35 (20 tur, 10 pytań)  95% CI [0.60, 2.30] |
| Wnioskowanie | 1.95 (20 tur, 10 pytań)  95% CI [0.85, 3.20] |
| Odgrywanie ról | 3.25 (20 tur, 10 pytań)  95% CI [2.25, 4.30] |
| Nauki ścisłe | 2.60 (20 tur, 10 pytań)  95% CI [1.65, 3.65] |
| Piśmiennictwo | 2.90 (20 tur, 10 pytań)  95% CI [1.90, 4.10] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.49 (79 tur, 40 pytań)  95% CI [1.06, 1.99] |
| bez referencji | 2.81 (81 tur, 41 pytań)  95% CI [2.32, 3.33] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.70
- **task_completion**: 0.63
- **usefulness**: 0.25
- **polish**: 0.58

## Odsetek odpowiedzi w języku polskim

**91.2%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 146 | 91.2% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 5 | 3.1% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 9 | 5.6% |

## Tury bez oceny

Brak.
