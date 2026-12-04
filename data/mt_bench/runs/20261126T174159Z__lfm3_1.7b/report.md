# Łodyga — wyniki (Łodyga 0.1)

- Model: lfm3_1.7b · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261126T174159Z__lfm3_1.7b/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**4.99**  (160 tur, 80 pytań; 95% CI [4.43, 5.56])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 5.31 (80 tur, 80 pytań)  95% CI [4.66, 5.97] |
| Tura 2 | 4.66 (80 tur, 80 pytań)  95% CI [4.03, 5.34] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 6.30 (20 tur, 10 pytań)  95% CI [4.55, 8.00] |
| Ekstrakcja | 5.95 (20 tur, 10 pytań)  95% CI [4.40, 7.45] |
| Humanistyka | 4.35 (20 tur, 10 pytań)  95% CI [3.10, 5.60] |
| Matematyka | 8.25 (20 tur, 10 pytań)  95% CI [6.70, 9.50] |
| Wnioskowanie | 3.95 (20 tur, 10 pytań)  95% CI [2.80, 5.10] |
| Odgrywanie ról | 3.40 (20 tur, 10 pytań)  95% CI [2.55, 4.15] |
| Nauki ścisłe | 4.15 (20 tur, 10 pytań)  95% CI [3.40, 4.95] |
| Piśmiennictwo | 3.55 (20 tur, 10 pytań)  95% CI [2.75, 4.50] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 5.76 (79 tur, 40 pytań)  95% CI [4.85, 6.67] |
| bez referencji | 4.23 (81 tur, 41 pytań)  95% CI [3.69, 4.81] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 1.81
- **task_completion**: 1.75
- **usefulness**: 1.01
- **polish**: 0.42

## Odsetek odpowiedzi w języku polskim

**93.1%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 149 | 93.1% |
| inny język | 3 | 1.9% |
| brak treści językowej (tabele, kod, liczby) | 2 | 1.2% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 6 | 3.8% |

Wykryte inne języki — eng_Latn: 1, por_Latn: 2.

## Tury bez oceny

Brak.
