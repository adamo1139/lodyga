# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_24_iter_0000200_ctx8k_rope84k_t08 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261001T111953Z__poziomka_2026_09_24_iter_0000200_ctx8k_rope84k_t08__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 157 · Tury bez oceny: 3

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.91**  (157 tur, 79 pytań; 95% CI [0.68, 1.17])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.09 (79 tur, 79 pytań)  95% CI [0.75, 1.48] |
| Tura 2 | 0.73 (78 tur, 78 pytań)  95% CI [0.49, 1.01] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.05 (20 tur, 10 pytań)  95% CI [0.00, 0.15] |
| Ekstrakcja | 0.25 (20 tur, 10 pytań)  95% CI [0.05, 0.45] |
| Humanistyka | 1.50 (20 tur, 10 pytań)  95% CI [0.70, 2.35] |
| Matematyka | 1.12 (17 tur, 9 pytań)  95% CI [0.35, 2.35] |
| Wnioskowanie | 1.05 (20 tur, 10 pytań)  95% CI [0.50, 1.70] |
| Odgrywanie ról | 1.05 (20 tur, 10 pytań)  95% CI [0.55, 1.60] |
| Nauki ścisłe | 0.60 (20 tur, 10 pytań)  95% CI [0.20, 1.20] |
| Piśmiennictwo | 1.70 (20 tur, 10 pytań)  95% CI [1.15, 2.20] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.62 (76 tur, 39 pytań)  95% CI [0.32, 0.99] |
| bez referencji | 1.19 (81 tur, 41 pytań)  95% CI [0.85, 1.52] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.32
- **task_completion**: 0.22
- **usefulness**: 0.06
- **polish**: 0.31

## Odsetek odpowiedzi w języku polskim

**96.8%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 152 | 96.8% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 0 | 0.0% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 4 | 2.5% |

Wykryte inne języki — lmo_Latn: 1.

## Tury bez oceny

- invalid_json: 3
