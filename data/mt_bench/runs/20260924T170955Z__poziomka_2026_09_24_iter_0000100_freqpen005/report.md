# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_24_iter_0000100_freqpen005 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260924T170955Z__poziomka_2026_09_24_iter_0000100_freqpen005/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.27**  (158 tur, 80 pytań; 95% CI [0.99, 1.57])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.51 (78 tur, 78 pytań)  95% CI [1.12, 1.95] |
| Tura 2 | 1.02 (80 tur, 80 pytań)  95% CI [0.72, 1.35] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.20 (20 tur, 10 pytań)  95% CI [0.00, 0.45] |
| Ekstrakcja | 0.90 (20 tur, 10 pytań)  95% CI [0.40, 1.45] |
| Humanistyka | 1.45 (20 tur, 10 pytań)  95% CI [0.65, 2.25] |
| Matematyka | 0.94 (18 tur, 10 pytań)  95% CI [0.56, 1.28] |
| Wnioskowanie | 1.90 (20 tur, 10 pytań)  95% CI [1.05, 2.90] |
| Odgrywanie ról | 1.55 (20 tur, 10 pytań)  95% CI [0.75, 2.50] |
| Nauki ścisłe | 1.10 (20 tur, 10 pytań)  95% CI [0.55, 1.75] |
| Piśmiennictwo | 2.05 (20 tur, 10 pytań)  95% CI [1.25, 3.00] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.96 (77 tur, 40 pytań)  95% CI [0.64, 1.34] |
| bez referencji | 1.56 (81 tur, 41 pytań)  95% CI [1.15, 1.99] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.46
- **task_completion**: 0.38
- **usefulness**: 0.11
- **polish**: 0.31

## Odsetek odpowiedzi w języku polskim

**94.9%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 150 | 94.9% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 4 | 2.5% |

Wykryte inne języki — hne_Deva: 1.

## Tury bez oceny

- invalid_json: 2
