# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_24_iter_0000498_ctx8k_rope84k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260930T162811Z__poziomka_2026_09_24_iter_0000498_ctx8k_rope84k__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.46**  (159 tur, 80 pytań; 95% CI [1.16, 1.77])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.87 (79 tur, 79 pytań)  95% CI [1.39, 2.39] |
| Tura 2 | 1.05 (80 tur, 80 pytań)  95% CI [0.79, 1.32] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.25 (20 tur, 10 pytań)  95% CI [0.05, 0.45] |
| Ekstrakcja | 0.20 (20 tur, 10 pytań)  95% CI [0.00, 0.50] |
| Humanistyka | 2.60 (20 tur, 10 pytań)  95% CI [1.70, 3.50] |
| Matematyka | 0.74 (19 tur, 10 pytań)  95% CI [0.32, 1.16] |
| Wnioskowanie | 1.90 (20 tur, 10 pytań)  95% CI [1.10, 2.80] |
| Odgrywanie ról | 1.90 (20 tur, 10 pytań)  95% CI [1.15, 2.65] |
| Nauki ścisłe | 1.40 (20 tur, 10 pytań)  95% CI [0.70, 2.25] |
| Piśmiennictwo | 2.65 (20 tur, 10 pytań)  95% CI [2.10, 3.20] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.86 (78 tur, 40 pytań)  95% CI [0.55, 1.21] |
| bez referencji | 2.04 (81 tur, 41 pytań)  95% CI [1.60, 2.47] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.53
- **task_completion**: 0.40
- **usefulness**: 0.16
- **polish**: 0.38

## Odsetek odpowiedzi w języku polskim

**95.0%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 151 | 95.0% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 1 | 0.6% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 7 | 4.4% |

## Tury bez oceny

- invalid_json: 1
