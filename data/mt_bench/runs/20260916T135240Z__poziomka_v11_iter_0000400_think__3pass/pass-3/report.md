# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_v11_iter_0000400_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260916T135240Z__poziomka_v11_iter_0000400_think__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.49**  (158 tur, 80 pytań; 95% CI [0.32, 0.67])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 0.57 (79 tur, 79 pytań)  95% CI [0.32, 0.85] |
| Tura 2 | 0.41 (79 tur, 79 pytań)  95% CI [0.20, 0.65] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.05 (20 tur, 10 pytań)  95% CI [0.00, 0.15] |
| Ekstrakcja | 0.25 (20 tur, 10 pytań)  95% CI [0.00, 0.50] |
| Humanistyka | 1.25 (20 tur, 10 pytań)  95% CI [0.60, 1.90] |
| Matematyka | 0.67 (18 tur, 10 pytań)  95% CI [0.22, 1.22] |
| Wnioskowanie | 0.35 (20 tur, 10 pytań)  95% CI [0.00, 0.75] |
| Odgrywanie ról | 0.20 (20 tur, 10 pytań)  95% CI [0.00, 0.40] |
| Nauki ścisłe | 0.10 (20 tur, 10 pytań)  95% CI [0.00, 0.25] |
| Piśmiennictwo | 1.05 (20 tur, 10 pytań)  95% CI [0.40, 1.80] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.30 (77 tur, 40 pytań)  95% CI [0.14, 0.49] |
| bez referencji | 0.67 (81 tur, 41 pytań)  95% CI [0.40, 0.98] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.20
- **task_completion**: 0.18
- **usefulness**: 0.04
- **polish**: 0.06

## Odsetek odpowiedzi w języku polskim

**62.7%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 99 | 62.7% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 0 | 0.0% |
| pusta odpowiedź (model nic nie wygenerował) | 55 | 34.8% |
| nierozstrzygnięte (pewność < 0.5) | 3 | 1.9% |

Wykryte inne języki — cmn_Hant: 1.

## Tury bez oceny

- invalid_json: 2
