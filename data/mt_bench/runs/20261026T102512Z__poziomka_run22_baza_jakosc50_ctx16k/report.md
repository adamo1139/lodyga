# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_run22_baza_jakosc50_ctx16k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261026T102512Z__poziomka_run22_baza_jakosc50_ctx16k/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.84**  (158 tur, 80 pytań; 95% CI [1.51, 2.20])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 2.06 (79 tur, 79 pytań)  95% CI [1.59, 2.56] |
| Tura 2 | 1.62 (79 tur, 79 pytań)  95% CI [1.25, 2.01] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.35 (20 tur, 10 pytań)  95% CI [0.05, 0.70] |
| Ekstrakcja | 0.65 (20 tur, 10 pytań)  95% CI [0.30, 1.00] |
| Humanistyka | 2.50 (20 tur, 10 pytań)  95% CI [1.55, 3.55] |
| Matematyka | 1.68 (19 tur, 10 pytań)  95% CI [0.94, 2.53] |
| Wnioskowanie | 1.75 (20 tur, 10 pytań)  95% CI [1.05, 2.65] |
| Odgrywanie ról | 3.55 (20 tur, 10 pytań)  95% CI [2.55, 4.50] |
| Nauki ścisłe | 2.00 (19 tur, 10 pytań)  95% CI [1.16, 2.95] |
| Piśmiennictwo | 2.25 (20 tur, 10 pytań)  95% CI [1.65, 2.90] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.16 (77 tur, 40 pytań)  95% CI [0.79, 1.56] |
| bez referencji | 2.49 (81 tur, 41 pytań)  95% CI [2.01, 2.99] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.58
- **task_completion**: 0.54
- **usefulness**: 0.20
- **polish**: 0.53

## Odsetek odpowiedzi w języku polskim

**96.2%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 152 | 96.2% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 2 | 1.3% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 3 | 1.9% |

Wykryte inne języki — tat_Cyrl: 1.

## Tury bez oceny

- invalid_json: 2
