# Obligatorisk opgave: Fredagsbarens event-system
Python Elective 2026 Fall | Tidsramme: højst 4 lektioner
Byg en Flask API og en Streamlit-frontend, der taler med den via httpx . Det hele skal
kunne startes med docker compose up .
Opgaven
Fredagsbaren holder events som quiz, brætspilsaften og beerpong-turnering. I dag foregår
tilmeldingen i en Messenger-tråd, og ingen ved, hvornår et event er fuldt. I skal bygge
systemet, der holder styr på det:
1. En Flask API, der holder styr på events og tilmeldinger
2. En Streamlit-frontend, der henter og sender data til API'en med httpx
Det minder om noget, vi har lavet før, men med én ny regel: et event har et begrænset antal
pladser. Når det er fuldt, skal API'en sige nej.
I må gerne bruge AI, slå op i materialet fra session 5–7 og genbruge jeres egen kode. Det er
dog en god idé, at I kan forklare hver linje, I afleverer – I får brug for det til jeres eksamen.
Tidsplan (vejledende):
Del Indhold Tid
1 Flask API + swagger.json ca. 1½ lektion
2 Streamlit-frontend med httpx ca. 1½ lektion
3 Docker ca. 1 lektion
Aflevering
Aflever et link til et GitHub-repo med denne struktur. Systemet skal kunne startes med
docker compose up fra roden af repoet. Det er sådan, opgaven bliver rettet.
Opret projektet:
Mens I udvikler, kører I det lokalt i to terminaler:
Når I afleverer, skal det også virke med docker compose up (Del 3).
Del 1: Event-API'en i Flask
Byg api.py . Data må ligge i en liste i hukommelsen, ligesom users i hello_api.py . Start
med 2–3 events, så der er noget at vise.
Et event ser sådan ud:
fredagsbar/
├── api.py # Del 1: Flask API
├── swagger.json # Del 1: dokumentation af API'en
├── app.py # Del 2: Streamlit-frontend
├── Dockerfile # Del 3
├── docker-compose.yml # Del 3
├── .dockerignore # Del 3
├── pyproject.toml
├── uv.lock
└── README.md # hvordan man kører det hele
bash
uv init --no-package fredagsbar
cd fredagsbar
uv add flask httpx streamlit
bash
uv run api.py # terminal 1: API'en
uv run streamlit run app.py # terminal 2: frontenden
json
{
"id": 1,
"title": "Quizaften",
"date": "2026-11-13",
"capacity": 3,
"participants": ["Anna", "Bo"]
}
Endpoints
Metode URL Body Svar ved succes
GET /events – 200 + liste af events
GET /events/<id> – 200 + ét event
POST /events {"title", "date",
"capacity"}
201 + det nye event
POST /events/<id>/signups {"name"} 201 + det
opdaterede event
DELETE /events/<id>/signups/<name> – 204
DELETE /events/<id> – 204
Fejl, API'en skal håndtere
Svar med en JSON-body som {"error": "..."} og den rigtige statuskode:
Situation Statuskode
Eventet findes ikke 404
Tilmeldingen findes ikke (ved afmelding) 404
title , date eller capacity mangler, eller capacity er ikke et positivt heltal 400
Tilmelding uden name 400
Eventet er fuldt 409
Personen er allerede tilmeldt 409
Dokumentation
Lav en swagger.json , der beskriver alle seks endpoints, inkl. fejlkoderne. Tjek, at den
åbner uden fejl i Swagger Editor. Om I skriver den selv eller genererer den, bestemmer I,
men den skal passe med jeres kode.
Test alle endpoints i Postman eller Insomnia, før I går videre til Del 2.
Del 2: Streamlit-frontend med httpx
Byg app.py , så de andre i fredagsbaren kan bruge systemet uden Postman. Frontenden
taler med API'en via httpx .
1. Oversigt. Vis alle events i en st.dataframe med kolonnerne titel, dato, antal
tilmeldte og ledige pladser. Ledige pladser beregner I selv i frontenden.
2. Mit navn. Et st.text_input i sidebaren, hvor brugeren skriver sit navn. Gem det i
st.session_state , så det huskes, mens man klikker rundt.
3. Tilmeld og afmeld. Vælg et event med en st.selectbox . Vis dets deltagere, og giv
knapper til at tilmelde og afmelde det navn, der står i sidebaren. Er eventet fuldt, skal
tilmeldingsknappen være deaktiveret ( disabled=True ).
4. Opret event. En formular ( st.form ) med titel ( st.text_input ), dato
( st.date_input ) og antal pladser ( st.number_input ), der sender en POST til
API'en. Vis st.success , når det lykkes.
5. Når det går galt. Frontenden må aldrig vise en stack trace. Vis en tydelig st.error i
hvert af disse tilfælde:
API'en kører ikke ( httpx.ConnectError ). Test det ved at stoppe API'en, mens
frontenden kører.
API'en svarer for langsomt ( httpx.TimeoutException ). Læg midlertidigt
time.sleep(5) i ét endpoint, og brug timeout=2 .
API'en svarer med 400, 404 eller 409. Vis fejlbeskeden fra API'ens JSON-body,
så brugeren ser hvorfor det gik galt, ikke kun statuskoden.
Brug response.raise_for_status() og fang httpx.HTTPStatusError mindst ét
sted.
Tip: Efter en tilmelding skal oversigten vise det nye antal. Husk, at Streamlit kører hele
scriptet forfra ved hvert klik. Overvej, hvad det betyder for, hvornår I henter data fra
API'en.
Del 3: Docker
Systemet skal kunne startes med én kommando fra roden af repoet:
I skriver selv Dockerfile og docker-compose.yml .
Krav:
docker-compose.yml har to services: én til API'en og én til Streamlit-frontenden.
Frontenden kan åbnes på http://localhost:8501 .
API'en kan nås fra værtsmaskinen, så den kan testes i Postman. Skriv i README,
hvilken port den ligger på.
Frontenden kan hente og sende data til API'en, mens begge kører i Docker.
bash
docker compose up --build
Samme kode skal også kunne køre lokalt uden Docker, som beskrevet under
"Aflevering".
.venv må ikke komme med ind i image'et.
Ting, I sandsynligvis løber ind i:
Inde i Docker er 127.0.0.1 containeren selv, ikke den anden container. Hvordan
finder frontenden API'en? Slå op, hvordan services i samme docker-compose.yml
kan tale sammen.
Adressen på API'en er forskellig lokalt og i Docker. Overvej at læse den fra en
miljøvariabel med os.environ.get(...) .
Flask og Streamlit lytter som standard kun på localhost . Det er ikke nok inde i en
container.
Test det hele med docker compose up --build , inden I afleverer. Prøv også at slette jeres
images og bygge forfra, så I ved, at det virker på en anden maskine.
Godkendelse
Opgaven bedømmes med bestået / ikke bestået, og I får skriftlig feedback på jeres
aflevering. Punkterne herunder er det, jeg kigger efter. Opgaven kan dog være bestået,
selvom alle punkter ikke er 100 % opfyldt. Brug listen som tjekliste, inden I afleverer.
API (Del 1)
Alle seks endpoints virker og returnerer JSON
Korrekte statuskoder: 200, 201, 204, 400, 404 og 409
Et fuldt event kan ikke få flere tilmeldinger, og samme navn kan ikke tilmeldes to gange
swagger.json åbner i Swagger Editor og passer med koden
Frontend (Del 2)
Oversigt med ledige pladser
Navnet huskes i st.session_state
Tilmeld og afmeld virker, og knappen er deaktiveret, når eventet er fuldt
Man kan oprette et event via formularen
Tydelig st.error ved server nede, timeout og fejlsvar (400, 404, 409), aldrig en stack
trace
Docker (Del 3)
Dockerfile og docker-compose.yml er skrevet af gruppen selv
docker compose up --build starter både API og frontend uden fejl
Frontenden på http://localhost:8501 kan hente og sende data til API'en inde i Docker
API'en kan nås fra Postman, og porten står i README
Koden kører stadig lokalt uden Docker
