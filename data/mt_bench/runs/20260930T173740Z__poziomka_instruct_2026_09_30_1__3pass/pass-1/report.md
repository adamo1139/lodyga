# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_1 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260930T173740Z__poziomka_instruct_2026_09_30_1__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.44**  (160 tur, 80 pytań; 95% CI [1.13, 1.77])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.64 (80 tur, 80 pytań)  95% CI [1.23, 2.10] |
| Tura 2 | 1.24 (80 tur, 80 pytań)  95% CI [0.93, 1.60] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.30 (20 tur, 10 pytań)  95% CI [0.05, 0.55] |
| Ekstrakcja | 0.95 (20 tur, 10 pytań)  95% CI [0.45, 1.55] |
| Humanistyka | 1.60 (20 tur, 10 pytań)  95% CI [0.95, 2.25] |
| Matematyka | 1.05 (20 tur, 10 pytań)  95% CI [0.45, 1.75] |
| Wnioskowanie | 1.60 (20 tur, 10 pytań)  95% CI [0.60, 2.80] |
| Odgrywanie ról | 2.25 (20 tur, 10 pytań)  95% CI [1.00, 3.60] |
| Nauki ścisłe | 1.35 (20 tur, 10 pytań)  95% CI [0.75, 1.90] |
| Piśmiennictwo | 2.40 (20 tur, 10 pytań)  95% CI [1.70, 3.20] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.97 (79 tur, 40 pytań)  95% CI [0.63, 1.39] |
| bez referencji | 1.89 (81 tur, 41 pytań)  95% CI [1.43, 2.35] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.49
- **task_completion**: 0.38
- **usefulness**: 0.12
- **polish**: 0.44

## Odsetek odpowiedzi w języku polskim

**91.9%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 147 | 91.9% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 6 | 3.8% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 6 | 3.8% |

Wykryte inne języki — sun_Latn: 1.

## Tury bez oceny

Brak.
