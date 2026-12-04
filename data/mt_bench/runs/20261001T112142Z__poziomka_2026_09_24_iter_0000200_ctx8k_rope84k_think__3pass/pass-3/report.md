# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_24_iter_0000200_ctx8k_rope84k_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261001T112142Z__poziomka_2026_09_24_iter_0000200_ctx8k_rope84k_think__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.70**  (158 tur, 80 pytań; 95% CI [0.50, 0.93])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 0.91 (78 tur, 78 pytań)  95% CI [0.60, 1.27] |
| Tura 2 | 0.50 (80 tur, 80 pytań)  95% CI [0.31, 0.71] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.35 (20 tur, 10 pytań)  95% CI [0.10, 0.60] |
| Ekstrakcja | 0.20 (20 tur, 10 pytań)  95% CI [0.05, 0.35] |
| Humanistyka | 0.60 (20 tur, 10 pytań)  95% CI [0.10, 1.20] |
| Matematyka | 0.33 (18 tur, 10 pytań)  95% CI [0.05, 0.69] |
| Wnioskowanie | 0.80 (20 tur, 10 pytań)  95% CI [0.15, 1.85] |
| Odgrywanie ról | 1.10 (20 tur, 10 pytań)  95% CI [0.60, 1.60] |
| Nauki ścisłe | 0.55 (20 tur, 10 pytań)  95% CI [0.20, 0.90] |
| Piśmiennictwo | 1.65 (20 tur, 10 pytań)  95% CI [0.90, 2.45] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.40 (77 tur, 40 pytań)  95% CI [0.19, 0.71] |
| bez referencji | 0.99 (81 tur, 41 pytań)  95% CI [0.69, 1.30] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.27
- **task_completion**: 0.20
- **usefulness**: 0.05
- **polish**: 0.18

## Odsetek odpowiedzi w języku polskim

**74.7%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 118 | 74.7% |
| inny język | 3 | 1.9% |
| brak treści językowej (tabele, kod, liczby) | 4 | 2.5% |
| pusta odpowiedź (model nic nie wygenerował) | 27 | 17.1% |
| nierozstrzygnięte (pewność < 0.5) | 6 | 3.8% |

Wykryte inne języki — ast_Latn: 1, cmn_Hant: 1, fur_Latn: 1.

## Tury bez oceny

- invalid_json: 2
