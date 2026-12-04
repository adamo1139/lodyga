# Łodyga — wyniki (Łodyga 0.1)

- Model: poziomka_iter_0001718_chat_nothink · Sędzia: openai/gpt-5.6-luna
- Oceny: `/home/adamo/projects/pretain_pol/eval_sft/polish_mt_bench/data/mt_bench/runs/20260916T122647Z__poziomka_iter_0001718_chat_nothink/judgments.jsonl`
- Bootstrap: 10000 iteracji, seed 12345 (resampling pytań z zachowaniem obu tur razem)
- Tury ocenione: 158 · Tury bez oceny: 2

## Wynik ogólny (średnia arytmetyczna wszystkich ocenionych tur)

**1.33**  (158 tur, 80 pytań; 95% CI [1.02, 1.66])

## Średnie wg metryki

| Metryka | Średnia |
|---|---|
| Tura 1 | 1.54 (80 tur, 80 pytań)  95% CI [1.14, 1.99] |
| Tura 2 | 1.12 (78 tur, 78 pytań)  95% CI [0.78, 1.49] |

## Średnie wg kategorii

| Kategoria | Średnia |
|---|---|
| Kodowanie | 0.00 (20 tur, 10 pytań)  95% CI [0.00, 0.00] |
| Ekstrakcja | 0.40 (20 tur, 10 pytań)  95% CI [0.10, 0.75] |
| Humanistyka | 2.35 (20 tur, 10 pytań)  95% CI [1.55, 3.20] |
| Matematyka | 0.56 (18 tur, 10 pytań)  95% CI [0.21, 1.00] |
| Wnioskowanie | 1.10 (20 tur, 10 pytań)  95% CI [0.35, 2.20] |
| Odgrywanie ról | 2.85 (20 tur, 10 pytań)  95% CI [1.95, 3.70] |
| Nauki ścisłe | 1.15 (20 tur, 10 pytań)  95% CI [0.70, 1.60] |
| Piśmiennictwo | 2.15 (20 tur, 10 pytań)  95% CI [1.30, 2.95] |

## Odniesienia (z / bez referencji)

| Grupa | Średnia |
|---|---|
| z referencją | 0.61 (77 tur, 40 pytań)  95% CI [0.33, 0.96] |
| bez referencji | 2.01 (81 tur, 41 pytań)  95% CI [1.57, 2.46] |

## Średnie wymiarów (na ocenioną turę)

- **correctness**: 0.47
- **task_completion**: 0.41
- **usefulness**: 0.13
- **polish**: 0.32

## Odsetek odpowiedzi w języku polskim

**94.3%** odpowiedzi rozpoznano jako polskie (detektor: HPLT/OpenLID-v3, próg pewności 0.5; statystyka opisowa, nie czynnik mnożący wynik).

| Klasyfikacja | Tury | Udział |
|---|---:|---:|
| polski | 149 | 94.3% |
| inny język | 0 | 0.0% |
| brak treści językowej (tabele, kod, liczby) | 1 | 0.6% |
| pusta odpowiedź (model nic nie wygenerował) | 0 | 0.0% |
| nierozstrzygnięte (pewność < 0.5) | 8 | 5.1% |

## Tury bez oceny

- invalid_json: 2
