# Łodyga — wyniki (Łodyga 0.1)

- Model: gpt_oss_120b · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260918T141228Z__gpt_oss_120b__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**7.54**  (160 tur, 80 pytań; 95% CI [7.09, 7.98])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 7.99 (80 tur, 80 pytań)  95% CI [7.46, 8.47] |
| Tura 2 | 7.10 (80 tur, 80 pytań)  95% CI [6.58, 7.61] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 8.80 (20 tur, 10 pytań)  95% CI [8.05, 9.45] |
| Ekstrakcja | 8.45 (20 tur, 10 pytań)  95% CI [7.25, 9.55] |
| Humanistyka | 6.85 (20 tur, 10 pytań)  95% CI [6.15, 7.65] |
| Matematyka | 9.95 (20 tur, 10 pytań)  95% CI [9.85, 10.00] |
| Wnioskowanie | 7.45 (20 tur, 10 pytań)  95% CI [5.95, 8.70] |
| Odgrywanie ról | 5.95 (20 tur, 10 pytań)  95% CI [5.15, 6.70] |
| Nauki ścisłe | 6.35 (20 tur, 10 pytań)  95% CI [5.45, 7.30] |
| Piśmiennictwo | 6.55 (20 tur, 10 pytań)  95% CI [5.35, 7.75] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 8.32 (79 tur, 40 pytań)  95% CI [7.65, 8.92] |
| bez referencji | 6.79 (81 tur, 41 pytań)  95% CI [6.27, 7.31] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 2.69
- **task_completion**: 2.47
- **usefulness**: 1.49
- **polish**: 0.89

## Odsetek odpowiedzi w języku polskim

**88.8%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 142 | 88.8% |
| inny język | 5 | 3.1% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 10 | 6.2% |

Wykryte inne języki — eng_Latn: 3, eus_Latn: 1, fao_Latn: 1.

## Tury bez oceny

Brak.
