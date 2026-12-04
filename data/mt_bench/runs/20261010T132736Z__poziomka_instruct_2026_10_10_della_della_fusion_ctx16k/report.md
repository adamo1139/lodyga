# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_10_10_della_della_fusion_ctx16k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261010T132736Z__poziomka_instruct_2026_10_10_della_della_fusion_ctx16k/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.94**  (158 tur, 80 pytań; 95% CI [1.55, 2.34])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 2.08 (80 tur, 80 pytań)  95% CI [1.56, 2.61] |
| Tura 2 | 1.81 (78 tur, 78 pytań)  95% CI [1.38, 2.28] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.20 (20 tur, 10 pytań)  95% CI [0.00, 0.40] |
| Ekstrakcja | 0.90 (20 tur, 10 pytań)  95% CI [0.40, 1.60] |
| Humanistyka | 3.00 (20 tur, 10 pytań)  95% CI [2.10, 3.90] |
| Matematyka | 1.68 (19 tur, 10 pytań)  95% CI [0.42, 3.22] |
| Wnioskowanie | 1.30 (20 tur, 10 pytań)  95% CI [0.65, 1.95] |
| Odgrywanie ról | 3.37 (19 tur, 10 pytań)  95% CI [2.24, 4.37] |
| Nauki ścisłe | 2.05 (20 tur, 10 pytań)  95% CI [1.05, 3.10] |
| Piśmiennictwo | 3.10 (20 tur, 10 pytań)  95% CI [2.50, 3.70] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.00 (78 tur, 40 pytań)  95% CI [0.58, 1.51] |
| bez referencji | 2.86 (80 tur, 41 pytań)  95% CI [2.39, 3.33] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.66
- **task_completion**: 0.54
- **usefulness**: 0.29
- **polish**: 0.45

## Odsetek odpowiedzi w języku polskim

**96.2%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 152 | 96.2% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 4 | 2.5% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 2 | 1.3% |

## Tury bez oceny

- invalid_json: 2
