# Ceny pokojů
Ceny jsou přiřazeny k typu pokoje ([sloupec RoomTypes] (https://docs.google.com/spreadsheets/d/1Fr_kSWErYFeMk67g3T0KLM4FW3f2dxVnlQaWCRP8LEo/edit#gid=0)). 
Ceny mohou být ovlivněny datumem, dnem v týdnu a počtem osob na pokoji.
Systém nerozlišuje mezi typem osoby (dospělý, dítě, senior) při kalkulaci ceny. Důvodem je, že ani booking.com toto nedělá!

- vytvoření rozsahu platnosti ceníku (od - do. Zadává se ve formátu dd:mm - dd:mm). Pokud specifikujeme i dny ve kterých se má tento rozsah opakovat, tak můžeme zajisi např. to, aby se rozsah aplikoval pouze o víkendech.
- možnost rozsah kdykoliv zrušit, pozastavit, posunout, nebo jen změnit dny pro opakování.
- možnost zadat jinou cenu pokoje v závislosti na počtu osob na pokoji (zvýhodňovat tak větší počty osob)

## Opakování rozsahu
Rozsah je možné aplikovat na konkrétní dny v týdnu.  