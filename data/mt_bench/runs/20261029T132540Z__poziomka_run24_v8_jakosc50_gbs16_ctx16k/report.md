# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_run24_v8_jakosc50_gbs16_ctx16k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261029T132540Z__poziomka_run24_v8_jakosc50_gbs16_ctx16k/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**2.21**  (159 tur, 80 pytań; 95% CI [1.79, 2.66])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 2.56 (79 tur, 79 pytań)  95% CI [1.99, 3.16] |
| Tura 2 | 1.88 (80 tur, 80 pytań)  95% CI [1.46, 2.30] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.65 (20 tur, 10 pytań)  95% CI [0.35, 1.00] |
| Ekstrakcja | 0.90 (20 tur, 10 pytań)  95% CI [0.40, 1.50] |
| Humanistyka | 2.95 (20 tur, 10 pytań)  95% CI [2.20, 3.75] |
| Matematyka | 1.11 (19 tur, 10 pytań)  95% CI [0.45, 1.79] |
| Wnioskowanie | 2.75 (20 tur, 10 pytań)  95% CI [1.35, 4.30] |
| Odgrywanie ról | 3.80 (20 tur, 10 pytań)  95% CI [2.45, 5.20] |
| Nauki ścisłe | 2.35 (20 tur, 10 pytań)  95% CI [1.40, 3.35] |
| Piśmiennictwo | 3.15 (20 tur, 10 pytań)  95% CI [2.05, 4.30] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.29 (78 tur, 40 pytań)  95% CI [0.84, 1.84] |
| bez referencji | 3.10 (81 tur, 41 pytań)  95% CI [2.57, 3.66] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.73
- **task_completion**: 0.59
- **usefulness**: 0.28
- **polish**: 0.62

## Odsetek odpowiedzi w języku polskim

**88.7%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 141 | 88.7% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 15 | 9.4% |

## Tury bez oceny

- invalid_json: 1
