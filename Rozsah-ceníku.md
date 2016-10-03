# Rozsah Ceníku (PriceListRange)
**id | from | to | name**
 
Rozsah je primárně určen datem od a datumem do (rozsah). 
Rozsahy je možno opakovat pro konkrétní dny (PO-NE). Implicitně jsou rozsahy opakovány pro všechny dny v týdnu.
Rozsahy je možno zanořovat do sebe. Podmínkou je, že potomek má vždy menší, nebo rovnu hodnotu rozsahu. V případě rozsahu, který tuto podmínku nesplní **nebude** tento rozsah vložen. Stromové skládání rozsahů reprezentuje prioritu rozsahů. Při zjišťování ceny pokoje systém nejprve sestaví strom rozsahu od potomků k rodičům. 
možnost rozsah kdykoliv zrušit, pozastavit, posunout, nebo jen změnit dny pro opakování.
možnost zadat jinou cenu pokoje v závislosti na počtu osob na pokoji (zvýhodňovat tak větší počty osob).
Rozsahy jsou nezávislé na ceně pokojů, počtu osob. Pokud pohneme s rozsahem, tak věci na ně navázané se automaticky také změní.
# Opakovač dní v týdnu (PriceListRangeRepeator)
**id | id_range | day_number**
 
Zajišťuje, aby se rozsah mohl opakovat periodicky pro stanovené dny. Pokud v této tabulce rozsah nemá žádný záznam, tak potom se rozsah aplikuje v celém rozsahu od-do. Pokud má v této tabulce rozsah záznam, tak potom se rozsah opakuje pouze v tyto dny v rozsahu od-do. 

# Ceník (PriceList)
**id | id_roomtype | id_range | person | price**

Ceník je sestaven vždy při vytváření pokojů. Ceník se při založení pokoje vytvoří automaticky s přednastaveným rozsahem, který nelze měnit. Toto zajistí výchozí hodnotu ceny pokoje. Každý počet osob /pokoj tedy má v ceníku samostatnou cenu.
