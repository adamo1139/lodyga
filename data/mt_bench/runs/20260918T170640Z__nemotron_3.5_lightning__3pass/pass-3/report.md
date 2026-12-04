# Łodyga — wyniki (Łodyga 0.1)

- Model: nemotron_3.5_lightning · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260918T170640Z__nemotron_3.5_lightning__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**7.38**  (159 tur, 80 pytań; 95% CI [6.88, 7.86])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 7.84 (79 tur, 79 pytań)  95% CI [7.27, 8.37] |
| Tura 2 | 6.92 (80 tur, 80 pytań)  95% CI [6.36, 7.49] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 9.00 (20 tur, 10 pytań)  95% CI [8.30, 9.60] |
| Ekstrakcja | 8.05 (20 tur, 10 pytań)  95% CI [6.70, 9.25] |
| Humanistyka | 6.10 (20 tur, 10 pytań)  95% CI [5.15, 7.00] |
| Matematyka | 9.95 (20 tur, 10 pytań)  95% CI [9.85, 10.00] |
| Wnioskowanie | 7.60 (20 tur, 10 pytań)  95% CI [5.85, 9.05] |
| Odgrywanie ról | 5.95 (19 tur, 10 pytań)  95% CI [4.89, 6.89] |
| Nauki ścisłe | 6.45 (20 tur, 10 pytań)  95% CI [5.65, 7.30] |
| Piśmiennictwo | 5.85 (20 tur, 10 pytań)  95% CI [4.60, 7.10] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 8.43 (79 tur, 40 pytań)  95% CI [7.74, 9.05] |
| bez referencji | 6.34 (80 tur, 41 pytań)  95% CI [5.78, 6.89] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 2.91
- **task_completion**: 2.38
- **usefulness**: 1.53
- **polish**: 0.56

## Odsetek odpowiedzi w języku polskim

**61.6%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 98 | 61.6% |
| inny język | 36 | 22.6% |
| brak treści językowej (tabele, kod, liczby) | 6 | 3.8% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 19 | 11.9% |

Wykryte inne języki — eng_Latn: 34, eus_Latn: 1, fao_Latn: 1.

## Tury bez oceny

- invalid_json: 1
