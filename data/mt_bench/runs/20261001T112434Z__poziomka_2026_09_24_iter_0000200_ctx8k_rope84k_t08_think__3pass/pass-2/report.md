# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_24_iter_0000200_ctx8k_rope84k_t08_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261001T112434Z__poziomka_2026_09_24_iter_0000200_ctx8k_rope84k_t08_think__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.77**  (158 tur, 80 pytań; 95% CI [0.58, 0.97])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 0.99 (80 tur, 80 pytań)  95% CI [0.70, 1.30] |
| Tura 2 | 0.54 (78 tur, 78 pytań)  95% CI [0.33, 0.78] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.25 (20 tur, 10 pytań)  95% CI [0.00, 0.50] |
| Ekstrakcja | 0.10 (20 tur, 10 pytań)  95% CI [0.00, 0.25] |
| Humanistyka | 0.85 (20 tur, 10 pytań)  95% CI [0.35, 1.35] |
| Matematyka | 0.89 (18 tur, 10 pytań)  95% CI [0.28, 1.53] |
| Wnioskowanie | 0.75 (20 tur, 10 pytań)  95% CI [0.30, 1.25] |
| Odgrywanie ról | 1.05 (20 tur, 10 pytań)  95% CI [0.55, 1.55] |
| Nauki ścisłe | 0.60 (20 tur, 10 pytań)  95% CI [0.25, 0.95] |
| Piśmiennictwo | 1.65 (20 tur, 10 pytań)  95% CI [1.00, 2.35] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.57 (77 tur, 40 pytań)  95% CI [0.35, 0.81] |
| bez referencji | 0.95 (81 tur, 41 pytań)  95% CI [0.67, 1.26] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.28
- **task_completion**: 0.23
- **usefulness**: 0.04
- **polish**: 0.20

## Odsetek odpowiedzi w języku polskim

**75.3%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 119 | 75.3% |
| inny język | 3 | 1.9% |
| brak treści językowej (tabele, kod, liczby) | 2 | 1.3% |
| pusta odpowiedź (model nic nie wygenerował) | 21 | 13.3% |
| nierozstrzygnięte (pewność < 0.5) | 13 | 8.2% |

Wykryte inne języki — cmn_Hans: 1, cmn_Hant: 1, ita_Latn: 1.

## Tury bez oceny

- invalid_json: 2
