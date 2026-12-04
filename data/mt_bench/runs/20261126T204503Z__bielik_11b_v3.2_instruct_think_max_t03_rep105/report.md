# Łodyga — wyniki (Łodyga 0.1)

- Model: bielik_11b_v3.2_instruct_think_max_t03_rep105 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261126T204503Z__bielik_11b_v3.2_instruct_think_max_t03_rep105/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**7.35**  (160 tur, 80 pytań; 95% CI [6.86, 7.83])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 8.24 (80 tur, 80 pytań)  95% CI [7.76, 8.70] |
| Tura 2 | 6.46 (80 tur, 80 pytań)  95% CI [5.78, 7.12] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 7.50 (20 tur, 10 pytań)  95% CI [6.00, 8.80] |
| Ekstrakcja | 8.95 (20 tur, 10 pytań)  95% CI [7.85, 9.80] |
| Humanistyka | 6.35 (20 tur, 10 pytań)  95% CI [5.40, 7.25] |
| Matematyka | 9.55 (20 tur, 10 pytań)  95% CI [8.65, 10.00] |
| Wnioskowanie | 7.65 (20 tur, 10 pytań)  95% CI [6.20, 8.90] |
| Odgrywanie ról | 6.35 (20 tur, 10 pytań)  95% CI [4.90, 7.70] |
| Nauki ścisłe | 6.35 (20 tur, 10 pytań)  95% CI [5.85, 6.90] |
| Piśmiennictwo | 6.10 (20 tur, 10 pytań)  95% CI [4.75, 7.35] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 7.91 (79 tur, 40 pytań)  95% CI [7.15, 8.62] |
| bez referencji | 6.80 (81 tur, 41 pytań)  95% CI [6.23, 7.38] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 2.66
- **task_completion**: 2.39
- **usefulness**: 1.41
- **polish**: 0.89

## Odsetek odpowiedzi w języku polskim

**86.9%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 139 | 86.9% |
| inny język | 3 | 1.9% |
| brak treści językowej (tabele, kod, liczby) | 5 | 3.1% |
| pusta odpowiedź (model nic nie wygenerował) | 3 | 1.9% |
| nierozstrzygnięte (pewność < 0.5) | 10 | 6.2% |

Wykryte inne języki — eus_Latn: 1, fao_Latn: 1, mai_Deva: 1.

## Tury bez oceny

Brak.
