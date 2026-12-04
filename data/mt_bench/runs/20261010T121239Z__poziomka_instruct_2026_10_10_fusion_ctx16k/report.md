# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_10_10_fusion_ctx16k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261010T121239Z__poziomka_instruct_2026_10_10_fusion_ctx16k/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 156 · Tury bez oceny: 4

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**2.24**  (156 tur, 79 pytań; 95% CI [1.84, 2.67])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 2.66 (79 tur, 79 pytań)  95% CI [2.11, 3.24] |
| Tura 2 | 1.82 (77 tur, 77 pytań)  95% CI [1.40, 2.27] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.40 (20 tur, 10 pytań)  95% CI [0.15, 0.75] |
| Ekstrakcja | 1.00 (20 tur, 10 pytań)  95% CI [0.45, 1.55] |
| Humanistyka | 3.20 (20 tur, 10 pytań)  95% CI [2.20, 4.15] |
| Matematyka | 1.42 (19 tur, 10 pytań)  95% CI [0.47, 2.75] |
| Wnioskowanie | 2.25 (20 tur, 10 pytań)  95% CI [1.45, 3.10] |
| Odgrywanie ról | 3.76 (17 tur, 9 pytań)  95% CI [2.89, 4.61] |
| Nauki ścisłe | 2.15 (20 tur, 10 pytań)  95% CI [1.40, 3.00] |
| Piśmiennictwo | 3.95 (20 tur, 10 pytań)  95% CI [2.65, 5.20] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.25 (77 tur, 40 pytań)  95% CI [0.83, 1.71] |
| bez referencji | 3.22 (79 tur, 40 pytań)  95% CI [2.68, 3.76] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.73
- **task_completion**: 0.60
- **usefulness**: 0.29
- **polish**: 0.63

## Odsetek odpowiedzi w języku polskim

**96.8%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 151 | 96.8% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 2 | 1.3% |

## Tury bez oceny

- invalid_json: 4
