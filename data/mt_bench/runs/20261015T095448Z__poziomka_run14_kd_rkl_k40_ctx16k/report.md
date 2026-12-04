# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_run14_kd_rkl_k40_ctx16k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261015T095448Z__poziomka_run14_kd_rkl_k40_ctx16k/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**2.13**  (160 tur, 80 pytań; 95% CI [1.74, 2.54])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 2.56 (80 tur, 80 pytań)  95% CI [2.00, 3.17] |
| Tura 2 | 1.70 (80 tur, 80 pytań)  95% CI [1.30, 2.14] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 1.20 (20 tur, 10 pytań)  95% CI [0.55, 2.15] |
| Ekstrakcja | 0.50 (20 tur, 10 pytań)  95% CI [0.15, 0.95] |
| Humanistyka | 2.60 (20 tur, 10 pytań)  95% CI [1.70, 3.40] |
| Matematyka | 1.75 (20 tur, 10 pytań)  95% CI [0.90, 2.70] |
| Wnioskowanie | 1.60 (20 tur, 10 pytań)  95% CI [0.95, 2.25] |
| Odgrywanie ról | 3.95 (20 tur, 10 pytań)  95% CI [2.70, 5.25] |
| Nauki ścisłe | 2.40 (20 tur, 10 pytań)  95% CI [1.35, 3.55] |
| Piśmiennictwo | 3.05 (20 tur, 10 pytań)  95% CI [2.10, 4.05] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.41 (79 tur, 40 pytań)  95% CI [1.02, 1.84] |
| bez referencji | 2.84 (81 tur, 41 pytań)  95% CI [2.28, 3.43] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.64
- **task_completion**: 0.62
- **usefulness**: 0.26
- **polish**: 0.61

## Odsetek odpowiedzi w języku polskim

**88.8%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 142 | 88.8% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 2 | 1.2% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 15 | 9.4% |

Wykryte inne języki — sot_Latn: 1.

## Tury bez oceny

Brak.
