# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_run13_lotnictwo_2_uczen_ctx6k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261014T135620Z__poziomka_run13_lotnictwo_2_uczen_ctx6k/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.79**  (159 tur, 80 pytań; 95% CI [1.48, 2.11])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.84 (80 tur, 80 pytań)  95% CI [1.40, 2.30] |
| Tura 2 | 1.73 (79 tur, 79 pytań)  95% CI [1.37, 2.13] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.65 (20 tur, 10 pytań)  95% CI [0.30, 1.05] |
| Ekstrakcja | 1.10 (20 tur, 10 pytań)  95% CI [0.55, 1.70] |
| Humanistyka | 2.95 (20 tur, 10 pytań)  95% CI [2.10, 3.60] |
| Matematyka | 0.65 (20 tur, 10 pytań)  95% CI [0.25, 1.10] |
| Wnioskowanie | 1.45 (20 tur, 10 pytań)  95% CI [0.80, 2.10] |
| Odgrywanie ról | 2.80 (20 tur, 10 pytań)  95% CI [1.90, 3.80] |
| Nauki ścisłe | 2.16 (19 tur, 10 pytań)  95% CI [1.41, 2.95] |
| Piśmiennictwo | 2.55 (20 tur, 10 pytań)  95% CI [1.80, 3.35] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.99 (78 tur, 40 pytań)  95% CI [0.71, 1.29] |
| bez referencji | 2.56 (81 tur, 41 pytań)  95% CI [2.14, 2.96] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.58
- **task_completion**: 0.50
- **usefulness**: 0.21
- **polish**: 0.50

## Odsetek odpowiedzi w języku polskim

**92.5%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 147 | 92.5% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 2 | 1.3% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 10 | 6.3% |

## Tury bez oceny

- invalid_json: 1
