# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_run16_kd_v8_rkl_k10_ctx16k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261019T120401Z__poziomka_run16_kd_v8_rkl_k10_ctx16k/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 156 · Tury bez oceny: 4

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**2.02**  (156 tur, 79 pytań; 95% CI [1.65, 2.40])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 2.42 (78 tur, 78 pytań)  95% CI [1.88, 3.01] |
| Tura 2 | 1.62 (78 tur, 78 pytań)  95% CI [1.27, 1.99] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 1.10 (20 tur, 10 pytań)  95% CI [0.30, 2.20] |
| Ekstrakcja | 0.75 (20 tur, 10 pytań)  95% CI [0.35, 1.15] |
| Humanistyka | 2.55 (20 tur, 10 pytań)  95% CI [1.65, 3.45] |
| Matematyka | 1.24 (17 tur, 9 pytań)  95% CI [0.59, 1.94] |
| Wnioskowanie | 1.80 (20 tur, 10 pytań)  95% CI [1.20, 2.60] |
| Odgrywanie ról | 3.55 (20 tur, 10 pytań)  95% CI [2.45, 4.70] |
| Nauki ścisłe | 2.26 (19 tur, 10 pytań)  95% CI [1.33, 3.26] |
| Piśmiennictwo | 2.80 (20 tur, 10 pytań)  95% CI [1.75, 3.85] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.24 (75 tur, 39 pytań)  95% CI [0.87, 1.66] |
| bez referencji | 2.74 (81 tur, 41 pytań)  95% CI [2.22, 3.27] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.62
- **task_completion**: 0.66
- **usefulness**: 0.22
- **polish**: 0.51

## Odsetek odpowiedzi w języku polskim

**98.1%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 153 | 98.1% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 2 | 1.3% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 1 | 0.6% |

## Tury bez oceny

- invalid_json: 4
