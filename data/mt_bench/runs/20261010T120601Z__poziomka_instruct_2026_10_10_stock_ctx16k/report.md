# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_10_10_stock_ctx16k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261010T120601Z__poziomka_instruct_2026_10_10_stock_ctx16k/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**2.15**  (160 tur, 80 pytań; 95% CI [1.72, 2.61])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 2.56 (80 tur, 80 pytań)  95% CI [1.99, 3.16] |
| Tura 2 | 1.74 (80 tur, 80 pytań)  95% CI [1.32, 2.19] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.55 (20 tur, 10 pytań)  95% CI [0.00, 1.15] |
| Ekstrakcja | 1.45 (20 tur, 10 pytań)  95% CI [0.75, 2.30] |
| Humanistyka | 3.10 (20 tur, 10 pytań)  95% CI [1.90, 4.35] |
| Matematyka | 1.80 (20 tur, 10 pytań)  95% CI [0.65, 3.10] |
| Wnioskowanie | 1.95 (20 tur, 10 pytań)  95% CI [0.85, 3.45] |
| Odgrywanie ról | 3.15 (20 tur, 10 pytań)  95% CI [1.90, 4.40] |
| Nauki ścisłe | 2.15 (20 tur, 10 pytań)  95% CI [1.10, 3.45] |
| Piśmiennictwo | 3.05 (20 tur, 10 pytań)  95% CI [1.95, 4.20] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.33 (79 tur, 40 pytań)  95% CI [0.84, 1.91] |
| bez referencji | 2.95 (81 tur, 41 pytań)  95% CI [2.37, 3.56] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.73
- **task_completion**: 0.64
- **usefulness**: 0.28
- **polish**: 0.50

## Odsetek odpowiedzi w języku polskim

**93.8%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 150 | 93.8% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 4 | 2.5% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 5 | 3.1% |

Wykryte inne języki — deu_Latn: 1.

## Tury bez oceny

Brak.
