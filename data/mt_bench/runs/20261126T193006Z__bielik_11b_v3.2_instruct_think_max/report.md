# Łodyga — wyniki (Łodyga 0.1)

- Model: bielik_11b_v3.2_instruct_think_max · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261126T193006Z__bielik_11b_v3.2_instruct_think_max/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**6.96**  (159 tur, 80 pytań; 95% CI [6.36, 7.53])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 7.86 (79 tur, 79 pytań)  95% CI [7.20, 8.44] |
| Tura 2 | 6.06 (80 tur, 80 pytań)  95% CI [5.28, 6.83] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 6.25 (20 tur, 10 pytań)  95% CI [4.95, 7.55] |
| Ekstrakcja | 8.20 (20 tur, 10 pytań)  95% CI [6.60, 9.50] |
| Humanistyka | 7.60 (20 tur, 10 pytań)  95% CI [6.55, 8.60] |
| Matematyka | 8.37 (19 tur, 10 pytań)  95% CI [6.00, 10.00] |
| Wnioskowanie | 6.85 (20 tur, 10 pytań)  95% CI [5.20, 8.45] |
| Odgrywanie ról | 6.40 (20 tur, 10 pytań)  95% CI [4.40, 8.05] |
| Nauki ścisłe | 6.30 (20 tur, 10 pytań)  95% CI [4.90, 7.55] |
| Piśmiennictwo | 5.75 (20 tur, 10 pytań)  95% CI [4.55, 7.00] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 6.85 (78 tur, 40 pytań)  95% CI [5.90, 7.77] |
| bez referencji | 7.06 (81 tur, 41 pytań)  95% CI [6.39, 7.69] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 2.55
- **task_completion**: 2.22
- **usefulness**: 1.33
- **polish**: 0.86

## Odsetek odpowiedzi w języku polskim

**81.8%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 130 | 81.8% |
| inny język | 3 | 1.9% |
| brak treści językowej (tabele, kod, liczby) | 4 | 2.5% |
| pusta odpowiedź (model nic nie wygenerował) | 17 | 10.7% |
| nierozstrzygnięte (pewność < 0.5) | 5 | 3.1% |

Wykryte inne języki — deu_Latn: 1, eus_Latn: 1, fao_Latn: 1.

## Tury bez oceny

- invalid_json: 1
