# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_6_t08_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260930T232427Z__poziomka_instruct_2026_09_30_6_t08_think__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.25**  (158 tur, 80 pytań; 95% CI [0.92, 1.61])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.57 (79 tur, 79 pytań)  95% CI [1.09, 2.11] |
| Tura 2 | 0.92 (79 tur, 79 pytań)  95% CI [0.62, 1.24] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.15 (20 tur, 10 pytań)  95% CI [0.00, 0.30] |
| Ekstrakcja | 0.70 (20 tur, 10 pytań)  95% CI [0.40, 1.05] |
| Humanistyka | 2.05 (20 tur, 10 pytań)  95% CI [1.15, 3.05] |
| Matematyka | 1.16 (19 tur, 10 pytań)  95% CI [0.28, 2.26] |
| Wnioskowanie | 0.45 (20 tur, 10 pytań)  95% CI [0.20, 0.70] |
| Odgrywanie ról | 2.05 (19 tur, 10 pytań)  95% CI [1.00, 3.15] |
| Nauki ścisłe | 0.50 (20 tur, 10 pytań)  95% CI [0.00, 1.10] |
| Piśmiennictwo | 2.95 (20 tur, 10 pytań)  95% CI [1.90, 4.15] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.54 (78 tur, 40 pytań)  95% CI [0.29, 0.87] |
| bez referencji | 1.94 (80 tur, 41 pytań)  95% CI [1.43, 2.48] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.48
- **task_completion**: 0.34
- **usefulness**: 0.16
- **polish**: 0.27

## Odsetek odpowiedzi w języku polskim

**85.4%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 135 | 85.4% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 5 | 3.2% |
| pusta odpowiedź (model nic nie wygenerował) | 10 | 6.3% |
| nierozstrzygnięte (pewność < 0.5) | 7 | 4.4% |

Wykryte inne języki — zul_Latn: 1.

## Tury bez oceny

- invalid_json: 2
