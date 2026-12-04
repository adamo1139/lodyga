# Łodyga — wyniki (Łodyga 0.1)

- Model: ling_3.0_flash · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260918T201611Z__ling_3.0_flash__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**7.70**  (160 tur, 80 pytań; 95% CI [7.22, 8.16])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 8.14 (80 tur, 80 pytań)  95% CI [7.59, 8.66] |
| Tura 2 | 7.26 (80 tur, 80 pytań)  95% CI [6.70, 7.80] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 8.65 (20 tur, 10 pytań)  95% CI [7.30, 9.70] |
| Ekstrakcja | 9.15 (20 tur, 10 pytań)  95% CI [8.00, 9.90] |
| Humanistyka | 6.05 (20 tur, 10 pytań)  95% CI [5.15, 6.95] |
| Matematyka | 9.35 (20 tur, 10 pytań)  95% CI [8.45, 10.00] |
| Wnioskowanie | 8.30 (20 tur, 10 pytań)  95% CI [6.90, 9.50] |
| Odgrywanie ról | 6.85 (20 tur, 10 pytań)  95% CI [6.00, 7.55] |
| Nauki ścisłe | 7.25 (20 tur, 10 pytań)  95% CI [5.95, 8.45] |
| Piśmiennictwo | 6.00 (20 tur, 10 pytań)  95% CI [4.85, 7.25] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 8.42 (79 tur, 40 pytań)  95% CI [7.72, 9.04] |
| bez referencji | 7.00 (81 tur, 41 pytań)  95% CI [6.39, 7.60] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 2.88
- **task_completion**: 2.52
- **usefulness**: 1.61
- **polish**: 0.69

## Odsetek odpowiedzi w języku polskim

**91.2%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 146 | 91.2% |
| inny język | 3 | 1.9% |
| brak treści językowej (tabele, kod, liczby) | 4 | 2.5% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 7 | 4.4% |

Wykryte inne języki — eng_Latn: 1, eus_Latn: 1, fao_Latn: 1.

## Tury bez oceny

Brak.
