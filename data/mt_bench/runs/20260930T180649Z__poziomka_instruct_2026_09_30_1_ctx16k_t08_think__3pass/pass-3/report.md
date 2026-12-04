# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_1_ctx16k_t08_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260930T180649Z__poziomka_instruct_2026_09_30_1_ctx16k_t08_think__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.03**  (159 tur, 80 pytań; 95% CI [0.73, 1.34])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.28 (79 tur, 79 pytań)  95% CI [0.84, 1.76] |
| Tura 2 | 0.78 (80 tur, 80 pytań)  95% CI [0.50, 1.06] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.00 (20 tur, 10 pytań)  95% CI [0.00, 0.00] |
| Ekstrakcja | 0.25 (20 tur, 10 pytań)  95% CI [0.00, 0.60] |
| Humanistyka | 1.75 (20 tur, 10 pytań)  95% CI [1.10, 2.40] |
| Matematyka | 0.63 (19 tur, 10 pytań)  95% CI [0.00, 1.72] |
| Wnioskowanie | 0.70 (20 tur, 10 pytań)  95% CI [0.00, 1.65] |
| Odgrywanie ról | 1.80 (20 tur, 10 pytań)  95% CI [0.90, 2.80] |
| Nauki ścisłe | 0.40 (20 tur, 10 pytań)  95% CI [0.20, 0.65] |
| Piśmiennictwo | 2.65 (20 tur, 10 pytań)  95% CI [1.95, 3.40] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.41 (78 tur, 40 pytań)  95% CI [0.12, 0.78] |
| bez referencji | 1.62 (81 tur, 41 pytań)  95% CI [1.20, 2.05] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.38
- **task_completion**: 0.36
- **usefulness**: 0.16
- **polish**: 0.12

## Odsetek odpowiedzi w języku polskim

**86.8%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 138 | 86.8% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 1 | 0.6% |
| pusta odpowiedź (model nic nie wygenerował) | 15 | 9.4% |
| nierozstrzygnięte (pewność < 0.5) | 5 | 3.1% |

## Tury bez oceny

- invalid_json: 1
