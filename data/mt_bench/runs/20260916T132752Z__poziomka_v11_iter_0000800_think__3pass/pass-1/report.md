# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_v11_iter_0000800_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260916T132752Z__poziomka_v11_iter_0000800_think__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.62**  (159 tur, 80 pytań; 95% CI [0.46, 0.79])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 0.68 (80 tur, 80 pytań)  95% CI [0.42, 0.96] |
| Tura 2 | 0.56 (79 tur, 79 pytań)  95% CI [0.37, 0.77] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.10 (20 tur, 10 pytań)  95% CI [0.00, 0.25] |
| Ekstrakcja | 0.35 (20 tur, 10 pytań)  95% CI [0.00, 0.75] |
| Humanistyka | 1.35 (20 tur, 10 pytań)  95% CI [0.90, 1.80] |
| Matematyka | 0.53 (19 tur, 10 pytań)  95% CI [0.17, 1.05] |
| Wnioskowanie | 0.50 (20 tur, 10 pytań)  95% CI [0.20, 0.80] |
| Odgrywanie ról | 0.35 (20 tur, 10 pytań)  95% CI [0.05, 0.70] |
| Nauki ścisłe | 0.55 (20 tur, 10 pytań)  95% CI [0.20, 1.00] |
| Piśmiennictwo | 1.20 (20 tur, 10 pytań)  95% CI [0.60, 1.85] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.40 (78 tur, 40 pytań)  95% CI [0.23, 0.58] |
| bez referencji | 0.83 (81 tur, 41 pytań)  95% CI [0.56, 1.10] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.23
- **task_completion**: 0.18
- **usefulness**: 0.05
- **polish**: 0.15

## Odsetek odpowiedzi w języku polskim

**71.1%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 113 | 71.1% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 0 | 0.0% |
| pusta odpowiedź (model nic nie wygenerował) | 42 | 26.4% |
| nierozstrzygnięte (pewność < 0.5) | 4 | 2.5% |

## Tury bez oceny

- invalid_json: 1
