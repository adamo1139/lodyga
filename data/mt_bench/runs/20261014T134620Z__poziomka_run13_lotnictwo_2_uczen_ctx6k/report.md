# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_run13_lotnictwo_2_uczen_ctx6k · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261014T134620Z__poziomka_run13_lotnictwo_2_uczen_ctx6k/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.64**  (158 tur, 79 pytań; 95% CI [1.32, 1.99])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.77 (79 tur, 79 pytań)  95% CI [1.34, 2.23] |
| Tura 2 | 1.51 (79 tur, 79 pytań)  95% CI [1.13, 1.92] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.55 (20 tur, 10 pytań)  95% CI [0.10, 1.10] |
| Ekstrakcja | 0.55 (20 tur, 10 pytań)  95% CI [0.25, 0.85] |
| Humanistyka | 2.50 (20 tur, 10 pytań)  95% CI [1.70, 3.35] |
| Matematyka | 0.72 (18 tur, 9 pytań)  95% CI [0.28, 1.22] |
| Wnioskowanie | 1.45 (20 tur, 10 pytań)  95% CI [0.75, 2.25] |
| Odgrywanie ról | 2.25 (20 tur, 10 pytań)  95% CI [1.15, 3.35] |
| Nauki ścisłe | 2.10 (20 tur, 10 pytań)  95% CI [1.05, 3.25] |
| Piśmiennictwo | 2.90 (20 tur, 10 pytań)  95% CI [2.15, 3.75] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.81 (77 tur, 39 pytań)  95% CI [0.53, 1.12] |
| bez referencji | 2.43 (81 tur, 41 pytań)  95% CI [1.95, 2.93] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.51
- **task_completion**: 0.51
- **usefulness**: 0.22
- **polish**: 0.40

## Odsetek odpowiedzi w języku polskim

**93.7%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 148 | 93.7% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 1 | 0.6% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 8 | 5.1% |

Wykryte inne języki — hne_Deva: 1.

## Tury bez oceny

- invalid_json: 2
