# Long-tailed klasifikace obrázků na CIFAR-100-LT

Semestrální projekt z předmětu Deep Learning.

Projekt porovnává vlastní konvoluční síť (model A) a předtrénovaný ResNet-50 s lineární hlavou (model B) na CIFAR-100 s výrazně nevyváženými třídami (poměr 100:1). Zkoumá se vliv ztrátové funkce (cross-entropy, vážená cross-entropy, logit adjustment) a vliv self-supervised předtrénování (SimCLR).


## Obsah repozitáře

- semestralni_projekt_krizanek.ipynb – celý kód (data, trénování, vyhodnocení) včetně výstupů
- requirements.txt – potřebné knihovny
- report - technická zpráva v LaTeXu
- Technicka_zprava_krizanek.pdf - technická zpráva ve formátu PDF


## Návod k reprodukci výsledků

1. Otevřete notebook v Google Colabu a nastavte GPU na T4 GPU. Lokálně stačí `pip install -r requirements.txt`.
2. **Příprava dat:** probíhá automaticky v části 1 notebooku. Stáhne se CIFAR-100, vytvoří se long-tailed trénovací množina, vyvážená validační množina (20 obrázků na třídu) a použije se původní vyvážený test. Data se do repozitáře neukládají.
3. **Trénování:** spusťte všechny buňky zeshora dolů (Run all). Část 6 hledá hyperparametry (Optuna), část 7 a 8 provádí finální běhy a experimenty. Celý běh trvá zhruba 40 minut.
4. **Vyhodnocení:** výsledné tabulky a grafy vznikají v části 9 notebooku.


## Hardware a náhodnost

- Hardware: NVIDIA Tesla T4 (Google Colab).
- Náhodná semena: finální běhy používají seedy 0, 1, 2. Výběr dat i Optuna používají seed 0.
- Výsledky na GPU se mohou při stejném seedu mírně lišit.


## Kde najít výsledky

Všechny tabulky a grafy jsou ve výstupech notebooku, v části 9 (hlavní výsledková tabulka, náročnost modelů, grafy). Podrobný popis a diskuze jsou v technické zprávě.


## Hlavní zjištění

Předtrénovaný ResNet-50 překonal vlastní CNN o 24 procentních bodů v accuracy (57,6 % proti 33,4 %). Logit adjustment výrazně zvýšil přesnost na vzácných třídách (o 15,5 p.b. u modelu A a o 19,7 p.b. u modelu B) za cenu poklesu na častých třídách. Self-supervised předtrénování SimCLR v této malé konfiguraci nepomohlo.


## Využití generativní AI

Při návrhu kódu, experimentů, a při vysvětlování metod byla využita generativní AI (Claude a Gemini). Správnost byla ověřována spuštěním kódu a kontrolou výsledků.
