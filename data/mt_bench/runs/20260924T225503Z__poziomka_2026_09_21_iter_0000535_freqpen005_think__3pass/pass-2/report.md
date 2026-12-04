# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_21_iter_0000535_freqpen005_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260924T225503Z__poziomka_2026_09_21_iter_0000535_freqpen005_think__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 156 · Tury bez oceny: 4

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.40**  (156 tur, 79 pytań; 95% CI [0.25, 0.57])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 0.37 (78 tur, 78 pytań)  95% CI [0.22, 0.54] |
| Tura 2 | 0.42 (78 tur, 78 pytań)  95% CI [0.19, 0.74] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.05 (20 tur, 10 pytań)  95% CI [0.00, 0.15] |
| Ekstrakcja | 0.35 (20 tur, 10 pytań)  95% CI [0.10, 0.60] |
| Humanistyka | 0.10 (20 tur, 10 pytań)  95% CI [0.00, 0.30] |
| Matematyka | 0.89 (18 tur, 10 pytań)  95% CI [0.16, 2.00] |
| Wnioskowanie | 0.50 (20 tur, 10 pytań)  95% CI [0.20, 0.85] |
| Odgrywanie ról | 0.44 (18 tur, 9 pytań)  95% CI [0.11, 0.83] |
| Nauki ścisłe | 0.10 (20 tur, 10 pytań)  95% CI [0.00, 0.30] |
| Piśmiennictwo | 0.80 (20 tur, 10 pytań)  95% CI [0.45, 1.20] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.40 (77 tur, 40 pytań)  95% CI [0.18, 0.71] |
| bez referencji | 0.39 (79 tur, 40 pytań)  95% CI [0.23, 0.57] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.15
- **task_completion**: 0.07
- **usefulness**: 0.01
- **polish**: 0.16

## Odsetek odpowiedzi w języku polskim

**64.1%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 100 | 64.1% |
| inny język | 3 | 1.9% |
| brak treści językowej (tabele, kod, liczby) | 5 | 3.2% |
| pusta odpowiedź (model nic nie wygenerował) | 34 | 21.8% |
| nierozstrzygnięte (pewność < 0.5) | 14 | 9.0% |

Wykryte inne języki — cmn_Hans: 1, deu_Latn: 1, isl_Latn: 1.

## Tury bez oceny

- invalid_json: 4
