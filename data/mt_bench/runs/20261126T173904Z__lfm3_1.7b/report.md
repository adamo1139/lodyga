# Łodyga — wyniki (Łodyga 0.1)

- Model: lfm3_1.7b · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261126T173904Z__lfm3_1.7b/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**4.87**  (159 tur, 80 pytań; 95% CI [4.27, 5.46])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 5.29 (80 tur, 80 pytań)  95% CI [4.62, 5.95] |
| Tura 2 | 4.44 (79 tur, 79 pytań)  95% CI [3.77, 5.10] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 5.65 (20 tur, 10 pytań)  95% CI [3.50, 7.80] |
| Ekstrakcja | 6.65 (20 tur, 10 pytań)  95% CI [5.00, 8.25] |
| Humanistyka | 4.15 (20 tur, 10 pytań)  95% CI [3.10, 5.20] |
| Matematyka | 8.16 (19 tur, 10 pytań)  95% CI [6.61, 9.45] |
| Wnioskowanie | 4.10 (20 tur, 10 pytań)  95% CI [2.70, 5.55] |
| Odgrywanie ról | 3.25 (20 tur, 10 pytań)  95% CI [2.20, 4.30] |
| Nauki ścisłe | 3.90 (20 tur, 10 pytań)  95% CI [3.25, 4.55] |
| Piśmiennictwo | 3.25 (20 tur, 10 pytań)  95% CI [2.65, 3.80] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 5.53 (78 tur, 40 pytań)  95% CI [4.51, 6.55] |
| bez referencji | 4.23 (81 tur, 41 pytań)  95% CI [3.71, 4.81] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 1.77
- **task_completion**: 1.69
- **usefulness**: 0.94
- **polish**: 0.47

## Odsetek odpowiedzi w języku polskim

**92.5%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 147 | 92.5% |
| inny język | 3 | 1.9% |
| brak treści językowej (tabele, kod, liczby) | 2 | 1.3% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 7 | 4.4% |

Wykryte inne języki — eng_Latn: 1, por_Latn: 2.

## Tury bez oceny

- invalid_json: 1
