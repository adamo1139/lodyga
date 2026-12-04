# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_21_iter_0000535_ctx16k_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260924T231852Z__poziomka_2026_09_21_iter_0000535_ctx16k_think__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.17**  (160 tur, 80 pytań; 95% CI [0.06, 0.33])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 0.25 (80 tur, 80 pytań)  95% CI [0.05, 0.56] |
| Tura 2 | 0.09 (80 tur, 80 pytań)  95% CI [0.03, 0.15] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.50 (20 tur, 10 pytań)  95% CI [0.00, 1.50] |
| Ekstrakcja | 0.10 (20 tur, 10 pytań)  95% CI [0.00, 0.25] |
| Humanistyka | 0.00 (20 tur, 10 pytań)  95% CI [0.00, 0.00] |
| Matematyka | 0.10 (20 tur, 10 pytań)  95% CI [0.00, 0.25] |
| Wnioskowanie | 0.05 (20 tur, 10 pytań)  95% CI [0.00, 0.15] |
| Odgrywanie ról | 0.05 (20 tur, 10 pytań)  95% CI [0.00, 0.15] |
| Nauki ścisłe | 0.05 (20 tur, 10 pytań)  95% CI [0.00, 0.15] |
| Piśmiennictwo | 0.50 (20 tur, 10 pytań)  95% CI [0.10, 1.05] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.19 (79 tur, 40 pytań)  95% CI [0.03, 0.47] |
| bez referencji | 0.15 (81 tur, 41 pytań)  95% CI [0.04, 0.30] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.08
- **task_completion**: 0.04
- **usefulness**: 0.02
- **polish**: 0.03

## Odsetek odpowiedzi w języku polskim

**45.0%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 72 | 45.0% |
| inny język | 5 | 3.1% |
| brak treści językowej (tabele, kod, liczby) | 8 | 5.0% |
| pusta odpowiedź (model nic nie wygenerował) | 64 | 40.0% |
| nierozstrzygnięte (pewność < 0.5) | 11 | 6.9% |

Wykryte inne języki — cmn_Hans: 1, cmn_Hant: 1, nld_Latn: 1, srp_Latn: 2.

## Tury bez oceny

Brak.
