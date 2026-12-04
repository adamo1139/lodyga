# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_3_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260930T203803Z__poziomka_instruct_2026_09_30_3_think__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.09**  (159 tur, 80 pytań; 95% CI [0.83, 1.37])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.38 (79 tur, 79 pytań)  95% CI [1.00, 1.78] |
| Tura 2 | 0.80 (80 tur, 80 pytań)  95% CI [0.54, 1.10] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.00 (20 tur, 10 pytań)  95% CI [0.00, 0.00] |
| Ekstrakcja | 0.55 (20 tur, 10 pytań)  95% CI [0.30, 0.80] |
| Humanistyka | 1.65 (20 tur, 10 pytań)  95% CI [0.90, 2.45] |
| Matematyka | 1.00 (20 tur, 10 pytań)  95% CI [0.30, 1.75] |
| Wnioskowanie | 0.65 (20 tur, 10 pytań)  95% CI [0.20, 1.25] |
| Odgrywanie ról | 1.90 (20 tur, 10 pytań)  95% CI [1.15, 2.65] |
| Nauki ścisłe | 0.79 (19 tur, 10 pytań)  95% CI [0.22, 1.45] |
| Piśmiennictwo | 2.15 (20 tur, 10 pytań)  95% CI [1.40, 2.95] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.50 (78 tur, 40 pytań)  95% CI [0.26, 0.78] |
| bez referencji | 1.65 (81 tur, 41 pytań)  95% CI [1.28, 2.04] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.42
- **task_completion**: 0.35
- **usefulness**: 0.11
- **polish**: 0.21

## Odsetek odpowiedzi w języku polskim

**79.2%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 126 | 79.2% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 1 | 0.6% |
| pusta odpowiedź (model nic nie wygenerował) | 23 | 14.5% |
| nierozstrzygnięte (pewność < 0.5) | 8 | 5.0% |

Wykryte inne języki — deu_Latn: 1.

## Tury bez oceny

- invalid_json: 1
