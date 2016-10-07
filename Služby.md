# Služby (Services)

**DB: t_services**

Služby jsou příplatkové věci, které se přičítají k celkové ceně. Služby se přiřazují k objednávce. Službu by mělo být možné do objednávky kdykoliv zpětně přidat, odebrat, nebo upravit.

Pokud služba určí, že má nějakou kapacitu, potom není možné službu přiobjednat, pokud bude služba ve stanoveném termínu již plně obsazena (např. půjčení vybavení, parkovací místa).

*Služba by také měla určit, kolikrát je možno ji přidat k objednávce (např. domácí mazlíček, parkovací místo).

# Služby v rezervaci (ServicesInBooking) 

**DB: t_servicesinbooking**

Služby, které si klient objednal v rámci rezervace.