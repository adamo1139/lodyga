# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_7_t08 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261001T001331Z__poziomka_instruct_2026_09_30_7_t08__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.49**  (160 tur, 80 pytań; 95% CI [1.25, 1.75])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.80 (80 tur, 80 pytań)  95% CI [1.43, 2.19] |
| Tura 2 | 1.19 (80 tur, 80 pytań)  95% CI [0.91, 1.49] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.40 (20 tur, 10 pytań)  95% CI [0.10, 0.80] |
| Ekstrakcja | 0.75 (20 tur, 10 pytań)  95% CI [0.40, 1.10] |
| Humanistyka | 2.35 (20 tur, 10 pytań)  95% CI [1.65, 2.95] |
| Matematyka | 1.00 (20 tur, 10 pytań)  95% CI [0.45, 1.55] |
| Wnioskowanie | 1.50 (20 tur, 10 pytań)  95% CI [0.95, 2.10] |
| Odgrywanie ról | 2.05 (20 tur, 10 pytań)  95% CI [1.25, 2.90] |
| Nauki ścisłe | 1.60 (20 tur, 10 pytań)  95% CI [1.20, 2.00] |
| Piśmiennictwo | 2.30 (20 tur, 10 pytań)  95% CI [1.70, 2.95] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.94 (79 tur, 40 pytań)  95% CI [0.68, 1.22] |
| bez referencji | 2.04 (81 tur, 41 pytań)  95% CI [1.70, 2.38] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.51
- **task_completion**: 0.44
- **usefulness**: 0.14
- **polish**: 0.41

## Odsetek odpowiedzi w języku polskim

**94.4%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 151 | 94.4% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 4 | 2.5% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 5 | 3.1% |

## Tury bez oceny

Brak.
