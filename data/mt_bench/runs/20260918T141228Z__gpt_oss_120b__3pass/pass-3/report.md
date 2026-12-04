# Łodyga — wyniki (Łodyga 0.1)

- Model: gpt_oss_120b · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260918T141228Z__gpt_oss_120b__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**7.75**  (159 tur, 80 pytań; 95% CI [7.29, 8.20])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 8.09 (80 tur, 80 pytań)  95% CI [7.55, 8.59] |
| Tura 2 | 7.41 (79 tur, 79 pytań)  95% CI [6.86, 7.95] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 8.40 (20 tur, 10 pytań)  95% CI [7.60, 9.15] |
| Ekstrakcja | 8.80 (20 tur, 10 pytań)  95% CI [7.45, 10.00] |
| Humanistyka | 6.70 (20 tur, 10 pytań)  95% CI [5.65, 7.70] |
| Matematyka | 10.00 (20 tur, 10 pytań)  95% CI [10.00, 10.00] |
| Wnioskowanie | 7.65 (20 tur, 10 pytań)  95% CI [5.85, 9.10] |
| Odgrywanie ról | 6.95 (19 tur, 10 pytań)  95% CI [6.11, 7.88] |
| Nauki ścisłe | 6.15 (20 tur, 10 pytań)  95% CI [5.25, 7.05] |
| Piśmiennictwo | 7.30 (20 tur, 10 pytań)  95% CI [5.80, 8.60] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 8.33 (79 tur, 40 pytań)  95% CI [7.62, 8.95] |
| bez referencji | 7.17 (80 tur, 41 pytań)  95% CI [6.58, 7.75] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 2.80
- **task_completion**: 2.50
- **usefulness**: 1.55
- **polish**: 0.91

## Odsetek odpowiedzi w języku polskim

**88.7%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 141 | 88.7% |
| inny język | 2 | 1.3% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 13 | 8.2% |

Wykryte inne języki — eng_Latn: 1, eus_Latn: 1.

## Tury bez oceny

- invalid_json: 1
