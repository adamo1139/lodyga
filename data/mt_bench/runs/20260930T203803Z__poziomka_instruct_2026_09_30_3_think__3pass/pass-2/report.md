# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_3_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260930T203803Z__poziomka_instruct_2026_09_30_3_think__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 156 · Tury bez oceny: 4

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.87**  (156 tur, 80 pytań; 95% CI [0.64, 1.13])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.13 (78 tur, 78 pytań)  95% CI [0.78, 1.53] |
| Tura 2 | 0.62 (78 tur, 78 pytań)  95% CI [0.38, 0.88] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.15 (20 tur, 10 pytań)  95% CI [0.00, 0.35] |
| Ekstrakcja | 0.50 (20 tur, 10 pytań)  95% CI [0.30, 0.70] |
| Humanistyka | 1.20 (20 tur, 10 pytań)  95% CI [0.55, 2.05] |
| Matematyka | 0.71 (17 tur, 10 pytań)  95% CI [0.11, 1.50] |
| Wnioskowanie | 0.30 (20 tur, 10 pytań)  95% CI [0.00, 0.70] |
| Odgrywanie ról | 1.50 (20 tur, 10 pytań)  95% CI [0.90, 2.15] |
| Nauki ścisłe | 0.53 (19 tur, 10 pytań)  95% CI [0.20, 0.89] |
| Piśmiennictwo | 2.05 (20 tur, 10 pytań)  95% CI [1.25, 3.05] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.43 (75 tur, 40 pytań)  95% CI [0.23, 0.66] |
| bez referencji | 1.28 (81 tur, 41 pytań)  95% CI [0.92, 1.70] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.33
- **task_completion**: 0.28
- **usefulness**: 0.06
- **polish**: 0.19

## Odsetek odpowiedzi w języku polskim

**78.8%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 123 | 78.8% |
| inny język | 2 | 1.3% |
| brak treści językowej (tabele, kod, liczby) | 6 | 3.8% |
| pusta odpowiedź (model nic nie wygenerował) | 19 | 12.2% |
| nierozstrzygnięte (pewność < 0.5) | 6 | 3.8% |

Wykryte inne języki — yue_Hant: 2.

## Tury bez oceny

- invalid_json: 4
