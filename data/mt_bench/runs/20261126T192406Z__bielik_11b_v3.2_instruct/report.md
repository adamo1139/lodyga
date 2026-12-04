# Łodyga — wyniki (Łodyga 0.1)

- Model: bielik_11b_v3.2_instruct · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261126T192406Z__bielik_11b_v3.2_instruct/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**7.33**  (159 tur, 80 pytań; 95% CI [6.80, 7.84])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 8.18 (79 tur, 79 pytań)  95% CI [7.59, 8.73] |
| Tura 2 | 6.49 (80 tur, 80 pytań)  95% CI [5.84, 7.12] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 6.15 (20 tur, 10 pytań)  95% CI [4.40, 8.00] |
| Ekstrakcja | 8.20 (20 tur, 10 pytań)  95% CI [7.25, 9.15] |
| Humanistyka | 7.75 (20 tur, 10 pytań)  95% CI [6.65, 8.80] |
| Matematyka | 9.00 (19 tur, 10 pytań)  95% CI [7.35, 10.00] |
| Wnioskowanie | 6.55 (20 tur, 10 pytań)  95% CI [4.75, 8.25] |
| Odgrywanie ról | 7.50 (20 tur, 10 pytań)  95% CI [6.25, 8.65] |
| Nauki ścisłe | 6.85 (20 tur, 10 pytań)  95% CI [5.85, 7.80] |
| Piśmiennictwo | 6.70 (20 tur, 10 pytań)  95% CI [5.60, 7.65] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 7.03 (78 tur, 40 pytań)  95% CI [6.14, 7.88] |
| bez referencji | 7.62 (81 tur, 41 pytań)  95% CI [7.10, 8.11] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 2.75
- **task_completion**: 2.22
- **usefulness**: 1.41
- **polish**: 0.94

## Odsetek odpowiedzi w języku polskim

**93.1%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 148 | 93.1% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 5 | 3.1% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 5 | 3.1% |

Wykryte inne języki — eus_Latn: 1.

## Tury bez oceny

- invalid_json: 1
