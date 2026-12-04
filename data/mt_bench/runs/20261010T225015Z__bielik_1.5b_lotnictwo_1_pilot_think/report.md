# Łodyga — wyniki (Łodyga 0.1)

- Model: bielik_1.5b_lotnictwo_1_pilot_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261010T225015Z__bielik_1.5b_lotnictwo_1_pilot_think/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 157 · Tury bez oceny: 3

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**2.73**  (157 tur, 80 pytań; 95% CI [2.32, 3.15])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 3.27 (79 tur, 79 pytań)  95% CI [2.66, 3.90] |
| Tura 2 | 2.18 (78 tur, 78 pytań)  95% CI [1.81, 2.59] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 1.35 (20 tur, 10 pytań)  95% CI [0.55, 2.15] |
| Ekstrakcja | 3.40 (20 tur, 10 pytań)  95% CI [1.95, 4.80] |
| Humanistyka | 2.85 (20 tur, 10 pytań)  95% CI [1.75, 3.95] |
| Matematyka | 3.61 (18 tur, 10 pytań)  95% CI [2.10, 5.16] |
| Wnioskowanie | 2.45 (20 tur, 10 pytań)  95% CI [1.85, 3.15] |
| Odgrywanie ról | 3.32 (19 tur, 10 pytań)  95% CI [2.20, 4.45] |
| Nauki ścisłe | 2.35 (20 tur, 10 pytań)  95% CI [1.55, 3.10] |
| Piśmiennictwo | 2.60 (20 tur, 10 pytań)  95% CI [1.75, 3.70] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 2.35 (77 tur, 40 pytań)  95% CI [1.76, 2.97] |
| bez referencji | 3.09 (80 tur, 41 pytań)  95% CI [2.57, 3.62] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.91
- **task_completion**: 0.90
- **usefulness**: 0.39
- **polish**: 0.52

## Odsetek odpowiedzi w języku polskim

**91.7%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 144 | 91.7% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 2 | 1.3% |
| pusta odpowiedź (model nic nie wygenerował) | 9 | 5.7% |
| nierozstrzygnięte (pewność < 0.5) | 2 | 1.3% |

## Tury bez oceny

- invalid_json: 3
