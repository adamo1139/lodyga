# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_7_t08_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261001T001809Z__poziomka_instruct_2026_09_30_7_t08_think__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.11**  (160 tur, 80 pytań; 95% CI [0.84, 1.40])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.34 (80 tur, 80 pytań)  95% CI [0.94, 1.76] |
| Tura 2 | 0.89 (80 tur, 80 pytań)  95% CI [0.61, 1.20] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.10 (20 tur, 10 pytań)  95% CI [0.00, 0.30] |
| Ekstrakcja | 0.50 (20 tur, 10 pytań)  95% CI [0.15, 0.95] |
| Humanistyka | 1.35 (20 tur, 10 pytań)  95% CI [0.65, 2.05] |
| Matematyka | 0.50 (20 tur, 10 pytań)  95% CI [0.25, 0.75] |
| Wnioskowanie | 0.85 (20 tur, 10 pytań)  95% CI [0.35, 1.45] |
| Odgrywanie ról | 2.10 (20 tur, 10 pytań)  95% CI [1.35, 2.90] |
| Nauki ścisłe | 0.75 (20 tur, 10 pytań)  95% CI [0.25, 1.30] |
| Piśmiennictwo | 2.75 (20 tur, 10 pytań)  95% CI [1.90, 3.55] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.48 (79 tur, 40 pytań)  95% CI [0.28, 0.71] |
| bez referencji | 1.73 (81 tur, 41 pytań)  95% CI [1.30, 2.17] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.41
- **task_completion**: 0.36
- **usefulness**: 0.14
- **polish**: 0.21

## Odsetek odpowiedzi w języku polskim

**88.8%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 142 | 88.8% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 5 | 3.1% |
| pusta odpowiedź (model nic nie wygenerował) | 7 | 4.4% |
| nierozstrzygnięte (pewność < 0.5) | 5 | 3.1% |

Wykryte inne języki — scn_Latn: 1.

## Tury bez oceny

Brak.
