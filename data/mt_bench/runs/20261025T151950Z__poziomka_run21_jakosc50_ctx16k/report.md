# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_run21_jakosc50_ctx16k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261025T151950Z__poziomka_run21_jakosc50_ctx16k/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 156 · Tury bez oceny: 4

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**2.17**  (156 tur, 79 pytań; 95% CI [1.83, 2.53])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 2.39 (77 tur, 77 pytań)  95% CI [1.92, 2.87] |
| Tura 2 | 1.95 (79 tur, 79 pytań)  95% CI [1.56, 2.35] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.74 (19 tur, 10 pytań)  95% CI [0.28, 1.25] |
| Ekstrakcja | 1.05 (20 tur, 10 pytań)  95% CI [0.70, 1.40] |
| Humanistyka | 2.80 (20 tur, 10 pytań)  95% CI [2.00, 3.70] |
| Matematyka | 1.94 (17 tur, 9 pytań)  95% CI [1.18, 3.00] |
| Wnioskowanie | 1.55 (20 tur, 10 pytań)  95% CI [0.95, 2.10] |
| Odgrywanie ról | 3.75 (20 tur, 10 pytań)  95% CI [2.65, 4.85] |
| Nauki ścisłe | 2.25 (20 tur, 10 pytań)  95% CI [1.50, 3.15] |
| Piśmiennictwo | 3.15 (20 tur, 10 pytań)  95% CI [2.40, 4.10] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.32 (75 tur, 39 pytań)  95% CI [1.00, 1.67] |
| bez referencji | 2.95 (81 tur, 41 pytań)  95% CI [2.46, 3.45] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.69
- **task_completion**: 0.63
- **usefulness**: 0.28
- **polish**: 0.57

## Odsetek odpowiedzi w języku polskim

**96.2%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 150 | 96.2% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 2 | 1.3% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 3 | 1.9% |

Wykryte inne języki — deu_Latn: 1.

## Tury bez oceny

- invalid_json: 4
