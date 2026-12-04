# Łodyga — wyniki (Łodyga 0.1)

- Model: polka_1.1b_chat · Sędzia: openai/gpt-5.6-luna
- Oceny: `data/mt_bench/runs/20260916T231321Z__polka_1.1b_chat__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 157 · Tury bez oceny: 3

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.80**  (157 tur, 80 pytań; 95% CI [0.58, 1.04])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 0.86 (79 tur, 79 pytań)  95% CI [0.58, 1.20] |
| Tura 2 | 0.73 (78 tur, 78 pytań)  95% CI [0.50, 0.99] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.55 (20 tur, 10 pytań)  95% CI [0.00, 1.65] |
| Ekstrakcja | 0.25 (20 tur, 10 pytań)  95% CI [0.10, 0.40] |
| Humanistyka | 1.25 (20 tur, 10 pytań)  95% CI [0.60, 1.95] |
| Matematyka | 0.26 (19 tur, 10 pytań)  95% CI [0.00, 0.55] |
| Wnioskowanie | 0.74 (19 tur, 10 pytań)  95% CI [0.28, 1.26] |
| Odgrywanie ról | 1.53 (19 tur, 10 pytań)  95% CI [0.94, 2.15] |
| Nauki ścisłe | 0.45 (20 tur, 10 pytań)  95% CI [0.00, 0.95] |
| Piśmiennictwo | 1.35 (20 tur, 10 pytań)  95% CI [0.95, 1.75] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.45 (77 tur, 40 pytań)  95% CI [0.20, 0.81] |
| bez referencji | 1.12 (80 tur, 41 pytań)  95% CI [0.84, 1.43] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.33
- **task_completion**: 0.27
- **usefulness**: 0.06
- **polish**: 0.13

## Odsetek odpowiedzi w języku polskim

**96.2%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 151 | 96.2% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 2 | 1.3% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 4 | 2.5% |

## Tury bez oceny

- invalid_json: 3
