# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_run24_v8_jakosc50_gbs16_ctx16k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261029T132509Z__poziomka_run24_v8_jakosc50_gbs16_ctx16k/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**2.24**  (160 tur, 80 pytań; 95% CI [1.86, 2.64])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 2.48 (80 tur, 80 pytań)  95% CI [1.99, 3.00] |
| Tura 2 | 2.00 (80 tur, 80 pytań)  95% CI [1.59, 2.45] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 1.05 (20 tur, 10 pytań)  95% CI [0.50, 1.70] |
| Ekstrakcja | 0.60 (20 tur, 10 pytań)  95% CI [0.25, 0.95] |
| Humanistyka | 3.40 (20 tur, 10 pytań)  95% CI [2.60, 4.10] |
| Matematyka | 1.90 (20 tur, 10 pytań)  95% CI [1.05, 2.85] |
| Wnioskowanie | 1.75 (20 tur, 10 pytań)  95% CI [0.90, 3.05] |
| Odgrywanie ról | 3.65 (20 tur, 10 pytań)  95% CI [2.75, 4.55] |
| Nauki ścisłe | 1.95 (20 tur, 10 pytań)  95% CI [1.30, 2.60] |
| Piśmiennictwo | 3.60 (20 tur, 10 pytań)  95% CI [2.60, 4.65] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.41 (79 tur, 40 pytań)  95% CI [1.01, 1.86] |
| bez referencji | 3.05 (81 tur, 41 pytań)  95% CI [2.55, 3.54] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.69
- **task_completion**: 0.61
- **usefulness**: 0.28
- **polish**: 0.66

## Odsetek odpowiedzi w języku polskim

**93.1%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 149 | 93.1% |
| inny język | 3 | 1.9% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 5 | 3.1% |

Wykryte inne języki — cmn_Hans: 2, cmn_Hant: 1.

## Tury bez oceny

Brak.
