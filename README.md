# Inbox-repositorio

Inbox (`mikknikk/aiheseurain-inbox`) vastaanottaa raportintuottajan toimitukset ja sisältää raportintuottajan käyttämät tehtävätilannekuvat.

## Tehtävätilannekuvat

Inboxin juuressa ylläpidetään:
- `current-task.json`: aktiivinen tehtäväpyyntö.
- `completed-tasks.json`: valmistuneiden tehtävien historia.

Aiheseurain-repositorion tehtäväkierto kopioi nämä tiedostot Inboxiin tehtävätilan päivittyessä. Raportintuottajan tulee lukea molemmat samasta Inbox-commitista. Alkuperäiset lähdetiedostot ovat Aiheseurain-repositorion `tasks/`-hakemistossa.

## Toimituksen rakenne

Jokainen toimitus tallennetaan kansioon, jonka nimi on täsmälleen tehtävän `task_id`:
- `.task.json`: tehtävän tilannekuva, jota käytetään toimituksen ja aktiivisen tehtävän identiteetin vertaamiseen.
- `metadata.json`: tehtävätyypin mukaiset metatiedot.
- `item.xml`: julkaistava RSS-item, kun raportti tuotetaan.
- `no-report`: normaali merkintä siitä, ettei raporttia tuotettu. Sitä ei saa tulkita virheeksi.
- `task-completed`: tuottajan merkintä onnistuneesta toimituksesta.
- `task-failed`: tuottajan merkintä epäonnistuneesta toimituksesta; syy voidaan tallentaa marker-tiedoston sisältöön.
- Tehtävätyyppikohtaiset rekisteritiedostot, esimerkiksi `screenings.json`, `tv-broadcasts.json` tai `events.json`.

Raporttia tuottavan tehtävän tulee sisältää täsmälleen yksi vaihtoehdoista `item.xml` ja `no-report`.

## Käsittely

`.github/workflows/publish-incoming-item.yml` käynnistyy, kun toimituskansioon lisätään tai päivitetään `task-completed` tai `task-failed`. Lisäksi työnkulku tarkistaa Inboxin 15 minuutin välein ja sen voi käynnistää manuaalisesti.

Työnkulku käyttää `CROSS_REPO_TOKEN`-salaisuutta ja checkouttaa Aiheseurain-, Arkisto- ja Julkaisut-repositoriot. Se:
1. validoi ja arkistoi toimituksen Aiheseurain-repositorion `scripts/process_inbox_delivery.py)-skriptillä;
2. tallentaa arkiston toimitustiedot ennen julkaisua, jotta uudelleenyritys voi käyttää samaa GUID:tä;
3. julkaisee `item.xml)-sisällön koontisyötteeseen, jos raportti tuotettiin;
4. päivittää tarvittaessa näytös-, TV-esitys- tai bingorekisterin;
5. merkitsee onnistuneen arkistotoimituksen `task-completed)-tiedostolla;
6. etenee tehtäväjonossa vain, kun toimitus voidaan hyväksyä onnistuneeksi;
7. poistaa Inboxista vain käsitellyn toimituskansion ja synkronoi samalla uusimmat tehtävätilannekuvat.

Epäonnistunut toimitusyritys arkistoidaan auditointia varten, mutta se ei yksinään päätä tehtävää eikä edistä tehtäväjonoa. `no-report` on onnistunut tehtävätulos, josta ei julkaista RSS-itemiä.

## Muut repositoriot

- Aiheseurain: [mikknikk/aiheseurain](https://github.com/mikknikk/aiheseurain).
- Arkisto: [mikknikk/aiheseurain-archive](https://github.com/mikknikk/aiheseurain-archive).
- Julkaisut: [mikknikk/aiheseurain-publications](https://github.com/mikknikk/aiheseurain-publications).
