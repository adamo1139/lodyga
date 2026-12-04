# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_run7_v13_gbs16_ctx16k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261007T123440Z__poziomka_run7_v13_gbs16_ctx16k/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 156 · Tury bez oceny: 4

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**2.13**  (156 tur, 80 pytań; 95% CI [1.73, 2.54])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 2.50 (80 tur, 80 pytań)  95% CI [1.95, 3.09] |
| Tura 2 | 1.75 (76 tur, 76 pytań)  95% CI [1.38, 2.14] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.35 (20 tur, 10 pytań)  95% CI [0.00, 0.80] |
| Ekstrakcja | 1.30 (20 tur, 10 pytań)  95% CI [0.60, 2.10] |
| Humanistyka | 3.65 (20 tur, 10 pytań)  95% CI [2.90, 4.40] |
| Matematyka | 1.28 (18 tur, 10 pytań)  95% CI [0.37, 2.58] |
| Wnioskowanie | 1.65 (20 tur, 10 pytań)  95% CI [0.60, 3.05] |
| Odgrywanie ról | 3.58 (19 tur, 10 pytań)  95% CI [2.47, 4.60] |
| Nauki ścisłe | 2.32 (19 tur, 10 pytań)  95% CI [1.60, 3.05] |
| Piśmiennictwo | 2.95 (20 tur, 10 pytań)  95% CI [2.25, 3.60] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.04 (76 tur, 40 pytań)  95% CI [0.62, 1.56] |
| bez referencji | 3.17 (80 tur, 41 pytań)  95% CI [2.76, 3.59] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.72
- **task_completion**: 0.59
- **usefulness**: 0.29
- **polish**: 0.54

## Odsetek odpowiedzi w języku polskim

**92.3%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 144 | 92.3% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 1 | 0.6% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 11 | 7.1% |

## Tury bez oceny

- invalid_json: 4
