# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_10_10_fusion_ctx16k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261010T121425Z__poziomka_instruct_2026_10_10_fusion_ctx16k/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 157 · Tury bez oceny: 3

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**2.11**  (157 tur, 79 pytań; 95% CI [1.69, 2.54])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 2.42 (78 tur, 78 pytań)  95% CI [1.86, 3.00] |
| Tura 2 | 1.80 (79 tur, 79 pytań)  95% CI [1.38, 2.23] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.45 (20 tur, 10 pytań)  95% CI [0.15, 0.80] |
| Ekstrakcja | 1.10 (20 tur, 10 pytań)  95% CI [0.30, 2.05] |
| Humanistyka | 2.45 (20 tur, 10 pytań)  95% CI [1.55, 3.50] |
| Matematyka | 1.05 (20 tur, 10 pytań)  95% CI [0.15, 2.10] |
| Wnioskowanie | 2.25 (20 tur, 10 pytań)  95% CI [1.05, 3.60] |
| Odgrywanie ról | 4.00 (18 tur, 9 pytań)  95% CI [2.83, 5.00] |
| Nauki ścisłe | 2.21 (19 tur, 10 pytań)  95% CI [1.21, 3.21] |
| Piśmiennictwo | 3.55 (20 tur, 10 pytań)  95% CI [2.55, 4.50] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.17 (78 tur, 40 pytań)  95% CI [0.71, 1.70] |
| bez referencji | 3.04 (79 tur, 40 pytań)  95% CI [2.48, 3.59] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.70
- **task_completion**: 0.59
- **usefulness**: 0.31
- **polish**: 0.50

## Odsetek odpowiedzi w języku polskim

**94.3%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 148 | 94.3% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 5 | 3.2% |

Wykryte inne języki — deu_Latn: 1.

## Tury bez oceny

- invalid_json: 3
