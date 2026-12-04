# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_iter_0001718 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260915T223354Z__poziomka_iter_0001718/judgments.jsonl`
- Bootstrap: 500 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 157 · Tury bez oceny: 3

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.12**  (157 tur, 80 pytań; 95% CI [0.84, 1.45])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.23 (79 tur, 79 pytań)  95% CI [0.77, 1.71] |
| Tura 2 | 1.01 (78 tur, 78 pytań)  95% CI [0.69, 1.37] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.05 (20 tur, 10 pytań)  95% CI [0.00, 0.15] |
| Ekstrakcja | 0.80 (20 tur, 10 pytań)  95% CI [0.40, 1.25] |
| Humanistyka | 0.95 (20 tur, 10 pytań)  95% CI [0.50, 1.45] |
| Matematyka | 1.94 (17 tur, 10 pytań)  95% CI [0.73, 3.35] |
| Wnioskowanie | 0.95 (20 tur, 10 pytań)  95% CI [0.25, 2.20] |
| Odgrywanie ról | 1.50 (20 tur, 10 pytań)  95% CI [0.85, 2.35] |
| Nauki ścisłe | 0.55 (20 tur, 10 pytań)  95% CI [0.15, 1.05] |
| Piśmiennictwo | 2.35 (20 tur, 10 pytań)  95% CI [1.50, 3.30] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.87 (76 tur, 40 pytań)  95% CI [0.46, 1.36] |
| bez referencji | 1.36 (81 tur, 41 pytań)  95% CI [0.98, 1.74] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.41
- **task_completion**: 0.33
- **usefulness**: 0.15
- **polish**: 0.24

## Odsetek odpowiedzi w języku polskim

**88.5%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 139 | 88.5% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 1 | 0.6% |
| pusta odpowiedź (model nic nie wygenerował) | 9 | 5.7% |
| nierozstrzygnięte (pewność < 0.5) | 8 | 5.1% |

## Tury bez oceny

- invalid_json: 3
