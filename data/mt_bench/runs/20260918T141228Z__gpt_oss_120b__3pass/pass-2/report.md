# Łodyga — wyniki (Łodyga 0.1)

- Model: gpt_oss_120b · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260918T141228Z__gpt_oss_120b__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**7.64**  (160 tur, 80 pytań; 95% CI [7.17, 8.08])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 8.10 (80 tur, 80 pytań)  95% CI [7.56, 8.62] |
| Tura 2 | 7.17 (80 tur, 80 pytań)  95% CI [6.66, 7.69] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 8.20 (20 tur, 10 pytań)  95% CI [7.15, 9.05] |
| Ekstrakcja | 8.80 (20 tur, 10 pytań)  95% CI [7.35, 9.85] |
| Humanistyka | 6.70 (20 tur, 10 pytań)  95% CI [5.95, 7.45] |
| Matematyka | 9.75 (20 tur, 10 pytań)  95% CI [9.25, 10.00] |
| Wnioskowanie | 7.70 (20 tur, 10 pytań)  95% CI [6.05, 9.00] |
| Odgrywanie ról | 6.35 (20 tur, 10 pytań)  95% CI [5.30, 7.35] |
| Nauki ścisłe | 6.40 (20 tur, 10 pytań)  95% CI [5.60, 7.15] |
| Piśmiennictwo | 7.20 (20 tur, 10 pytań)  95% CI [5.80, 8.50] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 8.15 (79 tur, 40 pytań)  95% CI [7.40, 8.80] |
| bez referencji | 7.14 (81 tur, 41 pytań)  95% CI [6.57, 7.68] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 2.76
- **task_completion**: 2.48
- **usefulness**: 1.52
- **polish**: 0.88

## Odsetek odpowiedzi w języku polskim

**90.0%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 144 | 90.0% |
| inny język | 3 | 1.9% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 10 | 6.2% |

Wykryte inne języki — eng_Latn: 2, eus_Latn: 1.

## Tury bez oceny

Brak.
