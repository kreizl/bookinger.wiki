# Pokoje (Rooms)

**DB: t_rooms**

Pokoje reprezentují instance [typů pokojů](/kreizl/bookinger/wiki/Typy-pokojů). V aplikaci existuje vždy více instancí, než typů. Pro každý pokoj, který budeme chtít mít v rezervaci, musí být vytvořena minimálně jedna jeho instance, aby se mohl v rezervaci zobrazit.

Smyslem instancí pokojů je nabídnout zákazníkovi možnost zarezervovat si přesně konktrétní pokoj. Samozřejmě že administrátor mu může přidělit jakoukoliv instanci pokoje, který není v daný termín obsazený. Systém automaticky přiděluje instance v rezervaci. Pokud bude toto chtít administrátor změnit, bude muset manuálně vybrat instanci.

Každému vytvořenému pokoji bude možné přidat samostatný popis, číslo pokoje v rámci ubytovacího zařízení a fotogalerii*.