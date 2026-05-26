# Interoperability roadmap

### Introduction

IASO is an innovative, open-source, bilingual (EN/FR) data collection platform with advanced geospatial features to plan, monitor and evaluate health, environmental or social programmes in low- and middle-income settings (LMICs). IASO is recognized as a [Digital Public Good](https://www.digitalpublicgoods.net/r/iaso) by the Digital Public Good Alliance and listed as a [Digital Square Software Global Good](https://globalgoodsguidebook.org/global-goods/iaso/), a testament to its proven impact.

### Open standards already implemented

SSL
GeoPackage
JWT
UTF-8
HTML
CSS
ECMAScript
JSON
XML
HTTPS
CSV
REST
FHIR API

### Interoperability roadmap

1. Currently exploring (2026)


- **WHO SMART guidelines**

-  **DHIS2 Tracker data import/export**

Recently, we implemented case management features in IASO (entities), which is
mainly the possibility to collect and store data about individuals. One
goal will be to further develop the integration between IASO and DHIS2
Tracker, to allow the import and export of data linked to individuals. As DHIS2 Tracker has already implemented the FHIR standard, this will ease the process of integrating both softwares.


2.  **Long-term (end of 2026 and beyond)**

-  **Microplanning**

IASO is growing more and more to be a planning system, e.g. for
vaccination campaigns. We need to investigate if there are existing
standards (outside of calendar standards like caldav) , especially in
the OHIE specification that could be reused to expose our plannings to
external systems.

-  **Logistics**

There is a growing demand for IASO to be able to handle logistics, in
order to monitor stocks of certain health-related or other supplies,
such as vaccines, mosquito nets in certain locations. If IASO would
further develop features in this field, Bluesquare will make sure to
follow the openHIE “Logistics Management Information System (LMIS)” and
“Product Catalogue” components principles.

