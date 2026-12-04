# Łodyga — wyniki (Łodyga 0.1)

- Model: gollem_v6_250m_instruct · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20261005T091104Z__gollem_v6_250m_instruct__3pass/pass-1/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 159 · Tury bez oceny: 1

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**0.87**  (159 tur, 80 pytań; 95% CI [0.69, 1.04])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 0.86 (79 tur, 79 pytań)  95% CI [0.67, 1.08] |
| Tura 2 | 0.88 (80 tur, 80 pytań)  95% CI [0.64, 1.15] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.35 (20 tur, 10 pytań)  95% CI [0.10, 0.60] |
| Ekstrakcja | 0.47 (19 tur, 10 pytań)  95% CI [0.11, 0.94] |
| Humanistyka | 1.10 (20 tur, 10 pytań)  95% CI [0.75, 1.50] |
| Matematyka | 0.80 (20 tur, 10 pytań)  95% CI [0.55, 1.05] |
| Wnioskowanie | 1.00 (20 tur, 10 pytań)  95% CI [0.25, 1.85] |
| Odgrywanie ról | 0.85 (20 tur, 10 pytań)  95% CI [0.45, 1.30] |
| Nauki ścisłe | 1.25 (20 tur, 10 pytań)  95% CI [0.70, 1.85] |
| Piśmiennictwo | 1.10 (20 tur, 10 pytań)  95% CI [0.80, 1.40] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.68 (79 tur, 40 pytań)  95% CI [0.44, 0.96] |
| bez referencji | 1.05 (80 tur, 41 pytań)  95% CI [0.84, 1.27] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.23
- **task_completion**: 0.17
- **usefulness**: 0.02
- **polish**: 0.45

## Odsetek odpowiedzi w języku polskim

**92.5%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 147 | 92.5% |
| inny język | 4 | 2.5% |
| brak treści językowej (tabele, kod, liczby) | 1 | 0.6% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 7 | 4.4% |

Wykryte inne języki — eng_Latn: 2, hin_Deva: 2.

## Tury bez oceny

- invalid_json: 1
