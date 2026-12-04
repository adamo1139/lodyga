# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_24_iter_0000300_ctx8k_rope84k_t08 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261001T114456Z__poziomka_2026_09_24_iter_0000300_ctx8k_rope84k_t08__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.87**  (158 tur, 80 pytań; 95% CI [0.61, 1.16])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.30 (79 tur, 79 pytań)  95% CI [0.86, 1.81] |
| Tura 2 | 0.43 (79 tur, 79 pytań)  95% CI [0.24, 0.67] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.15 (20 tur, 10 pytań)  95% CI [0.00, 0.45] |
| Ekstrakcja | 0.20 (20 tur, 10 pytań)  95% CI [0.05, 0.35] |
| Humanistyka | 0.70 (20 tur, 10 pytań)  95% CI [0.35, 1.05] |
| Matematyka | 0.28 (18 tur, 10 pytań)  95% CI [0.00, 0.62] |
| Wnioskowanie | 1.95 (20 tur, 10 pytań)  95% CI [0.65, 3.30] |
| Odgrywanie ról | 0.95 (20 tur, 10 pytań)  95% CI [0.45, 1.70] |
| Nauki ścisłe | 0.50 (20 tur, 10 pytań)  95% CI [0.20, 0.80] |
| Piśmiennictwo | 2.15 (20 tur, 10 pytań)  95% CI [1.50, 2.85] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.70 (77 tur, 40 pytań)  95% CI [0.31, 1.17] |
| bez referencji | 1.02 (81 tur, 41 pytań)  95% CI [0.71, 1.38] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.37
- **task_completion**: 0.25
- **usefulness**: 0.08
- **polish**: 0.17

## Odsetek odpowiedzi w języku polskim

**93.0%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 147 | 93.0% |
| inny język | 2 | 1.3% |
| brak treści językowej (tabele, kod, liczby) | 1 | 0.6% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 8 | 5.1% |

Wykryte inne języki — cmn_Hant: 1, eng_Latn: 1.

## Tury bez oceny

- invalid_json: 2
