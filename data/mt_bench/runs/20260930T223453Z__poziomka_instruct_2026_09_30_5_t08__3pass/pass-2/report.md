# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_5_t08 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260930T223453Z__poziomka_instruct_2026_09_30_5_t08__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.58**  (159 tur, 80 pytań; 95% CI [1.28, 1.89])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.84 (80 tur, 80 pytań)  95% CI [1.40, 2.31] |
| Tura 2 | 1.32 (79 tur, 79 pytań)  95% CI [0.99, 1.67] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.50 (20 tur, 10 pytań)  95% CI [0.15, 1.00] |
| Ekstrakcja | 0.85 (20 tur, 10 pytań)  95% CI [0.30, 1.50] |
| Humanistyka | 2.50 (20 tur, 10 pytań)  95% CI [1.70, 3.25] |
| Matematyka | 0.68 (19 tur, 10 pytań)  95% CI [0.26, 1.15] |
| Wnioskowanie | 1.55 (20 tur, 10 pytań)  95% CI [0.90, 2.45] |
| Odgrywanie ról | 2.35 (20 tur, 10 pytań)  95% CI [1.40, 3.35] |
| Nauki ścisłe | 1.60 (20 tur, 10 pytań)  95% CI [0.70, 2.50] |
| Piśmiennictwo | 2.55 (20 tur, 10 pytań)  95% CI [1.80, 3.40] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.82 (78 tur, 40 pytań)  95% CI [0.53, 1.15] |
| bez referencji | 2.31 (81 tur, 41 pytań)  95% CI [1.88, 2.74] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.53
- **task_completion**: 0.45
- **usefulness**: 0.19
- **polish**: 0.40

## Odsetek odpowiedzi w języku polskim

**91.2%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 145 | 91.2% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 11 | 6.9% |

## Tury bez oceny

- invalid_json: 1
