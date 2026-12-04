# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_21_iter_0000535_ctx16k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260924T231229Z__poziomka_2026_09_21_iter_0000535_ctx16k__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.25**  (158 tur, 80 pytań; 95% CI [0.15, 0.37])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 0.30 (80 tur, 80 pytań)  95% CI [0.16, 0.46] |
| Tura 2 | 0.21 (78 tur, 78 pytań)  95% CI [0.09, 0.35] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.05 (20 tur, 10 pytań)  95% CI [0.00, 0.15] |
| Ekstrakcja | 0.05 (20 tur, 10 pytań)  95% CI [0.00, 0.15] |
| Humanistyka | 0.20 (20 tur, 10 pytań)  95% CI [0.00, 0.50] |
| Matematyka | 0.00 (18 tur, 10 pytań)  95% CI [0.00, 0.00] |
| Wnioskowanie | 0.65 (20 tur, 10 pytań)  95% CI [0.20, 1.20] |
| Odgrywanie ról | 0.30 (20 tur, 10 pytań)  95% CI [0.05, 0.65] |
| Nauki ścisłe | 0.20 (20 tur, 10 pytań)  95% CI [0.00, 0.50] |
| Piśmiennictwo | 0.55 (20 tur, 10 pytań)  95% CI [0.30, 0.80] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.18 (77 tur, 40 pytań)  95% CI [0.04, 0.36] |
| bez referencji | 0.32 (81 tur, 41 pytań)  95% CI [0.19, 0.46] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.12
- **task_completion**: 0.08
- **usefulness**: 0.00
- **polish**: 0.05

## Odsetek odpowiedzi w języku polskim

**75.3%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 119 | 75.3% |
| inny język | 11 | 7.0% |
| brak treści językowej (tabele, kod, liczby) | 9 | 5.7% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 19 | 12.0% |

Wykryte inne języki — cmn_Hant: 2, epo_Latn: 2, fur_Latn: 1, hun_Latn: 3, jpn_Jpan: 1, swe_Latn: 1, yue_Hant: 1.

## Tury bez oceny

- invalid_json: 2
