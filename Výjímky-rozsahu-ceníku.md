# Výjímky rozsahu ceníku (PriceListRangeException)

**DB: t_pricelistrangeexception**

Výjímky rozsahu jsou určeny pro přepsání určitého rozsahu. Výjímky jsou stanoveny datem od a datem do (rozsah).

U výjímek máme možnost nechat výjímku opakovat pro určité dny ve stanoveném rozsahu. Výchozí chování výjímek je opakování ve všech dnech v týdnu ve stanoveném rozsahu. K tomuto slouží tzv. **repeator**, což není nic jiného, než jen sloupec v db. Pokud je hodnota repeatoru = 0, tak se výjímka opakuje ve všech dnech v týdnu. Repeator je bitová maska pro určení dní v týdnu, které se budou opakovat.

## Repeator
Logika v binární podobě je následující: 0b00000000. Každý bit reprezentuje den v týdnu. Začíná se zleva od pondělí. Tento přístup nám dovoluje jedním číslem obsáhnout opakování pro všechny dny v týdnu v libovolné kombinaci.