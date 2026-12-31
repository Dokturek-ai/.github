<a href="https://dokturek.ai/"><img src="https://raw.githubusercontent.com/Dokturek-ai/.github/main/profile/dokturek.svg" alt="Doktůrek" width="100%"></a>

<p align="center">
  <strong>Víc času na pacienty, míň na papíry.</strong><br>
  Vyvíjíme ambulantní informační systém pro české praktické lékaře.
</p>

<p align="center">
  <a href="https://dokturek.ai/jak-to-funguje">Jak Doktůrek funguje</a> &nbsp;·&nbsp;
  <a href="https://dokturek.ai/prevod-dat-a-propojeni-ordinace">Integrace a HL7 FHIR</a> &nbsp;·&nbsp;
  <a href="https://dokturek.ai/blog">Blog</a> &nbsp;·&nbsp;
  <a href="https://dokturek.ai/tym">Náš tým</a>
</p>

## Co vyvíjíme

Propojujeme kartotéku, dokumentaci a vykazování péče, aby lékař nemusel stejné údaje zadávat několikrát. Ze zápisu o návštěvě Doktůrek [navrhne kódy diagnóz a výkony pro pojišťovnu](https://dokturek.ai/kodovani-diagnoz-mkn-10). Lékař návrh zkontroluje, upraví a schválí.

### Standardy a metodiky

Při vývoji se řídíme [standardy elektronického zdravotnictví Ministerstva zdravotnictví ČR](https://ncez.mzcr.cz/cs/standardy-elektronickeho-zdravotnictvi-popis). Pro kódování diagnóz používáme [českou verzi MKN-10 od ÚZIS ČR](https://mkn10.uzis.cz/). U elektronických receptů postupujeme podle [technické dokumentace SÚKL](https://epreskripce.gov.cz/homepage/dodavatel/).

Pro výměnu zdravotních dat používáme [HL7 FHIR](https://hl7.org/fhir/), pro klinické pojmy SNOMED CT a pro laboratorní vyšetření LOINC.

<p align="center">
  <img src="https://raw.githubusercontent.com/Dokturek-ai/.github/main/profile/zdroje.svg" alt="MZ ČR, ÚZIS ČR, SÚKL a HL7 FHIR" width="420">
</p>

## Naše nástroje na GitHubu

| Repozitář | Co v něm najdete |
| :--- | :--- |
| [**knowledge-work-plugins**](https://github.com/Dokturek-ai/knowledge-work-plugins) | Pluginy pro Claude, se kterými náš tým pracuje na produktu, designu, marketingu a zákaznické podpoře. |
| [**developer-toolkit**](https://github.com/Dokturek-ai/developer-toolkit) | Skripty a konfigurace vývojářských nástrojů pro práci s platformou Medplum. |

Některé vývojářské nástroje mohou měnit data. Před použitím si přečtěte `README.md` a `RISK.md` konkrétního nástroje a vyzkoušejte ho lokálně na smyšlených datech. Údaje pacientů na GitHub nepatří.
