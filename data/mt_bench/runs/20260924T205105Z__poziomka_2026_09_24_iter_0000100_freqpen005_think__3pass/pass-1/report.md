# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_24_iter_0000100_freqpen005_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260924T205105Z__poziomka_2026_09_24_iter_0000100_freqpen005_think__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 156 · Tury bez oceny: 4

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.97**  (156 tur, 80 pytań; 95% CI [0.72, 1.23])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.30 (80 tur, 80 pytań)  95% CI [0.88, 1.77] |
| Tura 2 | 0.62 (76 tur, 76 pytań)  95% CI [0.42, 0.84] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.65 (20 tur, 10 pytań)  95% CI [0.00, 1.70] |
| Ekstrakcja | 0.55 (20 tur, 10 pytań)  95% CI [0.25, 0.90] |
| Humanistyka | 0.80 (20 tur, 10 pytań)  95% CI [0.40, 1.25] |
| Matematyka | 1.19 (16 tur, 10 pytań)  95% CI [0.29, 2.37] |
| Wnioskowanie | 0.60 (20 tur, 10 pytań)  95% CI [0.25, 0.95] |
| Odgrywanie ról | 1.40 (20 tur, 10 pytań)  95% CI [0.65, 2.30] |
| Nauki ścisłe | 0.80 (20 tur, 10 pytań)  95% CI [0.30, 1.40] |
| Piśmiennictwo | 1.80 (20 tur, 10 pytań)  95% CI [1.10, 2.45] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.73 (75 tur, 40 pytań)  95% CI [0.41, 1.14] |
| bez referencji | 1.19 (81 tur, 41 pytań)  95% CI [0.85, 1.54] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.38
- **task_completion**: 0.33
- **usefulness**: 0.10
- **polish**: 0.16

## Odsetek odpowiedzi w języku polskim

**86.5%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 135 | 86.5% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 4 | 2.6% |
| pusta odpowiedź (model nic nie wygenerował) | 13 | 8.3% |
| nierozstrzygnięte (pewność < 0.5) | 4 | 2.6% |

## Tury bez oceny

- invalid_json: 4
