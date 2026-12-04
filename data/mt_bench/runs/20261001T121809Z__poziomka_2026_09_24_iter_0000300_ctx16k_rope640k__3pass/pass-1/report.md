# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_24_iter_0000300_ctx16k_rope640k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261001T121809Z__poziomka_2026_09_24_iter_0000300_ctx16k_rope640k__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.81**  (158 tur, 80 pytań; 95% CI [0.61, 1.03])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.06 (79 tur, 79 pytań)  95% CI [0.78, 1.37] |
| Tura 2 | 0.56 (79 tur, 79 pytań)  95% CI [0.34, 0.80] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.25 (20 tur, 10 pytań)  95% CI [0.00, 0.60] |
| Ekstrakcja | 0.40 (20 tur, 10 pytań)  95% CI [0.10, 0.70] |
| Humanistyka | 0.32 (19 tur, 10 pytań)  95% CI [0.06, 0.59] |
| Matematyka | 0.89 (19 tur, 10 pytań)  95% CI [0.56, 1.21] |
| Wnioskowanie | 1.35 (20 tur, 10 pytań)  95% CI [0.65, 2.10] |
| Odgrywanie ról | 1.25 (20 tur, 10 pytań)  95% CI [0.65, 1.95] |
| Nauki ścisłe | 0.25 (20 tur, 10 pytań)  95% CI [0.00, 0.50] |
| Piśmiennictwo | 1.75 (20 tur, 10 pytań)  95% CI [1.15, 2.45] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.68 (78 tur, 40 pytań)  95% CI [0.43, 0.96] |
| bez referencji | 0.94 (80 tur, 41 pytań)  95% CI [0.64, 1.27] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.28
- **task_completion**: 0.23
- **usefulness**: 0.06
- **polish**: 0.23

## Odsetek odpowiedzi w języku polskim

**91.1%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 144 | 91.1% |
| inny język | 2 | 1.3% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 9 | 5.7% |

Wykryte inne języki — cmn_Hant: 1, deu_Latn: 1.

## Tury bez oceny

- invalid_json: 2
