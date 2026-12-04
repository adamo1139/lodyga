# Łodyga — wyniki (Łodyga 0.1)

- Model: gollem_v6_250m_instruct · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261005T091104Z__gollem_v6_250m_instruct__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 160 · Tury bez oceny: 0

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.09**  (160 tur, 80 pytań; 95% CI [0.86, 1.36])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.06 (80 tur, 80 pytań)  95% CI [0.76, 1.41] |
| Tura 2 | 1.12 (80 tur, 80 pytań)  95% CI [0.84, 1.48] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 1.05 (20 tur, 10 pytań)  95% CI [0.20, 2.35] |
| Ekstrakcja | 0.70 (20 tur, 10 pytań)  95% CI [0.40, 1.00] |
| Humanistyka | 1.10 (20 tur, 10 pytań)  95% CI [0.80, 1.40] |
| Matematyka | 0.65 (20 tur, 10 pytań)  95% CI [0.40, 0.90] |
| Wnioskowanie | 1.30 (20 tur, 10 pytań)  95% CI [0.70, 2.20] |
| Odgrywanie ról | 1.05 (20 tur, 10 pytań)  95% CI [0.65, 1.55] |
| Nauki ścisłe | 0.70 (20 tur, 10 pytań)  95% CI [0.40, 1.00] |
| Piśmiennictwo | 2.20 (20 tur, 10 pytań)  95% CI [1.40, 3.10] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.89 (79 tur, 40 pytań)  95% CI [0.56, 1.31] |
| bez referencji | 1.30 (81 tur, 41 pytań)  95% CI [1.01, 1.62] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.29
- **task_completion**: 0.20
- **usefulness**: 0.06
- **polish**: 0.54

## Odsetek odpowiedzi w języku polskim

**88.8%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 142 | 88.8% |
| inny język | 6 | 3.8% |
| brak treści językowej (tabele, kod, liczby) | 3 | 1.9% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 9 | 5.6% |

Wykryte inne języki — cmn_Hans: 1, deu_Latn: 1, eng_Latn: 3, nld_Latn: 1.

## Tury bez oceny

Brak.
