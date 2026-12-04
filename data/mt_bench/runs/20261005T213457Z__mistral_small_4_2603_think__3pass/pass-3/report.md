# Łodyga — wyniki (Łodyga 0.1)

- Model: mistral_small_4_2603_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261005T213457Z__mistral_small_4_2603_think__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**7.86**  (159 tur, 80 pytań; 95% CI [7.43, 8.26])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 8.47 (79 tur, 79 pytań)  95% CI [7.99, 8.90] |
| Tura 2 | 7.25 (80 tur, 80 pytań)  95% CI [6.66, 7.81] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 7.65 (20 tur, 10 pytań)  95% CI [5.95, 8.95] |
| Ekstrakcja | 9.25 (20 tur, 10 pytań)  95% CI [8.40, 9.90] |
| Humanistyka | 7.45 (20 tur, 10 pytań)  95% CI [6.65, 8.20] |
| Matematyka | 9.55 (20 tur, 10 pytań)  95% CI [8.65, 10.00] |
| Wnioskowanie | 8.15 (20 tur, 10 pytań)  95% CI [7.10, 9.10] |
| Odgrywanie ról | 7.25 (20 tur, 10 pytań)  95% CI [6.40, 8.00] |
| Nauki ścisłe | 6.79 (19 tur, 10 pytań)  95% CI [5.78, 7.68] |
| Piśmiennictwo | 6.70 (20 tur, 10 pytań)  95% CI [5.70, 7.75] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 8.33 (79 tur, 40 pytań)  95% CI [7.67, 8.91] |
| bez referencji | 7.39 (80 tur, 41 pytań)  95% CI [6.87, 7.88] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 2.86
- **task_completion**: 2.49
- **usefulness**: 1.55
- **polish**: 0.96

## Odsetek odpowiedzi w języku polskim

**92.5%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 147 | 92.5% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 5 | 3.1% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 6 | 3.8% |

Wykryte inne języki — eus_Latn: 1.

## Tury bez oceny

- total_mismatch: 1
