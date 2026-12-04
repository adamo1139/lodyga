# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_24_iter_0000498_freqpen005_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260930T155108Z__poziomka_2026_09_24_iter_0000498_freqpen005_think__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.24**  (159 tur, 80 pytań; 95% CI [0.96, 1.54])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.62 (80 tur, 80 pytań)  95% CI [1.20, 2.09] |
| Tura 2 | 0.85 (79 tur, 79 pytań)  95% CI [0.61, 1.13] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.15 (20 tur, 10 pytań)  95% CI [0.00, 0.35] |
| Ekstrakcja | 0.70 (20 tur, 10 pytań)  95% CI [0.35, 1.05] |
| Humanistyka | 1.25 (20 tur, 10 pytań)  95% CI [0.55, 2.10] |
| Matematyka | 1.00 (19 tur, 10 pytań)  95% CI [0.25, 2.21] |
| Wnioskowanie | 0.70 (20 tur, 10 pytań)  95% CI [0.35, 1.10] |
| Odgrywanie ról | 2.10 (20 tur, 10 pytań)  95% CI [1.15, 3.20] |
| Nauki ścisłe | 1.55 (20 tur, 10 pytań)  95% CI [0.95, 2.20] |
| Piśmiennictwo | 2.45 (20 tur, 10 pytań)  95% CI [1.90, 3.05] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.64 (78 tur, 40 pytań)  95% CI [0.38, 0.99] |
| bez referencji | 1.81 (81 tur, 41 pytań)  95% CI [1.42, 2.23] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.47
- **task_completion**: 0.36
- **usefulness**: 0.14
- **polish**: 0.27

## Odsetek odpowiedzi w języku polskim

**85.5%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 136 | 85.5% |
| inny język | 2 | 1.3% |
| brak treści językowej (tabele, kod, liczby) | 5 | 3.1% |
| pusta odpowiedź (model nic nie wygenerował) | 4 | 2.5% |
| nierozstrzygnięte (pewność < 0.5) | 12 | 7.5% |

Wykryte inne języki — deu_Latn: 1, glg_Latn: 1.

## Tury bez oceny

- invalid_json: 1
