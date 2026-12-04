# Łodyga — wyniki (Łodyga 0.1)

- Model: lfm3_1.7b_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261126T174759Z__lfm3_1.7b_think/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**6.24**  (160 tur, 80 pytań; 95% CI [5.61, 6.87])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 6.78 (80 tur, 80 pytań)  95% CI [6.10, 7.42] |
| Tura 2 | 5.71 (80 tur, 80 pytań)  95% CI [5.03, 6.40] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 8.35 (20 tur, 10 pytań)  95% CI [6.60, 9.60] |
| Ekstrakcja | 8.70 (20 tur, 10 pytań)  95% CI [7.60, 9.55] |
| Humanistyka | 4.15 (20 tur, 10 pytań)  95% CI [3.10, 5.25] |
| Matematyka | 9.50 (20 tur, 10 pytań)  95% CI [8.90, 10.00] |
| Wnioskowanie | 6.60 (20 tur, 10 pytań)  95% CI [5.45, 7.85] |
| Odgrywanie ról | 4.00 (20 tur, 10 pytań)  95% CI [2.60, 5.25] |
| Nauki ścisłe | 4.50 (20 tur, 10 pytań)  95% CI [3.55, 5.45] |
| Piśmiennictwo | 4.15 (20 tur, 10 pytań)  95% CI [3.20, 5.10] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 7.58 (79 tur, 40 pytań)  95% CI [6.67, 8.43] |
| bez referencji | 4.94 (81 tur, 41 pytań)  95% CI [4.27, 5.61] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 2.31
- **task_completion**: 2.15
- **usefulness**: 1.29
- **polish**: 0.49

## Odsetek odpowiedzi w języku polskim

**84.4%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 135 | 84.4% |
| inny język | 5 | 3.1% |
| brak treści językowej (tabele, kod, liczby) | 5 | 3.1% |
| pusta odpowiedź (model nic nie wygenerował) | 1 | 0.6% |
| nierozstrzygnięte (pewność < 0.5) | 14 | 8.8% |

Wykryte inne języki — eng_Latn: 5.

## Tury bez oceny

Brak.
