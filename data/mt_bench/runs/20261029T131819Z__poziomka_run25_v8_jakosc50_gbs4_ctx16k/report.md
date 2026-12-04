# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_run25_v8_jakosc50_gbs4_ctx16k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261029T131819Z__poziomka_run25_v8_jakosc50_gbs4_ctx16k/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 156 · Tury bez oceny: 4

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**2.28**  (156 tur, 80 pytań; 95% CI [1.87, 2.71])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 2.51 (76 tur, 76 pytań)  95% CI [1.95, 3.11] |
| Tura 2 | 2.06 (80 tur, 80 pytań)  95% CI [1.61, 2.58] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.95 (20 tur, 10 pytań)  95% CI [0.70, 1.20] |
| Ekstrakcja | 1.16 (19 tur, 10 pytań)  95% CI [0.32, 2.35] |
| Humanistyka | 2.80 (20 tur, 10 pytań)  95% CI [1.95, 3.75] |
| Matematyka | 1.42 (19 tur, 10 pytań)  95% CI [0.90, 2.00] |
| Wnioskowanie | 2.65 (20 tur, 10 pytań)  95% CI [1.30, 4.15] |
| Odgrywanie ról | 3.42 (19 tur, 10 pytań)  95% CI [2.35, 4.45] |
| Nauki ścisłe | 2.45 (20 tur, 10 pytań)  95% CI [1.60, 3.35] |
| Piśmiennictwo | 3.42 (19 tur, 10 pytań)  95% CI [2.00, 4.95] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.60 (77 tur, 40 pytań)  95% CI [1.13, 2.13] |
| bez referencji | 2.95 (79 tur, 41 pytań)  95% CI [2.39, 3.54] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.68
- **task_completion**: 0.66
- **usefulness**: 0.31
- **polish**: 0.63

## Odsetek odpowiedzi w języku polskim

**88.5%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 138 | 88.5% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 7 | 4.5% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 11 | 7.1% |

## Tury bez oceny

- invalid_json: 4
