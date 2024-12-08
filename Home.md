[![License: CC BY-SA 4.0](https://img.shields.io/badge/License-CC%20BY--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-sa/4.0/) 

# Byzantine Seals in TEI-XML: the SigiDoc Guidelines 2.0 (under construction)

SigiDoc is a data model for the scholarly edition of Byzantine seals in
TEI-XML, largely based on the experience gained by EpiDoc for
inscriptions and papyri. This means that becoming familiar with the [EpiDoc
Guidelines](https://epidoc.stoa.org/gl/latest/) is extremely important also when using SigiDoc. These
*SigiDoc Guidelines* are mainly focused on four major topics: the
metadata (such as physical
description, history, dating, etc.), the transcription of seals' legends, features such
as apparatus criticus, commentary or bibliography, and the indexing of
the data (to these topics should be added the general overview of the XML structure of a SigiDoc edition, available [here](https://github.com/SigiDoc/Template)).

Consequently, this page groups together the links to all these main
sections of the Guidelines:

## List of Guidelines

1. [Metadata](https://github.com/SigiDoc/Guidelines/wiki/1.-Metadata)

2. [Transcription Guidelines: Leidenisation](https://github.com/SigiDoc/Guidelines/wiki/2.-Transcription-Guidelines:-Leidenisation)

3. [Commentary and Documentary Sections](https://github.com/SigiDoc/Guidelines/wiki/3.-Commentary-and-Documentary-Sections)

4. [Indexing](https://github.com/SigiDoc/Guidelines/wiki/4.-Indexing)

5. [Controlled vocabularies](https://github.com/SigiDoc/Guidelines/wiki/5.-Controlled-vocabularies)

6. [Attributes and values](https://github.com/SigiDoc/Guidelines/wiki/6.-Attributes-and-Values)

7. [Images](https://github.com/SigiDoc/Guidelines/wiki/7.-Images)

<!-- -->

##### How to cite these Guidelines:

Alessio Sopracasa, Martina Filosa *et al.* (2024), *SigiDoc Guidelines:
Byzantine Seals in TEI-XML (version 2.0)*. Available: https://github.com/SigiDoc/Guidelines/wiki.

<!-- -->

## Introducing SigiDoc: Some History

SigiDoc represents the extension of the digital approach, already
applied to inscriptions, coins, and papyri, to Byzantine seals. In the
early years, the main aim was to store and analyse data; but in 2006, at
the time of the Byzantine Congress in [London](http://insaph.kcl.ac.uk/project/calendar/sigidoc.html), a group of sigillographers met to consider
the possible next step, a way of publishing seals, using XML markup,
which could incorporate the functions of a database. Talks continued in
2010 and 2011 at King's College London, Dumbarton Oaks, and during the
Byzantine Congress held in Sofia (a record of some of those previous
discussions is still available in a [Wiki](http://sigidoc.wikidot.com/), which,
however, has not been updated since 2011). The intention was to build on
the markup protocols which had been created for inscriptions
([EpiDoc](https://github.com/EpiDoc)) which were then developed for papyri
([Papyri.info](http://papyri.info/)), and
later modified for the publication of coins
([Nomisma](http://nomisma.org/)). Professor
Charlotte Roueché and her colleagues were using EpiDoc for inscriptions,
and she and Professor Jean-Claude Cheynet attempted to get funding to
extend the work to seals; but this was only successful in 2015, in the
framework of a Marie Curie fellowship at King's College London
([Digiseal](https://cordis.europa.eu/project/rcn/195119/factsheet/en)), where Dr Alessio Sopracasa worked under
the supervision of Prof. Roueché and Dr. Gabriel Bodard, one of the main
architects of EpiDoc, and SigiDoc entered in a second - and very
different - phase of its development.

In the next years, notably thanks to the interest showed by Prof. Claudia
Sode (Cologne University), a small but determined team has been created
around Dr Sopracasa, including, besides Prof. Sode, Dr Vivien Prigent
(from the CNRS) and Martina Filosa (from Cologne University), and with
the technical assistance of several digital humanists.

SigiDoc went public for the first time in May 2019: it was presented to
the international community of Byzantine sigillographers during the
[12th International Symposium of Byzantine Sigillography](http://bit.ly/3ESb2jA) held at the Hermitage Museum,
St. Petersburg.

SigiDoc is largely based on the experience of EpiDoc, the set of
recommendations for epigraphic material and makes an extensive use of [EFES](https://github.com/EpiDoc/EFES/wiki) (EpiDoc Front-End Services), a customisable platform for the online
publication of ancient texts in EpiDoc. EpiDoc in particular gave SigiDoc
experience and solutions for the description and the analysis of seals'
legends and metadata (physical description, history, dating, etc.), but
this body of experience has been adapted, selected, and enhanced in
order to make it suitable for SigiDoc, which builds on the experience
already gained in other fields to develop a set of tools specifically
designed for sigillographers.

### DigiByzSeal

The current and future developments of SigiDoc are now carried out in
the framework of the French-German project *Unlocking the Hidden Value of Seals: New
Methodologies for Historical Research in Byzantine Studies* ([DigiByzSeal](https://ifa.phil-fak.uni-koeln.de/forschung/byzantinistik-und-neugriechische-philologie-forschung/drittmittel-projekte/digibyzseal)), jointy funded by the [Agence Nationale de la Recherche](https://anr.fr/Project-ANR-21-FRAL-0008) and the [Deutsche Forschungsgemeinschaft](https://gepris.dfg.de/gepris/projekt/469385434) and involving the [Monde byzantin](https://www.orient-mediterranee.com/program/reveler-le-potentiel-meconnu-des-sceaux-nouvelles-methodologies-pour-la-recherche-historique-dans-le-domaine-des-etudes-byzantines/) team of the UMR 8167 (Centre National de la Recherche Scientifique-CNRS, Paris), the [Department of Byzantine Studies and Modern Greek Philology ](https://ifa.phil-fak.uni-koeln.de/en/forschung/byzantinistik-und-neugriechische-philologie-forschung/drittmittel-projekte/digibyzseal)of the University of Cologne and the [Cologne Center for eHumanities](https://cceh.uni-koeln.de/portfolio/seals-byzantine-studies/) of the University of Cologne.

The project members are:

#### **Principal investigators:**

-   [Claes Neuefeind](https://cceh.uni-koeln.de/personen/claes-neuefeind/) (Universität zu Köln)
-   [Claudia Sode](https://ifa.phil-fak.uni-koeln.de/mitarbeiterinnen/nach-abteilungen-einrichtungen/byzantinistik-und-neugriechische-philologie/sode) (Universität zu Köln)
-   [Alessio Sopracasa](https://cv.hal.science/alessio-sopracasa) (Sorbonne Université - CNRS UMR 8167)

#### **French team:**

-   [Numa Buchs](https://www.orient-mediterranee.com/member/buchs-numa/)
-   [Jean-Claude Cheynet](https://www.orient-mediterranee.com/member/cheynet-jean/)
-   [Sima Meziridou](https://www.orient-mediterranee.com/member/meziridou-sima/)
-   [Vivien Prigent](https://www.orient-mediterranee.com/member/prigent-vivien/)

#### **German team:**

-   [Jan Bigalke](https://cceh.uni-koeln.de/personen/jan-bigalke/)
-   [Jonathan Blumtritt](https://cceh.uni-koeln.de/personen/jonathan-blumtritt/)
-   [Maria Teresa Catalano](https://ifa.phil-fak.uni-koeln.de/mitarbeiterinnen/nach-abteilungen-einrichtungen/byzantinistik-und-neugriechische-philologie/catalano)
-   [Sviatoslav Drach](https://cceh.uni-koeln.de/personen/sviatoslav-drach/)
-   [Sofia Efthymoglou](https://ifa.phil-fak.uni-koeln.de/mitarbeiterinnen/nach-abteilungen-einrichtungen/byzantinistik-und-neugriechische-philologie/efthymoglou)
-   [Pia Tabea Charlene Evening](https://ifa.phil-fak.uni-koeln.de/mitarbeiterinnen/nach-abteilungen-einrichtungen/byzantinistik-und-neugriechische-philologie/evening)
-   [Martina Filosa](https://ifa.phil-fak.uni-koeln.de/mitarbeiterinnen/nach-abteilungen-einrichtungen/byzantinistik-und-neugriechische-philologie/filosa)
-   [Benedikte Löbbert](https://cceh.uni-koeln.de/personen/benedikte-loebbert/)
-   [Marcel Schaeben](https://cceh.uni-koeln.de/personen/marcel-schaeben/)

##### Responsibility for this page

-   Author: Alessio Sopracasa

-   Author: Martina Filosa

*SigiDoc version: 2.0*
