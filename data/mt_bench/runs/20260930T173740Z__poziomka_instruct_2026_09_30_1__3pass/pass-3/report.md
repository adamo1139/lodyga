# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_1 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260930T173740Z__poziomka_instruct_2026_09_30_1__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.67**  (158 tur, 80 pytań; 95% CI [1.35, 2.01])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.95 (80 tur, 80 pytań)  95% CI [1.46, 2.46] |
| Tura 2 | 1.38 (78 tur, 78 pytań)  95% CI [1.06, 1.74] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.50 (20 tur, 10 pytań)  95% CI [0.20, 0.90] |
| Ekstrakcja | 0.90 (20 tur, 10 pytań)  95% CI [0.50, 1.35] |
| Humanistyka | 1.55 (20 tur, 10 pytań)  95% CI [0.70, 2.55] |
| Matematyka | 2.22 (18 tur, 10 pytań)  95% CI [1.17, 3.42] |
| Wnioskowanie | 1.40 (20 tur, 10 pytań)  95% CI [0.85, 2.05] |
| Odgrywanie ról | 2.70 (20 tur, 10 pytań)  95% CI [1.60, 3.90] |
| Nauki ścisłe | 1.80 (20 tur, 10 pytań)  95% CI [1.10, 2.50] |
| Piśmiennictwo | 2.35 (20 tur, 10 pytań)  95% CI [1.45, 3.30] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.30 (77 tur, 40 pytań)  95% CI [0.93, 1.72] |
| bez referencji | 2.02 (81 tur, 41 pytań)  95% CI [1.56, 2.52] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.54
- **task_completion**: 0.49
- **usefulness**: 0.18
- **polish**: 0.46

## Odsetek odpowiedzi w języku polskim

**91.8%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 145 | 91.8% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 6 | 3.8% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 6 | 3.8% |

Wykryte inne języki — deu_Latn: 1.

## Tury bez oceny

- invalid_json: 2
