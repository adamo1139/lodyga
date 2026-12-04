# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_4 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260930T213617Z__poziomka_instruct_2026_09_30_4__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 157 · Tury bez oceny: 3

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.52**  (157 tur, 80 pytań; 95% CI [1.21, 1.85])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.59 (79 tur, 79 pytań)  95% CI [1.22, 2.00] |
| Tura 2 | 1.45 (78 tur, 78 pytań)  95% CI [1.05, 1.88] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.25 (20 tur, 10 pytań)  95% CI [0.05, 0.45] |
| Ekstrakcja | 1.30 (20 tur, 10 pytań)  95% CI [0.60, 2.10] |
| Humanistyka | 1.90 (20 tur, 10 pytań)  95% CI [0.90, 2.90] |
| Matematyka | 1.12 (17 tur, 10 pytań)  95% CI [0.41, 2.06] |
| Wnioskowanie | 1.20 (20 tur, 10 pytań)  95% CI [0.55, 2.05] |
| Odgrywanie ról | 2.50 (20 tur, 10 pytań)  95% CI [1.40, 3.65] |
| Nauki ścisłe | 1.50 (20 tur, 10 pytań)  95% CI [1.00, 2.00] |
| Piśmiennictwo | 2.35 (20 tur, 10 pytań)  95% CI [1.65, 3.05] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.91 (76 tur, 40 pytań)  95% CI [0.59, 1.27] |
| bez referencji | 2.10 (81 tur, 41 pytań)  95% CI [1.63, 2.57] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.55
- **task_completion**: 0.44
- **usefulness**: 0.15
- **polish**: 0.39

## Odsetek odpowiedzi w języku polskim

**94.9%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 149 | 94.9% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 6 | 3.8% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 2 | 1.3% |

## Tury bez oceny

- invalid_json: 3
