# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_run10_v4_gbs16_ctx16k_t08 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261010T102432Z__poziomka_run10_v4_gbs16_ctx16k_t08/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.93**  (160 tur, 80 pytań; 95% CI [1.56, 2.33])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 2.00 (80 tur, 80 pytań)  95% CI [1.56, 2.46] |
| Tura 2 | 1.86 (80 tur, 80 pytań)  95% CI [1.41, 2.35] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.50 (20 tur, 10 pytań)  95% CI [0.10, 1.10] |
| Ekstrakcja | 0.90 (20 tur, 10 pytań)  95% CI [0.40, 1.45] |
| Humanistyka | 2.65 (20 tur, 10 pytań)  95% CI [1.60, 3.75] |
| Matematyka | 1.55 (20 tur, 10 pytań)  95% CI [0.60, 2.90] |
| Wnioskowanie | 2.10 (20 tur, 10 pytań)  95% CI [1.15, 3.25] |
| Odgrywanie ról | 2.75 (20 tur, 10 pytań)  95% CI [1.75, 3.85] |
| Nauki ścisłe | 1.95 (20 tur, 10 pytań)  95% CI [1.05, 2.95] |
| Piśmiennictwo | 3.05 (20 tur, 10 pytań)  95% CI [2.20, 3.95] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.14 (79 tur, 40 pytań)  95% CI [0.70, 1.65] |
| bez referencji | 2.70 (81 tur, 41 pytań)  95% CI [2.22, 3.20] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.59
- **task_completion**: 0.53
- **usefulness**: 0.23
- **polish**: 0.58

## Odsetek odpowiedzi w języku polskim

**94.4%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 151 | 94.4% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 2 | 1.2% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 7 | 4.4% |

## Tury bez oceny

Brak.
