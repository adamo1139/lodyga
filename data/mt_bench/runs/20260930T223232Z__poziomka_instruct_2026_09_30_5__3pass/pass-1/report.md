# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_5 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260930T223232Z__poziomka_instruct_2026_09_30_5__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.61**  (158 tur, 80 pytań; 95% CI [1.30, 1.93])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 2.01 (79 tur, 79 pytań)  95% CI [1.54, 2.51] |
| Tura 2 | 1.20 (79 tur, 79 pytań)  95% CI [0.86, 1.58] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.55 (20 tur, 10 pytań)  95% CI [0.15, 1.10] |
| Ekstrakcja | 1.10 (20 tur, 10 pytań)  95% CI [0.65, 1.55] |
| Humanistyka | 1.65 (20 tur, 10 pytań)  95% CI [1.00, 2.40] |
| Matematyka | 1.39 (18 tur, 10 pytań)  95% CI [0.56, 2.50] |
| Wnioskowanie | 1.40 (20 tur, 10 pytań)  95% CI [0.70, 2.15] |
| Odgrywanie ról | 2.45 (20 tur, 10 pytań)  95% CI [1.25, 3.70] |
| Nauki ścisłe | 1.85 (20 tur, 10 pytań)  95% CI [1.25, 2.45] |
| Piśmiennictwo | 2.45 (20 tur, 10 pytań)  95% CI [1.55, 3.40] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.09 (77 tur, 40 pytań)  95% CI [0.74, 1.47] |
| bez referencji | 2.10 (81 tur, 41 pytań)  95% CI [1.67, 2.55] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.56
- **task_completion**: 0.44
- **usefulness**: 0.16
- **polish**: 0.45

## Odsetek odpowiedzi w języku polskim

**93.7%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 148 | 93.7% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 2 | 1.3% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 8 | 5.1% |

## Tury bez oceny

- invalid_json: 2
