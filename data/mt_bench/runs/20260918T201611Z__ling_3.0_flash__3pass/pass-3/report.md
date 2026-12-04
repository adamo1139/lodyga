# Łodyga — wyniki (Łodyga 0.1)

- Model: ling_3.0_flash · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260918T201611Z__ling_3.0_flash__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**7.78**  (160 tur, 80 pytań; 95% CI [7.29, 8.22])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 8.01 (80 tur, 80 pytań)  95% CI [7.45, 8.54] |
| Tura 2 | 7.54 (80 tur, 80 pytań)  95% CI [6.99, 8.06] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 8.55 (20 tur, 10 pytań)  95% CI [6.95, 9.70] |
| Ekstrakcja | 9.30 (20 tur, 10 pytań)  95% CI [8.25, 10.00] |
| Humanistyka | 5.95 (20 tur, 10 pytań)  95% CI [5.20, 6.80] |
| Matematyka | 9.75 (20 tur, 10 pytań)  95% CI [9.25, 10.00] |
| Wnioskowanie | 8.80 (20 tur, 10 pytań)  95% CI [7.70, 9.65] |
| Odgrywanie ról | 6.50 (20 tur, 10 pytań)  95% CI [5.50, 7.50] |
| Nauki ścisłe | 7.30 (20 tur, 10 pytań)  95% CI [6.60, 8.05] |
| Piśmiennictwo | 6.05 (20 tur, 10 pytań)  95% CI [4.80, 7.25] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 8.63 (79 tur, 40 pytań)  95% CI [7.95, 9.22] |
| bez referencji | 6.94 (81 tur, 41 pytań)  95% CI [6.36, 7.52] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 2.96
- **task_completion**: 2.53
- **usefulness**: 1.61
- **polish**: 0.68

## Odsetek odpowiedzi w języku polskim

**90.6%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 145 | 90.6% |
| inny język | 4 | 2.5% |
| brak treści językowej (tabele, kod, liczby) | 4 | 2.5% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 7 | 4.4% |

Wykryte inne języki — cmn_Hans: 1, eng_Latn: 1, eus_Latn: 1, fao_Latn: 1.

## Tury bez oceny

Brak.
