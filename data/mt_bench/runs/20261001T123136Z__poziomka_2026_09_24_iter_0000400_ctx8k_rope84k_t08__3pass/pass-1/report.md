# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_24_iter_0000400_ctx8k_rope84k_t08 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261001T123136Z__poziomka_2026_09_24_iter_0000400_ctx8k_rope84k_t08__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.40**  (159 tur, 80 pytań; 95% CI [1.09, 1.73])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.66 (80 tur, 80 pytań)  95% CI [1.23, 2.14] |
| Tura 2 | 1.13 (79 tur, 79 pytań)  95% CI [0.78, 1.53] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.15 (20 tur, 10 pytań)  95% CI [0.00, 0.40] |
| Ekstrakcja | 0.50 (20 tur, 10 pytań)  95% CI [0.20, 0.85] |
| Humanistyka | 1.75 (20 tur, 10 pytań)  95% CI [0.90, 2.55] |
| Matematyka | 2.16 (19 tur, 10 pytań)  95% CI [1.05, 3.42] |
| Wnioskowanie | 1.10 (20 tur, 10 pytań)  95% CI [0.45, 2.05] |
| Odgrywanie ról | 1.75 (20 tur, 10 pytań)  95% CI [1.00, 2.55] |
| Nauki ścisłe | 1.40 (20 tur, 10 pytań)  95% CI [0.90, 2.00] |
| Piśmiennictwo | 2.40 (20 tur, 10 pytań)  95% CI [1.45, 3.40] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.00 (78 tur, 40 pytań)  95% CI [0.60, 1.48] |
| bez referencji | 1.78 (81 tur, 41 pytań)  95% CI [1.37, 2.21] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.50
- **task_completion**: 0.45
- **usefulness**: 0.14
- **polish**: 0.30

## Odsetek odpowiedzi w języku polskim

**92.5%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 147 | 92.5% |
| inny język | 3 | 1.9% |
| brak treści językowej (tabele, kod, liczby) | 2 | 1.3% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 7 | 4.4% |

Wykryte inne języki — asm_Beng: 1, cmn_Hans: 1, cmn_Hant: 1.

## Tury bez oceny

- invalid_json: 1
