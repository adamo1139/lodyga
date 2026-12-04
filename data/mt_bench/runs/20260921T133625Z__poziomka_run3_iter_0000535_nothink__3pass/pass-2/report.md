# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_run3_iter_0000535_nothink · Sędzia: openai/gpt-5.6-luna
- Oceny: `data/mt_bench/runs/20260921T133625Z__poziomka_run3_iter_0000535_nothink__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 156 · Tury bez oceny: 4

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.21**  (156 tur, 80 pytań; 95% CI [0.06, 0.41])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 0.24 (80 tur, 80 pytań)  95% CI [0.07, 0.46] |
| Tura 2 | 0.18 (76 tur, 76 pytań)  95% CI [0.01, 0.49] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.00 (19 tur, 10 pytań)  95% CI [0.00, 0.00] |
| Ekstrakcja | 0.00 (20 tur, 10 pytań)  95% CI [0.00, 0.00] |
| Humanistyka | 0.11 (19 tur, 10 pytań)  95% CI [0.00, 0.32] |
| Matematyka | 0.78 (18 tur, 10 pytań)  95% CI [0.00, 2.05] |
| Wnioskowanie | 0.45 (20 tur, 10 pytań)  95% CI [0.00, 1.25] |
| Odgrywanie ról | 0.20 (20 tur, 10 pytań)  95% CI [0.00, 0.50] |
| Nauki ścisłe | 0.05 (20 tur, 10 pytań)  95% CI [0.00, 0.15] |
| Piśmiennictwo | 0.15 (20 tur, 10 pytań)  95% CI [0.00, 0.30] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.32 (76 tur, 40 pytań)  95% CI [0.03, 0.71] |
| bez referencji | 0.11 (80 tur, 41 pytań)  95% CI [0.04, 0.21] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.08
- **task_completion**: 0.06
- **usefulness**: 0.02
- **polish**: 0.04

## Odsetek odpowiedzi w języku polskim

**59.0%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 92 | 59.0% |
| inny język | 29 | 18.6% |
| brak treści językowej (tabele, kod, liczby) | 14 | 9.0% |
| pusta odpowiedź (model nic nie wygenerował) | 7 | 4.5% |
| nierozstrzygnięte (pewność < 0.5) | 14 | 9.0% |

Wykryte inne języki — bjn_Latn: 1, bos_Latn: 1, ces_Latn: 1, cmn_Hans: 1, cmn_Hant: 7, fij_Latn: 1, hrv_Latn: 1, hun_Latn: 7, jpn_Jpan: 1, lij_Latn: 1, min_Latn: 1, tat_Cyrl: 1, tpi_Latn: 1, vec_Latn: 1, yue_Hant: 3.

## Tury bez oceny

- invalid_json: 4
