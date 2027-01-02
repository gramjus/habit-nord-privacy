# Wrist Retreat · Kolnes Studio

[Norsk](#personvernerklæring) · [English](#privacy-policy)

## Personvernerklæring

Wrist Retreat er en meditasjonsapp for Garmin-klokker. **Fra versjon 1.1.0 lagrer klokka automatisk fullførte meditasjoner og pusteøkter som Garmin-aktiviteter.** Dette gjelder også «Pust 1 min». Lagringen kan ikke slås av. Det gjelder også etter oppgradering fra en testversjon der du valgte bort lagring.

Versjon 1.0.0 oppretter ingen Garmin-aktiviteter.

### Lagring hos Garmin

Wrist Retreat starter Garmins opptaksfunksjon (`Fit`) idet selve økten begynner. Når tiden er ute eller du velger «Lagre», ber appen klokka lagre aktiviteten. Den kan inneholde aktivitetstype, dato, tidspunkt, varighet, **puls selv om Økttall er av** og andre målinger som Garmin registrerer. Versjoner før 1.2.0 bruker ikke GPS.

Når du setter økten på pause, stopper opptaket til du fortsetter. Avbryter du en tidsbestemt økt i appen, forkastes opptaket. Hvis du fortsetter en uferdig økt etter å ha åpnet appen på nytt, kan bare tidtakeren fortsette. Appen lagrer ingen delvis aktivitet. Oppsummeringen viser om klokka lagret aktiviteten, om lagringen mislyktes eller om bare tidtakeren var i bruk.

Klokka kan synkronisere aktiviteten til Garmin Connect. Synlighet og deling følger innstillingene dine hos Garmin. Du kan slette aktiviteter på klokka og i Garmin Connect. Aktiviteter du har lagret, blir værende selv om du avinstallerer appen.

### Rolig gåtur og GPS fra versjon 1.2.0

«Fri meditasjon» og «Rolig gåtur» har ingen forhåndsvalgt varighet. Du stopper økten og velger «Lagre» for å fullføre. Klokka kan lagre også økter under ett minutt som Garmin-aktiviteter. Den lokale statistikken og rekken teller økter fra ett helt minutt.

Wrist Retreat ber om tilgang til posisjon (`Positioning`) for «Rolig gåtur». Når du velger **Start** på turen, slår appen automatisk på GPS. Hvis opptaket ikke starter, ber appen klokka slå av GPS igjen. Den stopper forespørselen ved pause, avslutning eller lukking. Fortsetter du samme opptak, starter GPS igjen. Appen ber aldri om GPS i menyen, under meditasjon eller under pusteøvelser.

Appen bruker posisjonsoppdateringene til å sjekke GPS-signalet og leser distanse fra klokka. Den lagrer ingen egen kopi av koordinatene. Garmin kan lagre ruten i aktiviteten og synkronisere den til Garmin Connect, også når «Økttall» er av. Svakt signal kan gi manglende rute eller unøyaktig distanse. Kartet kan vise hvor du starter og slutter. Sjekk hvem som kan se aktivitetene dine i Garmin Connect før du deler en tur.

### Valgfrie økttall

**Økttall** er på ved ny installasjon fra versjon 1.1.0. I versjon 1.0.0 er funksjonen av som standard. Ved oppgradering beholder du den lagrede innstillingen, også hvis den var av. Du kan slå funksjonen av eller på under **Innstillinger → Økttall**. Dette påvirker ikke Garmins aktivitetslagring.

Med **Økttall** på bruker Wrist Retreat klokkens sensorer (`Sensor`) til å lese puls og tiden mellom hjerteslagene.

I hovedmenyen og «Dagens tanke» starter appen verken sensormålinger eller aktivitetsopptak.

**Før start fra versjon 1.1.0** kan appen sjekke puls og signal for pulsvariasjon (HRV) mens du velger meditasjon eller pusteøvelse, endrer øktvalg eller venter på at økten skal starte. Appen forkaster disse prøvene. Når økten starter, begynner en ny måling. Bare data fra selve økten inngår i snittpuls og HRV.

**Under økten fra versjon 1.1.0** kan du se puls, anslått HRV, stress og pustefrekvens når klokka har data. Pustefrekvensen er Garmins måling i pust per minutt. Pusterytmen du velger i øvelsen, styrer bare veiledningen.

**Etter økten** kan du se snittpuls, anslått HRV og siste stressnivå når disse målingene finnes. Fra versjon 1.2.0 kan du åpne tallene med DOWN etter meditasjon. Pauser holdes utenfor beregningene. HRV er appens eget RMSSD-estimat i millisekunder og krever minst ett minutt med tilstrekkelig signal. Stress er Garmins siste tilgjengelige verdi fra 0 til 100. Appen leser den fra klokka eller fra sensorhistorikken for det siste aktive minuttet (`SensorHistory`). Verdien viser ikke hvordan økten har påvirket stressnivået.

**Fra versjon 1.2.0** kan Wrist Retreat holde håndleddssensoren i gang fra forberedelsen til økten. Ved start forkaster appen målingene fra forberedelsen og nullstiller beregningen. Hvis klokka ikke sender slagintervaller, kan appen gjøre flere forsøk med pauser mellom. Den beregner aldri HRV eller stress fra pulstallet alene.

Stress vises bare når Garmin leverer en gyldig verdi. På første generasjon MARQ Athlete leser appen ikke stresshistorikk. Enkelte eldre USB-testutgaver hadde en valgfri kontroll etter lagring. Den er fjernet fra testpakke 21.

Appen behandler målingene i minnet på klokka og tømmer resultatene når du går ut av oppsummeringen eller lukker appen. Den legger ingen egne målefelt i aktiviteten. Garmin kan registrere egne målinger som beskrevet over. En økt som gjenopptas etter at appen har vært lukket, vises uten økttall.

### Opplysninger på klokka

Appen bruker lokal dato og tid til dagens innhold, forslag til pusterytme og statistikk. Den leser klokkens innstillinger for lyd, vibrasjon og «Ikke forstyrr». Fra versjon 1.1.1 kan appen også sjekke om skjermen krever vern mot innbrenning. Den bruker dette til å styre baklyset under økten. Valgene for baklys og pustevibrasjon lagres på klokka.

Fra versjon 1.1.0 sjekker appen klokkemodell og Connect IQ-versjon for å velge aktivitetstype. På første generasjon MARQ Athlete kan klokka lagre ett ja/nei-svar om den klarte å starte et meditasjonsopptak. Dette hjelper appen å unngå gjentatte feil. Svaret blir på klokka og inneholder ingen helsedata.

Wrist Retreat lagrer innstillingene dine og en eventuell uferdig økt på klokka. Det omfatter blant annet sist valgte meditasjon, øvelse, pusterytme og varighet, intervallet mellom påminnelser og en eventuell egen pusterytme. Tidligere versjoner kan ha lagret favoritter og fremdrift i minikurset. Disse opplysningene kan fortsatt ligge på klokka etter oppgradering. Den nye menyen bruker dem ikke.

Statistikken inneholder antall fullførte økter, totalt antall minutter, datoen for siste fullførte økt, minutter per dag de siste sju dagene og opplysninger om rekken og rekorden din. Å skjule rekken sletter ikke historikken.

### Deling og kontakt

Kolnes Studio mottar ingen øktdata. Appen bruker verken reklame eller analyseverktøy. Garmin behandler aktiviteter, synkronisering, egne klokkemålinger, Connect IQ-butikken og eventuelle kjøp etter sine egne personvernvilkår.

Bruk «Kontakt utvikleren» på siden for Wrist Retreat i Connect IQ Store hvis du har spørsmål om personvern. Kolnes Studio bruker opplysningene du selv deler, til å svare på henvendelsen. Unngå å sende helseopplysninger.

## Privacy policy

Wrist Retreat is a meditation app for Garmin watches. **From version 1.1.0, your watch automatically saves completed meditation and breathing sessions as Garmin activities.** This includes “Breathe 1 min”. You cannot turn off saving. This also applies if you opted out of saving in an earlier test version.

Version 1.0.0 creates no Garmin activities.

### Activity storage with Garmin

Wrist Retreat starts Garmin’s recording feature (`Fit`) when the session itself begins. When the timer finishes or you select “Save”, the app asks your watch to save the activity. It may include the activity type, date, time, duration, **heart rate even when Session stats are off** and other measurements recorded by Garmin. Versions before 1.2.0 do not use GPS.

Pausing the session pauses recording until you resume. Cancelling a timed session in the app discards the recording. If you resume an unfinished session after reopening the app, only the timer can continue. The app saves no partial activity. The summary shows whether your watch saved the activity, saving failed or only the timer ran.

Your watch may sync the activity to Garmin Connect. Your Garmin settings control visibility and sharing. You can delete activities on the watch and in Garmin Connect. Uninstalling the app leaves saved activities in place.

### Mindful Walk and GPS from version 1.2.0

Free meditation and Mindful Walk have no preset duration. Stop and select “Save” to complete the session. Garmin can save activities shorter than one minute. Local statistics and streaks count sessions of at least one full minute.

Wrist Retreat requests location permission (`Positioning`) for Mindful Walk. The app automatically requests GPS when you select **Start** on the walk screen. If recording fails to start, the app asks the watch to turn GPS off again. The app stops requesting location when you pause, finish or close the app. Resuming the same recording restarts GPS. Wrist Retreat never requests GPS in menus, meditation or breathing exercises.

The app uses location updates to check GPS signal quality and reads distance from your watch. It keeps no separate copy of your coordinates. Garmin may store the route in the activity and sync it to Garmin Connect, even with Session stats off. A weak signal may leave gaps in your route or affect distance accuracy. A map can reveal where you started and ended your walk. Check activity visibility in Garmin Connect before sharing a walk.

### Optional session stats

**Session stats** are on by default for new installations starting with version 1.1.0. In version 1.0.0 they are off by default. Upgrading preserves your saved setting, including an earlier off setting. You can turn the feature off or on in **Settings → Session stats**. This does not affect Garmin activity recording.

With **Session stats** on, Wrist Retreat uses the watch’s sensors (`Sensor`) to read heart rate and the intervals between heartbeats.

The app does not start any sensor readings or activity recordings in the main menu or in Daily thought.

**Before a session, starting with version 1.1.0**, the app can check your heart rate and the signal for heart rate variability (HRV) while you choose a meditation or breathing exercise, adjust session options or wait for the session to begin. The app discards these readings and starts measuring again when the session begins. Only readings from the session count towards average heart rate and HRV.

**During a session, starting with version 1.1.0**, you can see heart rate, estimated HRV, stress and breathing rate when available. Garmin measures breathing rate in breaths per minute. The rhythm you choose for the exercise only controls the breathing guide.

**After a session**, you can see average heart rate, estimated HRV and the latest stress level when available. From version 1.2.0, press DOWN after meditation to view these readings. The app excludes pauses from these calculations. HRV is the app’s own RMSSD estimate in milliseconds and requires at least one minute with sufficient data. Stress is Garmin’s latest available reading from 0 to 100. The app reads it from the watch or the sensor history for the most recent active minute (`SensorHistory`). This reading cannot tell you how the session affected your stress level.

**From version 1.2.0**, Wrist Retreat may keep the wrist sensor running as you move from preparation to the session. The app discards the preparation readings and resets its calculations at the start of the session. If the watch does not send beat intervals, the app may retry several times with pauses between attempts. It never estimates HRV or stress from your heart rate alone.

Stress is shown only when Garmin provides a valid reading. The app does not read stress history on the first-generation MARQ Athlete. Earlier USB test builds offered an optional check after saving. Test build 21 removes this check.

The app processes the readings in watch memory and clears the results when you leave the summary or close the app. It adds no custom measurement fields to the activity. Garmin may record its own readings as described above. Sessions resumed after reopening the app have no sensor results.

### Information on your watch

The app uses the local date and time for daily content, suggested breathing rhythms and statistics. It reads your watch settings for sound, vibration and Do Not Disturb. From version 1.1.1, the app may also check whether the display requires burn-in protection to manage the backlight during a session. It saves your backlight and breath cue preferences on the watch.

From version 1.1.0, the app checks your watch model and Connect IQ version to choose an activity type. On the first-generation MARQ Athlete, it may store a yes or no value indicating whether the watch could start a meditation recording. This helps prevent repeated errors. The value stays on your watch and contains no health data.

Wrist Retreat saves your settings and any unfinished session on your watch. Settings include the last meditation, exercise, breathing rhythm and duration you selected, the reminder interval and any custom breathing rhythm. Earlier versions may have saved favourites and mini course progress. These details may remain on your watch after an update. The new menu does not use them.

For practice history, it stores total completed sessions and minutes, the date of your last completed session, minutes per day for the past seven days and information about your streak and personal best. Hiding the streak keeps your history intact.

### Sharing and contact

Kolnes Studio receives no session data. The app uses no advertising or analytics tools. Garmin processes activities, synchronisation, its own watch measurements, the Connect IQ Store and any purchases under its own privacy terms.

For privacy questions, use Contact Developer on the Wrist Retreat listing in the Connect IQ Store. Kolnes Studio uses the information you choose to share to answer your enquiry. Please leave out health information.
