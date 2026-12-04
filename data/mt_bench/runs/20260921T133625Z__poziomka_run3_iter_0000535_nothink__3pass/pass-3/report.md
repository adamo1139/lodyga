# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_run3_iter_0000535_nothink · Sędzia: openai/gpt-5.6-luna
- Oceny: `data/mt_bench/runs/20260921T133625Z__poziomka_run3_iter_0000535_nothink__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.21**  (159 tur, 80 pytań; 95% CI [0.09, 0.34])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 0.30 (79 tur, 79 pytań)  95% CI [0.11, 0.54] |
| Tura 2 | 0.11 (80 tur, 80 pytań)  95% CI [0.03, 0.23] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.00 (20 tur, 10 pytań)  95% CI [0.00, 0.00] |
| Ekstrakcja | 0.00 (20 tur, 10 pytań)  95% CI [0.00, 0.00] |
| Humanistyka | 0.10 (20 tur, 10 pytań)  95% CI [0.00, 0.30] |
| Matematyka | 0.45 (20 tur, 10 pytań)  95% CI [0.10, 0.85] |
| Wnioskowanie | 0.10 (20 tur, 10 pytań)  95% CI [0.00, 0.30] |
| Odgrywanie ról | 0.37 (19 tur, 10 pytań)  95% CI [0.00, 0.89] |
| Nauki ścisłe | 0.00 (20 tur, 10 pytań)  95% CI [0.00, 0.00] |
| Piśmiennictwo | 0.65 (20 tur, 10 pytań)  95% CI [0.10, 1.35] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.14 (79 tur, 40 pytań)  95% CI [0.04, 0.28] |
| bez referencji | 0.28 (80 tur, 41 pytań)  95% CI [0.09, 0.50] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.09
- **task_completion**: 0.07
- **usefulness**: 0.02
- **polish**: 0.03

## Odsetek odpowiedzi w języku polskim

**58.5%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 93 | 58.5% |
| inny język | 29 | 18.2% |
| brak treści językowej (tabele, kod, liczby) | 14 | 8.8% |
| pusta odpowiedź (model nic nie wygenerował) | 5 | 3.1% |
| nierozstrzygnięte (pewność < 0.5) | 18 | 11.3% |

Wykryte inne języki — afr_Latn: 1, cmn_Hans: 2, cmn_Hant: 3, fas_Arab: 1, fur_Latn: 2, gla_Latn: 1, hun_Latn: 8, khk_Cyrl: 2, lao_Laoo: 1, mlt_Latn: 2, tat_Cyrl: 2, yue_Hant: 4.

## Tury bez oceny

- invalid_json: 1
