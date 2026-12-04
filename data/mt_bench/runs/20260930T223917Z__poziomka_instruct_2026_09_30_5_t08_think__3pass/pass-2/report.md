# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_5_t08_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260930T223917Z__poziomka_instruct_2026_09_30_5_t08_think__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.35**  (160 tur, 80 pytań; 95% CI [1.03, 1.70])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.79 (80 tur, 80 pytań)  95% CI [1.27, 2.36] |
| Tura 2 | 0.91 (80 tur, 80 pytań)  95% CI [0.68, 1.18] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.20 (20 tur, 10 pytań)  95% CI [0.00, 0.50] |
| Ekstrakcja | 0.85 (20 tur, 10 pytań)  95% CI [0.15, 1.55] |
| Humanistyka | 1.60 (20 tur, 10 pytań)  95% CI [0.80, 2.70] |
| Matematyka | 0.95 (20 tur, 10 pytań)  95% CI [0.20, 1.95] |
| Wnioskowanie | 1.50 (20 tur, 10 pytań)  95% CI [0.45, 2.85] |
| Odgrywanie ról | 2.15 (20 tur, 10 pytań)  95% CI [1.45, 2.85] |
| Nauki ścisłe | 0.95 (20 tur, 10 pytań)  95% CI [0.20, 1.85] |
| Piśmiennictwo | 2.60 (20 tur, 10 pytań)  95% CI [2.00, 3.20] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.75 (79 tur, 40 pytań)  95% CI [0.37, 1.21] |
| bez referencji | 1.94 (81 tur, 41 pytań)  95% CI [1.51, 2.38] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.54
- **task_completion**: 0.42
- **usefulness**: 0.16
- **polish**: 0.23

## Odsetek odpowiedzi w języku polskim

**92.5%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 148 | 92.5% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 2 | 1.2% |
| pusta odpowiedź (model nic nie wygenerował) | 5 | 3.1% |
| nierozstrzygnięte (pewność < 0.5) | 5 | 3.1% |

## Tury bez oceny

Brak.
