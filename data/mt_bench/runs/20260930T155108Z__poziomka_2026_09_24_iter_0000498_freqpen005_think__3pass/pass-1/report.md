# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_24_iter_0000498_freqpen005_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260930T155108Z__poziomka_2026_09_24_iter_0000498_freqpen005_think__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 157 · Tury bez oceny: 3

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.27**  (157 tur, 80 pytań; 95% CI [0.97, 1.61])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.59 (79 tur, 79 pytań)  95% CI [1.10, 2.14] |
| Tura 2 | 0.95 (78 tur, 78 pytań)  95% CI [0.67, 1.24] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.05 (20 tur, 10 pytań)  95% CI [0.00, 0.15] |
| Ekstrakcja | 0.65 (20 tur, 10 pytań)  95% CI [0.25, 1.05] |
| Humanistyka | 1.25 (20 tur, 10 pytań)  95% CI [0.75, 1.90] |
| Matematyka | 1.65 (17 tur, 10 pytań)  95% CI [0.47, 3.06] |
| Wnioskowanie | 0.70 (20 tur, 10 pytań)  95% CI [0.35, 1.10] |
| Odgrywanie ról | 1.85 (20 tur, 10 pytań)  95% CI [0.90, 2.90] |
| Nauki ścisłe | 1.35 (20 tur, 10 pytań)  95% CI [0.75, 2.05] |
| Piśmiennictwo | 2.75 (20 tur, 10 pytań)  95% CI [1.85, 3.85] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.74 (76 tur, 40 pytań)  95% CI [0.38, 1.16] |
| bez referencji | 1.78 (81 tur, 41 pytań)  95% CI [1.37, 2.24] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.47
- **task_completion**: 0.40
- **usefulness**: 0.15
- **polish**: 0.25

## Odsetek odpowiedzi w języku polskim

**87.9%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 138 | 87.9% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 2 | 1.3% |
| pusta odpowiedź (model nic nie wygenerował) | 10 | 6.4% |
| nierozstrzygnięte (pewność < 0.5) | 6 | 3.8% |

Wykryte inne języki — deu_Latn: 1.

## Tury bez oceny

- invalid_json: 3
