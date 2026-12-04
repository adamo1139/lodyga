# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_10_10_della_ctx16k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261010T115952Z__poziomka_instruct_2026_10_10_della_ctx16k/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**2.18**  (158 tur, 79 pytań; 95% CI [1.78, 2.59])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 2.44 (79 tur, 79 pytań)  95% CI [1.91, 3.01] |
| Tura 2 | 1.91 (79 tur, 79 pytań)  95% CI [1.51, 2.35] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.55 (20 tur, 10 pytań)  95% CI [0.05, 1.30] |
| Ekstrakcja | 1.75 (20 tur, 10 pytań)  95% CI [0.80, 2.90] |
| Humanistyka | 3.15 (20 tur, 10 pytań)  95% CI [2.10, 4.20] |
| Matematyka | 1.17 (18 tur, 9 pytań)  95% CI [0.39, 2.33] |
| Wnioskowanie | 1.75 (20 tur, 10 pytań)  95% CI [1.15, 2.40] |
| Odgrywanie ról | 2.80 (20 tur, 10 pytań)  95% CI [1.80, 3.80] |
| Nauki ścisłe | 2.55 (20 tur, 10 pytań)  95% CI [1.55, 3.55] |
| Piśmiennictwo | 3.60 (20 tur, 10 pytań)  95% CI [2.60, 4.65] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.25 (77 tur, 39 pytań)  95% CI [0.86, 1.69] |
| bez referencji | 3.06 (81 tur, 41 pytań)  95% CI [2.55, 3.58] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.69
- **task_completion**: 0.62
- **usefulness**: 0.31
- **polish**: 0.56

## Odsetek odpowiedzi w języku polskim

**95.6%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 151 | 95.6% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 1 | 0.6% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 6 | 3.8% |

## Tury bez oceny

- invalid_json: 2
