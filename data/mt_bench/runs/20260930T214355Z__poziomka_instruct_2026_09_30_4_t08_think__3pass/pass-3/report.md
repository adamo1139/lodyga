# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_4_t08_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260930T214355Z__poziomka_instruct_2026_09_30_4_t08_think__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.02**  (159 tur, 80 pytań; 95% CI [0.75, 1.32])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.27 (80 tur, 80 pytań)  95% CI [0.86, 1.74] |
| Tura 2 | 0.76 (79 tur, 79 pytań)  95% CI [0.48, 1.08] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.15 (20 tur, 10 pytań)  95% CI [0.00, 0.35] |
| Ekstrakcja | 0.45 (20 tur, 10 pytań)  95% CI [0.20, 0.75] |
| Humanistyka | 1.60 (20 tur, 10 pytań)  95% CI [0.70, 2.70] |
| Matematyka | 1.53 (19 tur, 10 pytań)  95% CI [0.53, 2.75] |
| Wnioskowanie | 0.45 (20 tur, 10 pytań)  95% CI [0.20, 0.70] |
| Odgrywanie ról | 1.25 (20 tur, 10 pytań)  95% CI [0.65, 1.80] |
| Nauki ścisłe | 0.55 (20 tur, 10 pytań)  95% CI [0.25, 0.90] |
| Piśmiennictwo | 2.20 (20 tur, 10 pytań)  95% CI [1.35, 3.20] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.64 (78 tur, 40 pytań)  95% CI [0.34, 1.01] |
| bez referencji | 1.38 (81 tur, 41 pytań)  95% CI [0.99, 1.81] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.38
- **task_completion**: 0.35
- **usefulness**: 0.10
- **polish**: 0.19

## Odsetek odpowiedzi w języku polskim

**84.3%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 134 | 84.3% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 0 | 0.0% |
| pusta odpowiedź (model nic nie wygenerował) | 14 | 8.8% |
| nierozstrzygnięte (pewność < 0.5) | 11 | 6.9% |

## Tury bez oceny

- invalid_json: 1
