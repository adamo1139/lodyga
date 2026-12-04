# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_1_t08_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260930T174531Z__poziomka_instruct_2026_09_30_1_t08_think__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.07**  (160 tur, 80 pytań; 95% CI [0.81, 1.35])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.41 (80 tur, 80 pytań)  95% CI [1.01, 1.86] |
| Tura 2 | 0.72 (80 tur, 80 pytań)  95% CI [0.51, 0.95] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.60 (20 tur, 10 pytań)  95% CI [0.00, 1.60] |
| Ekstrakcja | 0.75 (20 tur, 10 pytań)  95% CI [0.30, 1.25] |
| Humanistyka | 1.25 (20 tur, 10 pytań)  95% CI [0.80, 1.80] |
| Matematyka | 0.30 (20 tur, 10 pytań)  95% CI [0.05, 0.55] |
| Wnioskowanie | 0.45 (20 tur, 10 pytań)  95% CI [0.20, 0.70] |
| Odgrywanie ról | 1.60 (20 tur, 10 pytań)  95% CI [0.90, 2.30] |
| Nauki ścisłe | 0.80 (20 tur, 10 pytań)  95% CI [0.15, 1.60] |
| Piśmiennictwo | 2.80 (20 tur, 10 pytań)  95% CI [2.25, 3.40] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.53 (79 tur, 40 pytań)  95% CI [0.26, 0.88] |
| bez referencji | 1.59 (81 tur, 41 pytań)  95% CI [1.22, 1.98] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.41
- **task_completion**: 0.33
- **usefulness**: 0.12
- **polish**: 0.21

## Odsetek odpowiedzi w języku polskim

**88.1%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 141 | 88.1% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 2 | 1.2% |
| pusta odpowiedź (model nic nie wygenerował) | 11 | 6.9% |
| nierozstrzygnięte (pewność < 0.5) | 6 | 3.8% |

## Tury bez oceny

Brak.
