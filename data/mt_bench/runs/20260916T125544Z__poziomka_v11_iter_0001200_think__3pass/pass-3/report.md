# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_v11_iter_0001200_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260916T125544Z__poziomka_v11_iter_0001200_think__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.29**  (158 tur, 80 pytań; 95% CI [0.18, 0.42])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 0.29 (80 tur, 80 pytań)  95% CI [0.12, 0.49] |
| Tura 2 | 0.29 (78 tur, 78 pytań)  95% CI [0.17, 0.44] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.05 (20 tur, 10 pytań)  95% CI [0.00, 0.15] |
| Ekstrakcja | 0.05 (20 tur, 10 pytań)  95% CI [0.00, 0.15] |
| Humanistyka | 0.55 (20 tur, 10 pytań)  95% CI [0.20, 0.90] |
| Matematyka | 0.28 (18 tur, 10 pytań)  95% CI [0.06, 0.50] |
| Wnioskowanie | 0.15 (20 tur, 10 pytań)  95% CI [0.00, 0.35] |
| Odgrywanie ról | 0.40 (20 tur, 10 pytań)  95% CI [0.05, 0.80] |
| Nauki ścisłe | 0.30 (20 tur, 10 pytań)  95% CI [0.00, 0.70] |
| Piśmiennictwo | 0.55 (20 tur, 10 pytań)  95% CI [0.00, 1.20] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.14 (77 tur, 40 pytań)  95% CI [0.06, 0.23] |
| bez referencji | 0.43 (81 tur, 41 pytań)  95% CI [0.23, 0.66] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.10
- **task_completion**: 0.10
- **usefulness**: 0.03
- **polish**: 0.06

## Odsetek odpowiedzi w języku polskim

**55.1%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 87 | 55.1% |
| inny język | 2 | 1.3% |
| brak treści językowej (tabele, kod, liczby) | 1 | 0.6% |
| pusta odpowiedź (model nic nie wygenerował) | 65 | 41.1% |
| nierozstrzygnięte (pewność < 0.5) | 3 | 1.9% |

Wykryte inne języki — deu_Latn: 2.

## Tury bez oceny

- invalid_json: 2
