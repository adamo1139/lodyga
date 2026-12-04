# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_v11_iter_0000400_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260916T135240Z__poziomka_v11_iter_0000400_think__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.45**  (160 tur, 80 pytań; 95% CI [0.29, 0.64])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 0.56 (80 tur, 80 pytań)  95% CI [0.30, 0.90] |
| Tura 2 | 0.34 (80 tur, 80 pytań)  95% CI [0.21, 0.46] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.50 (20 tur, 10 pytań)  95% CI [0.00, 1.50] |
| Ekstrakcja | 0.15 (20 tur, 10 pytań)  95% CI [0.00, 0.35] |
| Humanistyka | 0.55 (20 tur, 10 pytań)  95% CI [0.25, 0.95] |
| Matematyka | 0.60 (20 tur, 10 pytań)  95% CI [0.25, 1.00] |
| Wnioskowanie | 0.40 (20 tur, 10 pytań)  95% CI [0.15, 0.75] |
| Odgrywanie ról | 0.45 (20 tur, 10 pytań)  95% CI [0.15, 0.80] |
| Nauki ścisłe | 0.15 (20 tur, 10 pytań)  95% CI [0.00, 0.40] |
| Piśmiennictwo | 0.80 (20 tur, 10 pytań)  95% CI [0.35, 1.40] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.43 (79 tur, 40 pytań)  95% CI [0.20, 0.74] |
| bez referencji | 0.47 (81 tur, 41 pytań)  95% CI [0.28, 0.68] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.16
- **task_completion**: 0.13
- **usefulness**: 0.02
- **polish**: 0.14

## Odsetek odpowiedzi w języku polskim

**63.1%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 101 | 63.1% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 52 | 32.5% |
| nierozstrzygnięte (pewność < 0.5) | 4 | 2.5% |

## Tury bez oceny

Brak.
