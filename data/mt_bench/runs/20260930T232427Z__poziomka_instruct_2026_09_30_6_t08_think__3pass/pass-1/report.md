# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_6_t08_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260930T232427Z__poziomka_instruct_2026_09_30_6_t08_think__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.10**  (160 tur, 80 pytań; 95% CI [0.85, 1.37])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.40 (80 tur, 80 pytań)  95% CI [1.00, 1.86] |
| Tura 2 | 0.80 (80 tur, 80 pytań)  95% CI [0.56, 1.05] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.20 (20 tur, 10 pytań)  95% CI [0.00, 0.45] |
| Ekstrakcja | 1.00 (20 tur, 10 pytań)  95% CI [0.45, 1.70] |
| Humanistyka | 1.30 (20 tur, 10 pytań)  95% CI [0.70, 1.90] |
| Matematyka | 1.00 (20 tur, 10 pytań)  95% CI [0.35, 2.00] |
| Wnioskowanie | 0.35 (20 tur, 10 pytań)  95% CI [0.00, 0.85] |
| Odgrywanie ról | 1.60 (20 tur, 10 pytań)  95% CI [1.05, 2.10] |
| Nauki ścisłe | 0.80 (20 tur, 10 pytań)  95% CI [0.45, 1.20] |
| Piśmiennictwo | 2.55 (20 tur, 10 pytań)  95% CI [1.85, 3.30] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.53 (79 tur, 40 pytań)  95% CI [0.28, 0.85] |
| bez referencji | 1.65 (81 tur, 41 pytań)  95% CI [1.32, 2.00] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.46
- **task_completion**: 0.33
- **usefulness**: 0.12
- **polish**: 0.19

## Odsetek odpowiedzi w języku polskim

**90.6%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 145 | 90.6% |
| inny język | 2 | 1.2% |
| brak treści językowej (tabele, kod, liczby) | 1 | 0.6% |
| pusta odpowiedź (model nic nie wygenerował) | 8 | 5.0% |
| nierozstrzygnięte (pewność < 0.5) | 4 | 2.5% |

Wykryte inne języki — cmn_Hant: 1, deu_Latn: 1.

## Tury bez oceny

Brak.
