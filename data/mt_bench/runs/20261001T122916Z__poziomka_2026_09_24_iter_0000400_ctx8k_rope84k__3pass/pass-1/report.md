# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_24_iter_0000400_ctx8k_rope84k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261001T122916Z__poziomka_2026_09_24_iter_0000400_ctx8k_rope84k__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.32**  (159 tur, 80 pytań; 95% CI [1.01, 1.65])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.66 (80 tur, 80 pytań)  95% CI [1.24, 2.14] |
| Tura 2 | 0.97 (79 tur, 79 pytań)  95% CI [0.66, 1.33] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.25 (20 tur, 10 pytań)  95% CI [0.05, 0.45] |
| Ekstrakcja | 0.85 (20 tur, 10 pytań)  95% CI [0.15, 1.70] |
| Humanistyka | 1.10 (20 tur, 10 pytań)  95% CI [0.40, 1.80] |
| Matematyka | 1.53 (19 tur, 10 pytań)  95% CI [0.67, 2.72] |
| Wnioskowanie | 1.45 (20 tur, 10 pytań)  95% CI [0.65, 2.35] |
| Odgrywanie ról | 2.15 (20 tur, 10 pytań)  95% CI [1.10, 3.25] |
| Nauki ścisłe | 1.00 (20 tur, 10 pytań)  95% CI [0.55, 1.55] |
| Piśmiennictwo | 2.25 (20 tur, 10 pytań)  95% CI [1.35, 3.10] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.00 (78 tur, 40 pytań)  95% CI [0.62, 1.43] |
| bez referencji | 1.63 (81 tur, 41 pytań)  95% CI [1.18, 2.09] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.47
- **task_completion**: 0.41
- **usefulness**: 0.11
- **polish**: 0.33

## Odsetek odpowiedzi w języku polskim

**88.1%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 140 | 88.1% |
| inny język | 2 | 1.3% |
| brak treści językowej (tabele, kod, liczby) | 5 | 3.1% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 12 | 7.5% |

Wykryte inne języki — cmn_Hant: 1, deu_Latn: 1.

## Tury bez oceny

- invalid_json: 1
