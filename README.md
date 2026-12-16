# Inbox-repositorio

Inbox-repositorio (`mikknikk/aiheseurain-inbox`) vastaanottaa Aiheseurain-järjestelmän raportintuottajan toimitukset.

## Raportin toimittaminen

1. Raportintuottaja tallentaa tuotoksensa toimituskohtaiseen alikansioon, jonka nimi on täsmälleen tehtävän `task_id`.
2. Toimitus sisältää tehtävätyypin ohjeiden mukaiset tiedostot. `task-completed` merkitsee toimituksen valmiiksi.
3. Inbox-repositorion GitHub Actions -työnkulku käsittelee valmiin toimituksen, julkaisee RSS-itemin Julkaisurepositoriossa ja siirtää toimituksen Arkistorepositorioon.
4. Käsittelyn jälkeen toimituskansio poistetaan Inbox-repositoriosta.

## Muut repositoriot

- Aiheseurain-repositorio: `mikknikk/aiheseurain`.
- Arkistorepositorio: `mikknikk/aiheseurain-archive`.
- Julkaisurepositorio: `mikknikk/aiheseurain-publications`.
