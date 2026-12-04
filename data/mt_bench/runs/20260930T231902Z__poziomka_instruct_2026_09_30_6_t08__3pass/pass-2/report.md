# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_6_t08 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260930T231902Z__poziomka_instruct_2026_09_30_6_t08__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.61**  (158 tur, 80 pytań; 95% CI [1.29, 1.97])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.85 (79 tur, 79 pytań)  95% CI [1.39, 2.33] |
| Tura 2 | 1.38 (79 tur, 79 pytań)  95% CI [1.00, 1.78] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.45 (20 tur, 10 pytań)  95% CI [0.10, 0.85] |
| Ekstrakcja | 0.60 (20 tur, 10 pytań)  95% CI [0.25, 0.95] |
| Humanistyka | 2.45 (20 tur, 10 pytań)  95% CI [1.30, 3.65] |
| Matematyka | 1.17 (18 tur, 10 pytań)  95% CI [0.29, 2.37] |
| Wnioskowanie | 1.40 (20 tur, 10 pytań)  95% CI [0.80, 2.10] |
| Odgrywanie ról | 2.25 (20 tur, 10 pytań)  95% CI [1.10, 3.40] |
| Nauki ścisłe | 1.85 (20 tur, 10 pytań)  95% CI [1.35, 2.35] |
| Piśmiennictwo | 2.70 (20 tur, 10 pytań)  95% CI [2.00, 3.45] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.96 (77 tur, 40 pytań)  95% CI [0.63, 1.34] |
| bez referencji | 2.23 (81 tur, 41 pytań)  95% CI [1.75, 2.73] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.53
- **task_completion**: 0.50
- **usefulness**: 0.20
- **polish**: 0.38

## Odsetek odpowiedzi w języku polskim

**94.3%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 149 | 94.3% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 1 | 0.6% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 7 | 4.4% |

Wykryte inne języki — deu_Latn: 1.

## Tury bez oceny

- invalid_json: 2
