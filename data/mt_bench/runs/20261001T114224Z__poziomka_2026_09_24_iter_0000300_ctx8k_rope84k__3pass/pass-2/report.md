# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_24_iter_0000300_ctx8k_rope84k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261001T114224Z__poziomka_2026_09_24_iter_0000300_ctx8k_rope84k__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.88**  (160 tur, 80 pytań; 95% CI [0.62, 1.16])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 0.97 (80 tur, 80 pytań)  95% CI [0.64, 1.38] |
| Tura 2 | 0.78 (80 tur, 80 pytań)  95% CI [0.50, 1.12] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.20 (20 tur, 10 pytań)  95% CI [0.00, 0.40] |
| Ekstrakcja | 0.30 (20 tur, 10 pytań)  95% CI [0.05, 0.60] |
| Humanistyka | 0.65 (20 tur, 10 pytań)  95% CI [0.20, 1.25] |
| Matematyka | 1.75 (20 tur, 10 pytań)  95% CI [0.75, 2.95] |
| Wnioskowanie | 1.30 (20 tur, 10 pytań)  95% CI [0.40, 2.60] |
| Odgrywanie ról | 0.70 (20 tur, 10 pytań)  95% CI [0.40, 1.00] |
| Nauki ścisłe | 0.35 (20 tur, 10 pytań)  95% CI [0.10, 0.60] |
| Piśmiennictwo | 1.75 (20 tur, 10 pytań)  95% CI [1.10, 2.50] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.92 (79 tur, 40 pytań)  95% CI [0.52, 1.43] |
| bez referencji | 0.83 (81 tur, 41 pytań)  95% CI [0.56, 1.14] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.28
- **task_completion**: 0.26
- **usefulness**: 0.04
- **polish**: 0.29

## Odsetek odpowiedzi w języku polskim

**90.0%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 144 | 90.0% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 4 | 2.5% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 11 | 6.9% |

Wykryte inne języki — cmn_Hant: 1.

## Tury bez oceny

Brak.
