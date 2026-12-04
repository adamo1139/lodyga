# Łodyga — wyniki (Łodyga 0.1)

- Model: nemotron_3.5_lightning · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260918T170640Z__nemotron_3.5_lightning__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**7.27**  (159 tur, 80 pytań; 95% CI [6.79, 7.74])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 7.88 (80 tur, 80 pytań)  95% CI [7.38, 8.36] |
| Tura 2 | 6.66 (79 tur, 79 pytań)  95% CI [6.04, 7.27] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 9.10 (20 tur, 10 pytań)  95% CI [8.35, 9.75] |
| Ekstrakcja | 8.55 (20 tur, 10 pytań)  95% CI [7.35, 9.55] |
| Humanistyka | 5.85 (20 tur, 10 pytań)  95% CI [5.05, 6.65] |
| Matematyka | 9.26 (19 tur, 10 pytań)  95% CI [8.10, 9.95] |
| Wnioskowanie | 7.75 (20 tur, 10 pytań)  95% CI [6.45, 9.00] |
| Odgrywanie ról | 6.20 (20 tur, 10 pytań)  95% CI [5.10, 7.30] |
| Nauki ścisłe | 6.05 (20 tur, 10 pytań)  95% CI [5.25, 6.85] |
| Piśmiennictwo | 5.50 (20 tur, 10 pytań)  95% CI [4.45, 6.55] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 8.17 (78 tur, 40 pytań)  95% CI [7.48, 8.79] |
| bez referencji | 6.41 (81 tur, 41 pytań)  95% CI [5.83, 6.99] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 2.87
- **task_completion**: 2.40
- **usefulness**: 1.53
- **polish**: 0.48

## Odsetek odpowiedzi w języku polskim

**62.3%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 99 | 62.3% |
| inny język | 35 | 22.0% |
| brak treści językowej (tabele, kod, liczby) | 4 | 2.5% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 21 | 13.2% |

Wykryte inne języki — eng_Latn: 34, fao_Latn: 1.

## Tury bez oceny

- invalid_json: 1
