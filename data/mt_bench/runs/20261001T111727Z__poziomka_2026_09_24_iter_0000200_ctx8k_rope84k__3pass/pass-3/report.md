# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_24_iter_0000200_ctx8k_rope84k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261001T111727Z__poziomka_2026_09_24_iter_0000200_ctx8k_rope84k__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.12**  (160 tur, 80 pytań; 95% CI [0.89, 1.39])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.34 (80 tur, 80 pytań)  95% CI [1.00, 1.70] |
| Tura 2 | 0.91 (80 tur, 80 pytań)  95% CI [0.61, 1.27] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.20 (20 tur, 10 pytań)  95% CI [0.00, 0.40] |
| Ekstrakcja | 0.60 (20 tur, 10 pytań)  95% CI [0.35, 0.85] |
| Humanistyka | 0.65 (20 tur, 10 pytań)  95% CI [0.35, 0.95] |
| Matematyka | 1.15 (20 tur, 10 pytań)  95% CI [0.50, 2.00] |
| Wnioskowanie | 1.75 (20 tur, 10 pytań)  95% CI [0.90, 2.80] |
| Odgrywanie ról | 1.45 (20 tur, 10 pytań)  95% CI [0.90, 1.95] |
| Nauki ścisłe | 0.90 (20 tur, 10 pytań)  95% CI [0.45, 1.40] |
| Piśmiennictwo | 2.30 (20 tur, 10 pytań)  95% CI [1.65, 2.95] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.94 (79 tur, 40 pytań)  95% CI [0.58, 1.34] |
| bez referencji | 1.31 (81 tur, 41 pytań)  95% CI [1.01, 1.62] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.37
- **task_completion**: 0.28
- **usefulness**: 0.07
- **polish**: 0.41

## Odsetek odpowiedzi w języku polskim

**91.2%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 146 | 91.2% |
| inny język | 2 | 1.2% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 9 | 5.6% |

Wykryte inne języki — cmn_Hant: 2.

## Tury bez oceny

Brak.
