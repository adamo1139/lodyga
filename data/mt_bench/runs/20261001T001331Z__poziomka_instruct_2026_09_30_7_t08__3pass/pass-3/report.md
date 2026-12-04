# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_7_t08 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261001T001331Z__poziomka_instruct_2026_09_30_7_t08__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.52**  (160 tur, 80 pytań; 95% CI [1.24, 1.82])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.79 (80 tur, 80 pytań)  95% CI [1.36, 2.24] |
| Tura 2 | 1.25 (80 tur, 80 pytań)  95% CI [0.96, 1.56] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.55 (20 tur, 10 pytań)  95% CI [0.15, 1.00] |
| Ekstrakcja | 0.90 (20 tur, 10 pytań)  95% CI [0.40, 1.50] |
| Humanistyka | 2.30 (20 tur, 10 pytań)  95% CI [1.55, 2.95] |
| Matematyka | 0.60 (20 tur, 10 pytań)  95% CI [0.30, 0.90] |
| Wnioskowanie | 1.20 (20 tur, 10 pytań)  95% CI [0.40, 2.30] |
| Odgrywanie ról | 2.50 (20 tur, 10 pytań)  95% CI [1.70, 3.25] |
| Nauki ścisłe | 1.55 (20 tur, 10 pytań)  95% CI [1.05, 2.05] |
| Piśmiennictwo | 2.55 (20 tur, 10 pytań)  95% CI [1.95, 3.20] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.77 (79 tur, 40 pytań)  95% CI [0.50, 1.12] |
| bez referencji | 2.25 (81 tur, 41 pytań)  95% CI [1.89, 2.60] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.55
- **task_completion**: 0.45
- **usefulness**: 0.13
- **polish**: 0.39

## Odsetek odpowiedzi w języku polskim

**91.9%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 147 | 91.9% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 10 | 6.2% |

## Tury bez oceny

Brak.
