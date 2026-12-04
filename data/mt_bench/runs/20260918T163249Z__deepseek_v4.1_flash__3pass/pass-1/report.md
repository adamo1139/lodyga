# Łodyga — wyniki (Łodyga 0.1)

- Model: deepseek_v4.1_flash · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260918T163249Z__deepseek_v4.1_flash__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**9.34**  (160 tur, 80 pytań; 95% CI [9.09, 9.56])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 9.65 (80 tur, 80 pytań)  95% CI [9.43, 9.82] |
| Tura 2 | 9.03 (80 tur, 80 pytań)  95% CI [8.59, 9.41] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 9.85 (20 tur, 10 pytań)  95% CI [9.65, 10.00] |
| Ekstrakcja | 9.20 (20 tur, 10 pytań)  95% CI [8.10, 9.85] |
| Humanistyka | 9.35 (20 tur, 10 pytań)  95% CI [8.80, 9.80] |
| Matematyka | 10.00 (20 tur, 10 pytań)  95% CI [10.00, 10.00] |
| Wnioskowanie | 9.70 (20 tur, 10 pytań)  95% CI [9.20, 10.00] |
| Odgrywanie ról | 9.50 (20 tur, 10 pytań)  95% CI [9.05, 9.85] |
| Nauki ścisłe | 8.50 (20 tur, 10 pytań)  95% CI [7.85, 9.15] |
| Piśmiennictwo | 8.60 (20 tur, 10 pytań)  95% CI [7.70, 9.45] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 9.52 (79 tur, 40 pytań)  95% CI [9.13, 9.82] |
| bez referencji | 9.16 (81 tur, 41 pytań)  95% CI [8.82, 9.47] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 3.64
- **task_completion**: 2.84
- **usefulness**: 1.88
- **polish**: 0.99

## Odsetek odpowiedzi w języku polskim

**90.0%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 144 | 90.0% |
| inny język | 2 | 1.2% |
| brak treści językowej (tabele, kod, liczby) | 7 | 4.4% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 7 | 4.4% |

Wykryte inne języki — eus_Latn: 1, fao_Latn: 1.

## Tury bez oceny

Brak.
