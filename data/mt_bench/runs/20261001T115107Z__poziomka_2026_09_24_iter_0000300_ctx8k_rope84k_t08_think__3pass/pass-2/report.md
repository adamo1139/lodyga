# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_24_iter_0000300_ctx8k_rope84k_t08_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261001T115107Z__poziomka_2026_09_24_iter_0000300_ctx8k_rope84k_t08_think__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.09**  (160 tur, 80 pytań; 95% CI [0.01, 0.24])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 0.15 (80 tur, 80 pytań)  95% CI [0.00, 0.42] |
| Tura 2 | 0.04 (80 tur, 80 pytań)  95% CI [0.00, 0.09] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.55 (20 tur, 10 pytań)  95% CI [0.00, 1.55] |
| Ekstrakcja | 0.00 (20 tur, 10 pytań)  95% CI [0.00, 0.00] |
| Humanistyka | 0.00 (20 tur, 10 pytań)  95% CI [0.00, 0.00] |
| Matematyka | 0.15 (20 tur, 10 pytań)  95% CI [0.00, 0.30] |
| Wnioskowanie | 0.00 (20 tur, 10 pytań)  95% CI [0.00, 0.00] |
| Odgrywanie ról | 0.00 (20 tur, 10 pytań)  95% CI [0.00, 0.00] |
| Nauki ścisłe | 0.05 (20 tur, 10 pytań)  95% CI [0.00, 0.15] |
| Piśmiennictwo | 0.00 (20 tur, 10 pytań)  95% CI [0.00, 0.00] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.19 (79 tur, 40 pytań)  95% CI [0.03, 0.47] |
| bez referencji | 0.00 (81 tur, 41 pytań)  95% CI [0.00, 0.00] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.03
- **task_completion**: 0.02
- **usefulness**: 0.01
- **polish**: 0.04

## Odsetek odpowiedzi w języku polskim

**0.0%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 0 | 0.0% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 0 | 0.0% |
| pusta odpowiedź (model nic nie wygenerował) | 160 | 100.0% |
| nierozstrzygnięte (pewność < 0.5) | 0 | 0.0% |

## Tury bez oceny

Brak.
