# Łodyga — wyniki (Łodyga 0.1)

- Model: bielik_11b_v3.1_instruct_protokol_bez_promptu · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261126T190820Z__bielik_11b_v3.1_instruct_protokol_bez_promptu/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**6.88**  (158 tur, 79 pytań; 95% CI [6.29, 7.43])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 7.37 (79 tur, 79 pytań)  95% CI [6.67, 8.03] |
| Tura 2 | 6.39 (79 tur, 79 pytań)  95% CI [5.77, 7.00] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 5.15 (20 tur, 10 pytań)  95% CI [3.30, 7.15] |
| Ekstrakcja | 7.75 (20 tur, 10 pytań)  95% CI [6.00, 9.20] |
| Humanistyka | 7.55 (20 tur, 10 pytań)  95% CI [6.40, 8.70] |
| Matematyka | 8.17 (18 tur, 9 pytań)  95% CI [6.39, 9.67] |
| Wnioskowanie | 6.05 (20 tur, 10 pytań)  95% CI [4.60, 7.35] |
| Odgrywanie ról | 7.15 (20 tur, 10 pytań)  95% CI [5.35, 8.70] |
| Nauki ścisłe | 6.75 (20 tur, 10 pytań)  95% CI [5.75, 7.80] |
| Piśmiennictwo | 6.60 (20 tur, 10 pytań)  95% CI [5.50, 7.50] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 6.26 (77 tur, 39 pytań)  95% CI [5.36, 7.13] |
| bez referencji | 7.47 (81 tur, 41 pytań)  95% CI [6.83, 8.06] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 2.48
- **task_completion**: 2.16
- **usefulness**: 1.32
- **polish**: 0.92

## Odsetek odpowiedzi w języku polskim

**92.4%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 146 | 92.4% |
| inny język | 2 | 1.3% |
| brak treści językowej (tabele, kod, liczby) | 4 | 2.5% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 6 | 3.8% |

Wykryte inne języki — eus_Latn: 1, fao_Latn: 1.

## Tury bez oceny

- invalid_json: 2
