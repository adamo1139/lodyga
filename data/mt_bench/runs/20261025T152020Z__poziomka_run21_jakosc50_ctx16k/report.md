# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_run21_jakosc50_ctx16k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261025T152020Z__poziomka_run21_jakosc50_ctx16k/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.96**  (158 tur, 80 pytań; 95% CI [1.60, 2.34])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 2.14 (79 tur, 79 pytań)  95% CI [1.68, 2.62] |
| Tura 2 | 1.77 (79 tur, 79 pytań)  95% CI [1.37, 2.23] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.45 (20 tur, 10 pytań)  95% CI [0.10, 0.85] |
| Ekstrakcja | 0.65 (20 tur, 10 pytań)  95% CI [0.30, 1.15] |
| Humanistyka | 2.25 (20 tur, 10 pytań)  95% CI [1.50, 3.15] |
| Matematyka | 1.22 (18 tur, 10 pytań)  95% CI [0.50, 2.16] |
| Wnioskowanie | 2.05 (20 tur, 10 pytań)  95% CI [1.50, 2.70] |
| Odgrywanie ról | 3.55 (20 tur, 10 pytań)  95% CI [2.30, 4.70] |
| Nauki ścisłe | 2.25 (20 tur, 10 pytań)  95% CI [1.30, 3.25] |
| Piśmiennictwo | 3.15 (20 tur, 10 pytań)  95% CI [2.30, 4.05] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.14 (77 tur, 40 pytań)  95% CI [0.81, 1.50] |
| bez referencji | 2.73 (81 tur, 41 pytań)  95% CI [2.21, 3.25] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.68
- **task_completion**: 0.54
- **usefulness**: 0.21
- **polish**: 0.53

## Odsetek odpowiedzi w języku polskim

**95.6%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 151 | 95.6% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 6 | 3.8% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 0 | 0.0% |

Wykryte inne języki — deu_Latn: 1.

## Tury bez oceny

- invalid_json: 2
