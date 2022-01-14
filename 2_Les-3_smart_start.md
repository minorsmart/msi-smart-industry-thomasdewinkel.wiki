_Voor de derde les van smart start is het de bedoeling dat je een aantal onderzoeksmethodes verzameld voor het verzamelen van data voor de onderzoeksvragen. Vervolgens moet je voor die methodes actuele inzichten in kaart brengen en de balengrijkste experts benoemen. Ten slotte moet je kritisch kijken naar je oorspronkelijke set van methodes en deze aanpassen indien nodig op basis van de verkregen inzichten._

# 2.1. Onderzoeksmethodes

## 2.1.1. Algemeen doel

Het doel is om methodes te vinden waarmee ik invulling kan geven aan ieder onbekend protocol die in het diagram hieronder op de lijnen staan. Voor ieder protocol komt een aparte methode, omdat ieder protocol anders qua aanpak is. Daarbij kunnen ook experts nodig zijn bij gebrek aan zelfkennis of aan benodigde extra kennis bovenop de bronnen.

![design](http://www.plantuml.com/plantuml/png/XP71JiCm38RlVWgh9pZa1T1KxG6O1Eg1SzfuMqHRLuvNX13lJXte5X3JSadiVFxr_yasgHSz3Jtqj5TKHec7esA8Gfr67i7Mo86msd4RUyBfo2DLw1CEkV5aDMusWUROKLr_00IlllM9q0v6XdPtOS6Bnhtl5Aj6MVo1q4-JATgEYzGAr3NycaJdE3CF2pG9AtVSBn1ydZtImFAEIMFt-kqnDnghRtkyi8Na2xM9P2R1kqbuZe7aFak_hHStXSyIK6ItPbHQfVxaXcBAKXjXgPldnv_0K4PpxihJ52QTot_hwlyusD8OJaF_1G00)

## 2.1.2. Protocollen

Hieronder worden per protocol de volgende dingen beschreven:

1. De vragen
2. De bronnen
3. Experts (indien nodig)

### 2.1.2.1. Webserver (provider) <-> Webserver (provider)

![design](http://www.plantuml.com/plantuml/png/JOz1gi90343tEKNewlz5Bo1bw07SY0lNQPDge7Oa4yU5U7Tdb1Qp2hoN1-cJa_dzEiCiawD7D3rV75bDHjUuG9abic1paY69PJ7ykrdCocB_3LB2nmQwZYNhA24y0PYS1ag2TQaU3ri2WCnrej6_NNLPKrWgAmm1uEUgRUF7s1NbUDXN-WBePU7om1i0)

**De vragen**

De vragen die hierbij centraal staan:
1. Wat sla je centraal bij de webserver (provider) op? 

**Bronnen**

**Experts**
1. Interviews houden met webservers (providers) om na te gaan wat zij van dit concept vinden.

### 2.1.2.2. Webserver (provider) <-> device (mobile phone)**

![design](http://www.plantuml.com/plantuml/png/XP71JiCm38RlVWgh9pZa1T0KxG6O1Dg1izjuMwIkZbol713lJbmHA0Y9N9BOdtzzKVQpaThjEiB89qCJr7o-6AQiF5YM2NnDaXYxW_HvP2mNcRX3cl6w5fxyZhjTuYKF7ECRG2AZdcP6FpYP-iCt2wIMJpGOTaSJfJCZbUA9lcEDQa2Cy6CIGv2LUQXGKJ4PPAmGl3V75-vdreKLxsf_oOdrVar-ROr_JRyYO2FgnMpSedv9mcRA5PrmnUFpuwSTm4OWX5i9yS-7x7bAzJS-0000)

**De vragen**

De vragen die hierbij centraal staan:
1. Welke gegevens stuur je van de webserver (provider) naar het device (mobile phone)? 
2. Hoe zorg je dat het device (mobile phone) weet dat het bericht daadwerkelijk van de juiste webserver (provider afkomt) (authenticatie)?
3. Wat stuur je van het device (mobile phone) terug naar de webserver (provider)?
4. Hoe verwerk je toestemming (acceptatie) in dat bericht (toestemming verschilt per type bericht, bij prive gegevens bijvoorbeeld)?

**Bronnen**

**Experts**
1. Experts voor authenticatie protocollen.
2. Experts voor veilige communicatie tussen device (mobile phone) en webserver (provider).

### 2.1.2.3. Device (mobile phone) <-> Device (mobile phone)**

![design](http://www.plantuml.com/plantuml/png/LSzDYiCm30NWlKxno3uN68B91G83FO5YAud1iOoZTbDwzpg1KhhI3vyUQ3oCgzttH4aMWobgN3T3Y5MyHSr4b3K8kaddc0HbqomT-C1-BVxF6SCGv16zEFSa2cmyyo4ucrE6UVfQucfnOM_eRgQLLm6NSYMsYXRr0SxHpoNwNY_prr2fQkerDKGleb5oQ5-y0G00)

**De vragen**

De vragen die hierbij centraal staan:
1. Wat sla je lokaal op het device (mobile phone)? 
2. Kun je hier blockchain voor gebruiken?

**Bronnen**

**Experts**
1. Interviews houden met gebruikers om na te gaan wat zij van dit concept vinden. Ook navragen wat zij vinden van het concept om zelf je data in beheer te hebben.
2. Experts voor gegevensopslag (blockchain).

### 2.1.2.4. Device (mobile phone) <-> memory stick**

![design](http://www.plantuml.com/plantuml/png/XP1TIi0m3CVVSugmzrr0Hja51i9EaBNPLkoQqaP1nBlRLdJw8FQbJVZzF-XSbB8-Nm42xuegcFrnAZgVsQgN2Er4SOp38fiFZEcKo0DImQil7jkCq-JunLisvWt0aT96XR4z6kcsvMQX9lgThEAmgcGw62cbxbXlh5PVW37mIudZA9rvg53Aec8bL0ZUlplo9VaLYthxzDcnBzOs_z_nPhibm0zrpVuh7MQEhlxX1m00)

**De vragen**

De vragen die hierbij centraal staan:
1. Wat sla je op de memory stick op?
2. Hoe wissel je data tussen het device (mobile phone) en de memory stick uit? 
3. Kun je hier blockchain voor gebruiken?

**Bronnen**

**Experts**
1. Experts voor gegevensopslag (blockchain).
2. Experts voor veilige communicatie tussen device (mobile phone) en memory stick.

# 2.2. Bronnen 

