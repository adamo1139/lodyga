# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_5 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260930T223232Z__poziomka_instruct_2026_09_30_5__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.49**  (158 tur, 80 pytań; 95% CI [1.21, 1.78])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.65 (79 tur, 79 pytań)  95% CI [1.27, 2.06] |
| Tura 2 | 1.33 (79 tur, 79 pytań)  95% CI [1.00, 1.71] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.60 (20 tur, 10 pytań)  95% CI [0.20, 1.10] |
| Ekstrakcja | 0.85 (20 tur, 10 pytań)  95% CI [0.50, 1.15] |
| Humanistyka | 2.25 (20 tur, 10 pytań)  95% CI [1.60, 2.90] |
| Matematyka | 1.33 (18 tur, 10 pytań)  95% CI [0.75, 2.06] |
| Wnioskowanie | 1.30 (20 tur, 10 pytań)  95% CI [0.65, 2.35] |
| Odgrywanie ról | 2.40 (20 tur, 10 pytań)  95% CI [1.45, 3.35] |
| Nauki ścisłe | 1.00 (20 tur, 10 pytań)  95% CI [0.55, 1.50] |
| Piśmiennictwo | 2.15 (20 tur, 10 pytań)  95% CI [1.45, 3.05] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.00 (77 tur, 40 pytań)  95% CI [0.69, 1.37] |
| bez referencji | 1.95 (81 tur, 41 pytań)  95% CI [1.56, 2.37] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.49
- **task_completion**: 0.39
- **usefulness**: 0.13
- **polish**: 0.48

## Odsetek odpowiedzi w języku polskim

**96.2%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 152 | 96.2% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 4 | 2.5% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 2 | 1.3% |

## Tury bez oceny

- invalid_json: 2
