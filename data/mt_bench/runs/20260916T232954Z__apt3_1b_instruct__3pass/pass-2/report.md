# Łodyga — wyniki (Łodyga 0.1)

- Model: apt3_1b_instruct · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260916T232954Z__apt3_1b_instruct__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.37**  (160 tur, 80 pytań; 95% CI [0.26, 0.49])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 0.49 (80 tur, 80 pytań)  95% CI [0.33, 0.68] |
| Tura 2 | 0.25 (80 tur, 80 pytań)  95% CI [0.14, 0.40] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.15 (20 tur, 10 pytań)  95% CI [0.00, 0.30] |
| Ekstrakcja | 0.25 (20 tur, 10 pytań)  95% CI [0.10, 0.40] |
| Humanistyka | 0.70 (20 tur, 10 pytań)  95% CI [0.25, 1.25] |
| Matematyka | 0.35 (20 tur, 10 pytań)  95% CI [0.10, 0.60] |
| Wnioskowanie | 0.55 (20 tur, 10 pytań)  95% CI [0.25, 0.95] |
| Odgrywanie ról | 0.45 (20 tur, 10 pytań)  95% CI [0.10, 0.90] |
| Nauki ścisłe | 0.20 (20 tur, 10 pytań)  95% CI [0.00, 0.40] |
| Piśmiennictwo | 0.30 (20 tur, 10 pytań)  95% CI [0.15, 0.45] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.34 (79 tur, 40 pytań)  95% CI [0.22, 0.49] |
| bez referencji | 0.40 (81 tur, 41 pytań)  95% CI [0.23, 0.59] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.08
- **task_completion**: 0.07
- **usefulness**: 0.01
- **polish**: 0.21

## Odsetek odpowiedzi w języku polskim

**95.0%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 152 | 95.0% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 4 | 2.5% |

Wykryte inne języki — eng_Latn: 1.

## Tury bez oceny

Brak.
