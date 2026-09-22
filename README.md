# Model financijske i operativne analitike: Simulacija poslovanja u djelatnosti detaljnog čišćenja i uređivanja vozila
Cjelovit, dinamičan i kvantitativno napredan poslovni i financijski model izrađen u Excelu za potrebe auto detailing salona. 
Podatci su simulirani radi demonstracije. 

Metodologija, matematičke formule i ekonometrijske strukture postavljene su prema realnim tržišnim i operativnim uvjetima.
Model povezuje operativne podatke, stohastičke simulacije, ponašanje kupaca, cjenovnu osjetljivost, analizu troškova te napredne statističke i predikcijske metode u svrhu optimizacije poslovanja i upravljanja rizikom.

**1. Stohastičko modeliranje i raspodjela potražnje:** Modeliranje vjerojatnosti odabira umjesto fiksne nasumičnosti, ugrađene su realistične težine potražnje (npr. 60% vjerojatnosti za osnovne pakete, 5% za najskuplji paket, uz odgovarajuće ponderiranje po veličini vozila.

**Monte Carlo simulacija:** Tisuće automatiziranih iteracija s dinamičkim osvježavanjem za izradu distribucije vjerojatnosti mjesečnih prihoda i profita. 

**Kvantifikacija rizika (Value at Risk - VaR):** Izračun maksimalnog očekivanog gubitka/rizika pri razinama povjerenja od 95% i 99%.

**2. Prognoziranje i vremenske serije** 

*Holt-Winters trostruko eksponencijalno zaglađivanje:* Primjena modela s parametrima razine, trenda i sezonalnosti za prognoziranje budućih prihoda i broja dolazaka (uskoro).

*Sezonska i vremenska analiza:* Izračun mjesečnih, kvartalnih i dnevnih indeksa potražnje radi identifikacije najprofitabilnijih dana u tjednu i sezonskih špica.

**3. Ekonometrija i analiza osjetljivosti** 

*OLS regresijska analiza:* Multivarijantni model koji ispituje utjecaj strukture usluga i veličine vozila na ukupni neto profit ($R^2 = 0,97$).

*Logaritamska cjenovna elastičnost potražnje:* Analiza osjetljivosti kupaca na promjenu cijena po kategorijama usluga i vozila s izračunom očekivanog gubitka/dobitka u potražnji i prihodima.

**4. Analiza potrošača** 

*Klasterizacija kupaca (k-means / Euklidska udaljenost):* Automatizirana segmentacija baze na VIP, Standardne i Basic kupce na temelju frekvencije dolazaka i ukupne potrošnje.

*Customer Lifetime Value (CLV/LTV) i stopa odlaska korisnika:* Izračun dugoročne vrijednosti kupca, stope odljeva te prosječne vrijednosti transakcije.

**5. Deskriptivna statistika i analiza distribucije**

*Statistički pokazatelji:* Srednje vrijednosti i mjere disperzije 

*Analiza ekstrema i koncentracije:* Primjena kvartila (Q1, Q3, IQR)

**6. Operativna analiza troškova** 

*Analiza točke pokrića:* Izračun potrebnog broja vozila i usluga na dnevnoj i mjesečnoj bazi za pokrivanje fiksnih i varijabilnih troškova.

*Nadzorna ploča (Dashboard):* Interaktivni pregled ključnih pokazatelja (KPIs) poput ukupnih prihoda, rashoda, neto profita, te bruto/neto satnica.

**Simulirano je 365 transakcija u 2 godine što označava 0,5 auti po danu**
**Raspodjela težina prema uslugama od najjeftinije prema najskuplje su: 60%, 20%, 15%, 5%**
**Raspodjela težina prema veličini auta od manjeg do većeg su: 50%, 30%, 20%**

**Podaci u modelu su sintetički i nasumično generirani. Pritiskom na tipku F9 u Excelu ili promjenom bilo koje ćelije, sve se funkcije automatski preračunavaju te daju uvid u potpuno nove scenarije poslovanja u realnom vremenu.**
