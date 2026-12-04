# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_1 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260930T173740Z__poziomka_instruct_2026_09_30_1__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.41**  (158 tur, 80 pytań; 95% CI [1.11, 1.74])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.63 (79 tur, 79 pytań)  95% CI [1.18, 2.14] |
| Tura 2 | 1.19 (79 tur, 79 pytań)  95% CI [0.89, 1.53] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.60 (20 tur, 10 pytań)  95% CI [0.15, 1.20] |
| Ekstrakcja | 0.95 (20 tur, 10 pytań)  95% CI [0.50, 1.40] |
| Humanistyka | 1.40 (20 tur, 10 pytań)  95% CI [0.80, 2.15] |
| Matematyka | 1.22 (18 tur, 10 pytań)  95% CI [0.39, 2.57] |
| Wnioskowanie | 1.55 (20 tur, 10 pytań)  95% CI [0.80, 2.55] |
| Odgrywanie ról | 2.20 (20 tur, 10 pytań)  95% CI [0.95, 3.45] |
| Nauki ścisłe | 1.45 (20 tur, 10 pytań)  95% CI [0.90, 2.10] |
| Piśmiennictwo | 1.90 (20 tur, 10 pytań)  95% CI [1.15, 2.90] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.03 (77 tur, 40 pytań)  95% CI [0.66, 1.46] |
| bez referencji | 1.78 (81 tur, 41 pytań)  95% CI [1.35, 2.22] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.48
- **task_completion**: 0.38
- **usefulness**: 0.12
- **polish**: 0.43

## Odsetek odpowiedzi w języku polskim

**93.7%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 148 | 93.7% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 1 | 0.6% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 8 | 5.1% |

Wykryte inne języki — deu_Latn: 1.

## Tury bez oceny

- invalid_json: 2
