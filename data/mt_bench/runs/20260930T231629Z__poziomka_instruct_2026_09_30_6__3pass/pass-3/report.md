# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_instruct_2026_09_30_6 · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260930T231629Z__poziomka_instruct_2026_09_30_6__3pass/pass-3/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.83**  (158 tur, 80 pytań; 95% CI [1.51, 2.16])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 2.27 (79 tur, 79 pytań)  95% CI [1.76, 2.81] |
| Tura 2 | 1.39 (79 tur, 79 pytań)  95% CI [1.01, 1.82] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.95 (20 tur, 10 pytań)  95% CI [0.35, 1.65] |
| Ekstrakcja | 1.40 (20 tur, 10 pytań)  95% CI [0.75, 2.10] |
| Humanistyka | 1.75 (20 tur, 10 pytań)  95% CI [0.85, 2.70] |
| Matematyka | 2.17 (18 tur, 10 pytań)  95% CI [0.93, 3.47] |
| Wnioskowanie | 2.20 (20 tur, 10 pytań)  95% CI [1.35, 3.05] |
| Odgrywanie ról | 2.90 (20 tur, 10 pytań)  95% CI [1.75, 4.05] |
| Nauki ścisłe | 1.45 (20 tur, 10 pytań)  95% CI [0.90, 2.15] |
| Piśmiennictwo | 1.85 (20 tur, 10 pytań)  95% CI [1.40, 2.30] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 1.53 (77 tur, 40 pytań)  95% CI [1.08, 2.01] |
| bez referencji | 2.11 (81 tur, 41 pytań)  95% CI [1.68, 2.56] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.65
- **task_completion**: 0.54
- **usefulness**: 0.20
- **polish**: 0.44

## Odsetek odpowiedzi w języku polskim

**96.2%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 152 | 96.2% |
| inny język | 1 | 0.6% |
| brak treści językowej (tabele, kod, liczby) | 4 | 2.5% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 1 | 0.6% |

Wykryte inne języki — deu_Latn: 1.

## Tury bez oceny

- invalid_json: 2
