# Łodyga — wyniki (Łodyga 0.1)

- Model: bielik_11b_v3.2_instruct_think_max · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261126T201126Z__bielik_11b_v3.2_instruct_think_max/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**7.30**  (160 tur, 80 pytań; 95% CI [6.70, 7.86])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 7.84 (80 tur, 80 pytań)  95% CI [7.15, 8.47] |
| Tura 2 | 6.76 (80 tur, 80 pytań)  95% CI [6.04, 7.46] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 7.30 (20 tur, 10 pytań)  95% CI [6.10, 8.50] |
| Ekstrakcja | 8.45 (20 tur, 10 pytań)  95% CI [6.90, 10.00] |
| Humanistyka | 6.95 (20 tur, 10 pytań)  95% CI [5.20, 8.45] |
| Matematyka | 8.95 (20 tur, 10 pytań)  95% CI [7.05, 10.00] |
| Wnioskowanie | 6.90 (20 tur, 10 pytań)  95% CI [5.40, 8.45] |
| Odgrywanie ról | 7.00 (20 tur, 10 pytań)  95% CI [5.20, 8.45] |
| Nauki ścisłe | 6.70 (20 tur, 10 pytań)  95% CI [5.80, 7.55] |
| Piśmiennictwo | 6.15 (20 tur, 10 pytań)  95% CI [4.35, 7.90] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 7.49 (79 tur, 40 pytań)  95% CI [6.63, 8.32] |
| bez referencji | 7.11 (81 tur, 41 pytań)  95% CI [6.30, 7.87] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 2.67
- **task_completion**: 2.31
- **usefulness**: 1.42
- **polish**: 0.90

## Odsetek odpowiedzi w języku polskim

**85.0%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 136 | 85.0% |
| inny język | 3 | 1.9% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 11 | 6.9% |
| nierozstrzygnięte (pewność < 0.5) | 7 | 4.4% |

Wykryte inne języki — deu_Latn: 1, eus_Latn: 1, fao_Latn: 1.

## Tury bez oceny

Brak.
