# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_run24_v8_jakosc50_gbs16_ctx16k_t08 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261029T130243Z__poziomka_run24_v8_jakosc50_gbs16_ctx16k_t08/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**2.27**  (160 tur, 80 pytań; 95% CI [1.89, 2.67])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 2.64 (80 tur, 80 pytań)  95% CI [2.09, 3.24] |
| Tura 2 | 1.91 (80 tur, 80 pytań)  95% CI [1.52, 2.33] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.70 (20 tur, 10 pytań)  95% CI [0.35, 1.05] |
| Ekstrakcja | 1.20 (20 tur, 10 pytań)  95% CI [0.40, 2.15] |
| Humanistyka | 2.60 (20 tur, 10 pytań)  95% CI [2.00, 3.20] |
| Matematyka | 2.30 (20 tur, 10 pytań)  95% CI [1.40, 3.35] |
| Wnioskowanie | 2.20 (20 tur, 10 pytań)  95% CI [1.15, 3.50] |
| Odgrywanie ról | 3.15 (20 tur, 10 pytań)  95% CI [1.95, 4.35] |
| Nauki ścisłe | 2.40 (20 tur, 10 pytań)  95% CI [1.45, 3.35] |
| Piśmiennictwo | 3.65 (20 tur, 10 pytań)  95% CI [2.85, 4.55] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.59 (79 tur, 40 pytań)  95% CI [1.14, 2.11] |
| bez referencji | 2.94 (81 tur, 41 pytań)  95% CI [2.44, 3.44] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.70
- **task_completion**: 0.61
- **usefulness**: 0.30
- **polish**: 0.66

## Odsetek odpowiedzi w języku polskim

**90.6%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 145 | 90.6% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 4 | 2.5% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 10 | 6.2% |

Wykryte inne języki — hin_Deva: 1.

## Tury bez oceny

Brak.
