# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_run25_v8_jakosc50_gbs4_ctx16k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261029T131741Z__poziomka_run25_v8_jakosc50_gbs4_ctx16k/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**2.21**  (160 tur, 80 pytań; 95% CI [1.86, 2.58])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 2.41 (80 tur, 80 pytań)  95% CI [1.91, 2.94] |
| Tura 2 | 2.01 (80 tur, 80 pytań)  95% CI [1.62, 2.44] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.70 (20 tur, 10 pytań)  95% CI [0.40, 0.95] |
| Ekstrakcja | 0.80 (20 tur, 10 pytań)  95% CI [0.50, 1.15] |
| Humanistyka | 3.30 (20 tur, 10 pytań)  95% CI [2.40, 4.05] |
| Matematyka | 1.25 (20 tur, 10 pytań)  95% CI [1.00, 1.50] |
| Wnioskowanie | 2.40 (20 tur, 10 pytań)  95% CI [1.35, 3.65] |
| Odgrywanie ról | 3.90 (20 tur, 10 pytań)  95% CI [2.90, 4.80] |
| Nauki ścisłe | 2.15 (20 tur, 10 pytań)  95% CI [1.65, 2.65] |
| Piśmiennictwo | 3.20 (20 tur, 10 pytań)  95% CI [2.45, 4.00] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.32 (79 tur, 40 pytań)  95% CI [0.99, 1.73] |
| bez referencji | 3.09 (81 tur, 41 pytań)  95% CI [2.63, 3.54] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.72
- **task_completion**: 0.63
- **usefulness**: 0.24
- **polish**: 0.62

## Odsetek odpowiedzi w języku polskim

**88.1%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 141 | 88.1% |
| inny język | 6 | 3.8% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 10 | 6.2% |

Wykryte inne języki — cmn_Hans: 2, eng_Latn: 1, fas_Arab: 2, slv_Latn: 1.

## Tury bez oceny

Brak.
