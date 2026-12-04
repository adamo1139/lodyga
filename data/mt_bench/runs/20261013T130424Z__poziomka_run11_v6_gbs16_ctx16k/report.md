# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_run11_v6_gbs16_ctx16k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261013T130424Z__poziomka_run11_v6_gbs16_ctx16k/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**2.16**  (158 tur, 80 pytań; 95% CI [1.76, 2.56])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 2.47 (79 tur, 79 pytań)  95% CI [1.87, 3.10] |
| Tura 2 | 1.85 (79 tur, 79 pytań)  95% CI [1.46, 2.28] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 1.05 (20 tur, 10 pytań)  95% CI [0.25, 2.15] |
| Ekstrakcja | 0.45 (20 tur, 10 pytań)  95% CI [0.30, 0.60] |
| Humanistyka | 3.05 (20 tur, 10 pytań)  95% CI [2.25, 3.95] |
| Matematyka | 2.26 (19 tur, 10 pytań)  95% CI [1.20, 3.45] |
| Wnioskowanie | 2.40 (20 tur, 10 pytań)  95% CI [1.25, 3.70] |
| Odgrywanie ról | 3.32 (19 tur, 10 pytań)  95% CI [2.17, 4.35] |
| Nauki ścisłe | 1.85 (20 tur, 10 pytań)  95% CI [1.15, 2.70] |
| Piśmiennictwo | 2.95 (20 tur, 10 pytań)  95% CI [2.10, 3.85] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.63 (78 tur, 40 pytań)  95% CI [1.11, 2.18] |
| bez referencji | 2.67 (80 tur, 41 pytań)  95% CI [2.16, 3.18] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.63
- **task_completion**: 0.63
- **usefulness**: 0.30
- **polish**: 0.59

## Odsetek odpowiedzi w języku polskim

**89.2%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 141 | 89.2% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 4 | 2.5% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 12 | 7.6% |

Wykryte inne języki — lvs_Latn: 1.

## Tury bez oceny

- invalid_json: 2
