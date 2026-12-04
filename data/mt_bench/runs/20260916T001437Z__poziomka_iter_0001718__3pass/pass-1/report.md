# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_iter_0001718 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260916T001437Z__poziomka_iter_0001718__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.16**  (158 tur, 79 pytań; 95% CI [0.86, 1.49])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.54 (79 tur, 79 pytań)  95% CI [1.05, 2.09] |
| Tura 2 | 0.77 (79 tur, 79 pytań)  95% CI [0.48, 1.09] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.00 (20 tur, 10 pytań)  95% CI [0.00, 0.00] |
| Ekstrakcja | 0.65 (20 tur, 10 pytań)  95% CI [0.25, 1.15] |
| Humanistyka | 1.35 (20 tur, 10 pytań)  95% CI [0.70, 2.10] |
| Matematyka | 1.50 (18 tur, 9 pytań)  95% CI [0.56, 2.61] |
| Wnioskowanie | 1.35 (20 tur, 10 pytań)  95% CI [0.40, 2.50] |
| Odgrywanie ról | 1.80 (20 tur, 10 pytań)  95% CI [0.80, 2.95] |
| Nauki ścisłe | 0.60 (20 tur, 10 pytań)  95% CI [0.25, 1.05] |
| Piśmiennictwo | 2.05 (20 tur, 10 pytań)  95% CI [1.15, 3.05] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.91 (77 tur, 39 pytań)  95% CI [0.51, 1.38] |
| bez referencji | 1.40 (81 tur, 41 pytań)  95% CI [0.97, 1.85] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.40
- **task_completion**: 0.40
- **usefulness**: 0.17
- **polish**: 0.19

## Odsetek odpowiedzi w języku polskim

**82.3%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 130 | 82.3% |
| inny język | 5 | 3.2% |
| brak treści językowej (tabele, kod, liczby) | 1 | 0.6% |
| pusta odpowiedź (model nic nie wygenerował) | 17 | 10.8% |
| nierozstrzygnięte (pewność < 0.5) | 5 | 3.2% |

Wykryte inne języki — cmn_Hant: 1, deu_Latn: 1, eng_Latn: 1, sun_Latn: 1, swe_Latn: 1.

## Tury bez oceny

- invalid_json: 2
