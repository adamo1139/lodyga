# Łodyga — wyniki (Łodyga 0.1)

- Model: bielik_11b_v3.2_instruct · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261126T192210Z__bielik_11b_v3.2_instruct/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**7.37**  (160 tur, 80 pytań; 95% CI [6.90, 7.81])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 8.18 (80 tur, 80 pytań)  95% CI [7.61, 8.70] |
| Tura 2 | 6.56 (80 tur, 80 pytań)  95% CI [5.97, 7.14] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 6.55 (20 tur, 10 pytań)  95% CI [4.75, 8.25] |
| Ekstrakcja | 8.15 (20 tur, 10 pytań)  95% CI [6.95, 9.20] |
| Humanistyka | 7.60 (20 tur, 10 pytań)  95% CI [6.85, 8.30] |
| Matematyka | 9.40 (20 tur, 10 pytań)  95% CI [8.85, 9.85] |
| Wnioskowanie | 6.65 (20 tur, 10 pytań)  95% CI [5.20, 8.00] |
| Odgrywanie ról | 7.45 (20 tur, 10 pytań)  95% CI [6.05, 8.60] |
| Nauki ścisłe | 6.85 (20 tur, 10 pytań)  95% CI [6.00, 7.80] |
| Piśmiennictwo | 6.30 (20 tur, 10 pytań)  95% CI [5.40, 7.00] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 7.29 (79 tur, 40 pytań)  95% CI [6.49, 8.04] |
| bez referencji | 7.44 (81 tur, 41 pytań)  95% CI [6.96, 7.91] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 2.74
- **task_completion**: 2.26
- **usefulness**: 1.41
- **polish**: 0.96

## Odsetek odpowiedzi w języku polskim

**92.5%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 148 | 92.5% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 6 | 3.8% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 5 | 3.1% |

Wykryte inne języki — eus_Latn: 1.

## Tury bez oceny

Brak.
