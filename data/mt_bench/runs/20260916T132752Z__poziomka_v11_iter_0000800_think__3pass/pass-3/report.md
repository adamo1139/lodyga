# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_v11_iter_0000800_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260916T132752Z__poziomka_v11_iter_0000800_think__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.71**  (158 tur, 80 pytań; 95% CI [0.46, 0.97])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 0.82 (79 tur, 79 pytań)  95% CI [0.46, 1.25] |
| Tura 2 | 0.59 (79 tur, 79 pytań)  95% CI [0.37, 0.85] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.45 (20 tur, 10 pytań)  95% CI [0.00, 1.10] |
| Ekstrakcja | 0.45 (20 tur, 10 pytań)  95% CI [0.00, 1.00] |
| Humanistyka | 1.55 (20 tur, 10 pytań)  95% CI [0.65, 2.50] |
| Matematyka | 1.11 (19 tur, 10 pytań)  95% CI [0.25, 2.41] |
| Wnioskowanie | 0.20 (20 tur, 10 pytań)  95% CI [0.00, 0.40] |
| Odgrywanie ról | 0.74 (19 tur, 10 pytań)  95% CI [0.25, 1.28] |
| Nauki ścisłe | 0.20 (20 tur, 10 pytań)  95% CI [0.00, 0.40] |
| Piśmiennictwo | 1.00 (20 tur, 10 pytań)  95% CI [0.25, 1.90] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.51 (78 tur, 40 pytań)  95% CI [0.23, 0.90] |
| bez referencji | 0.90 (80 tur, 41 pytań)  95% CI [0.55, 1.29] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.26
- **task_completion**: 0.25
- **usefulness**: 0.09
- **polish**: 0.11

## Odsetek odpowiedzi w języku polskim

**68.4%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 108 | 68.4% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 0 | 0.0% |
| pusta odpowiedź (model nic nie wygenerował) | 45 | 28.5% |
| nierozstrzygnięte (pewność < 0.5) | 5 | 3.2% |

## Tury bez oceny

- invalid_json: 2
