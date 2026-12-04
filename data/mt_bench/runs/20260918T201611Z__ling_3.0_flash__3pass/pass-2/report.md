# Łodyga — wyniki (Łodyga 0.1)

- Model: ling_3.0_flash · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260918T201611Z__ling_3.0_flash__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**7.71**  (160 tur, 80 pytań; 95% CI [7.25, 8.14])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 8.41 (80 tur, 80 pytań)  95% CI [7.94, 8.85] |
| Tura 2 | 7.00 (80 tur, 80 pytań)  95% CI [6.42, 7.56] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 8.85 (20 tur, 10 pytań)  95% CI [7.90, 9.60] |
| Ekstrakcja | 9.10 (20 tur, 10 pytań)  95% CI [7.95, 9.85] |
| Humanistyka | 6.15 (20 tur, 10 pytań)  95% CI [5.35, 6.95] |
| Matematyka | 10.00 (20 tur, 10 pytań)  95% CI [10.00, 10.00] |
| Wnioskowanie | 8.75 (20 tur, 10 pytań)  95% CI [7.80, 9.60] |
| Odgrywanie ról | 6.35 (20 tur, 10 pytań)  95% CI [5.60, 7.15] |
| Nauki ścisłe | 7.05 (20 tur, 10 pytań)  95% CI [6.40, 7.70] |
| Piśmiennictwo | 5.40 (20 tur, 10 pytań)  95% CI [4.50, 6.40] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 8.72 (79 tur, 40 pytań)  95% CI [8.15, 9.23] |
| bez referencji | 6.72 (81 tur, 41 pytań)  95% CI [6.17, 7.26] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 2.89
- **task_completion**: 2.50
- **usefulness**: 1.60
- **polish**: 0.71

## Odsetek odpowiedzi w języku polskim

**90.6%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 145 | 90.6% |
| inny język | 3 | 1.9% |
| brak treści językowej (tabele, kod, liczby) | 2 | 1.2% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 10 | 6.2% |

Wykryte inne języki — eng_Latn: 1, eus_Latn: 1, fao_Latn: 1.

## Tury bez oceny

Brak.
