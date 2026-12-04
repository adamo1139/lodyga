# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_0909_iter_0000400_nothink · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260916T145833Z__poziomka_0909_iter_0000400_nothink__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.65**  (159 tur, 80 pytań; 95% CI [0.47, 0.86])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 0.71 (80 tur, 80 pytań)  95% CI [0.46, 1.00] |
| Tura 2 | 0.59 (79 tur, 79 pytań)  95% CI [0.39, 0.82] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.00 (20 tur, 10 pytań)  95% CI [0.00, 0.00] |
| Ekstrakcja | 0.45 (20 tur, 10 pytań)  95% CI [0.15, 0.85] |
| Humanistyka | 0.80 (20 tur, 10 pytań)  95% CI [0.45, 1.25] |
| Matematyka | 0.50 (20 tur, 10 pytań)  95% CI [0.05, 1.25] |
| Wnioskowanie | 0.70 (20 tur, 10 pytań)  95% CI [0.35, 1.10] |
| Odgrywanie ról | 1.21 (19 tur, 10 pytań)  95% CI [0.53, 1.95] |
| Nauki ścisłe | 0.35 (20 tur, 10 pytań)  95% CI [0.10, 0.60] |
| Piśmiennictwo | 1.25 (20 tur, 10 pytań)  95% CI [0.60, 1.95] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.42 (79 tur, 40 pytań)  95% CI [0.22, 0.67] |
| bez referencji | 0.89 (80 tur, 41 pytań)  95% CI [0.60, 1.19] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.23
- **task_completion**: 0.25
- **usefulness**: 0.06
- **polish**: 0.12

## Odsetek odpowiedzi w języku polskim

**95.6%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 152 | 95.6% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 2 | 1.3% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 5 | 3.1% |

## Tury bez oceny

- invalid_json: 1
