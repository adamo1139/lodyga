# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_2026_09_24_iter_0000100_freqpen005 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260924T182101Z__poziomka_2026_09_24_iter_0000100_freqpen005__2pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 154 · Tury bez oceny: 6

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.49**  (154 tur, 80 pytań; 95% CI [1.22, 1.77])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.61 (77 tur, 77 pytań)  95% CI [1.23, 2.03] |
| Tura 2 | 1.36 (77 tur, 77 pytań)  95% CI [1.00, 1.77] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.79 (19 tur, 10 pytań)  95% CI [0.37, 1.22] |
| Ekstrakcja | 0.60 (20 tur, 10 pytań)  95% CI [0.20, 1.00] |
| Humanistyka | 2.20 (20 tur, 10 pytań)  95% CI [1.35, 3.05] |
| Matematyka | 1.11 (18 tur, 10 pytań)  95% CI [0.61, 1.56] |
| Wnioskowanie | 1.50 (20 tur, 10 pytań)  95% CI [0.80, 2.35] |
| Odgrywanie ról | 1.61 (18 tur, 10 pytań)  95% CI [0.88, 2.53] |
| Nauki ścisłe | 1.84 (19 tur, 10 pytań)  95% CI [1.06, 2.67] |
| Piśmiennictwo | 2.20 (20 tur, 10 pytań)  95% CI [1.45, 2.85] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.99 (76 tur, 40 pytań)  95% CI [0.71, 1.30] |
| bez referencji | 1.97 (78 tur, 41 pytań)  95% CI [1.58, 2.37] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.52
- **task_completion**: 0.44
- **usefulness**: 0.15
- **polish**: 0.38

## Odsetek odpowiedzi w języku polskim

**93.5%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 144 | 93.5% |
| inny język | 2 | 1.3% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 5 | 3.2% |

Wykryte inne języki — deu_Latn: 1, srp_Latn: 1.

## Tury bez oceny

- invalid_json: 6
