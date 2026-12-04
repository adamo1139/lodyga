# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_v11_iter_0000400_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260916T135240Z__poziomka_v11_iter_0000400_think__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.57**  (160 tur, 80 pytań; 95% CI [0.34, 0.83])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 0.84 (80 tur, 80 pytań)  95% CI [0.44, 1.32] |
| Tura 2 | 0.30 (80 tur, 80 pytań)  95% CI [0.17, 0.45] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.65 (20 tur, 10 pytań)  95% CI [0.05, 1.65] |
| Ekstrakcja | 0.80 (20 tur, 10 pytań)  95% CI [0.15, 1.85] |
| Humanistyka | 0.70 (20 tur, 10 pytań)  95% CI [0.20, 1.35] |
| Matematyka | 0.25 (20 tur, 10 pytań)  95% CI [0.05, 0.55] |
| Wnioskowanie | 0.25 (20 tur, 10 pytań)  95% CI [0.10, 0.40] |
| Odgrywanie ról | 0.50 (20 tur, 10 pytań)  95% CI [0.10, 1.05] |
| Nauki ścisłe | 0.05 (20 tur, 10 pytań)  95% CI [0.00, 0.15] |
| Piśmiennictwo | 1.35 (20 tur, 10 pytań)  95% CI [0.40, 2.50] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.47 (79 tur, 40 pytań)  95% CI [0.18, 0.85] |
| bez referencji | 0.67 (81 tur, 41 pytań)  95% CI [0.35, 1.05] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.21
- **task_completion**: 0.18
- **usefulness**: 0.06
- **polish**: 0.12

## Odsetek odpowiedzi w języku polskim

**68.8%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 110 | 68.8% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 43 | 26.9% |
| nierozstrzygnięte (pewność < 0.5) | 4 | 2.5% |

## Tury bez oceny

Brak.
