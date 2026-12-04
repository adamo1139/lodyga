# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_0909_iter_0000400_nothink · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260916T145833Z__poziomka_0909_iter_0000400_nothink__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 157 · Tury bez oceny: 3

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.62**  (157 tur, 80 pytań; 95% CI [0.43, 0.83])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 0.76 (78 tur, 78 pytań)  95% CI [0.46, 1.10] |
| Tura 2 | 0.48 (79 tur, 79 pytań)  95% CI [0.30, 0.67] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.10 (20 tur, 10 pytań)  95% CI [0.00, 0.30] |
| Ekstrakcja | 0.10 (20 tur, 10 pytań)  95% CI [0.00, 0.30] |
| Humanistyka | 0.90 (20 tur, 10 pytań)  95% CI [0.45, 1.40] |
| Matematyka | 1.18 (17 tur, 10 pytań)  95% CI [0.20, 2.41] |
| Wnioskowanie | 0.50 (20 tur, 10 pytań)  95% CI [0.15, 0.90] |
| Odgrywanie ról | 0.60 (20 tur, 10 pytań)  95% CI [0.20, 1.05] |
| Nauki ścisłe | 0.40 (20 tur, 10 pytań)  95% CI [0.10, 0.75] |
| Piśmiennictwo | 1.25 (20 tur, 10 pytań)  95% CI [0.70, 1.80] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.43 (76 tur, 40 pytań)  95% CI [0.17, 0.78] |
| bez referencji | 0.79 (81 tur, 41 pytań)  95% CI [0.56, 1.05] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.24
- **task_completion**: 0.25
- **usefulness**: 0.06
- **polish**: 0.07

## Odsetek odpowiedzi w języku polskim

**92.4%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 145 | 92.4% |
| inny język | 2 | 1.3% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 7 | 4.5% |

Wykryte inne języki — bug_Latn: 1, kin_Latn: 1.

## Tury bez oceny

- invalid_json: 3
