# Klustring av amerikanska aktier för riskspridning

Investerare som vill sprida sin risk tänker ofta att det räcker att välja aktier från olika sektorer. Men är aktier från olika sektorer verkligen så olika?
I mitt projekt har jag grupperat ungefär 2 000 amerikanska aktier efter hur de faktiskt har betett sig och sedan jämfört grupperna med sektorerna.

**App:** https://aktieklustring.streamlit.app

I appen kan man välja eller söka efter en specifik aktie, t.ex. NVIDIA, och se vilken grupp den hamnat i, vilka aktier som har betett sig mest likt och varför.


## Resultat

- Aktierna delades in i fem grupper: stabila storbolag, medelbolag, högbeta-vinnare, krisbolag och forskningsbolag.
- Det som skiljer mest mellan grupperna är volatilitet och kursfall (max_fall), enligt Random Forest och SHAP.
- ARI mellan kluster och sektorer är bara 0,03, så klustren följer inte sektorerna. Vissa sektorer (t.ex. Utilities) håller till stor del ihop, medan andra (t.ex. Technology och Health Care) är mer utspridda.

## VG-delar

- **Extern data (2):** hämtad via API från Nasdaq, SEC EDGAR och Yahoo Finance
- **Jämförelse av metoder (6.3):** K-means, Ward och Gaussian Mixture, med motivering av valet
- **Feature importance (8):** Random Forest, permutation importance och SHAP
- **Avancerat experiment (9):** jämförelse mellan kluster och sektorer
- **App för slutanvändare:** Streamlit-appen, publicerad på Streamlit Community Cloud (länk ovan)
- **Installationsinstruktioner:** se "Köra projektet lokalt" nedan


## Datakällor

Datan har hämtats från 3 källor med `src/fetch_data.py`:

- **Nasdaq API:** alla amerikanska aktier med sektor och börsvärde
- **SEC EDGAR:** räkenskaper för 2025 (omsättning, resultat, FoU, tillgångar, skulder)
- **Yahoo Finance:** tre års historik av dagliga kurser (november 2023–november 2026)

Jag har gjort ett urval så att bara aktier med börsvärde över 300 miljoner dollar, komplett räkenskapsdata och 3 års kurshistorik är med. Detta gav totalt 2 002 aktier.

## Metoder

- **EDA och statistiskt test:** jag har undersökt fördelningar, korrelationer och skillnader mellan sektorer. Med ett Kruskal–Wallis-test (som jämför tre eller fler grupper) visade jag att sektorerna skiljer sig signifikant åt i alla nio nyckeltal.
- **Preprocessing:** begränsning av extremvärden (winsorizing), skalning (StandardScaler) och PCA för att visualisera.
- **Klustring:** unsupervised learning med K-means, jämfört med hierarkisk klustring (Ward) och Gaussian Mixture. K-means gav bäst resultat med k = 5 och 8 nyckeltal (silhouette 0,25) och var stabil när modellen tränades om (ARI 0,95).
- **Tolkning:** klusterprofiler, Random Forest, permutation importance och SHAP.
- **Kluster mot sektorer:** korstabell och Adjusted Rand Index.

Hela analysen finns i [`notebooks/analys.ipynb`](notebooks/analys.ipynb).

## Repostruktur

```
├── app/app.py              # Streamlit-appen
├── data/raw/               # Rådata från API:erna
├── data/processed/         # Bearbetat klusterresultat som läses av appen
├── notebooks/analys.ipynb  # Hela analysen
├── src/fetch_data.py       # Hämtar rådata från 3 API:er och sparar i data/raw
└── requirements.txt        # Paket som behövs för att köra projektet
```

## Köra projektet lokalt

Appen finns redan publicerad på Streamlit (länk ovan), men om man vill köra den lokalt:

### Installation

Kräver Python 3.10 eller senare.

```bash
git clone https://github.com/peter868686/Aktieklustring.git
cd Aktieklustring
python -m venv .venv
.venv\Scripts\activate        # Windows (på Mac/Linux: source .venv/bin/activate)
pip install -r requirements.txt
```

### Starta appen lokalt

```bash
python -m streamlit run app/app.py
```

**Köra analysen:** Installera Jupyter (`pip install jupyter`), öppna `notebooks/analys.ipynb` och kör alla celler. Rådatan finns redan i `data/raw/`, så inga API-anrop behövs.


## Begränsningar

- Endast 2 002 aktier, vilket inte räknas som "big data". Vissa sektorer har endast 20–30 aktier, vilket gör resultaten för dem mer osäkra.
- Finanssektorn är underrepresenterad, eftersom många finansbolag saknade komplett räkenskapsdata.
- Historiskt beteende garanterar inte framtida beteende. Projektet ger inga investeringsråd.


