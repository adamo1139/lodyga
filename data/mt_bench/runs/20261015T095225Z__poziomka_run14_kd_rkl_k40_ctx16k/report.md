# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_run14_kd_rkl_k40_ctx16k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261015T095225Z__poziomka_run14_kd_rkl_k40_ctx16k/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.98**  (160 tur, 80 pytań; 95% CI [1.61, 2.37])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 2.30 (80 tur, 80 pytań)  95% CI [1.79, 2.84] |
| Tura 2 | 1.66 (80 tur, 80 pytań)  95% CI [1.30, 2.05] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.90 (20 tur, 10 pytań)  95% CI [0.50, 1.45] |
| Ekstrakcja | 0.80 (20 tur, 10 pytań)  95% CI [0.45, 1.20] |
| Humanistyka | 2.95 (20 tur, 10 pytań)  95% CI [1.80, 4.05] |
| Matematyka | 1.95 (20 tur, 10 pytań)  95% CI [1.20, 3.05] |
| Wnioskowanie | 1.75 (20 tur, 10 pytań)  95% CI [0.90, 2.65] |
| Odgrywanie ról | 3.00 (20 tur, 10 pytań)  95% CI [1.75, 4.40] |
| Nauki ścisłe | 1.90 (20 tur, 10 pytań)  95% CI [0.85, 3.00] |
| Piśmiennictwo | 2.60 (20 tur, 10 pytań)  95% CI [1.90, 3.30] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.43 (79 tur, 40 pytań)  95% CI [1.04, 1.88] |
| bez referencji | 2.52 (81 tur, 41 pytań)  95% CI [1.96, 3.07] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.61
- **task_completion**: 0.57
- **usefulness**: 0.24
- **polish**: 0.56

## Odsetek odpowiedzi w języku polskim

**90.0%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 144 | 90.0% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 13 | 8.1% |

## Tury bez oceny

Brak.
