# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_24_iter_0000400_ctx8k_rope84k_t08 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261001T123136Z__poziomka_2026_09_24_iter_0000400_ctx8k_rope84k_t08__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.19**  (159 tur, 80 pytań; 95% CI [0.92, 1.47])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.49 (79 tur, 79 pytań)  95% CI [1.09, 1.91] |
| Tura 2 | 0.89 (80 tur, 80 pytań)  95% CI [0.59, 1.21] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.15 (20 tur, 10 pytań)  95% CI [0.00, 0.30] |
| Ekstrakcja | 0.35 (20 tur, 10 pytań)  95% CI [0.10, 0.60] |
| Humanistyka | 1.65 (20 tur, 10 pytań)  95% CI [0.90, 2.45] |
| Matematyka | 0.84 (19 tur, 10 pytań)  95% CI [0.22, 1.70] |
| Wnioskowanie | 0.70 (20 tur, 10 pytań)  95% CI [0.35, 1.10] |
| Odgrywanie ról | 2.20 (20 tur, 10 pytań)  95% CI [1.40, 3.00] |
| Nauki ścisłe | 1.30 (20 tur, 10 pytań)  95% CI [0.65, 2.00] |
| Piśmiennictwo | 2.30 (20 tur, 10 pytań)  95% CI [1.70, 2.90] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.51 (78 tur, 40 pytań)  95% CI [0.30, 0.77] |
| bez referencji | 1.84 (81 tur, 41 pytań)  95% CI [1.47, 2.22] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.41
- **task_completion**: 0.37
- **usefulness**: 0.13
- **polish**: 0.28

## Odsetek odpowiedzi w języku polskim

**89.3%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 142 | 89.3% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 8 | 5.0% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 8 | 5.0% |

Wykryte inne języki — tat_Cyrl: 1.

## Tury bez oceny

- invalid_json: 1
