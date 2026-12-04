# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_run24_v8_jakosc50_gbs16_ctx16k_t08 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261029T130314Z__poziomka_run24_v8_jakosc50_gbs16_ctx16k_t08/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**2.37**  (160 tur, 80 pytań; 95% CI [2.01, 2.74])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 2.52 (80 tur, 80 pytań)  95% CI [1.98, 3.09] |
| Tura 2 | 2.21 (80 tur, 80 pytań)  95% CI [1.81, 2.65] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.80 (20 tur, 10 pytań)  95% CI [0.40, 1.20] |
| Ekstrakcja | 1.30 (20 tur, 10 pytań)  95% CI [0.60, 2.20] |
| Humanistyka | 3.50 (20 tur, 10 pytań)  95% CI [2.90, 4.15] |
| Matematyka | 2.45 (20 tur, 10 pytań)  95% CI [1.60, 3.45] |
| Wnioskowanie | 1.75 (20 tur, 10 pytań)  95% CI [1.25, 2.40] |
| Odgrywanie ról | 3.50 (20 tur, 10 pytań)  95% CI [2.50, 4.55] |
| Nauki ścisłe | 2.15 (20 tur, 10 pytań)  95% CI [1.35, 2.90] |
| Piśmiennictwo | 3.50 (20 tur, 10 pytań)  95% CI [2.30, 4.70] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.52 (79 tur, 40 pytań)  95% CI [1.17, 1.91] |
| bez referencji | 3.20 (81 tur, 41 pytań)  95% CI [2.69, 3.70] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.79
- **task_completion**: 0.61
- **usefulness**: 0.29
- **polish**: 0.68

## Odsetek odpowiedzi w języku polskim

**89.4%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 143 | 89.4% |
| inny język | 4 | 2.5% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 10 | 6.2% |

Wykryte inne języki — fas_Arab: 2, hin_Deva: 1, slv_Latn: 1.

## Tury bez oceny

Brak.
