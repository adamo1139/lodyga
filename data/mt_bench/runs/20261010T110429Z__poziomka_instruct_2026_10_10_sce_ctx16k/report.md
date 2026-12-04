# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_10_10_sce_ctx16k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261010T110429Z__poziomka_instruct_2026_10_10_sce_ctx16k/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**2.04**  (158 tur, 79 pytań; 95% CI [1.67, 2.43])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 2.46 (79 tur, 79 pytań)  95% CI [1.92, 3.01] |
| Tura 2 | 1.62 (79 tur, 79 pytań)  95% CI [1.29, 1.97] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.55 (20 tur, 10 pytań)  95% CI [0.25, 0.90] |
| Ekstrakcja | 1.00 (20 tur, 10 pytań)  95% CI [0.55, 1.50] |
| Humanistyka | 2.90 (20 tur, 10 pytań)  95% CI [2.05, 3.90] |
| Matematyka | 0.50 (18 tur, 9 pytań)  95% CI [0.11, 0.94] |
| Wnioskowanie | 2.10 (20 tur, 10 pytań)  95% CI [1.15, 3.20] |
| Odgrywanie ról | 3.10 (20 tur, 10 pytań)  95% CI [2.05, 4.05] |
| Nauki ścisłe | 2.60 (20 tur, 10 pytań)  95% CI [1.50, 3.80] |
| Piśmiennictwo | 3.40 (20 tur, 10 pytań)  95% CI [2.85, 3.95] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.06 (77 tur, 39 pytań)  95% CI [0.72, 1.47] |
| bez referencji | 2.96 (81 tur, 41 pytań)  95% CI [2.46, 3.44] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.63
- **task_completion**: 0.54
- **usefulness**: 0.28
- **polish**: 0.58

## Odsetek odpowiedzi w języku polskim

**94.9%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 150 | 94.9% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 5 | 3.2% |

## Tury bez oceny

- invalid_json: 2
