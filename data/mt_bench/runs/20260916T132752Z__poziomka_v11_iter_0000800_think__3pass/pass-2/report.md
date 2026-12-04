# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_v11_iter_0000800_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260916T132752Z__poziomka_v11_iter_0000800_think__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.70**  (160 tur, 80 pytań; 95% CI [0.47, 0.96])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 0.89 (80 tur, 80 pytań)  95% CI [0.53, 1.31] |
| Tura 2 | 0.51 (80 tur, 80 pytań)  95% CI [0.34, 0.70] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.15 (20 tur, 10 pytań)  95% CI [0.00, 0.45] |
| Ekstrakcja | 0.20 (20 tur, 10 pytań)  95% CI [0.00, 0.40] |
| Humanistyka | 1.35 (20 tur, 10 pytań)  95% CI [0.60, 2.20] |
| Matematyka | 1.35 (20 tur, 10 pytań)  95% CI [0.40, 2.60] |
| Wnioskowanie | 0.40 (20 tur, 10 pytań)  95% CI [0.15, 0.65] |
| Odgrywanie ról | 0.45 (20 tur, 10 pytań)  95% CI [0.10, 0.85] |
| Nauki ścisłe | 0.40 (20 tur, 10 pytań)  95% CI [0.15, 0.70] |
| Piśmiennictwo | 1.30 (20 tur, 10 pytań)  95% CI [0.55, 2.25] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.54 (79 tur, 40 pytań)  95% CI [0.26, 0.93] |
| bez referencji | 0.85 (81 tur, 41 pytań)  95% CI [0.54, 1.22] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.28
- **task_completion**: 0.26
- **usefulness**: 0.06
- **polish**: 0.10

## Odsetek odpowiedzi w języku polskim

**70.0%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 112 | 70.0% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 1 | 0.6% |
| pusta odpowiedź (model nic nie wygenerował) | 39 | 24.4% |
| nierozstrzygnięte (pewność < 0.5) | 7 | 4.4% |

Wykryte inne języki — bjn_Latn: 1.

## Tury bez oceny

Brak.
