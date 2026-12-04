# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_24_iter_0000300_ctx16k_rope640k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261001T121809Z__poziomka_2026_09_24_iter_0000300_ctx16k_rope640k__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.72**  (159 tur, 80 pytań; 95% CI [0.55, 0.91])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 0.94 (79 tur, 79 pytań)  95% CI [0.66, 1.24] |
| Tura 2 | 0.51 (80 tur, 80 pytań)  95% CI [0.34, 0.71] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.00 (20 tur, 10 pytań)  95% CI [0.00, 0.00] |
| Ekstrakcja | 0.65 (20 tur, 10 pytań)  95% CI [0.25, 1.10] |
| Humanistyka | 0.60 (20 tur, 10 pytań)  95% CI [0.15, 1.15] |
| Matematyka | 0.84 (19 tur, 10 pytań)  95% CI [0.42, 1.30] |
| Wnioskowanie | 1.15 (20 tur, 10 pytań)  95% CI [0.60, 1.80] |
| Odgrywanie ról | 0.65 (20 tur, 10 pytań)  95% CI [0.30, 1.00] |
| Nauki ścisłe | 0.45 (20 tur, 10 pytań)  95% CI [0.10, 0.85] |
| Piśmiennictwo | 1.45 (20 tur, 10 pytań)  95% CI [1.00, 2.00] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.60 (78 tur, 40 pytań)  95% CI [0.37, 0.87] |
| bez referencji | 0.84 (81 tur, 41 pytań)  95% CI [0.60, 1.10] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.24
- **task_completion**: 0.23
- **usefulness**: 0.03
- **polish**: 0.22

## Odsetek odpowiedzi w języku polskim

**91.2%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 145 | 91.2% |
| inny język | 2 | 1.3% |
| brak treści językowej (tabele, kod, liczby) | 4 | 2.5% |
| pusta odpowiedź (model nic nie wygenerował) | 2 | 1.3% |
| nierozstrzygnięte (pewność < 0.5) | 6 | 3.8% |

Wykryte inne języki — hun_Latn: 1, vec_Latn: 1.

## Tury bez oceny

- invalid_json: 1
