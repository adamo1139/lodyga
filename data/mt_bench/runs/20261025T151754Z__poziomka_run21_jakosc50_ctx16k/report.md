# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_run21_jakosc50_ctx16k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261025T151754Z__poziomka_run21_jakosc50_ctx16k/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**2.21**  (159 tur, 80 pytań; 95% CI [1.82, 2.63])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 2.52 (80 tur, 80 pytań)  95% CI [1.95, 3.12] |
| Tura 2 | 1.90 (79 tur, 79 pytań)  95% CI [1.44, 2.41] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.40 (20 tur, 10 pytań)  95% CI [0.15, 0.70] |
| Ekstrakcja | 1.00 (20 tur, 10 pytań)  95% CI [0.50, 1.65] |
| Humanistyka | 3.40 (20 tur, 10 pytań)  95% CI [2.40, 4.30] |
| Matematyka | 1.21 (19 tur, 10 pytań)  95% CI [0.33, 2.39] |
| Wnioskowanie | 2.75 (20 tur, 10 pytań)  95% CI [1.60, 4.00] |
| Odgrywanie ról | 3.20 (20 tur, 10 pytań)  95% CI [2.20, 4.15] |
| Nauki ścisłe | 2.55 (20 tur, 10 pytań)  95% CI [1.60, 3.55] |
| Piśmiennictwo | 3.15 (20 tur, 10 pytań)  95% CI [2.35, 4.00] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.42 (78 tur, 40 pytań)  95% CI [0.93, 1.97] |
| bez referencji | 2.98 (81 tur, 41 pytań)  95% CI [2.49, 3.47] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.75
- **task_completion**: 0.64
- **usefulness**: 0.30
- **polish**: 0.53

## Odsetek odpowiedzi w języku polskim

**91.2%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 145 | 91.2% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 4 | 2.5% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 10 | 6.3% |

## Tury bez oceny

- invalid_json: 1
