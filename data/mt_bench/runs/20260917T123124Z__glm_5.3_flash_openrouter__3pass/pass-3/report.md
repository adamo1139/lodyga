# Łodyga — wyniki (Łodyga 0.1)

- Model: glm_5.3_flash_openrouter · Sędzia: openai/gpt-5.6-luna
- Oceny: `data/mt_bench/runs/20260917T123124Z__glm_5.3_flash_openrouter__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**8.58**  (158 tur, 80 pytań; 95% CI [8.23, 8.91])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 8.95 (79 tur, 79 pytań)  95% CI [8.51, 9.33] |
| Tura 2 | 8.22 (79 tur, 79 pytań)  95% CI [7.73, 8.67] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 9.16 (19 tur, 10 pytań)  95% CI [8.42, 9.78] |
| Ekstrakcja | 8.80 (20 tur, 10 pytań)  95% CI [7.55, 9.80] |
| Humanistyka | 8.53 (19 tur, 10 pytań)  95% CI [7.80, 9.22] |
| Matematyka | 10.00 (20 tur, 10 pytań)  95% CI [10.00, 10.00] |
| Wnioskowanie | 8.80 (20 tur, 10 pytań)  95% CI [7.75, 9.65] |
| Odgrywanie ról | 7.90 (20 tur, 10 pytań)  95% CI [6.80, 8.85] |
| Nauki ścisłe | 7.95 (20 tur, 10 pytań)  95% CI [7.40, 8.50] |
| Piśmiennictwo | 7.55 (20 tur, 10 pytań)  95% CI [6.55, 8.60] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 8.94 (78 tur, 40 pytań)  95% CI [8.42, 9.39] |
| bez referencji | 8.24 (80 tur, 41 pytań)  95% CI [7.80, 8.66] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 3.27
- **task_completion**: 2.62
- **usefulness**: 1.78
- **polish**: 0.91

## Odsetek odpowiedzi w języku polskim

**96.2%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 152 | 96.2% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 2 | 1.3% |

Wykryte inne języki — eus_Latn: 1.

## Tury bez oceny

- invalid_json: 2
