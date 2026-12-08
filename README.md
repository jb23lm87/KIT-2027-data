# Measuring an Individual’s Personal Cybersecurity Maturity: A Scored Instrument and Its Validation (Dataset & Tool)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24969040.svg)](https://doi.org/10.5281/zenodo.24969040)

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

Tento repozitár obsahuje podkladové empirické dáta, vyhodnocovací nástroj a kódovaciu knihu k vedeckému článku:  
*This repository contains the underlying empirical data, evaluation instrument, and codebook for the research paper:*

> **Measuring an Individual’s Personal Cybersecurity Maturity: A Scored Instrument and Its Validation**  
> **Authors:** Július Baráth, Miroslav Ďulík, Marcel Harakaľ, Martin Révay, Marek Benčík  
> **Affiliation:** Department of Informatics, Armed Forces Academy of General M. R. Štefánik, Liptovský Mikuláš, Slovakia  
> **Contact:** miroslav.dulikml@aos.sk  
> **ORCID:** [0000-0001-9184-5014](https://orcid.org/0000-0001-9184-5014) (Baráth), [0009-0007-1668-9390](https://orcid.org/0009-0007-1668-9390) (Harakaľ), [0009-0005-0204-241X](https://orcid.org/0009-0005-0204-241X) (Révay), [0009-0008-8716-8848](https://orcid.org/0009-0008-8716-8848) (Benčík)

---

## Obsah repozitára / Repository Structure

* **`codebook.md`** – Bilingválna (SK/EN) kódovacia kniha obsahujúca definície všetkých 45 premenných, hodnotiacich škál, domén, matematických vzorcov výpočtu skóre a prahových hodnôt úrovní zrelosti. *(Bilingual SK/EN codebook defining all 45 variables, scales, domains, scoring formulas, and maturity thresholds.)*
* **`LICENSE.md`** – Licenčné podmienky sprístupnenia dát (Creative Commons Attribution 4.0 International). *(Dataset license terms.)*
* **`dotaznik_osobna_kyberneticka_bezpecnost_v4a_short.xlsx`** – Metodický návod, zoznam 38 položiek s váhami ($w_i$) a nákladmi ($c_i$) overenými Delphi panelom, a automatizovaný výpočtový hárok pre určenie úrovne zrelosti ($L_0$–$L_3$) a plánu zlepšovania. *(Methodological instructions, 38 Delphi-validated items with weights and costs, and automated scoring spreadsheet.)*
* **Dátové súbory respondentov ($N = 238$) / Respondent Datasets:**
  * `SNIT Študent 1-2 ročník AOS(1-56).xlsx` ($n = 56$) – Študenti 1.–2. ročníka AOS (ne-IT zameranie) / *1st–2nd year non-IT students*
  * `SIT Študent 3-5 ročník AOS.(1-46).xlsx` ($n = 46$) – Študenti 3.–5. ročníka AOS (IT zameranie) / *3rd–5th year IT students*
  * `ZIT zamestnanec IT špecialista(1-47).xlsx` ($n = 47$) – Zamestnanci – IT špecialisti / *IT specialists*
  * `ZNIT zamestnanec nie-IT špecialista(1-36).xlsx` ($n = 36$) – Zamestnanci – nie-IT špecialisti / *Non-IT employees (cohort 1)*
  * `AIB Anketa Informačnej bezpečnosti 2026(1-53).xlsx` ($n = 53$) – Účastníci Ankety informačnej bezpečnosti 2026 (prevažne seniori $65+$ a kategória $50\text{–}64$ rokov; v článku rozdelené na podskupiny Seniori $n=41$ a Non-IT zamestnanci $n=12$) / *Information Security Survey 2026 participants (predominantly seniors 65+ and 50–64 age group)*

---

## Metodika výpočtu skóre / Scoring Methodology Summary

Nástroj hodnotí **38 položiek** rozdelených do **6 domén** na 3-stupňovej škále ($r_i \in \{0, 1, 2\}$, s možnosťou `NA` – netýka sa). Každá položka má expertnú váhu $w_i \in \{1, 2, 3\}$ (celkový súčet váh je $88$) a nákladovosť $c_i \in \{1, 2, 3\}$.

1. **Index domény ($S_d$) a celkový index ($S$):**
   $$S(I) = 100 \cdot \frac{\sum_{i \in I} w_i r_i}{2 \sum_{i \in I} w_i}$$
   *(Položky s odpoveďou `NA` sú vylúčené z čitateľa aj menovateľa.)*

2. **Pravidlo najslabšieho článku (Weakest-Domain Rule):**
   Úroveň zrelosti $L \in \{0, 1, 2, 3\}$ je dosiahnutá len vtedy, ak celkový index $S \ge T_k$ **a súčasne** každá jednotlivá doména spĺňa minimum $\min_d S_d \ge M_k$:
   * **Level 1 (Basic User Awareness):** $S \ge 35$ a $\min_d S_d \ge 20$
   * **Level 2 (Competent User):** $S \ge 60$ a $\min_d S_d \ge 40$
   * **Level 3 (Security Specialist):** $S \ge 85$ a $\min_d S_d \ge 60$

3. **Prioritizácia krokov zlepšenia ($P_i$):**
   $$P_i = \frac{w_i (2 - r_i)}{c_i}$$

---

## Ochrana osobných údajov / Privacy & Ethics

Všetky dáta boli zbierané anonymne. Identifikačné polia (e-mail, meno) boli pred exportom odstránené/anonymizované (`anonymous` / prázdne hodnoty) v súlade s nariadením GDPR.