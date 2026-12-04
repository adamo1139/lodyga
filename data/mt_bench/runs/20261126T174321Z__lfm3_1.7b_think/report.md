# Łodyga — wyniki (Łodyga 0.1)

- Model: lfm3_1.7b_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261126T174321Z__lfm3_1.7b_think/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**5.90**  (158 tur, 80 pytań; 95% CI [5.30, 6.51])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 6.35 (80 tur, 80 pytań)  95% CI [5.71, 6.99] |
| Tura 2 | 5.44 (78 tur, 78 pytań)  95% CI [4.76, 6.12] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 8.20 (20 tur, 10 pytań)  95% CI [7.00, 9.05] |
| Ekstrakcja | 7.95 (20 tur, 10 pytań)  95% CI [6.65, 9.10] |
| Humanistyka | 3.95 (20 tur, 10 pytań)  95% CI [3.05, 5.05] |
| Matematyka | 9.00 (18 tur, 10 pytań)  95% CI [7.74, 10.00] |
| Wnioskowanie | 6.20 (20 tur, 10 pytań)  95% CI [4.50, 7.80] |
| Odgrywanie ról | 3.90 (20 tur, 10 pytań)  95% CI [2.90, 4.90] |
| Nauki ścisłe | 4.25 (20 tur, 10 pytań)  95% CI [3.65, 4.85] |
| Piśmiennictwo | 4.05 (20 tur, 10 pytań)  95% CI [2.95, 5.40] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 7.21 (77 tur, 40 pytań)  95% CI [6.37, 8.00] |
| bez referencji | 4.65 (81 tur, 41 pytań)  95% CI [3.99, 5.38] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 2.14
- **task_completion**: 2.11
- **usefulness**: 1.20
- **polish**: 0.45

## Odsetek odpowiedzi w języku polskim

**84.2%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 133 | 84.2% |
| inny język | 6 | 3.8% |
| brak treści językowej (tabele, kod, liczby) | 6 | 3.8% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 13 | 8.2% |

Wykryte inne języki — eng_Latn: 6.

## Tury bez oceny

- invalid_json: 2
