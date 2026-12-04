# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_24_iter_0000498_freqpen005_think · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260930T155108Z__poziomka_2026_09_24_iter_0000498_freqpen005_think__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 155 · Tury bez oceny: 5

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.10**  (155 tur, 80 pytań; 95% CI [0.83, 1.39])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.29 (78 tur, 78 pytań)  95% CI [0.88, 1.74] |
| Tura 2 | 0.91 (77 tur, 77 pytań)  95% CI [0.64, 1.21] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.25 (20 tur, 10 pytań)  95% CI [0.00, 0.55] |
| Ekstrakcja | 0.65 (20 tur, 10 pytań)  95% CI [0.40, 0.95] |
| Humanistyka | 1.20 (20 tur, 10 pytań)  95% CI [0.65, 1.80] |
| Matematyka | 1.00 (18 tur, 10 pytań)  95% CI [0.28, 2.21] |
| Wnioskowanie | 0.63 (19 tur, 10 pytań)  95% CI [0.25, 1.05] |
| Odgrywanie ról | 1.84 (19 tur, 10 pytań)  95% CI [1.00, 2.95] |
| Nauki ścisłe | 0.47 (19 tur, 10 pytań)  95% CI [0.11, 0.88] |
| Piśmiennictwo | 2.75 (20 tur, 10 pytań)  95% CI [2.10, 3.35] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.53 (75 tur, 40 pytań)  95% CI [0.28, 0.89] |
| bez referencji | 1.64 (80 tur, 41 pytań)  95% CI [1.24, 2.05] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.38
- **task_completion**: 0.34
- **usefulness**: 0.11
- **polish**: 0.28

## Odsetek odpowiedzi w języku polskim

**84.5%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 131 | 84.5% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 6 | 3.9% |
| pusta odpowiedź (model nic nie wygenerował) | 9 | 5.8% |
| nierozstrzygnięte (pewność < 0.5) | 8 | 5.2% |

Wykryte inne języki — cmn_Hans: 1.

## Tury bez oceny

- invalid_json: 5
