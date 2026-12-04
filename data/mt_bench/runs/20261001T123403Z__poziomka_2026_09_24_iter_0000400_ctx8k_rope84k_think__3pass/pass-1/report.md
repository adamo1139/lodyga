# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_24_iter_0000400_ctx8k_rope84k_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261001T123403Z__poziomka_2026_09_24_iter_0000400_ctx8k_rope84k_think__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.97**  (160 tur, 80 pytań; 95% CI [0.71, 1.27])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.38 (80 tur, 80 pytań)  95% CI [0.95, 1.86] |
| Tura 2 | 0.57 (80 tur, 80 pytań)  95% CI [0.35, 0.85] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.10 (20 tur, 10 pytań)  95% CI [0.00, 0.25] |
| Ekstrakcja | 0.35 (20 tur, 10 pytań)  95% CI [0.00, 0.80] |
| Humanistyka | 0.80 (20 tur, 10 pytań)  95% CI [0.35, 1.40] |
| Matematyka | 0.70 (20 tur, 10 pytań)  95% CI [0.20, 1.30] |
| Wnioskowanie | 1.15 (20 tur, 10 pytań)  95% CI [0.25, 2.25] |
| Odgrywanie ról | 1.40 (20 tur, 10 pytań)  95% CI [0.70, 2.15] |
| Nauki ścisłe | 0.95 (20 tur, 10 pytań)  95% CI [0.50, 1.40] |
| Piśmiennictwo | 2.35 (20 tur, 10 pytań)  95% CI [1.40, 3.40] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.63 (79 tur, 40 pytań)  95% CI [0.33, 1.00] |
| bez referencji | 1.31 (81 tur, 41 pytań)  95% CI [0.92, 1.73] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.34
- **task_completion**: 0.33
- **usefulness**: 0.08
- **polish**: 0.23

## Odsetek odpowiedzi w języku polskim

**82.5%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 132 | 82.5% |
| inny język | 4 | 2.5% |
| brak treści językowej (tabele, kod, liczby) | 5 | 3.1% |
| pusta odpowiedź (model nic nie wygenerował) | 16 | 10.0% |
| nierozstrzygnięte (pewność < 0.5) | 3 | 1.9% |

Wykryte inne języki — cmn_Hans: 1, deu_Latn: 1, scn_Latn: 2.

## Tury bez oceny

Brak.
