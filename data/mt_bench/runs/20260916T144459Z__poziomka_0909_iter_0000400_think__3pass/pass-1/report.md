# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_0909_iter_0000400_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260916T144459Z__poziomka_0909_iter_0000400_think__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.66**  (160 tur, 80 pytań; 95% CI [0.46, 0.89])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 0.81 (80 tur, 80 pytań)  95% CI [0.50, 1.18] |
| Tura 2 | 0.51 (80 tur, 80 pytań)  95% CI [0.31, 0.72] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.05 (20 tur, 10 pytań)  95% CI [0.00, 0.15] |
| Ekstrakcja | 0.05 (20 tur, 10 pytań)  95% CI [0.00, 0.15] |
| Humanistyka | 1.15 (20 tur, 10 pytań)  95% CI [0.45, 2.05] |
| Matematyka | 0.50 (20 tur, 10 pytań)  95% CI [0.25, 0.75] |
| Wnioskowanie | 0.65 (20 tur, 10 pytań)  95% CI [0.05, 1.50] |
| Odgrywanie ról | 1.40 (20 tur, 10 pytań)  95% CI [0.85, 1.95] |
| Nauki ścisłe | 0.25 (20 tur, 10 pytań)  95% CI [0.05, 0.45] |
| Piśmiennictwo | 1.25 (20 tur, 10 pytań)  95% CI [0.60, 2.05] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.33 (79 tur, 40 pytań)  95% CI [0.14, 0.58] |
| bez referencji | 0.99 (81 tur, 41 pytań)  95% CI [0.67, 1.34] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.27
- **task_completion**: 0.23
- **usefulness**: 0.07
- **polish**: 0.09

## Odsetek odpowiedzi w języku polskim

**83.8%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 134 | 83.8% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 2 | 1.2% |
| pusta odpowiedź (model nic nie wygenerował) | 19 | 11.9% |
| nierozstrzygnięte (pewność < 0.5) | 5 | 3.1% |

## Tury bez oceny

Brak.
