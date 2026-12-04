# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_5_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260930T223638Z__poziomka_instruct_2026_09_30_5_think__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.26**  (158 tur, 80 pytań; 95% CI [0.97, 1.57])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.55 (80 tur, 80 pytań)  95% CI [1.11, 2.02] |
| Tura 2 | 0.96 (78 tur, 78 pytań)  95% CI [0.67, 1.28] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.30 (20 tur, 10 pytań)  95% CI [0.05, 0.60] |
| Ekstrakcja | 0.60 (20 tur, 10 pytań)  95% CI [0.40, 0.80] |
| Humanistyka | 1.05 (20 tur, 10 pytań)  95% CI [0.40, 1.85] |
| Matematyka | 1.50 (18 tur, 10 pytań)  95% CI [0.59, 2.58] |
| Wnioskowanie | 0.80 (20 tur, 10 pytań)  95% CI [0.50, 1.10] |
| Odgrywanie ról | 2.25 (20 tur, 10 pytań)  95% CI [1.15, 3.50] |
| Nauki ścisłe | 1.10 (20 tur, 10 pytań)  95% CI [0.60, 1.75] |
| Piśmiennictwo | 2.50 (20 tur, 10 pytań)  95% CI [1.75, 3.25] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.73 (77 tur, 40 pytań)  95% CI [0.46, 1.05] |
| bez referencji | 1.77 (81 tur, 41 pytań)  95% CI [1.33, 2.21] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.47
- **task_completion**: 0.37
- **usefulness**: 0.13
- **polish**: 0.28

## Odsetek odpowiedzi w języku polskim

**83.5%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 132 | 83.5% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 5 | 3.2% |
| pusta odpowiedź (model nic nie wygenerował) | 14 | 8.9% |
| nierozstrzygnięte (pewność < 0.5) | 7 | 4.4% |

## Tury bez oceny

- invalid_json: 2
