# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_10_07_sce_ctx16k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261007T124913Z__poziomka_instruct_2026_10_07_sce_ctx16k__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.79**  (160 tur, 80 pytań; 95% CI [1.44, 2.16])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 2.14 (80 tur, 80 pytań)  95% CI [1.66, 2.62] |
| Tura 2 | 1.44 (80 tur, 80 pytań)  95% CI [1.09, 1.82] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.20 (20 tur, 10 pytań)  95% CI [0.00, 0.40] |
| Ekstrakcja | 1.05 (20 tur, 10 pytań)  95% CI [0.60, 1.50] |
| Humanistyka | 2.60 (20 tur, 10 pytań)  95% CI [1.90, 3.35] |
| Matematyka | 0.50 (20 tur, 10 pytań)  95% CI [0.10, 1.05] |
| Wnioskowanie | 2.15 (20 tur, 10 pytań)  95% CI [1.20, 3.20] |
| Odgrywanie ról | 2.60 (20 tur, 10 pytań)  95% CI [1.65, 3.50] |
| Nauki ścisłe | 2.15 (20 tur, 10 pytań)  95% CI [1.15, 3.25] |
| Piśmiennictwo | 3.05 (20 tur, 10 pytań)  95% CI [2.15, 4.05] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.94 (79 tur, 40 pytań)  95% CI [0.58, 1.34] |
| bez referencji | 2.62 (81 tur, 41 pytań)  95% CI [2.16, 3.07] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.56
- **task_completion**: 0.49
- **usefulness**: 0.24
- **polish**: 0.49

## Odsetek odpowiedzi w języku polskim

**95.6%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 153 | 95.6% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 4 | 2.5% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 2 | 1.2% |

Wykryte inne języki — jpn_Jpan: 1.

## Tury bez oceny

Brak.
