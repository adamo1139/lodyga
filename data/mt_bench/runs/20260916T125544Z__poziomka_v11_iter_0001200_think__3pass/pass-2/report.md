# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_v11_iter_0001200_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260916T125544Z__poziomka_v11_iter_0001200_think__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.47**  (158 tur, 80 pytań; 95% CI [0.30, 0.67])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 0.56 (80 tur, 80 pytań)  95% CI [0.26, 0.93] |
| Tura 2 | 0.38 (78 tur, 78 pytań)  95% CI [0.22, 0.58] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.00 (20 tur, 10 pytań)  95% CI [0.00, 0.00] |
| Ekstrakcja | 0.55 (20 tur, 10 pytań)  95% CI [0.00, 1.55] |
| Humanistyka | 0.75 (20 tur, 10 pytań)  95% CI [0.25, 1.30] |
| Matematyka | 0.47 (19 tur, 10 pytań)  95% CI [0.20, 0.79] |
| Wnioskowanie | 0.21 (19 tur, 10 pytań)  95% CI [0.00, 0.55] |
| Odgrywanie ról | 0.70 (20 tur, 10 pytań)  95% CI [0.30, 1.15] |
| Nauki ścisłe | 0.35 (20 tur, 10 pytań)  95% CI [0.10, 0.65] |
| Piśmiennictwo | 0.75 (20 tur, 10 pytań)  95% CI [0.20, 1.45] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.36 (77 tur, 40 pytań)  95% CI [0.13, 0.68] |
| bez referencji | 0.58 (81 tur, 41 pytań)  95% CI [0.35, 0.84] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.21
- **task_completion**: 0.15
- **usefulness**: 0.04
- **polish**: 0.07

## Odsetek odpowiedzi w języku polskim

**54.4%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 86 | 54.4% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 0 | 0.0% |
| pusta odpowiedź (model nic nie wygenerował) | 67 | 42.4% |
| nierozstrzygnięte (pewność < 0.5) | 4 | 2.5% |

Wykryte inne języki — deu_Latn: 1.

## Tury bez oceny

- invalid_json: 2
