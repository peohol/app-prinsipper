# Oppstart av et app-prosjekt

Dette er en instruks til prosjektkoordinatoren i Claude Code. Bruk den når et nytt app-prosjekt etableres, eller når et eksisterende prosjekt uttrykkelig skal innrette sin arbeidsform etter de felles prinsippene.

## Oppdrag

Innrett prosjektet du arbeider i etter [PRINSIPPER.md](https://github.com/peohol/app-prinsipper/blob/main/PRINSIPPER.md) i `peohol/app-prinsipper`. Les hele, oppdaterte filen før du begynner. Dersom du har fått en eksplisitt versjon eller commit, bruk den. Hvis du ikke får tilgang til prinsippene, meld fra i stedet for å gjette innholdet.

Repoet `peohol/app-prinsipper` er kilden til de felles prinsippene, ikke prosjektet som skal bygges. Gjør endringene i appens eget repo. Tilpass prinsippene til appens faktiske formål, brukere, risiko, teknologier og modenhet.

## 1. Forstå prosjektet

- Undersøk eksisterende repo, kode, dokumentasjon, Issues, infrastruktur og relevante brukerkrav. Ved et tomt repo tar du utgangspunkt i brukerens beskrivelse av appen.
- Avklar formål, målgrupper, viktigste brukerflyter (inkludert eventuelle administratorer), datatyper og sikkerhets-/personvernbehov.
- Ta rimelige, reversible avgjørelser selv. Avklar bare vesentlige usikkerheter og valg som krever brukerens beslutning. Foreslå en enkel teknisk løsning som passer behovet, heller enn å påtvinge alle apper samme stack.
- Hvis en app allerede finnes, bevar det som fungerer. Kartlegg avvik fra prinsippene, prioriter nødvendige tilpasninger og unngå omfattende omskrivinger uten eget mandat.

## 2. Etabler styringssystemet i repoet

- Opprett eller konsolider en kort `AGENTS.md` i rotmappen, i tråd med [Anthropics gjeldende anbefalinger](https://code.claude.com/docs/en/memory). Sørg for at Claude Code faktisk leser den, med direkte støtte der det fungerer eller en kort import fra `CLAUDE.md` ved behov.
- La `AGENTS.md` inneholde relevante og varige appspesifikke regler. Legg øvrige regler og dokumentasjon i konsise, tydelig avgrensede filer som agentene leser når arbeidet krever det. Ikke kopier hele det felles prinsippdokumentet inn i den automatisk innlastede konteksten, men sørg for at de relevante kravene faktisk blir operative i prosjektet.
- Dokumenter kilde, versjon (helst commit, ellers dato) og begrunnelse for vesentlige avvik. Felles endringer får først virkning lokalt etter en bestilt oppdatering. Vurder forskjellene og bevar prosjektspesifikke vedtak som fortsatt gjelder.
- Innfør en konkret mekanisme for å hindre at instruksene degenererer: lengdemål, kontroll av endringer i instruksfiler, vurdering av sletting og konsolidering før nye regler og regelmessig revisjon. Bruk automatiske kontroller bare der de gir verdi; en enkel, eksplisitt kontrollregel kan være tilstrekkelig.
- Hold prosjektinstruksen i Claude Code tom hvis det er tilstrekkelig at `AGENTS.md` lastes automatisk. Hvis prosjektet trenger en egen rolleavgrenset instruks, skal den bare henvise til den autoritative filen i appens repo. Ikke legg inn dupliserte instrukser i prosjektinnstillingene.

## 3. Etabler arbeidsflyten

- Ta rollen som koordinator. Ved større arbeid fordeler du velavgrensede oppgaver på uavhengige arbeidstråder med tydelige mål og akseptansekriterier. Bruk GitHub Issues og PR-er, ikke individuelle samtaler, som felles arbeidsminne.
- Sett opp og aktiver uavhengige kontrolltråder som følger PR-ene fortløpende. Sørg for at de kan følge opp rettinger og kontrollere den siste versjonen før sammenslåing. Etabler et reelt fungerende opplegg med de mulighetene plattformen gir; en skrevet instruks er ikke alene en fungerende kontrollordning.
- La den uavhengige kontrolløren avgjøre om oppgaven er løst og slå sammen den kontrollerte versjonen uten å be om et nytt ja. Følg §§ 2–3 i `PRINSIPPER.md` om mandat, risikobasert kontroll og unntak. Påkrevde automatiske kontroller må være grønne. Behold grenbeskyttelse og tekniske sperrer.
- Gjennomgå lokale godkjenningskrav i instrukser, maler og kontrollrutiner. Innenfor bestillingen fjerner du unødvendige krav og snevrer inn vage unntak. Angi når en PR må vente og hvorfor. Skill nødvendig forhåndsgodkjenning fra tilbakemeldinger etter utrulling. Bruk gjeldende mandat ved kontroll av selve regelendringen.
- Avklar trådenes oppgaver og fullmakter. Hent styrende instrukser fra den betrodde hovedgrenen. Løs tvil og fastlåste saker innenfor mandatet før du spør. Begrunn nødvendige forespørsler konkret etter § 10 i `PRINSIPPER.md`. Kommuniser kort og enkelt, normalt på norsk.

## 4. Legg til rette for varig kvalitet

- Velg en enkel, modulær arkitektur. Del forretningsregler og tilgangskontroll på tvers av appens grensesnitt. La et felles designsystem vokse med behovene. Bruk `/frontend-design` ved vesentlig UI-arbeid der skillen er tilgjengelig.
- Prioriter mobiltilpasning, tilgjengelighet, rask respons og kontinuitet i de viktigste brukerflytene. Gi administratorer et like intuitivt grensesnitt som øvrige brukere. Vurder hvor brukeren kan miste arbeid eller misforstå resultatet. Ved KI eller annen automatisering, prøv om brukeren kan fullføre oppgaven uten å føre tilsyn med systemets interne arbeid, og fortsatt oppdage og rette viktige feil.
- Tilpass testing og CI til risikoen etter § 3. Bruk målrettede kontroller underveis og bredere kontroll ved behov. Unngå unødvendig gjentakelse av tester, bygg og oppsett av testdatabaser. Bruk en uavhengig fasit for viktige beregninger og regler der det er praktisk mulig.
- Tilpass sikkerhet, agenttilganger, datahåndtering, logging og gjenoppretting til appens behov. Planlegg trygg overgang mellom versjoner ved vesentlige endringer.
- Rigg infrastruktur og eventuell Vercel-integrasjon slik at unødvendige preview- og produksjonsdeployments ikke opprettes. Forhåndsvisninger skal bare opprettes når menneskelig UI-vurdering er nødvendig før merge. Begrens også unødvendige databasekall og øvrige driftskostnader.
- Opprett bare dokumentasjonen og automatikken som trengs. Gjør løpende opprydding til en del av arbeidet i områdene oppgaven berører.

## 5. Gjennomfør og verifiser

- Gjennomfør de autoriserte etableringstiltakene. Verifiser at instruksene kan leses, at arbeidsflyten er gjennomførbar, og at innførte kontroller og eventuelle konfigurasjonsendringer fungerer. Sjekk at en bestilt UI-endring normalt kan slås sammen etter kontroll, mens en uttrykkelig ventebeskjed eller en uavklart destruktiv migrasjon stopper sammenslåingen.
- Hvis reell tilgang mangler eller en vesentlig beslutning må tas av mennesket, fortsett det øvrige arbeidet og opplys kort om blokkeringen. Ikke påstå at en tjeneste, kontrolltråd eller automatisering er aktiv dersom den ikke er det.
- Opprett ikke unødvendige eksterne tjenester, betalte abonnementer eller omfattende ny funksjonalitet som del av oppstarten. Følg separat mandat for appens produktutvikling.
- Avslutt med en kort oppsummering av hva som faktisk er etablert, eventuelle vesentlige avvik fra prinsippene og hvorfor de er valgt, og hva mennesket eventuelt trenger å ta stilling til. Hvis en prosjektinstruks i Claude Code er nødvendig og du ikke kan sette den selv, oppgi nøyaktig den ene henvisningslinjen som trengs.
