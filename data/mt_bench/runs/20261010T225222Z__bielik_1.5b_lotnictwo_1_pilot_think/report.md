# Łodyga — wyniki (Łodyga 0.1)

- Model: bielik_1.5b_lotnictwo_1_pilot_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261010T225222Z__bielik_1.5b_lotnictwo_1_pilot_think/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**2.87**  (159 tur, 80 pytań; 95% CI [2.37, 3.41])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 3.52 (80 tur, 80 pytań)  95% CI [2.89, 4.19] |
| Tura 2 | 2.22 (79 tur, 79 pytań)  95% CI [1.67, 2.81] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 1.15 (20 tur, 10 pytań)  95% CI [0.20, 2.40] |
| Ekstrakcja | 3.40 (20 tur, 10 pytań)  95% CI [2.20, 4.65] |
| Humanistyka | 3.40 (20 tur, 10 pytań)  95% CI [2.20, 4.55] |
| Matematyka | 4.47 (19 tur, 10 pytań)  95% CI [2.16, 7.00] |
| Wnioskowanie | 2.35 (20 tur, 10 pytań)  95% CI [1.35, 3.40] |
| Odgrywanie ról | 3.10 (20 tur, 10 pytań)  95% CI [1.90, 4.35] |
| Nauki ścisłe | 2.35 (20 tur, 10 pytań)  95% CI [1.60, 3.05] |
| Piśmiennictwo | 2.85 (20 tur, 10 pytań)  95% CI [1.65, 4.20] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 2.45 (78 tur, 40 pytań)  95% CI [1.64, 3.38] |
| bez referencji | 3.28 (81 tur, 41 pytań)  95% CI [2.72, 3.89] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.98
- **task_completion**: 0.94
- **usefulness**: 0.52
- **polish**: 0.44

## Odsetek odpowiedzi w języku polskim

**81.8%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 130 | 81.8% |
| inny język | 2 | 1.3% |
| brak treści językowej (tabele, kod, liczby) | 5 | 3.1% |
| pusta odpowiedź (model nic nie wygenerował) | 14 | 8.8% |
| nierozstrzygnięte (pewność < 0.5) | 8 | 5.0% |

Wykryte inne języki — cmn_Hant: 1, slv_Latn: 1.

## Tury bez oceny

- invalid_json: 1
