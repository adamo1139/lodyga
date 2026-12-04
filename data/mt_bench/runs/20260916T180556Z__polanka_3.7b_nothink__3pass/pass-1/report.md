# Łodyga — wyniki (Łodyga 0.1)

- Model: polanka_3.7b_nothink · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260916T180556Z__polanka_3.7b_nothink__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.87**  (158 tur, 80 pytań; 95% CI [0.70, 1.06])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 0.89 (79 tur, 79 pytań)  95% CI [0.65, 1.16] |
| Tura 2 | 0.86 (79 tur, 79 pytań)  95% CI [0.62, 1.11] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.25 (20 tur, 10 pytań)  95% CI [0.00, 0.60] |
| Ekstrakcja | 0.70 (20 tur, 10 pytań)  95% CI [0.30, 1.30] |
| Humanistyka | 0.90 (20 tur, 10 pytań)  95% CI [0.35, 1.50] |
| Matematyka | 1.06 (18 tur, 10 pytań)  95% CI [0.79, 1.35] |
| Wnioskowanie | 1.05 (20 tur, 10 pytań)  95% CI [0.55, 1.60] |
| Odgrywanie ról | 1.15 (20 tur, 10 pytań)  95% CI [0.85, 1.45] |
| Nauki ścisłe | 0.40 (20 tur, 10 pytań)  95% CI [0.15, 0.75] |
| Piśmiennictwo | 1.50 (20 tur, 10 pytań)  95% CI [0.90, 2.20] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.69 (77 tur, 40 pytań)  95% CI [0.47, 0.93] |
| bez referencji | 1.05 (81 tur, 41 pytań)  95% CI [0.80, 1.32] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.27
- **task_completion**: 0.23
- **usefulness**: 0.06
- **polish**: 0.31

## Odsetek odpowiedzi w języku polskim

**87.3%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 138 | 87.3% |
| inny język | 4 | 2.5% |
| brak treści językowej (tabele, kod, liczby) | 4 | 2.5% |
| pusta odpowiedź (model nic nie wygenerował) | 8 | 5.1% |
| nierozstrzygnięte (pewność < 0.5) | 4 | 2.5% |

Wykryte inne języki — eng_Latn: 3, smo_Latn: 1.

## Tury bez oceny

- invalid_json: 2
