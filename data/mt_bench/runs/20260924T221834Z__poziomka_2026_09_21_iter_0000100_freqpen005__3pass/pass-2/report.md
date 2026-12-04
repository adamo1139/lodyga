# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_21_iter_0000100_freqpen005 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260924T221834Z__poziomka_2026_09_21_iter_0000100_freqpen005__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.85**  (158 tur, 80 pytań; 95% CI [0.62, 1.09])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 0.94 (79 tur, 79 pytań)  95% CI [0.65, 1.27] |
| Tura 2 | 0.76 (79 tur, 79 pytań)  95% CI [0.49, 1.08] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.20 (20 tur, 10 pytań)  95% CI [0.00, 0.40] |
| Ekstrakcja | 0.80 (20 tur, 10 pytań)  95% CI [0.30, 1.35] |
| Humanistyka | 0.55 (20 tur, 10 pytań)  95% CI [0.20, 0.90] |
| Matematyka | 0.72 (18 tur, 10 pytań)  95% CI [0.41, 1.00] |
| Wnioskowanie | 1.00 (20 tur, 10 pytań)  95% CI [0.25, 1.90] |
| Odgrywanie ról | 1.35 (20 tur, 10 pytań)  95% CI [0.40, 2.40] |
| Nauki ścisłe | 0.45 (20 tur, 10 pytań)  95% CI [0.15, 0.80] |
| Piśmiennictwo | 1.70 (20 tur, 10 pytań)  95% CI [1.00, 2.45] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.65 (77 tur, 40 pytań)  95% CI [0.38, 0.95] |
| bez referencji | 1.04 (81 tur, 41 pytań)  95% CI [0.69, 1.42] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.35
- **task_completion**: 0.23
- **usefulness**: 0.05
- **polish**: 0.22

## Odsetek odpowiedzi w języku polskim

**78.5%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 124 | 78.5% |
| inny język | 2 | 1.3% |
| brak treści językowej (tabele, kod, liczby) | 2 | 1.3% |
| pusta odpowiedź (model nic nie wygenerował) | 17 | 10.8% |
| nierozstrzygnięte (pewność < 0.5) | 13 | 8.2% |

Wykryte inne języki — lat_Latn: 1, yue_Hant: 1.

## Tury bez oceny

- invalid_json: 2
