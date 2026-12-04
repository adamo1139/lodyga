# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_21_iter_0000535_freqpen005 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260924T224938Z__poziomka_2026_09_21_iter_0000535_freqpen005__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 157 · Tury bez oceny: 3

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.52**  (157 tur, 80 pytań; 95% CI [0.36, 0.69])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 0.78 (78 tur, 78 pytań)  95% CI [0.49, 1.12] |
| Tura 2 | 0.25 (79 tur, 79 pytań)  95% CI [0.14, 0.38] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.10 (20 tur, 10 pytań)  95% CI [0.00, 0.25] |
| Ekstrakcja | 0.25 (20 tur, 10 pytań)  95% CI [0.05, 0.45] |
| Humanistyka | 0.25 (20 tur, 10 pytań)  95% CI [0.00, 0.50] |
| Matematyka | 0.58 (19 tur, 10 pytań)  95% CI [0.22, 1.00] |
| Wnioskowanie | 1.00 (19 tur, 10 pytań)  95% CI [0.50, 1.60] |
| Odgrywanie ról | 0.95 (20 tur, 10 pytań)  95% CI [0.40, 1.55] |
| Nauki ścisłe | 0.16 (19 tur, 10 pytań)  95% CI [0.00, 0.50] |
| Piśmiennictwo | 0.85 (20 tur, 10 pytań)  95% CI [0.25, 1.55] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.46 (76 tur, 40 pytań)  95% CI [0.27, 0.68] |
| bez referencji | 0.57 (81 tur, 41 pytań)  95% CI [0.32, 0.84] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.21
- **task_completion**: 0.17
- **usefulness**: 0.03
- **polish**: 0.10

## Odsetek odpowiedzi w języku polskim

**87.9%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 138 | 87.9% |
| inny język | 4 | 2.5% |
| brak treści językowej (tabele, kod, liczby) | 5 | 3.2% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 10 | 6.4% |

Wykryte inne języki — cmn_Hans: 1, frp_Latn: 1, hun_Latn: 1, scn_Latn: 1.

## Tury bez oceny

- invalid_json: 3
