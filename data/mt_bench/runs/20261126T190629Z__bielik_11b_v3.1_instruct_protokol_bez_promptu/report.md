# Łodyga — wyniki (Łodyga 0.1)

- Model: bielik_11b_v3.1_instruct_protokol_bez_promptu · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261126T190629Z__bielik_11b_v3.1_instruct_protokol_bez_promptu/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**7.26**  (158 tur, 80 pytań; 95% CI [6.81, 7.70])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 7.96 (78 tur, 78 pytań)  95% CI [7.42, 8.49] |
| Tura 2 | 6.58 (80 tur, 80 pytań)  95% CI [5.99, 7.15] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 6.15 (20 tur, 10 pytań)  95% CI [4.75, 7.55] |
| Ekstrakcja | 8.75 (20 tur, 10 pytań)  95% CI [7.55, 9.70] |
| Humanistyka | 7.25 (20 tur, 10 pytań)  95% CI [6.25, 8.25] |
| Matematyka | 7.42 (19 tur, 10 pytań)  95% CI [5.56, 9.00] |
| Wnioskowanie | 8.26 (19 tur, 10 pytań)  95% CI [7.25, 9.16] |
| Odgrywanie ról | 7.05 (20 tur, 10 pytań)  95% CI [6.15, 8.00] |
| Nauki ścisłe | 6.95 (20 tur, 10 pytań)  95% CI [6.15, 7.75] |
| Piśmiennictwo | 6.30 (20 tur, 10 pytań)  95% CI [5.40, 7.30] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 7.23 (77 tur, 40 pytań)  95% CI [6.50, 7.94] |
| bez referencji | 7.28 (81 tur, 41 pytań)  95% CI [6.77, 7.79] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 2.66
- **task_completion**: 2.26
- **usefulness**: 1.41
- **polish**: 0.93

## Odsetek odpowiedzi w języku polskim

**93.0%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 147 | 93.0% |
| inny język | 2 | 1.3% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 6 | 3.8% |

Wykryte inne języki — eus_Latn: 1, fao_Latn: 1.

## Tury bez oceny

- invalid_json: 2
