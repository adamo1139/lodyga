# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_run3_iter_0000535_nothink · Sędzia: openai/gpt-5.6-luna
- Oceny: `data/mt_bench/runs/20260921T133625Z__poziomka_run3_iter_0000535_nothink__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 156 · Tury bez oceny: 4

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.20**  (156 tur, 80 pytań; 95% CI [0.11, 0.30])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 0.32 (79 tur, 79 pytań)  95% CI [0.16, 0.49] |
| Tura 2 | 0.08 (77 tur, 77 pytań)  95% CI [0.01, 0.17] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.00 (20 tur, 10 pytań)  95% CI [0.00, 0.00] |
| Ekstrakcja | 0.00 (20 tur, 10 pytań)  95% CI [0.00, 0.00] |
| Humanistyka | 0.00 (19 tur, 10 pytań)  95% CI [0.00, 0.00] |
| Matematyka | 0.33 (18 tur, 10 pytań)  95% CI [0.06, 0.67] |
| Wnioskowanie | 0.32 (19 tur, 10 pytań)  95% CI [0.00, 0.78] |
| Odgrywanie ról | 0.30 (20 tur, 10 pytań)  95% CI [0.05, 0.55] |
| Nauki ścisłe | 0.00 (20 tur, 10 pytań)  95% CI [0.00, 0.00] |
| Piśmiennictwo | 0.65 (20 tur, 10 pytań)  95% CI [0.35, 0.95] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.16 (76 tur, 40 pytań)  95% CI [0.04, 0.31] |
| bez referencji | 0.24 (80 tur, 41 pytań)  95% CI [0.11, 0.38] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.09
- **task_completion**: 0.06
- **usefulness**: 0.00
- **polish**: 0.04

## Odsetek odpowiedzi w języku polskim

**60.3%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 94 | 60.3% |
| inny język | 24 | 15.4% |
| brak treści językowej (tabele, kod, liczby) | 11 | 7.1% |
| pusta odpowiedź (model nic nie wygenerował) | 9 | 5.8% |
| nierozstrzygnięte (pewność < 0.5) | 18 | 11.5% |

Wykryte inne języki — cmn_Hans: 1, cmn_Hant: 2, deu_Latn: 1, gug_Latn: 1, hun_Latn: 7, mlt_Latn: 1, por_Latn: 1, som_Latn: 1, yue_Hant: 9.

## Tury bez oceny

- invalid_json: 4
