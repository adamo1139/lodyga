# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_6_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260930T232113Z__poziomka_instruct_2026_09_30_6_think__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.24**  (160 tur, 80 pytań; 95% CI [0.97, 1.54])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.64 (80 tur, 80 pytań)  95% CI [1.18, 2.15] |
| Tura 2 | 0.85 (80 tur, 80 pytań)  95% CI [0.59, 1.14] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.15 (20 tur, 10 pytań)  95% CI [0.00, 0.35] |
| Ekstrakcja | 1.00 (20 tur, 10 pytań)  95% CI [0.65, 1.35] |
| Humanistyka | 1.45 (20 tur, 10 pytań)  95% CI [0.90, 2.05] |
| Matematyka | 0.95 (20 tur, 10 pytań)  95% CI [0.20, 2.00] |
| Wnioskowanie | 0.70 (20 tur, 10 pytań)  95% CI [0.25, 1.40] |
| Odgrywanie ról | 1.75 (20 tur, 10 pytań)  95% CI [0.95, 2.60] |
| Nauki ścisłe | 1.15 (20 tur, 10 pytań)  95% CI [0.65, 1.65] |
| Piśmiennictwo | 2.80 (20 tur, 10 pytań)  95% CI [1.90, 3.70] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.68 (79 tur, 40 pytań)  95% CI [0.40, 1.04] |
| bez referencji | 1.79 (81 tur, 41 pytań)  95% CI [1.40, 2.20] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.46
- **task_completion**: 0.36
- **usefulness**: 0.13
- **polish**: 0.29

## Odsetek odpowiedzi w języku polskim

**81.9%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 131 | 81.9% |
| inny język | 3 | 1.9% |
| brak treści językowej (tabele, kod, liczby) | 5 | 3.1% |
| pusta odpowiedź (model nic nie wygenerował) | 11 | 6.9% |
| nierozstrzygnięte (pewność < 0.5) | 10 | 6.2% |

Wykryte inne języki — cmn_Hans: 1, cmn_Hant: 1, deu_Latn: 1.

## Tury bez oceny

Brak.
