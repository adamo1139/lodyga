# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_run10_v4_gbs16_ctx16k_think_fp005 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261010T104200Z__poziomka_run10_v4_gbs16_ctx16k_think_fp005/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 156 · Tury bez oceny: 4

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.03**  (156 tur, 80 pytań; 95% CI [0.80, 1.30])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.24 (78 tur, 78 pytań)  95% CI [0.86, 1.67] |
| Tura 2 | 0.82 (78 tur, 78 pytań)  95% CI [0.58, 1.10] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.53 (19 tur, 10 pytań)  95% CI [0.05, 1.17] |
| Ekstrakcja | 0.95 (20 tur, 10 pytań)  95% CI [0.30, 1.95] |
| Humanistyka | 0.90 (20 tur, 10 pytań)  95% CI [0.30, 1.55] |
| Matematyka | 0.83 (18 tur, 10 pytań)  95% CI [0.53, 1.11] |
| Wnioskowanie | 1.10 (20 tur, 10 pytań)  95% CI [0.50, 1.90] |
| Odgrywanie ról | 0.74 (19 tur, 10 pytań)  95% CI [0.30, 1.26] |
| Nauki ścisłe | 0.80 (20 tur, 10 pytań)  95% CI [0.40, 1.25] |
| Piśmiennictwo | 2.35 (20 tur, 10 pytań)  95% CI [1.60, 3.15] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.70 (76 tur, 40 pytań)  95% CI [0.46, 0.97] |
| bez referencji | 1.35 (80 tur, 41 pytań)  95% CI [0.96, 1.76] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.35
- **task_completion**: 0.24
- **usefulness**: 0.12
- **polish**: 0.33

## Odsetek odpowiedzi w języku polskim

**67.3%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 105 | 67.3% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 5 | 3.2% |
| pusta odpowiedź (model nic nie wygenerował) | 35 | 22.4% |
| nierozstrzygnięte (pewność < 0.5) | 11 | 7.1% |

## Tury bez oceny

- invalid_json: 4
