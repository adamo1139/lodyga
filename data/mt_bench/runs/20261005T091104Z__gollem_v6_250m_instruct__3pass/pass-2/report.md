# Łodyga — wyniki (Łodyga 0.1)

- Model: gollem_v6_250m_instruct · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261005T091104Z__gollem_v6_250m_instruct__3pass/pass-2/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.05**  (160 tur, 80 pytań; 95% CI [0.78, 1.39])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 0.95 (80 tur, 80 pytań)  95% CI [0.68, 1.26] |
| Tura 2 | 1.15 (80 tur, 80 pytań)  95% CI [0.79, 1.60] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 1.10 (20 tur, 10 pytań)  95% CI [0.15, 2.80] |
| Ekstrakcja | 0.80 (20 tur, 10 pytań)  95% CI [0.45, 1.15] |
| Humanistyka | 1.60 (20 tur, 10 pytań)  95% CI [0.65, 3.10] |
| Matematyka | 0.80 (20 tur, 10 pytań)  95% CI [0.55, 1.05] |
| Wnioskowanie | 1.35 (20 tur, 10 pytań)  95% CI [0.65, 2.40] |
| Odgrywanie ról | 0.70 (20 tur, 10 pytań)  95% CI [0.40, 1.00] |
| Nauki ścisłe | 0.80 (20 tur, 10 pytań)  95% CI [0.40, 1.20] |
| Piśmiennictwo | 1.25 (20 tur, 10 pytań)  95% CI [0.80, 1.85] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.01 (79 tur, 40 pytań)  95% CI [0.62, 1.54] |
| bez referencji | 1.09 (81 tur, 41 pytań)  95% CI [0.76, 1.55] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.26
- **task_completion**: 0.15
- **usefulness**: 0.07
- **polish**: 0.57

## Odsetek odpowiedzi w języku polskim

**90.0%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 144 | 90.0% |
| inny język | 6 | 3.8% |
| brak treści językowej (tabele, kod, liczby) | 4 | 2.5% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 6 | 3.8% |

Wykryte inne języki — eng_Latn: 4, slk_Latn: 1, swe_Latn: 1.

## Tury bez oceny

Brak.
