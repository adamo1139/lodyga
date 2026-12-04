# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_run15_v8_gbs16_ctx16k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261017T172114Z__poziomka_run15_v8_gbs16_ctx16k/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**2.31**  (160 tur, 80 pytań; 95% CI [1.91, 2.73])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 2.46 (80 tur, 80 pytań)  95% CI [1.93, 3.02] |
| Tura 2 | 2.15 (80 tur, 80 pytań)  95% CI [1.70, 2.61] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 1.05 (20 tur, 10 pytań)  95% CI [0.35, 2.05] |
| Ekstrakcja | 0.90 (20 tur, 10 pytań)  95% CI [0.50, 1.35] |
| Humanistyka | 3.25 (20 tur, 10 pytań)  95% CI [2.55, 3.90] |
| Matematyka | 1.25 (20 tur, 10 pytań)  95% CI [0.45, 2.25] |
| Wnioskowanie | 2.75 (20 tur, 10 pytań)  95% CI [1.75, 3.90] |
| Odgrywanie ról | 3.70 (20 tur, 10 pytań)  95% CI [2.45, 4.95] |
| Nauki ścisłe | 2.50 (20 tur, 10 pytań)  95% CI [1.50, 3.55] |
| Piśmiennictwo | 3.05 (20 tur, 10 pytań)  95% CI [1.90, 4.20] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.49 (79 tur, 40 pytań)  95% CI [1.01, 2.03] |
| bez referencji | 3.10 (81 tur, 41 pytań)  95% CI [2.57, 3.63] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.73
- **task_completion**: 0.67
- **usefulness**: 0.31
- **polish**: 0.60

## Odsetek odpowiedzi w języku polskim

**95.6%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 153 | 95.6% |
| inny język | 2 | 1.2% |
| brak treści językowej (tabele, kod, liczby) | 1 | 0.6% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 4 | 2.5% |

Wykryte inne języki — eng_Latn: 2.

## Tury bez oceny

Brak.
