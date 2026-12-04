# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_5_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260930T223638Z__poziomka_instruct_2026_09_30_5_think__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 157 · Tury bez oceny: 3

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.34**  (157 tur, 80 pytań; 95% CI [1.04, 1.69])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.75 (79 tur, 79 pytań)  95% CI [1.28, 2.28] |
| Tura 2 | 0.94 (78 tur, 78 pytań)  95% CI [0.62, 1.29] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.42 (19 tur, 10 pytań)  95% CI [0.17, 0.72] |
| Ekstrakcja | 1.15 (20 tur, 10 pytań)  95% CI [0.65, 1.70] |
| Humanistyka | 1.05 (20 tur, 10 pytań)  95% CI [0.40, 1.80] |
| Matematyka | 0.95 (19 tur, 10 pytań)  95% CI [0.26, 2.00] |
| Wnioskowanie | 0.90 (20 tur, 10 pytań)  95% CI [0.30, 1.85] |
| Odgrywanie ról | 2.68 (19 tur, 10 pytań)  95% CI [1.37, 4.06] |
| Nauki ścisłe | 1.20 (20 tur, 10 pytań)  95% CI [0.75, 1.65] |
| Piśmiennictwo | 2.40 (20 tur, 10 pytań)  95% CI [1.65, 3.20] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.83 (77 tur, 40 pytań)  95% CI [0.50, 1.24] |
| bez referencji | 1.84 (80 tur, 41 pytań)  95% CI [1.38, 2.33] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.48
- **task_completion**: 0.38
- **usefulness**: 0.17
- **polish**: 0.31

## Odsetek odpowiedzi w języku polskim

**80.3%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 126 | 80.3% |
| inny język | 2 | 1.3% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 18 | 11.5% |
| nierozstrzygnięte (pewność < 0.5) | 8 | 5.1% |

Wykryte inne języki — cmn_Hans: 1, deu_Latn: 1.

## Tury bez oceny

- invalid_json: 3
