# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_6_t08 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260930T231902Z__poziomka_instruct_2026_09_30_6_t08__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.49**  (160 tur, 80 pytań; 95% CI [1.18, 1.83])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.76 (80 tur, 80 pytań)  95% CI [1.30, 2.29] |
| Tura 2 | 1.23 (80 tur, 80 pytań)  95% CI [0.89, 1.60] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.80 (20 tur, 10 pytań)  95% CI [0.15, 1.70] |
| Ekstrakcja | 0.60 (20 tur, 10 pytań)  95% CI [0.25, 1.00] |
| Humanistyka | 1.60 (20 tur, 10 pytań)  95% CI [0.75, 2.50] |
| Matematyka | 1.20 (20 tur, 10 pytań)  95% CI [0.45, 2.15] |
| Wnioskowanie | 2.15 (20 tur, 10 pytań)  95% CI [0.95, 3.50] |
| Odgrywanie ról | 2.45 (20 tur, 10 pytań)  95% CI [1.60, 3.25] |
| Nauki ścisłe | 0.85 (20 tur, 10 pytań)  95% CI [0.30, 1.50] |
| Piśmiennictwo | 2.30 (20 tur, 10 pytań)  95% CI [1.60, 2.95] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.15 (79 tur, 40 pytań)  95% CI [0.72, 1.65] |
| bez referencji | 1.83 (81 tur, 41 pytań)  95% CI [1.40, 2.25] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.56
- **task_completion**: 0.43
- **usefulness**: 0.17
- **polish**: 0.33

## Odsetek odpowiedzi w języku polskim

**96.2%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 154 | 96.2% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 3 | 1.9% |

## Tury bez oceny

Brak.
