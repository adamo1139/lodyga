# Łodyga — wyniki (Łodyga 0.1)

- Model: bielik_11b_v3.1_instruct_protokol_bez_promptu · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261126T191014Z__bielik_11b_v3.1_instruct_protokol_bez_promptu/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**7.11**  (159 tur, 80 pytań; 95% CI [6.63, 7.58])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 7.81 (79 tur, 79 pytań)  95% CI [7.20, 8.38] |
| Tura 2 | 6.42 (80 tur, 80 pytań)  95% CI [5.86, 6.99] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 5.45 (20 tur, 10 pytań)  95% CI [3.85, 7.15] |
| Ekstrakcja | 7.60 (20 tur, 10 pytań)  95% CI [5.95, 9.10] |
| Humanistyka | 7.70 (20 tur, 10 pytań)  95% CI [6.60, 8.70] |
| Matematyka | 8.79 (19 tur, 10 pytań)  95% CI [7.89, 9.61] |
| Wnioskowanie | 6.45 (20 tur, 10 pytań)  95% CI [4.95, 7.85] |
| Odgrywanie ról | 7.15 (20 tur, 10 pytań)  95% CI [6.05, 8.05] |
| Nauki ścisłe | 6.85 (20 tur, 10 pytań)  95% CI [6.05, 7.70] |
| Piśmiennictwo | 7.00 (20 tur, 10 pytań)  95% CI [6.40, 7.70] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 6.71 (78 tur, 40 pytań)  95% CI [5.90, 7.48] |
| bez referencji | 7.51 (81 tur, 41 pytań)  95% CI [7.04, 7.98] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 2.58
- **task_completion**: 2.25
- **usefulness**: 1.38
- **polish**: 0.90

## Odsetek odpowiedzi w języku polskim

**92.5%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 147 | 92.5% |
| inny język | 2 | 1.3% |
| brak treści językowej (tabele, kod, liczby) | 5 | 3.1% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 5 | 3.1% |

Wykryte inne języki — eus_Latn: 1, fao_Latn: 1.

## Tury bez oceny

- invalid_json: 1
