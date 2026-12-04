# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_4 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260930T213617Z__poziomka_instruct_2026_09_30_4__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.31**  (159 tur, 80 pytań; 95% CI [1.04, 1.59])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.51 (79 tur, 79 pytań)  95% CI [1.13, 1.92] |
| Tura 2 | 1.11 (80 tur, 80 pytań)  95% CI [0.80, 1.46] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.25 (20 tur, 10 pytań)  95% CI [0.05, 0.45] |
| Ekstrakcja | 1.00 (20 tur, 10 pytań)  95% CI [0.65, 1.35] |
| Humanistyka | 1.30 (20 tur, 10 pytań)  95% CI [0.65, 2.00] |
| Matematyka | 1.58 (19 tur, 10 pytań)  95% CI [0.65, 2.75] |
| Wnioskowanie | 1.25 (20 tur, 10 pytań)  95% CI [0.75, 1.85] |
| Odgrywanie ról | 2.00 (20 tur, 10 pytań)  95% CI [1.10, 2.95] |
| Nauki ścisłe | 1.15 (20 tur, 10 pytań)  95% CI [0.55, 1.85] |
| Piśmiennictwo | 1.95 (20 tur, 10 pytań)  95% CI [1.20, 2.75] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.00 (78 tur, 40 pytań)  95% CI [0.68, 1.38] |
| bez referencji | 1.60 (81 tur, 41 pytań)  95% CI [1.23, 2.00] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.45
- **task_completion**: 0.36
- **usefulness**: 0.09
- **polish**: 0.40

## Odsetek odpowiedzi w języku polskim

**93.7%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 149 | 93.7% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 7 | 4.4% |

## Tury bez oceny

- invalid_json: 1
