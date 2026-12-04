# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_4_t08_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260930T214355Z__poziomka_instruct_2026_09_30_4_t08_think__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.97**  (160 tur, 80 pytań; 95% CI [0.73, 1.23])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.24 (80 tur, 80 pytań)  95% CI [0.85, 1.65] |
| Tura 2 | 0.70 (80 tur, 80 pytań)  95% CI [0.49, 0.94] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.10 (20 tur, 10 pytań)  95% CI [0.00, 0.25] |
| Ekstrakcja | 0.40 (20 tur, 10 pytań)  95% CI [0.20, 0.65] |
| Humanistyka | 1.20 (20 tur, 10 pytań)  95% CI [0.75, 1.65] |
| Matematyka | 1.10 (20 tur, 10 pytań)  95% CI [0.30, 2.05] |
| Wnioskowanie | 0.35 (20 tur, 10 pytań)  95% CI [0.00, 0.70] |
| Odgrywanie ról | 1.35 (20 tur, 10 pytań)  95% CI [0.85, 1.95] |
| Nauki ścisłe | 0.60 (20 tur, 10 pytań)  95% CI [0.20, 1.10] |
| Piśmiennictwo | 2.65 (20 tur, 10 pytań)  95% CI [2.00, 3.25] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.48 (79 tur, 40 pytań)  95% CI [0.23, 0.79] |
| bez referencji | 1.44 (81 tur, 41 pytań)  95% CI [1.11, 1.80] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.37
- **task_completion**: 0.34
- **usefulness**: 0.11
- **polish**: 0.14

## Odsetek odpowiedzi w języku polskim

**83.8%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 134 | 83.8% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 2 | 1.2% |
| pusta odpowiedź (model nic nie wygenerował) | 13 | 8.1% |
| nierozstrzygnięte (pewność < 0.5) | 11 | 6.9% |

## Tury bez oceny

Brak.
