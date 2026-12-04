# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_10_07_sce_ctx16k_think_fp005 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261007T130627Z__poziomka_instruct_2026_10_07_sce_ctx16k_think_fp005/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.86**  (159 tur, 80 pytań; 95% CI [0.62, 1.12])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.16 (80 tur, 80 pytań)  95% CI [0.79, 1.57] |
| Tura 2 | 0.54 (79 tur, 79 pytań)  95% CI [0.34, 0.78] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.40 (20 tur, 10 pytań)  95% CI [0.00, 0.95] |
| Ekstrakcja | 0.70 (20 tur, 10 pytań)  95% CI [0.25, 1.20] |
| Humanistyka | 1.15 (20 tur, 10 pytań)  95% CI [0.50, 1.95] |
| Matematyka | 0.16 (19 tur, 10 pytań)  95% CI [0.00, 0.32] |
| Wnioskowanie | 0.75 (20 tur, 10 pytań)  95% CI [0.30, 1.35] |
| Odgrywanie ról | 1.75 (20 tur, 10 pytań)  95% CI [0.85, 2.75] |
| Nauki ścisłe | 0.35 (20 tur, 10 pytań)  95% CI [0.10, 0.65] |
| Piśmiennictwo | 1.55 (20 tur, 10 pytań)  95% CI [0.75, 2.50] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.41 (78 tur, 40 pytań)  95% CI [0.22, 0.64] |
| bez referencji | 1.28 (81 tur, 41 pytań)  95% CI [0.89, 1.71] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.31
- **task_completion**: 0.21
- **usefulness**: 0.09
- **polish**: 0.25

## Odsetek odpowiedzi w języku polskim

**65.4%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 104 | 65.4% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 44 | 27.7% |
| nierozstrzygnięte (pewność < 0.5) | 7 | 4.4% |

Wykryte inne języki — hne_Deva: 1.

## Tury bez oceny

- invalid_json: 1
