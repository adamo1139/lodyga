# Łodyga — wyniki (Łodyga 0.1)

- Model: nemotron_3.5_lightning · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260918T170640Z__nemotron_3.5_lightning__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**7.42**  (160 tur, 80 pytań; 95% CI [6.94, 7.88])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 7.75 (80 tur, 80 pytań)  95% CI [7.21, 8.26] |
| Tura 2 | 7.10 (80 tur, 80 pytań)  95% CI [6.47, 7.71] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 8.70 (20 tur, 10 pytań)  95% CI [7.75, 9.50] |
| Ekstrakcja | 8.50 (20 tur, 10 pytań)  95% CI [7.35, 9.45] |
| Humanistyka | 6.45 (20 tur, 10 pytań)  95% CI [5.45, 7.40] |
| Matematyka | 9.95 (20 tur, 10 pytań)  95% CI [9.85, 10.00] |
| Wnioskowanie | 7.50 (20 tur, 10 pytań)  95% CI [5.95, 8.80] |
| Odgrywanie ról | 6.15 (20 tur, 10 pytań)  95% CI [4.90, 7.25] |
| Nauki ścisłe | 6.20 (20 tur, 10 pytań)  95% CI [5.70, 6.70] |
| Piśmiennictwo | 5.95 (20 tur, 10 pytań)  95% CI [4.70, 7.30] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 8.22 (79 tur, 40 pytań)  95% CI [7.45, 8.89] |
| bez referencji | 6.65 (81 tur, 41 pytań)  95% CI [6.10, 7.20] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 2.93
- **task_completion**: 2.41
- **usefulness**: 1.54
- **polish**: 0.55

## Odsetek odpowiedzi w języku polskim

**62.5%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 100 | 62.5% |
| inny język | 37 | 23.1% |
| brak treści językowej (tabele, kod, liczby) | 4 | 2.5% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 19 | 11.9% |

Wykryte inne języki — eng_Latn: 36, fao_Latn: 1.

## Tury bez oceny

Brak.
