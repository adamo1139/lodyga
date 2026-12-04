# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_24_iter_0000200_ctx8k_rope84k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261001T111727Z__poziomka_2026_09_24_iter_0000200_ctx8k_rope84k__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.07**  (160 tur, 80 pytań; 95% CI [0.81, 1.36])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.40 (80 tur, 80 pytań)  95% CI [0.95, 1.89] |
| Tura 2 | 0.75 (80 tur, 80 pytań)  95% CI [0.53, 1.00] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.05 (20 tur, 10 pytań)  95% CI [0.00, 0.15] |
| Ekstrakcja | 0.90 (20 tur, 10 pytań)  95% CI [0.15, 1.85] |
| Humanistyka | 0.90 (20 tur, 10 pytań)  95% CI [0.40, 1.50] |
| Matematyka | 1.20 (20 tur, 10 pytań)  95% CI [0.65, 1.85] |
| Wnioskowanie | 1.65 (20 tur, 10 pytań)  95% CI [0.85, 2.70] |
| Odgrywanie ról | 1.30 (20 tur, 10 pytań)  95% CI [0.70, 2.00] |
| Nauki ścisłe | 0.50 (20 tur, 10 pytań)  95% CI [0.10, 1.05] |
| Piśmiennictwo | 2.10 (20 tur, 10 pytań)  95% CI [1.30, 2.95] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.96 (79 tur, 40 pytań)  95% CI [0.59, 1.38] |
| bez referencji | 1.19 (81 tur, 41 pytań)  95% CI [0.83, 1.57] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.41
- **task_completion**: 0.28
- **usefulness**: 0.09
- **polish**: 0.29

## Odsetek odpowiedzi w języku polskim

**95.6%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 153 | 95.6% |
| inny język | 2 | 1.2% |
| brak treści językowej (tabele, kod, liczby) | 2 | 1.2% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 3 | 1.9% |

Wykryte inne języki — cmn_Hant: 2.

## Tury bez oceny

Brak.
