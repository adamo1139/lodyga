# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_24_iter_0000300_ctx16k_rope640k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261001T121809Z__poziomka_2026_09_24_iter_0000300_ctx16k_rope640k__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.61**  (160 tur, 80 pytań; 95% CI [0.44, 0.78])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 0.76 (80 tur, 80 pytań)  95% CI [0.54, 1.00] |
| Tura 2 | 0.45 (80 tur, 80 pytań)  95% CI [0.29, 0.62] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.10 (20 tur, 10 pytań)  95% CI [0.00, 0.25] |
| Ekstrakcja | 0.25 (20 tur, 10 pytań)  95% CI [0.00, 0.55] |
| Humanistyka | 0.40 (20 tur, 10 pytań)  95% CI [0.10, 0.70] |
| Matematyka | 0.45 (20 tur, 10 pytań)  95% CI [0.15, 0.80] |
| Wnioskowanie | 0.55 (20 tur, 10 pytań)  95% CI [0.25, 0.90] |
| Odgrywanie ról | 1.00 (20 tur, 10 pytań)  95% CI [0.50, 1.50] |
| Nauki ścisłe | 0.45 (20 tur, 10 pytań)  95% CI [0.15, 0.90] |
| Piśmiennictwo | 1.65 (20 tur, 10 pytań)  95% CI [1.05, 2.25] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.34 (79 tur, 40 pytań)  95% CI [0.19, 0.50] |
| bez referencji | 0.86 (81 tur, 41 pytań)  95% CI [0.59, 1.15] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.23
- **task_completion**: 0.17
- **usefulness**: 0.03
- **polish**: 0.17

## Odsetek odpowiedzi w języku polskim

**93.1%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 149 | 93.1% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 5 | 3.1% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 5 | 3.1% |

Wykryte inne języki — xho_Latn: 1.

## Tury bez oceny

Brak.
