# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_24_iter_0000100_freqpen005_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260924T205105Z__poziomka_2026_09_24_iter_0000100_freqpen005_think__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.12**  (158 tur, 80 pytań; 95% CI [0.87, 1.38])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.50 (78 tur, 78 pytań)  95% CI [1.10, 1.94] |
| Tura 2 | 0.75 (80 tur, 80 pytań)  95% CI [0.50, 1.04] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.05 (20 tur, 10 pytań)  95% CI [0.00, 0.15] |
| Ekstrakcja | 0.75 (20 tur, 10 pytań)  95% CI [0.25, 1.30] |
| Humanistyka | 1.26 (19 tur, 10 pytań)  95% CI [0.56, 2.00] |
| Matematyka | 1.21 (19 tur, 10 pytań)  95% CI [0.42, 2.25] |
| Wnioskowanie | 0.85 (20 tur, 10 pytań)  95% CI [0.45, 1.25] |
| Odgrywanie ról | 1.90 (20 tur, 10 pytań)  95% CI [1.25, 2.55] |
| Nauki ścisłe | 1.20 (20 tur, 10 pytań)  95% CI [0.65, 1.75] |
| Piśmiennictwo | 1.75 (20 tur, 10 pytań)  95% CI [1.15, 2.40] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.83 (78 tur, 40 pytań)  95% CI [0.53, 1.18] |
| bez referencji | 1.40 (80 tur, 41 pytań)  95% CI [1.05, 1.75] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.44
- **task_completion**: 0.38
- **usefulness**: 0.11
- **polish**: 0.20

## Odsetek odpowiedzi w języku polskim

**86.1%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 136 | 86.1% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 2 | 1.3% |
| pusta odpowiedź (model nic nie wygenerował) | 7 | 4.4% |
| nierozstrzygnięte (pewność < 0.5) | 13 | 8.2% |

## Tury bez oceny

- invalid_json: 2
