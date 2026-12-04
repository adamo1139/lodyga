# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_v11_iter_0000800_nothink · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260916T133350Z__poziomka_v11_iter_0000800_nothink__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 157 · Tury bez oceny: 3

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.14**  (157 tur, 80 pytań; 95% CI [0.83, 1.47])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.04 (80 tur, 80 pytań)  95% CI [0.70, 1.40] |
| Tura 2 | 1.25 (77 tur, 77 pytań)  95% CI [0.84, 1.69] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.20 (20 tur, 10 pytań)  95% CI [0.00, 0.60] |
| Ekstrakcja | 0.20 (20 tur, 10 pytań)  95% CI [0.05, 0.35] |
| Humanistyka | 2.20 (20 tur, 10 pytań)  95% CI [1.40, 2.95] |
| Matematyka | 0.53 (17 tur, 10 pytań)  95% CI [0.19, 0.88] |
| Wnioskowanie | 0.80 (20 tur, 10 pytań)  95% CI [0.10, 1.95] |
| Odgrywanie ról | 1.95 (20 tur, 10 pytań)  95% CI [0.95, 2.95] |
| Nauki ścisłe | 0.85 (20 tur, 10 pytań)  95% CI [0.30, 1.45] |
| Piśmiennictwo | 2.30 (20 tur, 10 pytań)  95% CI [1.40, 3.20] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.42 (76 tur, 40 pytań)  95% CI [0.17, 0.78] |
| bez referencji | 1.81 (81 tur, 41 pytań)  95% CI [1.37, 2.27] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.45
- **task_completion**: 0.34
- **usefulness**: 0.16
- **polish**: 0.18

## Odsetek odpowiedzi w języku polskim

**93.6%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 147 | 93.6% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 6 | 3.8% |

Wykryte inne języki — hin_Deva: 1.

## Tury bez oceny

- invalid_json: 3
