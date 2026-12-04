# Łodyga — wyniki (Łodyga 0.1)

- Model: polanka_3.7b_exp_260922_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261007T163834Z__polanka_3.7b_exp_260922_think__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.02**  (158 tur, 80 pytań; 95% CI [0.75, 1.30])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.09 (80 tur, 80 pytań)  95% CI [0.68, 1.56] |
| Tura 2 | 0.95 (78 tur, 78 pytań)  95% CI [0.68, 1.26] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.00 (20 tur, 10 pytań)  95% CI [0.00, 0.00] |
| Ekstrakcja | 0.35 (20 tur, 10 pytań)  95% CI [0.05, 0.70] |
| Humanistyka | 1.95 (20 tur, 10 pytań)  95% CI [1.35, 2.60] |
| Matematyka | 1.44 (18 tur, 10 pytań)  95% CI [0.65, 2.55] |
| Wnioskowanie | 1.10 (20 tur, 10 pytań)  95% CI [0.35, 2.20] |
| Odgrywanie ról | 1.40 (20 tur, 10 pytań)  95% CI [0.85, 2.05] |
| Nauki ścisłe | 0.10 (20 tur, 10 pytań)  95% CI [0.00, 0.25] |
| Piśmiennictwo | 1.85 (20 tur, 10 pytań)  95% CI [1.15, 2.60] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.68 (77 tur, 40 pytań)  95% CI [0.32, 1.11] |
| bez referencji | 1.35 (81 tur, 41 pytań)  95% CI [1.01, 1.70] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.37
- **task_completion**: 0.27
- **usefulness**: 0.10
- **polish**: 0.28

## Odsetek odpowiedzi w języku polskim

**84.2%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 133 | 84.2% |
| inny język | 13 | 8.2% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 3 | 1.9% |
| nierozstrzygnięte (pewność < 0.5) | 6 | 3.8% |

Wykryte inne języki — cmn_Hant: 1, eng_Latn: 12.

## Tury bez oceny

- invalid_json: 2
