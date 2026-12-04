# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_run7_v13_gbs16_ctx16k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261007T123328Z__poziomka_run7_v13_gbs16_ctx16k/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.91**  (158 tur, 80 pytań; 95% CI [1.54, 2.28])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 2.11 (79 tur, 79 pytań)  95% CI [1.62, 2.62] |
| Tura 2 | 1.70 (79 tur, 79 pytań)  95% CI [1.28, 2.14] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.15 (20 tur, 10 pytań)  95% CI [0.00, 0.30] |
| Ekstrakcja | 1.00 (20 tur, 10 pytań)  95% CI [0.60, 1.45] |
| Humanistyka | 3.00 (20 tur, 10 pytań)  95% CI [2.20, 3.80] |
| Matematyka | 1.00 (18 tur, 10 pytań)  95% CI [0.11, 2.05] |
| Wnioskowanie | 1.50 (20 tur, 10 pytań)  95% CI [0.50, 2.55] |
| Odgrywanie ról | 2.80 (20 tur, 10 pytań)  95% CI [2.00, 3.50] |
| Nauki ścisłe | 2.50 (20 tur, 10 pytań)  95% CI [1.55, 3.55] |
| Piśmiennictwo | 3.20 (20 tur, 10 pytań)  95% CI [2.35, 4.20] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.91 (77 tur, 40 pytań)  95% CI [0.54, 1.34] |
| bez referencji | 2.85 (81 tur, 41 pytań)  95% CI [2.43, 3.30] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.64
- **task_completion**: 0.49
- **usefulness**: 0.25
- **polish**: 0.52

## Odsetek odpowiedzi w języku polskim

**94.3%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 149 | 94.3% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 7 | 4.4% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 2 | 1.3% |

## Tury bez oceny

- invalid_json: 2
