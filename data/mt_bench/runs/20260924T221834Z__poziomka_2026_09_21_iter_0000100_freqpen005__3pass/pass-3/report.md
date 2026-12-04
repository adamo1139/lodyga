# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_21_iter_0000100_freqpen005 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260924T221834Z__poziomka_2026_09_21_iter_0000100_freqpen005__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 156 · Tury bez oceny: 4

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.77**  (156 tur, 80 pytań; 95% CI [0.57, 0.98])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 0.82 (79 tur, 79 pytań)  95% CI [0.57, 1.10] |
| Tura 2 | 0.71 (77 tur, 77 pytań)  95% CI [0.48, 0.97] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.10 (20 tur, 10 pytań)  95% CI [0.00, 0.25] |
| Ekstrakcja | 0.80 (20 tur, 10 pytań)  95% CI [0.35, 1.30] |
| Humanistyka | 0.50 (20 tur, 10 pytań)  95% CI [0.15, 0.90] |
| Matematyka | 0.76 (17 tur, 10 pytań)  95% CI [0.42, 1.07] |
| Wnioskowanie | 0.25 (20 tur, 10 pytań)  95% CI [0.05, 0.45] |
| Odgrywanie ról | 1.53 (19 tur, 10 pytań)  95% CI [0.68, 2.40] |
| Nauki ścisłe | 0.90 (20 tur, 10 pytań)  95% CI [0.35, 1.55] |
| Piśmiennictwo | 1.35 (20 tur, 10 pytań)  95% CI [0.80, 1.95] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.39 (76 tur, 40 pytań)  95% CI [0.24, 0.56] |
| bez referencji | 1.12 (80 tur, 41 pytań)  95% CI [0.81, 1.46] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.26
- **task_completion**: 0.24
- **usefulness**: 0.04
- **polish**: 0.22

## Odsetek odpowiedzi w języku polskim

**85.3%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 133 | 85.3% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 4 | 2.6% |
| pusta odpowiedź (model nic nie wygenerował) | 15 | 9.6% |
| nierozstrzygnięte (pewność < 0.5) | 4 | 2.6% |

## Tury bez oceny

- invalid_json: 4
