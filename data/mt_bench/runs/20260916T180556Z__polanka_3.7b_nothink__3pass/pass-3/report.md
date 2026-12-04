# Łodyga — wyniki (Łodyga 0.1)

- Model: polanka_3.7b_nothink · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260916T180556Z__polanka_3.7b_nothink__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.00**  (159 tur, 80 pytań; 95% CI [0.75, 1.28])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.30 (80 tur, 80 pytań)  95% CI [0.88, 1.79] |
| Tura 2 | 0.70 (79 tur, 79 pytań)  95% CI [0.48, 0.92] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.70 (20 tur, 10 pytań)  95% CI [0.10, 1.70] |
| Ekstrakcja | 0.40 (20 tur, 10 pytań)  95% CI [0.05, 0.85] |
| Humanistyka | 1.20 (20 tur, 10 pytań)  95% CI [0.45, 2.20] |
| Matematyka | 1.53 (19 tur, 10 pytań)  95% CI [0.67, 2.65] |
| Wnioskowanie | 0.95 (20 tur, 10 pytań)  95% CI [0.60, 1.40] |
| Odgrywanie ról | 1.20 (20 tur, 10 pytań)  95% CI [0.55, 1.90] |
| Nauki ścisłe | 0.40 (20 tur, 10 pytań)  95% CI [0.20, 0.65] |
| Piśmiennictwo | 1.65 (20 tur, 10 pytań)  95% CI [0.95, 2.50] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.86 (78 tur, 40 pytań)  95% CI [0.51, 1.27] |
| bez referencji | 1.14 (81 tur, 41 pytań)  95% CI [0.79, 1.52] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.34
- **task_completion**: 0.26
- **usefulness**: 0.08
- **polish**: 0.31

## Odsetek odpowiedzi w języku polskim

**88.1%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 140 | 88.1% |
| inny język | 3 | 1.9% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 9 | 5.7% |
| nierozstrzygnięte (pewność < 0.5) | 4 | 2.5% |

Wykryte inne języki — cmn_Hans: 1, eng_Latn: 1, hne_Deva: 1.

## Tury bez oceny

- invalid_json: 1
