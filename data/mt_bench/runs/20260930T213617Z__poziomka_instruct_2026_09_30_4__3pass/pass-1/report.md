# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_4 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260930T213617Z__poziomka_instruct_2026_09_30_4__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.27**  (159 tur, 80 pytań; 95% CI [0.95, 1.63])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.41 (79 tur, 79 pytań)  95% CI [1.00, 1.87] |
| Tura 2 | 1.14 (80 tur, 80 pytań)  95% CI [0.78, 1.55] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.40 (20 tur, 10 pytań)  95% CI [0.05, 0.80] |
| Ekstrakcja | 0.65 (20 tur, 10 pytań)  95% CI [0.35, 0.95] |
| Humanistyka | 1.30 (20 tur, 10 pytań)  95% CI [0.55, 2.00] |
| Matematyka | 0.74 (19 tur, 10 pytań)  95% CI [0.16, 1.40] |
| Wnioskowanie | 1.80 (20 tur, 10 pytań)  95% CI [0.85, 2.90] |
| Odgrywanie ról | 2.80 (20 tur, 10 pytań)  95% CI [1.25, 4.60] |
| Nauki ścisłe | 0.75 (20 tur, 10 pytań)  95% CI [0.45, 1.05] |
| Piśmiennictwo | 1.70 (20 tur, 10 pytań)  95% CI [1.10, 2.35] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.91 (78 tur, 40 pytań)  95% CI [0.57, 1.30] |
| bez referencji | 1.62 (81 tur, 41 pytań)  95% CI [1.12, 2.19] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.45
- **task_completion**: 0.35
- **usefulness**: 0.12
- **polish**: 0.36

## Odsetek odpowiedzi w języku polskim

**92.5%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 147 | 92.5% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 8 | 5.0% |

Wykryte inne języki — gug_Latn: 1.

## Tury bez oceny

- invalid_json: 1
