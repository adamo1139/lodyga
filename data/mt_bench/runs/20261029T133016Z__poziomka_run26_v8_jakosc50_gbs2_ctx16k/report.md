# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_run26_v8_jakosc50_gbs2_ctx16k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261029T133016Z__poziomka_run26_v8_jakosc50_gbs2_ctx16k/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**2.15**  (159 tur, 80 pytań; 95% CI [1.77, 2.55])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 2.41 (80 tur, 80 pytań)  95% CI [1.89, 2.98] |
| Tura 2 | 1.89 (79 tur, 79 pytań)  95% CI [1.51, 2.29] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 1.00 (20 tur, 10 pytań)  95% CI [0.40, 1.95] |
| Ekstrakcja | 0.75 (20 tur, 10 pytań)  95% CI [0.50, 1.00] |
| Humanistyka | 3.50 (20 tur, 10 pytań)  95% CI [2.55, 4.40] |
| Matematyka | 0.79 (19 tur, 10 pytań)  95% CI [0.38, 1.21] |
| Wnioskowanie | 1.95 (20 tur, 10 pytań)  95% CI [1.20, 2.90] |
| Odgrywanie ról | 3.50 (20 tur, 10 pytań)  95% CI [2.40, 4.75] |
| Nauki ścisłe | 2.65 (20 tur, 10 pytań)  95% CI [1.60, 3.75] |
| Piśmiennictwo | 3.00 (20 tur, 10 pytań)  95% CI [2.15, 3.90] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.10 (78 tur, 40 pytań)  95% CI [0.77, 1.50] |
| bez referencji | 3.16 (81 tur, 41 pytań)  95% CI [2.66, 3.66] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.74
- **task_completion**: 0.52
- **usefulness**: 0.29
- **polish**: 0.60

## Odsetek odpowiedzi w języku polskim

**89.9%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 143 | 89.9% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 6 | 3.8% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 10 | 6.3% |

## Tury bez oceny

- invalid_json: 1
