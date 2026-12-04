# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_21_iter_0000535_ctx16k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260924T231229Z__poziomka_2026_09_21_iter_0000535_ctx16k__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.27**  (158 tur, 80 pytań; 95% CI [0.15, 0.39])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 0.30 (79 tur, 79 pytań)  95% CI [0.16, 0.47] |
| Tura 2 | 0.23 (79 tur, 79 pytań)  95% CI [0.10, 0.38] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.00 (20 tur, 10 pytań)  95% CI [0.00, 0.00] |
| Ekstrakcja | 0.10 (20 tur, 10 pytań)  95% CI [0.00, 0.25] |
| Humanistyka | 0.00 (20 tur, 10 pytań)  95% CI [0.00, 0.00] |
| Matematyka | 0.37 (19 tur, 10 pytań)  95% CI [0.06, 0.70] |
| Wnioskowanie | 0.60 (20 tur, 10 pytań)  95% CI [0.10, 1.20] |
| Odgrywanie ról | 0.42 (19 tur, 10 pytań)  95% CI [0.11, 0.79] |
| Nauki ścisłe | 0.20 (20 tur, 10 pytań)  95% CI [0.00, 0.50] |
| Piśmiennictwo | 0.45 (20 tur, 10 pytań)  95% CI [0.10, 0.85] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.28 (78 tur, 40 pytań)  95% CI [0.12, 0.47] |
| bez referencji | 0.25 (80 tur, 41 pytań)  95% CI [0.11, 0.41] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.10
- **task_completion**: 0.09
- **usefulness**: 0.01
- **polish**: 0.06

## Odsetek odpowiedzi w języku polskim

**71.5%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 113 | 71.5% |
| inny język | 12 | 7.6% |
| brak treści językowej (tabele, kod, liczby) | 12 | 7.6% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 21 | 13.3% |

Wykryte inne języki — cmn_Hans: 1, cmn_Hant: 1, epo_Latn: 2, hne_Deva: 1, hrv_Latn: 1, hun_Latn: 2, lim_Latn: 1, lmo_Latn: 1, min_Latn: 1, sun_Latn: 1.

## Tury bez oceny

- invalid_json: 2
