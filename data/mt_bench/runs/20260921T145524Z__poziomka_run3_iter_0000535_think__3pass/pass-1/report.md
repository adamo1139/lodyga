# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_run3_iter_0000535_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260921T145524Z__poziomka_run3_iter_0000535_think__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 155 · Tury bez oceny: 5

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.10**  (155 tur, 80 pytań; 95% CI [0.01, 0.26])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 0.04 (77 tur, 77 pytań)  95% CI [0.00, 0.09] |
| Tura 2 | 0.17 (78 tur, 78 pytań)  95% CI [0.00, 0.46] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.06 (18 tur, 10 pytań)  95% CI [0.00, 0.17] |
| Ekstrakcja | 0.00 (20 tur, 10 pytań)  95% CI [0.00, 0.00] |
| Humanistyka | 0.00 (20 tur, 10 pytań)  95% CI [0.00, 0.00] |
| Matematyka | 0.00 (20 tur, 10 pytań)  95% CI [0.00, 0.00] |
| Wnioskowanie | 0.74 (19 tur, 10 pytań)  95% CI [0.00, 1.84] |
| Odgrywanie ról | 0.06 (18 tur, 10 pytań)  95% CI [0.00, 0.19] |
| Nauki ścisłe | 0.00 (20 tur, 10 pytań)  95% CI [0.00, 0.00] |
| Piśmiennictwo | 0.00 (20 tur, 10 pytań)  95% CI [0.00, 0.00] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.20 (76 tur, 40 pytań)  95% CI [0.01, 0.50] |
| bez referencji | 0.01 (79 tur, 41 pytań)  95% CI [0.00, 0.04] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.04
- **task_completion**: 0.03
- **usefulness**: 0.01
- **polish**: 0.02

## Odsetek odpowiedzi w języku polskim

**19.4%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 30 | 19.4% |
| inny język | 10 | 6.5% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 100 | 64.5% |
| nierozstrzygnięte (pewność < 0.5) | 12 | 7.7% |

Wykryte inne języki — ace_Arab: 1, cmn_Hans: 1, cmn_Hant: 2, frp_Latn: 1, hin_Deva: 1, hun_Latn: 1, lmo_Latn: 1, tat_Cyrl: 1, yue_Hant: 1.

## Tury bez oceny

- invalid_json: 5
