# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_run26_v8_jakosc50_gbs2_ctx16k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261029T133121Z__poziomka_run26_v8_jakosc50_gbs2_ctx16k/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**2.17**  (160 tur, 80 pytań; 95% CI [1.78, 2.58])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 2.39 (80 tur, 80 pytań)  95% CI [1.89, 2.91] |
| Tura 2 | 1.95 (80 tur, 80 pytań)  95% CI [1.52, 2.41] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.95 (20 tur, 10 pytań)  95% CI [0.45, 1.50] |
| Ekstrakcja | 0.80 (20 tur, 10 pytań)  95% CI [0.35, 1.40] |
| Humanistyka | 2.70 (20 tur, 10 pytań)  95% CI [1.70, 3.75] |
| Matematyka | 1.50 (20 tur, 10 pytań)  95% CI [0.90, 2.15] |
| Wnioskowanie | 2.45 (20 tur, 10 pytań)  95% CI [1.25, 3.85] |
| Odgrywanie ról | 3.70 (20 tur, 10 pytań)  95% CI [2.35, 4.90] |
| Nauki ścisłe | 1.75 (20 tur, 10 pytań)  95% CI [0.90, 2.75] |
| Piśmiennictwo | 3.50 (20 tur, 10 pytań)  95% CI [2.80, 4.10] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.32 (79 tur, 40 pytań)  95% CI [0.90, 1.81] |
| bez referencji | 3.00 (81 tur, 41 pytań)  95% CI [2.48, 3.52] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.69
- **task_completion**: 0.59
- **usefulness**: 0.28
- **polish**: 0.61

## Odsetek odpowiedzi w języku polskim

**88.1%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 141 | 88.1% |
| inny język | 3 | 1.9% |
| brak treści językowej (tabele, kod, liczby) | 5 | 3.1% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 11 | 6.9% |

Wykryte inne języki — fas_Arab: 1, tat_Cyrl: 2.

## Tury bez oceny

Brak.
