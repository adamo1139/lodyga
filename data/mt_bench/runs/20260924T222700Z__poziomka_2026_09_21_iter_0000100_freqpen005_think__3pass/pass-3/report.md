# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_21_iter_0000100_freqpen005_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260924T222700Z__poziomka_2026_09_21_iter_0000100_freqpen005_think__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.40**  (159 tur, 80 pytań; 95% CI [0.24, 0.61])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 0.38 (79 tur, 79 pytań)  95% CI [0.18, 0.62] |
| Tura 2 | 0.42 (80 tur, 80 pytań)  95% CI [0.17, 0.78] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.10 (20 tur, 10 pytań)  95% CI [0.00, 0.25] |
| Ekstrakcja | 0.25 (20 tur, 10 pytań)  95% CI [0.00, 0.60] |
| Humanistyka | 0.20 (20 tur, 10 pytań)  95% CI [0.00, 0.40] |
| Matematyka | 0.37 (19 tur, 10 pytań)  95% CI [0.11, 0.65] |
| Wnioskowanie | 0.80 (20 tur, 10 pytań)  95% CI [0.00, 1.95] |
| Odgrywanie ról | 0.75 (20 tur, 10 pytań)  95% CI [0.15, 1.50] |
| Nauki ścisłe | 0.15 (20 tur, 10 pytań)  95% CI [0.00, 0.35] |
| Piśmiennictwo | 0.60 (20 tur, 10 pytań)  95% CI [0.15, 1.25] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.41 (78 tur, 40 pytań)  95% CI [0.17, 0.76] |
| bez referencji | 0.40 (81 tur, 41 pytań)  95% CI [0.18, 0.65] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.16
- **task_completion**: 0.13
- **usefulness**: 0.03
- **polish**: 0.09

## Odsetek odpowiedzi w języku polskim

**42.1%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 67 | 42.1% |
| inny język | 2 | 1.3% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 84 | 52.8% |
| nierozstrzygnięte (pewność < 0.5) | 3 | 1.9% |

Wykryte inne języki — afr_Latn: 1, cmn_Hans: 1.

## Tury bez oceny

- invalid_json: 1
