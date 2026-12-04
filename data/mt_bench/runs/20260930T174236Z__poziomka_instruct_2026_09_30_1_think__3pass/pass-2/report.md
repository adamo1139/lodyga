# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_1_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260930T174236Z__poziomka_instruct_2026_09_30_1_think__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.22**  (158 tur, 80 pytań; 95% CI [0.94, 1.51])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.57 (80 tur, 80 pytań)  95% CI [1.11, 2.08] |
| Tura 2 | 0.85 (78 tur, 78 pytań)  95% CI [0.56, 1.17] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.58 (19 tur, 10 pytań)  95% CI [0.00, 1.67] |
| Ekstrakcja | 0.95 (20 tur, 10 pytań)  95% CI [0.60, 1.35] |
| Humanistyka | 1.25 (20 tur, 10 pytań)  95% CI [0.65, 1.90] |
| Matematyka | 0.95 (20 tur, 10 pytań)  95% CI [0.20, 1.95] |
| Wnioskowanie | 0.65 (20 tur, 10 pytań)  95% CI [0.35, 1.00] |
| Odgrywanie ról | 2.11 (19 tur, 10 pytań)  95% CI [1.18, 3.15] |
| Nauki ścisłe | 1.20 (20 tur, 10 pytań)  95% CI [0.60, 1.80] |
| Piśmiennictwo | 2.05 (20 tur, 10 pytań)  95% CI [1.30, 2.90] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.78 (78 tur, 40 pytań)  95% CI [0.45, 1.19] |
| bez referencji | 1.64 (80 tur, 41 pytań)  95% CI [1.26, 2.05] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.44
- **task_completion**: 0.37
- **usefulness**: 0.13
- **polish**: 0.27

## Odsetek odpowiedzi w języku polskim

**81.6%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 129 | 81.6% |
| inny język | 2 | 1.3% |
| brak treści językowej (tabele, kod, liczby) | 2 | 1.3% |
| pusta odpowiedź (model nic nie wygenerował) | 20 | 12.7% |
| nierozstrzygnięte (pewność < 0.5) | 5 | 3.2% |

Wykryte inne języki — cmn_Hant: 2.

## Tury bez oceny

- invalid_json: 2
