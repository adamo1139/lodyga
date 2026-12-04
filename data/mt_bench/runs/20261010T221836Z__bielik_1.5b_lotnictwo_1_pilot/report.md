# Łodyga — wyniki (Łodyga 0.1)

- Model: bielik_1.5b_lotnictwo_1_pilot · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261010T221836Z__bielik_1.5b_lotnictwo_1_pilot/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**3.81**  (160 tur, 80 pytań; 95% CI [3.35, 4.28])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 4.50 (80 tur, 80 pytań)  95% CI [3.83, 5.19] |
| Tura 2 | 3.11 (80 tur, 80 pytań)  95% CI [2.65, 3.59] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 2.65 (20 tur, 10 pytań)  95% CI [1.35, 4.00] |
| Ekstrakcja | 3.35 (20 tur, 10 pytań)  95% CI [2.20, 4.60] |
| Humanistyka | 4.60 (20 tur, 10 pytań)  95% CI [3.45, 5.90] |
| Matematyka | 4.25 (20 tur, 10 pytań)  95% CI [2.75, 5.95] |
| Wnioskowanie | 2.55 (20 tur, 10 pytań)  95% CI [1.45, 3.85] |
| Odgrywanie ról | 4.80 (20 tur, 10 pytań)  95% CI [3.55, 5.80] |
| Nauki ścisłe | 3.70 (20 tur, 10 pytań)  95% CI [2.75, 4.70] |
| Piśmiennictwo | 4.55 (20 tur, 10 pytań)  95% CI [3.90, 5.15] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 2.99 (79 tur, 40 pytań)  95% CI [2.32, 3.68] |
| bez referencji | 4.60 (81 tur, 41 pytań)  95% CI [4.11, 5.10] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 1.32
- **task_completion**: 1.11
- **usefulness**: 0.59
- **polish**: 0.78

## Odsetek odpowiedzi w języku polskim

**89.4%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 143 | 89.4% |
| inny język | 2 | 1.2% |
| brak treści językowej (tabele, kod, liczby) | 4 | 2.5% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 11 | 6.9% |

Wykryte inne języki — cmn_Hant: 1, eng_Latn: 1.

## Tury bez oceny

Brak.
