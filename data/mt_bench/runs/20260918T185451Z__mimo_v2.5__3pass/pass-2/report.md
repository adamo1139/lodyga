# Łodyga — wyniki (Łodyga 0.1)

- Model: mimo_v2.5 · Sędzia: openai/gpt-5.6-luna
- Oceny: `data/mt_bench/runs/20260918T185451Z__mimo_v2.5__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 150 · Tury bez oceny: 10

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**7.71**  (150 tur, 80 pytań; 95% CI [7.22, 8.18])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 8.19 (74 tur, 74 pytań)  95% CI [7.64, 8.69] |
| Tura 2 | 7.24 (76 tur, 76 pytań)  95% CI [6.61, 7.86] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 8.83 (18 tur, 10 pytań)  95% CI [7.95, 9.58] |
| Ekstrakcja | 8.84 (19 tur, 10 pytań)  95% CI [7.74, 9.85] |
| Humanistyka | 5.95 (19 tur, 10 pytań)  95% CI [4.68, 6.95] |
| Matematyka | 9.94 (18 tur, 10 pytań)  95% CI [9.83, 10.00] |
| Wnioskowanie | 8.65 (20 tur, 10 pytań)  95% CI [7.45, 9.65] |
| Odgrywanie ról | 6.53 (19 tur, 10 pytań)  95% CI [5.29, 7.50] |
| Nauki ścisłe | 7.26 (19 tur, 10 pytań)  95% CI [6.58, 7.95] |
| Piśmiennictwo | 5.67 (18 tur, 10 pytań)  95% CI [4.33, 7.11] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 8.84 (74 tur, 40 pytań)  95% CI [8.31, 9.32] |
| bez referencji | 6.61 (76 tur, 41 pytań)  95% CI [5.96, 7.21] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 2.97
- **task_completion**: 2.51
- **usefulness**: 1.59
- **polish**: 0.64

## Odsetek odpowiedzi w języku polskim

**86.7%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 130 | 86.7% |
| inny język | 4 | 2.7% |
| brak treści językowej (tabele, kod, liczby) | 2 | 1.3% |
| pusta odpowiedź (model nic nie wygenerował) | 1 | 0.7% |
| nierozstrzygnięte (pewność < 0.5) | 13 | 8.7% |

Wykryte inne języki — cmn_Hans: 1, eng_Latn: 2, eus_Latn: 1.

## Tury bez oceny

- invalid_json: 10
