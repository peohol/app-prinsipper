# App-prinsipper

Felles, løpende vedlikeholdte prinsipper for agentdrevet apputvikling med Claude Code. Målet er gode apper uten unødvendig kompleksitet, informasjonsstøy, driftskostnader eller manuelt koordineringsarbeid.

## Starte et nytt app-prosjekt

Opprett eller åpne Claude Code-prosjektet for den aktuelle appen, og gi koordinatoren denne ene meldingen:

```
Les og følg https://github.com/peohol/app-prinsipper/blob/main/OPPSTART.md for dette prosjektet.
```

Beskriv også appens formål og krav dersom koordinatoren ikke allerede kjenner dem. Oppstartsinstruksen leder agenten videre til de gjeldende prinsippene og ber den etablere prosjektets lokale arbeidsregler.

Meldingen er en engangsoppstart, ikke en permanent prosjektinstruks. Når oppstarten er gjennomført, skal appens eget repo inneholde nødvendige instrukser.

En bestilt implementering følges normalt helt frem til sammenslåing og ordinær automatisk utrulling. En uavhengig kontrollør slår sammen når vilkårene er oppfylt. Vil du selv vurdere en bestemt PR først, kan du be om at den holdes åpen.

## Dokumenter

- [OPPSTART.md](OPPSTART.md) – den gjenbrukbare oppstartsprompten for Claude Code.
- [PRINSIPPER.md](PRINSIPPER.md) – autoritativ samling av generelle utviklings-, UX-, styrings- og driftsprinsipper.
- [AGENTS.md](AGENTS.md) – korte regler for vedlikehold av dette repoet, ikke en mal som skal kopieres til app-prosjekter.

## Oppdatere prinsippene

Felles lærdom innarbeides her når vi får nye erfaringer. Endre eller konsolider eksisterende prinsipper fremfor å legge til stadig flere regler. Nye prosjekter bruker gjeldende versjon fra `main` ved oppstart.

Eksisterende app-prosjekter beholder sine lokale instrukser inntil en oppdatering er bestilt. Dette forhindrer at endringer i en felles regel uventet påvirker et pågående prosjekt. For bevisst å oppdatere et eksisterende prosjekt kan du gi koordinatoren denne meldingen:

```
Les https://github.com/peohol/app-prinsipper/blob/main/OPPSTART.md og innrett prosjektet etter gjeldende prinsipper. Vurder også om lokale godkjenningskrav er nødvendige. Bevar fungerende løsninger og gjeldende prosjektvedtak. Unngå unødvendig omskriving.
```

Prinsippene styrer hvordan arbeidet skal utføres, ikke hvilke apper som skal bygges eller hvilke teknologier som alltid skal brukes.
