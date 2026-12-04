# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_v11_iter_0000800_nothink · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260916T133350Z__poziomka_v11_iter_0000800_nothink__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.15**  (158 tur, 80 pytań; 95% CI [0.89, 1.42])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.23 (78 tur, 78 pytań)  95% CI [0.91, 1.58] |
| Tura 2 | 1.06 (80 tur, 80 pytań)  95% CI [0.75, 1.40] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.35 (20 tur, 10 pytań)  95% CI [0.00, 0.70] |
| Ekstrakcja | 0.40 (20 tur, 10 pytań)  95% CI [0.10, 0.80] |
| Humanistyka | 2.25 (20 tur, 10 pytań)  95% CI [1.30, 3.25] |
| Matematyka | 0.26 (19 tur, 10 pytań)  95% CI [0.06, 0.50] |
| Wnioskowanie | 0.95 (20 tur, 10 pytań)  95% CI [0.65, 1.25] |
| Odgrywanie ról | 1.70 (20 tur, 10 pytań)  95% CI [0.90, 2.65] |
| Nauki ścisłe | 0.85 (20 tur, 10 pytań)  95% CI [0.40, 1.35] |
| Piśmiennictwo | 2.42 (19 tur, 10 pytań)  95% CI [1.90, 3.05] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.42 (78 tur, 40 pytań)  95% CI [0.27, 0.59] |
| bez referencji | 1.85 (80 tur, 41 pytań)  95% CI [1.45, 2.26] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.39
- **task_completion**: 0.35
- **usefulness**: 0.15
- **polish**: 0.25

## Odsetek odpowiedzi w języku polskim

**95.6%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 151 | 95.6% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 4 | 2.5% |

## Tury bez oceny

- invalid_json: 2
