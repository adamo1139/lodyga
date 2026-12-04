# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_run3_iter_0000535_nothink · Sędzia: openai/gpt-5.6-luna
- Oceny: `data/mt_bench/runs/20260921T131614Z__poziomka_run3_iter_0000535_nothink__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.12**  (160 tur, 80 pytań; 95% CI [0.06, 0.18])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 0.12 (80 tur, 80 pytań)  95% CI [0.05, 0.23] |
| Tura 2 | 0.11 (80 tur, 80 pytań)  95% CI [0.04, 0.20] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.05 (20 tur, 10 pytań)  95% CI [0.00, 0.15] |
| Ekstrakcja | 0.05 (20 tur, 10 pytań)  95% CI [0.00, 0.15] |
| Humanistyka | 0.05 (20 tur, 10 pytań)  95% CI [0.00, 0.15] |
| Matematyka | 0.10 (20 tur, 10 pytań)  95% CI [0.00, 0.30] |
| Wnioskowanie | 0.05 (20 tur, 10 pytań)  95% CI [0.00, 0.15] |
| Odgrywanie ról | 0.30 (20 tur, 10 pytań)  95% CI [0.10, 0.55] |
| Nauki ścisłe | 0.10 (20 tur, 10 pytań)  95% CI [0.00, 0.25] |
| Piśmiennictwo | 0.25 (20 tur, 10 pytań)  95% CI [0.00, 0.50] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.09 (79 tur, 40 pytań)  95% CI [0.03, 0.16] |
| bez referencji | 0.15 (81 tur, 41 pytań)  95% CI [0.06, 0.25] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.03
- **task_completion**: 0.03
- **usefulness**: 0.00
- **polish**: 0.06

## Odsetek odpowiedzi w języku polskim

**55.0%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 88 | 55.0% |
| inny język | 12 | 7.5% |
| brak treści językowej (tabele, kod, liczby) | 7 | 4.4% |
| pusta odpowiedź (model nic nie wygenerował) | 46 | 28.7% |
| nierozstrzygnięte (pewność < 0.5) | 7 | 4.4% |

Wykryte inne języki — cmn_Hans: 3, frp_Latn: 1, hin_Deva: 1, hun_Latn: 6, yue_Hant: 1.

## Tury bez oceny

Brak.
