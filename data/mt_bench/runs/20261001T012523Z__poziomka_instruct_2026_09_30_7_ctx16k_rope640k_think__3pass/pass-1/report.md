# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_7_ctx16k_rope640k_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261001T012523Z__poziomka_instruct_2026_09_30_7_ctx16k_rope640k_think__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.22**  (159 tur, 80 pytań; 95% CI [0.92, 1.53])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.62 (80 tur, 80 pytań)  95% CI [1.14, 2.16] |
| Tura 2 | 0.81 (79 tur, 79 pytań)  95% CI [0.54, 1.10] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.15 (20 tur, 10 pytań)  95% CI [0.00, 0.30] |
| Ekstrakcja | 0.95 (20 tur, 10 pytań)  95% CI [0.35, 1.65] |
| Humanistyka | 1.45 (20 tur, 10 pytań)  95% CI [0.70, 2.25] |
| Matematyka | 0.95 (19 tur, 10 pytań)  95% CI [0.21, 2.06] |
| Wnioskowanie | 0.95 (20 tur, 10 pytań)  95% CI [0.25, 2.05] |
| Odgrywanie ról | 1.60 (20 tur, 10 pytań)  95% CI [0.85, 2.55] |
| Nauki ścisłe | 1.05 (20 tur, 10 pytań)  95% CI [0.50, 1.65] |
| Piśmiennictwo | 2.65 (20 tur, 10 pytań)  95% CI [1.95, 3.30] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.77 (78 tur, 40 pytań)  95% CI [0.42, 1.20] |
| bez referencji | 1.65 (81 tur, 41 pytań)  95% CI [1.25, 2.07] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.43
- **task_completion**: 0.42
- **usefulness**: 0.13
- **polish**: 0.24

## Odsetek odpowiedzi w języku polskim

**89.3%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 142 | 89.3% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 1 | 0.6% |
| pusta odpowiedź (model nic nie wygenerował) | 6 | 3.8% |
| nierozstrzygnięte (pewność < 0.5) | 10 | 6.3% |

## Tury bez oceny

- invalid_json: 1
