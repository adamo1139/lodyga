# Łodyga — wyniki (Łodyga 0.1)

- Model: mistral_small_4_2603_think_rozum_pl · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261005T224106Z__mistral_small_4_2603_think_rozum_pl__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**7.88**  (160 tur, 80 pytań; 95% CI [7.44, 8.29])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 8.38 (80 tur, 80 pytań)  95% CI [7.90, 8.81] |
| Tura 2 | 7.38 (80 tur, 80 pytań)  95% CI [6.81, 7.92] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 7.75 (20 tur, 10 pytań)  95% CI [6.35, 9.00] |
| Ekstrakcja | 8.90 (20 tur, 10 pytań)  95% CI [7.55, 10.00] |
| Humanistyka | 7.10 (20 tur, 10 pytań)  95% CI [6.10, 8.05] |
| Matematyka | 9.55 (20 tur, 10 pytań)  95% CI [8.90, 10.00] |
| Wnioskowanie | 8.10 (20 tur, 10 pytań)  95% CI [6.40, 9.45] |
| Odgrywanie ról | 7.25 (20 tur, 10 pytań)  95% CI [6.40, 8.05] |
| Nauki ścisłe | 6.95 (20 tur, 10 pytań)  95% CI [6.30, 7.70] |
| Piśmiennictwo | 7.40 (20 tur, 10 pytań)  95% CI [6.30, 8.50] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 8.19 (79 tur, 40 pytań)  95% CI [7.46, 8.84] |
| bez referencji | 7.57 (81 tur, 41 pytań)  95% CI [7.06, 8.06] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 2.86
- **task_completion**: 2.51
- **usefulness**: 1.56
- **polish**: 0.95

## Odsetek odpowiedzi w języku polskim

**92.5%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 148 | 92.5% |
| inny język | 2 | 1.2% |
| brak treści językowej (tabele, kod, liczby) | 5 | 3.1% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 5 | 3.1% |

Wykryte inne języki — cmn_Hant: 1, eus_Latn: 1.

## Tury bez oceny

Brak.
