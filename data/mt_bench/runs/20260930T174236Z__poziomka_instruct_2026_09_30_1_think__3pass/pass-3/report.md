# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_1_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260930T174236Z__poziomka_instruct_2026_09_30_1_think__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 157 · Tury bez oceny: 3

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.16**  (157 tur, 79 pytań; 95% CI [0.89, 1.46])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.42 (78 tur, 78 pytań)  95% CI [0.99, 1.88] |
| Tura 2 | 0.90 (79 tur, 79 pytań)  95% CI [0.61, 1.22] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.65 (20 tur, 10 pytań)  95% CI [0.05, 1.40] |
| Ekstrakcja | 0.65 (20 tur, 10 pytań)  95% CI [0.35, 1.00] |
| Humanistyka | 1.45 (20 tur, 10 pytań)  95% CI [0.90, 2.05] |
| Matematyka | 0.82 (17 tur, 9 pytań)  95% CI [0.28, 1.62] |
| Wnioskowanie | 0.65 (20 tur, 10 pytań)  95% CI [0.30, 1.10] |
| Odgrywanie ról | 1.85 (20 tur, 10 pytań)  95% CI [0.80, 3.00] |
| Nauki ścisłe | 0.95 (20 tur, 10 pytań)  95% CI [0.55, 1.40] |
| Piśmiennictwo | 2.20 (20 tur, 10 pytań)  95% CI [1.15, 3.40] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.61 (76 tur, 39 pytań)  95% CI [0.37, 0.88] |
| bez referencji | 1.68 (81 tur, 41 pytań)  95% CI [1.25, 2.14] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.43
- **task_completion**: 0.36
- **usefulness**: 0.12
- **polish**: 0.25

## Odsetek odpowiedzi w języku polskim

**80.3%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 126 | 80.3% |
| inny język | 3 | 1.9% |
| brak treści językowej (tabele, kod, liczby) | 5 | 3.2% |
| pusta odpowiedź (model nic nie wygenerował) | 18 | 11.5% |
| nierozstrzygnięte (pewność < 0.5) | 5 | 3.2% |

Wykryte inne języki — cmn_Hans: 1, deu_Latn: 1, dzo_Tibt: 1.

## Tury bez oceny

- invalid_json: 3
