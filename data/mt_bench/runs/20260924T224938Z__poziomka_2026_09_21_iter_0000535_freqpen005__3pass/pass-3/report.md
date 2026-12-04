# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_21_iter_0000535_freqpen005 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260924T224938Z__poziomka_2026_09_21_iter_0000535_freqpen005__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.55**  (158 tur, 80 pytań; 95% CI [0.35, 0.78])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 0.56 (80 tur, 80 pytań)  95% CI [0.34, 0.84] |
| Tura 2 | 0.54 (78 tur, 78 pytań)  95% CI [0.24, 0.92] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.05 (20 tur, 10 pytań)  95% CI [0.00, 0.15] |
| Ekstrakcja | 0.10 (20 tur, 10 pytań)  95% CI [0.00, 0.30] |
| Humanistyka | 0.35 (20 tur, 10 pytań)  95% CI [0.00, 0.70] |
| Matematyka | 1.28 (18 tur, 10 pytań)  95% CI [0.35, 2.45] |
| Wnioskowanie | 0.90 (20 tur, 10 pytań)  95% CI [0.30, 1.75] |
| Odgrywanie ról | 0.45 (20 tur, 10 pytań)  95% CI [0.15, 0.80] |
| Nauki ścisłe | 0.15 (20 tur, 10 pytań)  95% CI [0.00, 0.45] |
| Piśmiennictwo | 1.20 (20 tur, 10 pytań)  95% CI [0.55, 2.00] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.56 (77 tur, 40 pytań)  95% CI [0.24, 0.96] |
| bez referencji | 0.54 (81 tur, 41 pytań)  95% CI [0.30, 0.81] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.20
- **task_completion**: 0.16
- **usefulness**: 0.03
- **polish**: 0.16

## Odsetek odpowiedzi w języku polskim

**85.4%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 135 | 85.4% |
| inny język | 6 | 3.8% |
| brak treści językowej (tabele, kod, liczby) | 6 | 3.8% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 11 | 7.0% |

Wykryte inne języki — cmn_Hant: 2, eng_Latn: 1, gug_Latn: 1, swe_Latn: 1, yue_Hant: 1.

## Tury bez oceny

- invalid_json: 2
