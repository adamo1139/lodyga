# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_v11_iter_0000400_nothink · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260916T135935Z__poziomka_v11_iter_0000400_nothink__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.13**  (159 tur, 80 pytań; 95% CI [0.85, 1.43])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.19 (79 tur, 79 pytań)  95% CI [0.80, 1.61] |
| Tura 2 | 1.07 (80 tur, 80 pytań)  95% CI [0.74, 1.46] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.10 (20 tur, 10 pytań)  95% CI [0.00, 0.30] |
| Ekstrakcja | 0.80 (20 tur, 10 pytań)  95% CI [0.10, 1.75] |
| Humanistyka | 1.75 (20 tur, 10 pytań)  95% CI [1.05, 2.45] |
| Matematyka | 0.53 (19 tur, 10 pytań)  95% CI [0.25, 0.83] |
| Wnioskowanie | 1.00 (20 tur, 10 pytań)  95% CI [0.25, 2.00] |
| Odgrywanie ról | 1.90 (20 tur, 10 pytań)  95% CI [1.10, 2.80] |
| Nauki ścisłe | 0.65 (20 tur, 10 pytań)  95% CI [0.35, 0.95] |
| Piśmiennictwo | 2.30 (20 tur, 10 pytań)  95% CI [1.35, 3.20] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.64 (78 tur, 40 pytań)  95% CI [0.34, 1.03] |
| bez referencji | 1.60 (81 tur, 41 pytań)  95% CI [1.20, 2.02] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.45
- **task_completion**: 0.35
- **usefulness**: 0.12
- **polish**: 0.21

## Odsetek odpowiedzi w języku polskim

**89.3%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 142 | 89.3% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 2 | 1.3% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 14 | 8.8% |

Wykryte inne języki — deu_Latn: 1.

## Tury bez oceny

- invalid_json: 1
