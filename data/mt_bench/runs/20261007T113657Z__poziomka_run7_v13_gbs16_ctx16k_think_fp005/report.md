# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_run7_v13_gbs16_ctx16k_think_fp005 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261007T113657Z__poziomka_run7_v13_gbs16_ctx16k_think_fp005/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 157 · Tury bez oceny: 3

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.92**  (157 tur, 80 pytań; 95% CI [0.67, 1.19])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.30 (79 tur, 79 pytań)  95% CI [0.90, 1.77] |
| Tura 2 | 0.53 (78 tur, 78 pytań)  95% CI [0.35, 0.73] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.00 (19 tur, 10 pytań)  95% CI [0.00, 0.00] |
| Ekstrakcja | 0.60 (20 tur, 10 pytań)  95% CI [0.15, 1.15] |
| Humanistyka | 0.95 (20 tur, 10 pytań)  95% CI [0.40, 1.60] |
| Matematyka | 1.53 (19 tur, 10 pytań)  95% CI [0.47, 2.75] |
| Wnioskowanie | 0.85 (20 tur, 10 pytań)  95% CI [0.40, 1.35] |
| Odgrywanie ról | 1.63 (19 tur, 10 pytań)  95% CI [0.79, 2.47] |
| Nauki ścisłe | 0.55 (20 tur, 10 pytań)  95% CI [0.20, 1.00] |
| Piśmiennictwo | 1.25 (20 tur, 10 pytań)  95% CI [0.60, 2.00] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.72 (76 tur, 40 pytań)  95% CI [0.38, 1.14] |
| bez referencji | 1.10 (81 tur, 41 pytań)  95% CI [0.77, 1.46] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.32
- **task_completion**: 0.27
- **usefulness**: 0.08
- **polish**: 0.24

## Odsetek odpowiedzi w języku polskim

**66.2%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 104 | 66.2% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 47 | 29.9% |
| nierozstrzygnięte (pewność < 0.5) | 3 | 1.9% |

## Tury bez oceny

- invalid_json: 3
