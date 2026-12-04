# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_10_07_sce_ctx16k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261007T124913Z__poziomka_instruct_2026_10_07_sce_ctx16k__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**2.15**  (158 tur, 80 pytań; 95% CI [1.76, 2.55])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 2.53 (79 tur, 79 pytań)  95% CI [1.99, 3.11] |
| Tura 2 | 1.77 (79 tur, 79 pytań)  95% CI [1.35, 2.23] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.60 (20 tur, 10 pytań)  95% CI [0.15, 1.30] |
| Ekstrakcja | 1.32 (19 tur, 10 pytań)  95% CI [0.74, 1.89] |
| Humanistyka | 2.80 (20 tur, 10 pytań)  95% CI [1.85, 3.75] |
| Matematyka | 1.53 (19 tur, 10 pytań)  95% CI [0.60, 2.65] |
| Wnioskowanie | 1.75 (20 tur, 10 pytań)  95% CI [0.95, 2.55] |
| Odgrywanie ról | 3.80 (20 tur, 10 pytań)  95% CI [2.55, 4.90] |
| Nauki ścisłe | 2.15 (20 tur, 10 pytań)  95% CI [1.15, 3.25] |
| Piśmiennictwo | 3.20 (20 tur, 10 pytań)  95% CI [2.35, 4.00] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.26 (77 tur, 40 pytań)  95% CI [0.87, 1.68] |
| bez referencji | 3.00 (81 tur, 41 pytań)  95% CI [2.47, 3.53] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.74
- **task_completion**: 0.60
- **usefulness**: 0.28
- **polish**: 0.53

## Odsetek odpowiedzi w języku polskim

**94.9%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 150 | 94.9% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 6 | 3.8% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 2 | 1.3% |

## Tury bez oceny

- invalid_json: 2
