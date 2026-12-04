# Łodyga — wyniki (Łodyga 0.1)

- Model: bielik_11b_v3.1_instruct_protokol · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261126T190416Z__bielik_11b_v3.1_instruct_protokol/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**7.17**  (159 tur, 80 pytań; 95% CI [6.67, 7.66])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 7.91 (80 tur, 80 pytań)  95% CI [7.30, 8.47] |
| Tura 2 | 6.42 (79 tur, 79 pytań)  95% CI [5.77, 7.04] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 5.85 (20 tur, 10 pytań)  95% CI [4.10, 7.60] |
| Ekstrakcja | 8.05 (20 tur, 10 pytań)  95% CI [6.55, 9.25] |
| Humanistyka | 7.85 (20 tur, 10 pytań)  95% CI [6.75, 8.90] |
| Matematyka | 7.84 (19 tur, 10 pytań)  95% CI [6.58, 8.90] |
| Wnioskowanie | 7.05 (20 tur, 10 pytań)  95% CI [5.25, 8.65] |
| Odgrywanie ról | 7.60 (20 tur, 10 pytań)  95% CI [6.30, 8.80] |
| Nauki ścisłe | 6.30 (20 tur, 10 pytań)  95% CI [5.30, 7.30] |
| Piśmiennictwo | 6.85 (20 tur, 10 pytań)  95% CI [6.10, 7.70] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 6.88 (78 tur, 40 pytań)  95% CI [6.08, 7.67] |
| bez referencji | 7.44 (81 tur, 41 pytań)  95% CI [6.88, 8.00] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 2.67
- **task_completion**: 2.19
- **usefulness**: 1.40
- **polish**: 0.92

## Odsetek odpowiedzi w języku polskim

**93.7%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 149 | 93.7% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 7 | 4.4% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 2 | 1.3% |

Wykryte inne języki — eus_Latn: 1.

## Tury bez oceny

- invalid_json: 1
