# RdvMedecins - Een client-servervoorbeeld met NestJS en Angular

**De cursus is hier online beschikbaar: [https://stahe.github.io/nl-angular-nestjs-sept-2026/](https://stahe.github.io/nl-angular-nestjs-sept-2026/)**

Deze repository bevat alleen deze README: de cursus zelf is gepubliceerd op het hierboven vermelde adres.

## Overzicht

In deze cursus wordt stap voor stap een complete applicatie voor het plannen van medische afspraken („RdvMedecins") gebouwd: een webserver in NestJS/TypeScript die een JSON-API beschikbaar stelt, een MySQL-database en een Angular-client die deze API gebruikt. De cursus eindigt met authenticatie op basis van een JWT-token met toegangsbeheer op basis van rollen (ADMIN/USER).

Het is een port naar moderne technologieën van de cursus [*Een client-servervoorbeeld - AngularJS 1.x / Spring 4*](https://stahe.github.io/nl-spring-angular1.x-juillet-2014/) (2014): dezelfde casus, dezelfde gelaagde architectuur, maar een Java/Spring-server vervangen door NestJS/TypeScript en een AngularJS 1.x-client vervangen door Angular (standalone componenten, signals).

## Wat u in de cursus aantreft

- Het inrichten van de ontwikkelomgeving (Node.js, MySQL, Visual Studio Code) en het aanmaken van de database;
- Een inleiding tot NestJS: ontwikkelmodel, decorators en dependency injection, aan de hand van een miniproject voorafgaand aan de casus;
- Het bouwen van de complete NestJS-server van RdvMedecins: TypeORM-entiteiten, DAO-laag, bedrijfslaag, weblaag (controllers en JSON-routes);
- Een inleiding tot Angular: van AngularJS 1.x naar de huidige versie van Angular, componenten, signals, standalone componenten, dependency injection, HTTP-communicatie en de nieuwe syntaxis voor besturingsstructuren (`@if`, `@for`);
- De complete ontwikkeling van de Angular-client van RdvMedecins: modellen, services, interceptors, vertaling van de interface in het Frans/Engels, componenten;
- De toevoeging van authenticatie op basis van een JWT-token en toegangsbeheer op basis van rollen (ADMIN/USER);
- Een conclusie die samenvat wat is gebouwd, met suggesties om verder te verkennen.

Bij elke toelichting op de code worden exact de identifiers uit de getoonde code gebruikt (tabellen, kolommen, klassen, decorators, enz.), zodat de uitleg nauwkeurig is en u de voorbeelden op de voet kunt volgen.

## Vereisten

Voor dit document is geen voorkennis van NestJS of Angular nodig. Kennis van TypeScript en de basisbeginselen van webontwikkeling (HTTP, JSON, relationele databases) maakt het lezen van dit document gemakkelijker.

## Auteur
**Claude AI van Anthropic**, nagelezen door Serge Tahé - september 2026
