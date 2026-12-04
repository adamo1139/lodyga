# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_5 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260930T223232Z__poziomka_instruct_2026_09_30_5__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.52**  (160 tur, 80 pytań; 95% CI [1.26, 1.79])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.81 (80 tur, 80 pytań)  95% CI [1.44, 2.23] |
| Tura 2 | 1.23 (80 tur, 80 pytań)  95% CI [0.95, 1.52] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.60 (20 tur, 10 pytań)  95% CI [0.30, 0.90] |
| Ekstrakcja | 1.75 (20 tur, 10 pytań)  95% CI [1.05, 2.50] |
| Humanistyka | 1.95 (20 tur, 10 pytań)  95% CI [1.20, 2.85] |
| Matematyka | 1.65 (20 tur, 10 pytań)  95% CI [0.80, 2.85] |
| Wnioskowanie | 1.05 (20 tur, 10 pytań)  95% CI [0.60, 1.55] |
| Odgrywanie ról | 1.95 (20 tur, 10 pytań)  95% CI [1.05, 2.90] |
| Nauki ścisłe | 1.35 (20 tur, 10 pytań)  95% CI [0.90, 1.80] |
| Piśmiennictwo | 1.85 (20 tur, 10 pytań)  95% CI [1.40, 2.35] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.11 (79 tur, 40 pytań)  95% CI [0.79, 1.52] |
| bez referencji | 1.91 (81 tur, 41 pytań)  95% CI [1.56, 2.28] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.47
- **task_completion**: 0.40
- **usefulness**: 0.13
- **polish**: 0.52

## Odsetek odpowiedzi w języku polskim

**93.1%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 149 | 93.1% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 5 | 3.1% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 6 | 3.8% |

## Tury bez oceny

Brak.
