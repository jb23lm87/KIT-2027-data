# Kódovacia kniha dátového súboru (Codebook)

**Názov projektu / Project Title:** Measuring an Individual’s Personal Cybersecurity Maturity: A Scored Instrument and Its Validation

**Autori / Authors:** Július Baráth, Miroslav Ďulík, Marcel Harakaľ, Martin Révay, Marek Benčík (Armed Forces Academy of General M. R. Štefánik, Liptovský Mikuláš, Slovakia)

**Verzia nástroja / Instrument Version:** `dotaznik_osobna_kyberneticka_bezpecnost_v4a_short`

**Jazyky / Languages:** Slovenčina (SK) / English (EN)

**Dátum vytvorenia / Date:** December 2026

## 1. Prehľad dátových súborov / Dataset Overview

Podkladové dáta pozostávajú z piatich samostatných dátových súborov (kohort) zozbieraných prostredníctvom rovnakého dotazníkového nástroja, doplnených o metodický a vyhodnocovací hárok (`dotaznik_osobna_kyberneticka_bezpecnost_v4a_short.xlsx`).

*The underlying data consist of five separate datasets (cohorts) collected using the identical survey instrument, accompanied by a methodological and evaluation workbook (`dotaznik_osobna_kyberneticka_bezpecnost_v4a_short.xlsx`).*

| Súbor / File Name | Kód skupiny / Group Code | Popis cieľovej skupiny (SK) | Target Group Description (EN) | Počet respondentov / Sample Size ($N$) | 
| ----- | ----- | ----- | ----- | ----- | 
| `AIB Anketa Informačnej bezpečnosti 2026(1-53).xlsx` | `AIB` | Účastníci Ankety informačnej bezpečnosti 2026 — **obsahuje dve kategórie respondentov**: seniorov vo veku `65+` ($n = 41$) a pracujúcich dospelých mimo IT vo veku `35-49` a `50-64` ($n = 12$) | Participants of the Information Security Survey 2026 — **contains two respondent categories**: seniors aged `65+` ($n = 41$) and non-IT working adults aged `35-49` and `50-64` ($n = 12$) | 53 | 
| `SNIT Študent 1-2 ročník AOS(1-56).xlsx` | `SNIT` | Študenti 1. – 2. ročníka Akadémie ozbrojených síl (AOS), ne-IT zameranie | 1st–2nd year students of the Armed Forces Academy (AOS), non-IT specialization | 56 | 
| `SIT Študent 3-5 ročník AOS.(1-46).xlsx` | `SIT` | Študenti 3. – 5. ročníka Akadémie ozbrojených síl (AOS), IT zameranie | 3rd–5th year students of the Armed Forces Academy (AOS), IT specialization | 46 | 
| `ZNIT zamestnanec nie-IT špecialista(1-36).xlsx` | `ZNIT` | Zamestnanci – nie-IT špecialisti (primárna kohorta) | Employees – non-IT specialists (primary cohort) | 36 | 
| `ZIT zamestnanec IT špecialista(1-47).xlsx` | `ZIT` | Zamestnanci – IT špecialisti | Employees – IT specialists | 47 | 
| **Spolu / Total** | — | **Všetky kohorty spolu** | **All cohorts combined** | **238** | 

> **Poznámka k mapovaniu analytických skupín v článku (Tabuľka IV) / Note on Mapping to Analytical Groups in the Paper (Table IV):**
> Súbor `AIB` zahŕňa dve vekovo a profesijne odlišné kategórie. Pre účely porovnávacej štatistickej analýzy vo vedeckom článku sú respondenti zo súboru `AIB` vo veku `65+` ($n = 41$) analyzovaní ako samostatná skupina **Seniors** ($n = 41$), zatiaľ čo zvyšní respondenti zo súboru `AIB` v produktívnom veku `35-49` ($n = 2$) a `50-64` ($n = 10$) sú zlúčení so súborom `ZNIT` ($n = 36$) do spoločnej skupiny **Non-IT employees** ($n = 48$).
>
> *The `AIB` file encompasses two distinct age and occupational categories. For the comparative statistical analysis in the research article, respondents from `AIB` aged `65+` ($n = 41$) are analyzed as the **Seniors** group ($n = 41$), whereas the remaining working-age respondents from `AIB` aged `35-49` ($n = 2$) and `50-64` ($n = 10$) are merged with the `ZNIT` file ($n = 36$) to form the **Non-IT employees** group ($n = 48$).*

## 2. Hodnotiace škály a jednotky / Measurement Scales and Units

### 2.1 Položky kybernetickej hygieny a správania ($Q1$ – $Q38$) / Cybersecurity Hygiene & Behavior Items

Všetkých 38 obsahových položiek sa meria na 3-stupňovej ordinálnej škále implementácie (zavedenia bezpečnostného opatrenia do praxe):

*All 38 substantive items are measured on a 3-point ordinal implementation scale (adoption of the security measure in practice):*

| Hodnota / Value | Slovenský popis (SK) | English Label (EN) | Význam pre výpočet skóre / Scoring Meaning | 
| ----- | ----- | ----- | ----- | 
| **`0`** | **Nie** (opatrenie nepoužívam / nie je zavedené) | **No** (measure not used / not implemented) | $0$ bodov / points | 
| **`1`** | **Čiastočne** (opatrenie používam len niekedy alebo na časti účtov/zariadení) | **Partially** (used occasionally or on a subset of accounts/devices) | $1$ bod / point | 
| **`2`** | **Áno** (opatrenie používam dôsledne a pravidelne) | **Yes** (used consistently and regularly) | $2$ body / points | 
| **`NA` / prázdne** | **Netýka sa / Nezodpovedané** (napr. respondent nepoužíva AI nástroje, nevlastní IoT alebo otázku preskočil) | **Not Applicable (N/A) / Missing** (e.g., respondent does not use AI tools, owns no IoT, or skipped the item) | **Vylúčené z menovateľa** pri výpočte skóre / **Excluded from the denominator** during score calculation | 

### 2.2 Demografická premenná: Vek (`AGE`) / Demographic Variable: Age

* **Jednotka / Unit:** Roky (vekové intervaly) / Years (age brackets)

* **Kategórie / Categories:** `18–24` (v niektorých exportoch zapísané ako `18-24`), `25-34`, `35-49`, `50-64`, `65+`.

### 2.3 Časové údaje (`START_TIME`, `COMPLETION_TIME`) / Timestamps

* **Formát / Format:** `MM/DD/YY HH:MM:SS` (export z MS Forms / MS Forms export format).

## 3. Vysvetlivky premenných / Variable Dictionary

Každý zo surových súborov `.xlsx` obsahuje 45 stĺpcov. V tabuľke nižšie sú priradené štandardizované kódy premenných (`Variable Code`) pre účely štatistického spracovania (R, Python, SPSS) spolu s pôvodným znením v slovenčine a prekladom do angličtiny.

*Each raw `.xlsx` file contains 45 columns. The table below assigns standardized variable codes (`Variable Code`) for statistical processing (R, Python, SPSS) alongside the original Slovak wording and English translation.*

### 3.1 Administratívne metadáta / Administrative Metadata (Stĺpce / Columns 1–6)

| Stĺpec / Col | Kód premennej / Variable Code | Typ / Type | Pôvodný názov (SK) | Variable Description (EN) | Hodnoty / Values | 
| ----- | ----- | ----- | ----- | ----- | ----- | 
| 1 | `RESP_ID` | Integer | ID | Sequential respondent identifier within the specific cohort file | `1` – $N$ | 
| 2 | `START_TIME` | Datetime | Počiatočný čas | Timestamp when the respondent opened the survey | `MM/DD/YY HH:MM:SS` | 
| 3 | `COMPLETION_TIME` | Datetime | Čas dokončenia | Timestamp when the respondent submitted the survey | `MM/DD/YY HH:MM:SS` | 
| 4 | `EMAIL` | String | E-mail | Respondent email (anonymized during data collection) | `"anonymous"` | 
| 5 | `NAME` | String | Meno | Respondent name (empty due to anonymization) | `NA` (prázdne / empty) | 
| 6 | `LAST_MODIFIED` | Datetime | Čas poslednej úpravy | Timestamp of last modification (empty in MS Forms export) | `NA` (prázdne / empty) | 

### 3.2 Obsahové položky rozdelené podľa domén / Substantive Items by Domain (Stĺpce / Columns 7–44)

#### Doména A: Identita, autentifikácia a prístupy / Domain A: Identity, Authentication, and Access ($Q1$ – $Q8$)

| Stĺpec / Col | Kód / Code | Pôvodné znenie položky (SK) | Item Wording (EN) | Škála / Scale | 
| ----- | ----- | ----- | ----- | ----- | 
| 7 | `Q01_MFA_CRIT` | Kritické účty (e-mail, banka, hlavný účet cloudu/platformy) majú zapnuté overenie viacerými faktormi (MFA Multi-Factor Authentication). | Critical accounts (email, banking, primary cloud/platform account) have multi-factor authentication (MFA) enabled. | `0`, `1`, `2`, `NA` | 
| 8 | `Q02_PASS_UNIQ` | Na dôležitých službách používam rôzne, dlhé heslá alebo frázy (nepoužívam rovnaké heslo na viacerých službách). | I use different, long passwords or passphrases for important services (I do not reuse the same password across multiple services). | `0`, `1`, `2`, `NA` | 
| 9 | `Q03_PASS_SAFE` | Heslá neukladám v nezabezpečenej forme (papier pri počítači, nešifrovaná poznámka alebo súbor). | I do not store passwords in an unsecured form (paper near the computer, unencrypted note, or file). | `0`, `1`, `2`, `NA` | 
| 10 | `Q04_PASS_MGR` | Na generovanie a ukladanie unikátnych hesiel používam správcu hesiel. | I use a password manager to generate and store unique passwords. | `0`, `1`, `2`, `NA` | 
| 11 | `Q05_MFA_OTHER` | MFA (MFA - Multi-Factor Authentication) mám zapnuté aj na sociálnych sieťach, e-shopoch, účte štátnej e-identity a účte platformy (Apple/Google/Microsoft). | I also have MFA enabled on social networks, e-shops, national e-ID accounts, and platform accounts (Apple/Google/Microsoft). | `0`, `1`, `2`, `NA` | 
| 12 | `Q06_MFA_APP` | Ako druhý faktor používam aplikáciu na kódy (TOTP - Time-based One-Time Password), push schválenie alebo biometriu zariadenia, nie iba SMS. | As a second factor, I use an authenticator app (TOTP), push approval, or device biometrics, not just SMS. | `0`, `1`, `2`, `NA` | 
| 13 | `Q07_PASSKEY` | Na e-maile a finančných účtoch používam prístupový kľúč odolný voči phishingu (passkey, FIDO2, hardvérový kľúč). | I use a phishing-resistant passkey (passkey, FIDO2, hardware security key) on email and financial accounts. | `0`, `1`, `2`, `NA` | 
| 14 | `Q08_BREACH_CHK` | Pri podozrení na únik hneď mením heslo a ukončujem aktívne relácie; aspoň raz ročne kontrolujem, či sa moje e-maily nenachádzajú v uniknutých databázach. | Upon suspicion of a leak, I immediately change my password and terminate active sessions; at least once a year, I check if my emails appear in leaked databases. | `0`, `1`, `2`, `NA` | 

#### Doména B: Zálohovanie a obnova dát / Domain B: Data Backup and Recovery ($Q9$ – $Q14$)

| Stĺpec / Col | Kód / Code | Pôvodné znenie položky (SK) | Item Wording (EN) | Škála / Scale | 
| ----- | ----- | ----- | ----- | ----- | 
| 15 | `Q09_BKP_EXIST` | Dôležité súbory (fotografie, dokumenty) mám zálohované aspoň na jednom mieste mimo hlavného zariadenia. | Important files (photos, documents) are backed up in at least one location outside the primary device. | `0`, `1`, `2`, `NA` | 
| 16 | `Q10_BKP_REG` | Zálohujem pravidelne (automaticky alebo podľa plánu), nie iba občas. | I back up regularly (automatically or on a schedule), not just occasionally. | `0`, `1`, `2`, `NA` | 
| 17 | `Q11_BKP_321` | Mám aspoň dve zálohy originálnych dát, na 2 rôznych typoch médií, z toho jedna záloha mimo domova. | I have at least two backups of original data on 2 different types of media, with one backup stored off-site (outside the home). | `0`, `1`, `2`, `NA` | 
| 18 | `Q12_BKP_ENC` | Zálohy sú šifrované. | Backups are encrypted. | `0`, `1`, `2`, `NA` | 
| 19 | `Q13_BKP_TEST` | V posledných 12 mesiacoch som si overil(a) obnovu dát zo zálohy. | Within the last 12 months, I have verified data restoration from a backup. | `0`, `1`, `2`, `NA` | 
| 20 | `Q14_REC_PLAN` | Mám zapísaný plán obnovy prístupu k účtom a MFA pri strate telefónu (záložné kódy, náhradný kľúč) a zálohu dokladov totožnosti a kľúčových finančných dokumentov. | I have a written recovery plan for account and MFA access in case of phone loss (backup codes, spare key) and backups of IDs and key financial documents. | `0`, `1`, `2`, `NA` | 

#### Doména C: Zariadenia, aktualizácie a domáca sieť / Domain C: Devices, Updates, and Home Network ($Q15$ – $Q22$)

| Stĺpec / Col | Kód / Code | Pôvodné znenie položky (SK) | Item Wording (EN) | Škála / Scale | 
| ----- | ----- | ----- | ----- | ----- | 
| 21 | `Q15_OS_UPD` | Operačný systém a aplikácie sa aktualizujú automaticky alebo bezodkladne na všetkých zariadeniach vrátane mobilu. | The operating system and applications are updated automatically or promptly on all devices, including mobile phones. | `0`, `1`, `2`, `NA` | 
| 22 | `Q16_DEV_LOCK` | Zariadenia sú zamknuté heslom, PIN-om alebo biometriou a majú automatický zámok obrazovky. | Devices are locked with a password, PIN, or biometrics and have an automatic screen lock enabled. | `0`, `1`, `2`, `NA` | 
| 23 | `Q17_AV_FW` | Na počítačoch mám aktívnu ochranu pred škodlivým softvérom (antivírus) a firewall. | I have active anti-malware protection (antivirus) and a firewall on my computers. | `0`, `1`, `2`, `NA` | 
| 24 | `Q18_ROUTER_SEC` | Na domácom routeri mám zmenené predvolené heslo správcu a používam šifrovanie WPA2 alebo WPA3. | On my home router, I have changed the default administrator password and use WPA2 or WPA3 encryption. | `0`, `1`, `2`, `NA` | 
| 25 | `Q19_DISK_ENC` | Disky počítačov a mobilné zariadenia sú šifrované (BitLocker, FileVault, šifrovanie telefónu). | Computer drives and mobile devices are encrypted (BitLocker, FileVault, phone encryption). | `0`, `1`, `2`, `NA` | 
| 26 | `Q20_TRUST_APP` | Aplikácie inštalujem iba z dôveryhodných zdrojov (oficiálne obchody, overení vývojári). | I install applications only from trusted sources (official app stores, verified developers). | `0`, `1`, `2`, `NA` | 
| 27 | `Q21_GUEST_WIFI` | Pre hostí a smart zariadenia (IoT) používam samostatnú hosťovskú Wi-Fi sieť. | I use a separate guest Wi-Fi network for guests and smart devices (IoT). | `0`, `1`, `2`, `NA` | 
| 28 | `Q22_IOT_MGMT` | Mám prehľad zariadení vrátane IoT, vypínam zbytočné funkcie (diaľková správa, UPnP) a zariadenia bez podpory vyraďujem a bezpečne z nich mažem dáta. | I maintain an inventory of devices including IoT, disable unnecessary features (remote management, UPnP), and decommission unsupported devices after securely wiping data. | `0`, `1`, `2`, `NA` | 

#### Doména D: Phishing, komunikácia, súkromie a reakcia na incident / Domain D: Phishing, Communication, Privacy, and Incident Response ($Q23$ – $Q28$)

| Stĺpec / Col | Kód / Code | Pôvodné znenie položky (SK) | Item Wording (EN) | Škála / Scale | 
| ----- | ----- | ----- | ----- | ----- | 
| 29 | `Q23_PHISH_SIGN` | Poznám typické znaky phishingu a podvodných správ (naliehavosť, odkaz, príloha, falošný odosielateľ) a na odkazy z neoverených správ neklikám. | I recognize typical signs of phishing and fraudulent messages (urgency, links, attachments, spoofed sender) and do not click links in unverified messages. | `0`, `1`, `2`, `NA` | 
| 30 | `Q24_NO_DISCL` | Citlivé údaje (heslo, kód zo SMS, číslo karty) neposkytujem na výzvu e-mailom, SMS ani telefonátom. | I do not disclose sensitive data (passwords, SMS codes, card numbers) upon request via email, SMS, or phone call. | `0`, `1`, `2`, `NA` | 
| 31 | `Q25_SOC_PRIV` | Citlivé údaje (doklady, adresa, príjem) nezverejňujem na sociálnych sieťach. | I do not publish sensitive personal data (IDs, home address, income) on social media. | `0`, `1`, `2`, `NA` | 
| 32 | `Q26_PUB_WIFI` | Vo verejných Wi-Fi sieťach nevykonávam citlivé operácie (banka, e-mail) bez ochrany, napríklad VPN alebo mobilné dáta. | I do not perform sensitive operations (banking, email) on public Wi-Fi networks without protection, such as a VPN or mobile data. | `0`, `1`, `2`, `NA` | 
| 33 | `Q27_APP_PERM` | Nastavenia súkromia na sociálnych sieťach a v aplikáciách (poloha, kontakty, reklamy) pravidelne kontrolujem a obmedzujem. | I regularly review and restrict privacy settings on social networks and in apps (location, contacts, ads). | `0`, `1`, `2`, `NA` | 
| 34 | `Q28_INC_RESP` | Viem, čo robiť pri kompromitácii účtu alebo zariadenia (odpojiť, zmeniť heslá, informovať banku, nahlásiť incident) a poznám príslušné kontakty. | I know what to do if an account or device is compromised (disconnect, change passwords, notify the bank, report the incident) and know the relevant contacts. | `0`, `1`, `2`, `NA` | 

#### Doména E: Bezpečné používanie umelej inteligencie (AI) / Domain E: Safe Use of Artificial Intelligence (AI) ($Q29$ – $Q33$)

| Stĺpec / Col | Kód / Code | Pôvodné znenie položky (SK) | Item Wording (EN) | Škála / Scale | 
| ----- | ----- | ----- | ----- | ----- | 
| 35 | `Q29_AI_NODATA` | Do verejných AI nástrojov (chatboty) nevkladám osobné, finančné, zdravotné ani dôverné pracovné údaje. | I do not input personal, financial, health, or confidential work data into public AI tools (chatbots). | `0`, `1`, `2`, `NA` | 
| 36 | `Q30_AI_VERIFY` | Výstupy AI považujem za neoverené a dôležité informácie si preverujem v spoľahlivom zdroji. | I treat AI outputs as unverified and fact-check important information using a reliable source. | `0`, `1`, `2`, `NA` | 
| 37 | `Q31_DEEPFAKE` | Poznám riziká deepfake hlasu a videa a podvodov s klonovaným hlasom; pri nečakanej žiadosti o peniaze či údaje overím osobu iným kanálom (spätné volanie, dohodnuté kódové slovo). | I am aware of the risks of deepfake voice/video and voice-cloning scams; upon an unexpected request for money or data, I verify the person via another channel (callback, pre-agreed code word). | `0`, `1`, `2`, `NA` | 
| 38 | `Q32_AI_TRAIN` | V AI službách mám skontrolované nastavenia uchovávania a použitia mojich dát na trénovanie a využívam možnosti ich obmedzenia. | In AI services, I have reviewed data retention and model-training settings and utilize options to restrict the use of my data. | `0`, `1`, `2`, `NA` | 
| 39 | `Q33_AI_ETHICS` | Pred nasadením AI nástroja do práce alebo štúdia posúdim riziká a etiku (licencia, ochrana dát, pravidlá organizácie). | Before deploying an AI tool in work or study, I assess risks and ethics (licensing, data protection, organizational policies). | `0`, `1`, `2`, `NA` | 

#### Doména F: Fyzická bezpečnosť a krízová pripravenosť / Domain F: Physical Security and Crisis Preparedness ($Q34$ – $Q38$)

| Stĺpec / Col | Kód / Code | Pôvodné znenie položky (SK) | Item Wording (EN) | Škála / Scale | 
| ----- | ----- | ----- | ----- | ----- | 
| 40 | `Q34_PHYS_ATT` | Zariadenia a nosiče s citlivými dátami nenechávam bez dozoru voľne dostupné (zamykám miestnosť alebo skrinku, v cudzom prostredí nenechávam odomknuté). | I do not leave devices and storage media with sensitive data unattended and freely accessible (I lock the room or cabinet, and do not leave them unlocked in unfamiliar environments). | `0`, `1`, `2`, `NA` | 
| 41 | `Q35_SAFE_DOC` | Dôležité doklady, zmluvy a záložné nosiče mám uložené na uzamykateľnom mieste alebo v trezore. | Important documents, contracts, and backup media are stored in a lockable place or a safe. | `0`, `1`, `2`, `NA` | 
| 42 | `Q36_SHRED_WIPE` | Dokumenty a nosiče s osobnými údajmi pred likvidáciou skartujem alebo bezpečne vymažem. | I shred documents and securely wipe storage media containing personal data prior to disposal. | `0`, `1`, `2`, `NA` | 
| 43 | `Q37_FIND_DEV` | Na mobile, notebooku a tablete mám zapnuté vyhľadanie zariadenia a vzdialené zamknutie alebo vymazanie. | On my mobile phone, laptop, and tablet, I have "Find My Device" and remote lock/wipe enabled. | `0`, `1`, `2`, `NA` | 
| 44 | `Q38_ENV_CRISIS` | Priestory s technikou sú chránené (alarm, kamery, detektory dymu a vody) a mám plán pre krízové situácie (požiar, povodeň, krádež) vrátane ochrany zálohy. | Premises housing equipment are protected (alarm, cameras, smoke and water detectors), and I have a contingency plan for emergencies (fire, flood, theft), including backup protection. | `0`, `1`, `2`, `NA` | 

### 3.3 Demografické údaje / Demographic Data (Stĺpec / Column 45)

| Stĺpec / Col | Kód / Code | Typ / Type | Pôvodný názov (SK) | Variable Description (EN) | Hodnoty / Values | 
| ----- | ----- | ----- | ----- | ----- | ----- | 
| 45 | `AGE` | Ordinal / Categorical | Vek respondenta v rokoch | Respondent's age in years (age group) | `"18–24"`, `"25-34"`, `"35-49"`, `"50-64"`, `"65+"` | 

## 4. Odvodené premenné a metodika výpočtu skóre / Derived Variables and Scoring Methodology

V súlade s metodikou uvedenou v hárku **`Návod`** (súbor `dotaznik_osobna_kyberneticka_bezpecnost_v4a_short.xlsx`) a v Sekcii IV vedeckého článku sa celkové aj doménové indexy počítajú ako vážené percentuálne naplnenie zo všetkých **zodpovedaných** položiek (položky s hodnotou `NA` alebo prázdne bunky sa vylučujú z čitateľa aj z menovateľa, aby nedošlo k penalizácii respondentov za technológie, ktoré nevyužívajú).

*In accordance with the methodology specified in the **`Návod`** (Instructions) sheet of `dotaznik_osobna_kyberneticka_bezpecnost_v4a_short.xlsx` and Section IV of the research article, both overall and domain indices are calculated as a weighted percentage of all **answered** items (items with `NA` or empty cells are excluded from both numerator and denominator so respondents are not penalized for technologies they do not use).*

### 4.1 Matematická definícia indexov a úrovní / Mathematical Definition of Indices and Levels

Nech $I$ je množina zodpovedaných položiek v danej doméne (alebo zo všetkých 38 položiek pre celkový index), $r_i \in \{0, 1, 2\}$ je odpoveď respondenta a $w_i \in \{1, 2, 3\}$ je expertná váha položky $i$ (celkový súčet váh všetkých 38 položiek je $\sum w_i = 88$):

*Let* $I$ *be the set of answered items in a given domain (or across all 38 items for the overall index),* $r_i \in \{0, 1, 2\}$ *be the respondent's answer, and* $w_i \in \{1, 2, 3\}$ *be the expert weight of item* $i$ *(total weight across all 38 items is* $\sum w_i = 88$*):*

* **Index domény ($S_d$) a celkový index ($S$) / Domain Index ($S_d$) and Overall Index ($S$):**
  $$
  S(I) = 100 \cdot \frac{\sum_{i \in I} w_i r_i}{2 \sum_{i \in I} w_i} \quad [\%]
  $$

* **Priradenie úrovne zrelosti (Pravidlo najslabšieho článku) / Maturity Level Assignment (Weakest-Domain Rule):**
  $$
  L = \max\{k : S \ge T_k \text{ and } \min_d S_d \ge M_k\}
  $$
  *(ak nie sú splnené podmienky ani pre úroveň 1, výsledná úroveň je $L = 0$ / if Level 1 thresholds are not met, $L = 0$).*

* **Priorita krokov zlepšenia ($P_i$) / Improvement Step Priority ($P_i$):**
  $$
  P_i = \frac{w_i (2 - r_i)}{c_i}
  $$
  kde $c_i \in \{1, 2, 3\}$ je expertné hodnotenie nákladovosti položky $i$ (pre položky s $r_i = 2$ alebo `NA` platí $P_i = 0$).

### 4.2 Zoznam odvodených premenných / List of Derived Variables

| Kód odvodeného skóre / Derived Variable Code | Rozsah položiek / Item Scope | Názov domény (SK) | Domain Name (EN) | Max. počet položiek / Max Items ($|I|$) |
| :--- | :--- | :--- | :--- | :---: |
| `SCORE_TOTAL` ($S$) | `Q01` – `Q38` | **Celkový index kybernetickej zrelosti** | **Overall Cybersecurity Maturity Index** | 38 |
| `SCORE_DOM_A` ($S_A$) | `Q01` – `Q08` | Identita, autentifikácia a prístupy (Passwords) | Identity, Authentication, and Access | 8 |
| `SCORE_DOM_B` ($S_B$) | `Q09` – `Q14` | Zálohovanie a obnova dát (Backups) | Data Backup and Recovery | 6 |
| `SCORE_DOM_C` ($S_C$) | `Q15` – `Q22` | Zariadenia, aktualizácie a domáca sieť (Hardware & Software) | Devices, Updates, and Home Network | 8 |
| `SCORE_DOM_D` ($S_D$) | `Q23` – `Q28` | Phishing, komunikácia, súkromie a incidenty (Cyber Awareness) | Phishing, Communication, Privacy, and Incidents | 6 |
| `SCORE_DOM_E` ($S_E$) | `Q29` – `Q33` | Bezpečné používanie umelej inteligencie (AI Awareness) | Safe Use of Artificial Intelligence (AI) | 5 |
| `SCORE_DOM_F` ($S_F$) | `Q34` – `Q38` | Fyzická bezpečnosť a krízová pripravenosť (Physical Security) | Physical Security and Crisis Preparedness | 5 |
| `MATURITY_LEVEL` ($L$) | `SCORE_TOTAL` + `SCORE_DOM_*` | Výsledná úroveň zrelosti ($0, 1, 2, 3$) | Resulting Maturity Level ($0, 1, 2, 3$) | — |

## 5. Prahové hodnoty úrovní zrelosti / Maturity Level Thresholds

Podľa metodiky vyhodnotenia v liste `Návod` a Tabuľke III článku sa dosiahnutá úroveň zrelosti ($L$) určuje na základe celkového indexu ($S \ge T_k$) a minimálneho indexu v každej zo šiestich domén ($\min_d S_d \ge M_k$):

*According to the evaluation methodology in the `Návod` sheet and Table III of the paper, the achieved maturity level ($L$) is determined by both the overall index ($S \ge T_k$) and the minimum index across all six domains ($\min_d S_d \ge M_k$):*

| Úroveň / Level ($L$) | Názov úrovne (SK) | Level Name (EN) | Celkový index / Overall Index ($S \ge T_k$) | Minimum v každej doméne / Each Domain Index ($\min_d S_d \ge M_k$) | 
| :---: | ----- | ----- | :---: | :---: | 
| **`0`** | **Pod základnou úrovňou** | **Below Basic Level** | $< 35\,\%$ alebo $\min_d S_d < 20\,\%$ | — | 
| **`1`** | **Základné povedomie používateľa** | **Basic User Awareness** | $\ge 35\,\%$ | $\ge 20\,\%$ | 
| **`2`** | **Kompetentný používateľ** | **Competent User** | $\ge 60\,\%$ | $\ge 40\,\%$ | 
| **`3`** | **Bezpečnostný špecialista** | **Security Specialist** | $\ge 85\,\%$ | $\ge 60\,\%$ | 

## 6. Poznámky k spracovaniu dát / Data Processing Notes

1. **Rozdelenie súboru `AIB` na dve kategórie pri replikácii analýzy / Splitting the `AIB` File into Two Categories for Replication:** Súbor `AIB Anketa Informačnej bezpečnosti 2026(1-53).xlsx` obsahuje 53 záznamov z dvoch cieľových kategórií: seniorov vo veku `65+` ($n = 41$) a pracujúcich dospelých mimo IT sektora vo veku `35-49` ($n = 2$, `RESP_ID` 21 a 47) a `50-64` ($n = 10$, `RESP_ID` 18, 19, 22, 24, 25, 27, 35, 39, 50, 51). Pri vytváraní analytických skupín podľa Tabuľky IV článku sa záznamy z `AIB` filtrujú podľa stĺpca `AGE`: záznamy s `AGE == "65+"` tvoria skupinu **Seniors** ($n = 41$), zatiaľ čo zvyšných 12 záznamov z `AIB` sa spája s 36 záznamami zo súboru `ZNIT` do skupiny **Non-IT employees** ($n = 48$).

2. **Zjednotenie zápisu veku / Age String Normalization:** V súboroch `SNIT` a `SIT` je veková kategória 18 až 24 rokov zapísaná s pomlčkou en-dash (`18–24`), zatiaľ čo ostatné vekové kategórie (`25-34`, `35-49`, `50-64`) používajú spojovník (`-`). Pri spájaní dátových súborov odporúčame zjednotiť znak na štandardný spojovník (`18-24`).

3. **Anonymizácia / Anonymization:** Stĺpce `E-mail`, `Meno` a `Čas poslednej úpravy` neobsahujú žiadne osobné údaje (`anonymous` / prázdne hodnoty) v súlade s požiadavkami GDPR a etickými štandardmi výskumu.