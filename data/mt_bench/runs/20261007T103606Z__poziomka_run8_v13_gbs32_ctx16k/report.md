# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_run8_v13_gbs32_ctx16k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261007T103606Z__poziomka_run8_v13_gbs32_ctx16k/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.78**  (158 tur, 80 pytań; 95% CI [1.41, 2.16])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 2.15 (80 tur, 80 pytań)  95% CI [1.61, 2.73] |
| Tura 2 | 1.40 (78 tur, 78 pytań)  95% CI [1.08, 1.76] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.60 (20 tur, 10 pytań)  95% CI [0.25, 1.05] |
| Ekstrakcja | 0.85 (20 tur, 10 pytań)  95% CI [0.55, 1.10] |
| Humanistyka | 2.80 (20 tur, 10 pytań)  95% CI [1.90, 3.70] |
| Matematyka | 0.89 (19 tur, 10 pytań)  95% CI [0.00, 2.40] |
| Wnioskowanie | 1.50 (20 tur, 10 pytań)  95% CI [0.80, 2.25] |
| Odgrywanie ról | 2.47 (19 tur, 10 pytań)  95% CI [1.56, 3.50] |
| Nauki ścisłe | 2.00 (20 tur, 10 pytań)  95% CI [1.20, 2.90] |
| Piśmiennictwo | 3.10 (20 tur, 10 pytań)  95% CI [2.05, 4.20] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.92 (78 tur, 40 pytań)  95% CI [0.56, 1.39] |
| bez referencji | 2.61 (80 tur, 41 pytań)  95% CI [2.16, 3.09] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.59
- **task_completion**: 0.53
- **usefulness**: 0.20
- **polish**: 0.46

## Odsetek odpowiedzi w języku polskim

**98.1%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 155 | 98.1% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 2 | 1.3% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 1 | 0.6% |

## Tury bez oceny

- invalid_json: 2
