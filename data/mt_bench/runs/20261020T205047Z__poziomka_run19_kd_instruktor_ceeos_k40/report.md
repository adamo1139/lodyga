# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_run19_kd_instruktor_ceeos_k40 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261020T205047Z__poziomka_run19_kd_instruktor_ceeos_k40/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**2.36**  (160 tur, 80 pytań; 95% CI [1.96, 2.77])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 2.79 (80 tur, 80 pytań)  95% CI [2.25, 3.35] |
| Tura 2 | 1.93 (80 tur, 80 pytań)  95% CI [1.52, 2.35] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 1.45 (20 tur, 10 pytań)  95% CI [0.45, 2.65] |
| Ekstrakcja | 0.60 (20 tur, 10 pytań)  95% CI [0.30, 1.00] |
| Humanistyka | 3.70 (20 tur, 10 pytań)  95% CI [2.75, 4.60] |
| Matematyka | 1.10 (20 tur, 10 pytań)  95% CI [0.50, 1.75] |
| Wnioskowanie | 1.85 (20 tur, 10 pytań)  95% CI [1.45, 2.30] |
| Odgrywanie ról | 3.90 (20 tur, 10 pytań)  95% CI [2.50, 5.25] |
| Nauki ścisłe | 3.35 (20 tur, 10 pytań)  95% CI [2.40, 4.25] |
| Piśmiennictwo | 2.90 (20 tur, 10 pytań)  95% CI [2.10, 3.70] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.41 (79 tur, 40 pytań)  95% CI [1.00, 1.86] |
| bez referencji | 3.28 (81 tur, 41 pytań)  95% CI [2.74, 3.83] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.73
- **task_completion**: 0.66
- **usefulness**: 0.32
- **polish**: 0.64

## Odsetek odpowiedzi w języku polskim

**95.6%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 153 | 95.6% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 0 | 0.0% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 7 | 4.4% |

## Tury bez oceny

Brak.
