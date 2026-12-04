# Łodyga — wyniki (Łodyga 0.1)

- Model: bielik_1.5b_v3_instruct · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260916T203150Z__bielik_1.5b_v3_instruct__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 157 · Tury bez oceny: 3

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**3.72**  (157 tur, 80 pytań; 95% CI [3.23, 4.22])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 4.36 (78 tur, 78 pytań)  95% CI [3.72, 5.00] |
| Tura 2 | 3.09 (79 tur, 79 pytań)  95% CI [2.58, 3.61] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 2.90 (20 tur, 10 pytań)  95% CI [1.65, 4.20] |
| Ekstrakcja | 4.26 (19 tur, 10 pytań)  95% CI [2.94, 5.47] |
| Humanistyka | 3.50 (20 tur, 10 pytań)  95% CI [2.65, 4.40] |
| Matematyka | 5.32 (19 tur, 10 pytań)  95% CI [3.67, 6.89] |
| Wnioskowanie | 1.90 (20 tur, 10 pytań)  95% CI [0.95, 3.00] |
| Odgrywanie ról | 4.50 (20 tur, 10 pytań)  95% CI [2.85, 6.00] |
| Nauki ścisłe | 3.45 (20 tur, 10 pytań)  95% CI [2.70, 4.30] |
| Piśmiennictwo | 4.05 (19 tur, 10 pytań)  95% CI [3.00, 5.32] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 3.21 (78 tur, 40 pytań)  95% CI [2.47, 3.96] |
| bez referencji | 4.23 (79 tur, 41 pytań)  95% CI [3.62, 4.84] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 1.29
- **task_completion**: 1.19
- **usefulness**: 0.66
- **polish**: 0.58

## Odsetek odpowiedzi w języku polskim

**93.0%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 146 | 93.0% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 6 | 3.8% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 5 | 3.2% |

## Tury bez oceny

- invalid_json: 2
- invalid_score: 1
