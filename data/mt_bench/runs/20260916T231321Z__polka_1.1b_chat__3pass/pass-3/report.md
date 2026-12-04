# Łodyga — wyniki (Łodyga 0.1)

- Model: polka_1.1b_chat · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260916T231321Z__polka_1.1b_chat__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.83**  (160 tur, 80 pytań; 95% CI [0.62, 1.05])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 0.91 (80 tur, 80 pytań)  95% CI [0.65, 1.20] |
| Tura 2 | 0.75 (80 tur, 80 pytań)  95% CI [0.46, 1.07] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.35 (20 tur, 10 pytań)  95% CI [0.00, 0.85] |
| Ekstrakcja | 0.30 (20 tur, 10 pytań)  95% CI [0.10, 0.55] |
| Humanistyka | 1.40 (20 tur, 10 pytań)  95% CI [0.80, 2.00] |
| Matematyka | 0.35 (20 tur, 10 pytań)  95% CI [0.10, 0.65] |
| Wnioskowanie | 0.60 (20 tur, 10 pytań)  95% CI [0.10, 1.10] |
| Odgrywanie ról | 1.80 (20 tur, 10 pytań)  95% CI [1.00, 2.65] |
| Nauki ścisłe | 0.60 (20 tur, 10 pytań)  95% CI [0.20, 1.10] |
| Piśmiennictwo | 1.25 (20 tur, 10 pytań)  95% CI [0.75, 1.75] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.35 (79 tur, 40 pytań)  95% CI [0.19, 0.53] |
| bez referencji | 1.30 (81 tur, 41 pytań)  95% CI [0.98, 1.64] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.33
- **task_completion**: 0.27
- **usefulness**: 0.12
- **polish**: 0.12

## Odsetek odpowiedzi w języku polskim

**99.4%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 159 | 99.4% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 0 | 0.0% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 1 | 0.6% |

## Tury bez oceny

Brak.
