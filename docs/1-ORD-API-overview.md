# 1. Overview

The **Open Radar Data (ORD) API** is a service, which provides access to EUMETNET OPERA weather radar data and products and to links of a selection of national weather radar products. The **ORD API** enables users to access radar data for visualization, analysis, and integration into other systems.

**ORD API** was developed within the EU- and EUMETNET-funded [RODEO project](https://rodeo-project.eu/), which created a user interface and Application Programming Interfaces (APIs) for accessing meteorological datasets designated as High Value Datasets (HVDs) under the EU Implementing Regulation (EU) 2023/138 of the EU Open Data Directive (EU) 2019/1024. This project is also in line with WMO WIS 2.0 strategy. 

The software [Open Radar Data API](https://api.meteogate.eu/eu-eumetnet-weather-radar/docs) and the related [Open Radar Data Ingest API](https://radar.meteogate.eu/ingest/) (EUMETNET Members only) are located at [European Weather Cloud](https://europeanweather.cloud/) (EWC). 

As weather radar data are also classified as HVDs and, accordingly, one of the aims of RODEO is to provide near real-time and archived weather radar observations. The radar data are published both via a message queue using [MQTT](https://mqtt.org/) and through [EDR](https://ogcapi.ogc.org/edr/) - compliant APIs. Metadata will also be made available via [OGC Records](https://ogcapi.ogc.org/records/) APIs. 

## Open Radar Data (ORD) migration to new cloud infrastructure

Following the unfortunate cloud provider outage affecting the Open Radar Data (ORD) service on 11 November, we have migrated the platform to a new infrastructure and have begun restoring archive services.

From **December 8th, 2026** onwards, users are requested to use the new primary ORD service endpoints. 

Further details on the new architecture, service improvements, archive restoration, and updated service endpoints can be found in the [newsletter](https://github.com/EUMETNET/openradardata-documentation/raw/main/docs/attachments/ORD_API_newsletter_06122026.pdf).

### New primary service endpoints

**API:** 
https://api.meteogate.eu/eu-eumetnet-weather-radar

**MQTT (24-hour):**
wss://everyone:everyone@radar-mqtt.meteogate.eu:443/ordmqtt

**S3 (24-hour):**
https://s3.r1.cloud.eumetsat.int/openradar-24h/

**Data and product archive**
* The OPERA composite archive has been fully restored on the new infrastructure, and all Cloud Optimized GeoTIFF (COG) products have been updated.
* Restoration of the single-site radar data archive is still ongoing and requires the re-upload of past data to the new environment. The current goal is to complete the migration and make the full archive for 2021-2026 available by the end of the year.

### Backup service endpoints
Users may also continue to use the dedicated backup environment and use it for continuous backup

**API (same as for primary):**
https://api.meteogate.eu/eu-eumetnet-weather-radar

**MQTT (backup):**
wss://everyone:everyone@radar-backup.meteogate.eu:443/ordmqtt

**S3 (24-hour backup)**
https://object-store.os-api.cci1.ecmwf.int/openradar-24h-backup


---
## Please note: ORD API onboarding on MeteoGate is finalised on May 20th, and whitelisting is no longer needed.

With the onboarding completed, access for ORD API will be provided through **MeteoGate**. More information can be found in the [newsletter](https://github.com/EUMETNET/openradardata-documentation/raw/main/docs/attachments/ORD_API_newsletter_20052026_vs2.pdf).

With this transition, please note the changes in the access point addresses and notification service port, the following ORD services are now openly available:

- [ORD API via MeteoGate Gateway](https://api.meteogate.eu/eu-eumetnet-weather-radar)
- [ORD API swagger UI](https://api.meteogate.eu/eu-eumetnet-weather-radar/docs)  
- [Notification service](https://eumetnet.github.io/openradardata-documentation/4-ORD-API-subscribing-MQTTX/): The MQTT connection parameters have changed: username: everyone, port: 8884

---

## Overview

![ORD Overview](Images/ORD_Overview.png)

You have 3 options to use the ORD service:

1. `Person 3`: Use the ORD API via the MeteoGate Gateway in anonymous mode. This is suitable for trying out the ORD service, but it is not recommended for permanent usage because anonymous users have low query limits.
2. `Customer 1`: Use the ORD API via the MeteoGate Gateway with an API key. This option allows you to query data with a higher rate limit.
3. `User 2`: Subscribe to a topic(s) in the Notification Service. You will receive notification messages (in JSON format) immediately, containing links to the data. This is the most efficient way to access the data.

## Getting Started

1. [ORD API User Instructions](2-ORD-API-discovering-and-accessing-data.md)
2. [Subscribe to notification messages](4-ORD-API-subscribing-MQTTX.md)
3. For EUMETNET Members only on data ingestion: [ORD Ingest API User Instructions](3-ORD-API-publishing-data.md)
4. Visit the Swagger UI for the **Open Radar API** ([here](https://api.meteogate.eu/eu-eumetnet-weather-radar/docs)) and the **Ingest API** ([here](https://radar.meteogate.eu/ingest/docs)) to explore the endpoints and capabilities.
5. Public Meteogate API available via [MeteoGate Gateway](https://api.meteogate.eu/eu-eumetnet-weather-radar/docs)
6. The EUMETNET OPERA datasets in 24-cache are available at the S3 Bucket: [ORD S3 24h cache](https://s3.waw3-1.cloudferro.com/openradar-24h/)
7. The EUMETNET OPERA datasets archives are available at the S3 Bucket (TBD): [ORD S3 Archive](https://s3.waw3-1.cloudferro.com/openradar-archive/)

---

## Published datasets in ORD API
There are three types of data available via ORD.

Currently, the **ORD API** store the latest 24-h for the radar volume data and for the OPERA products both 24-h and archive are available. The radar volume data archive will be populated in later stage (TBD). 

### 1. European single-site volume radar data
**European single-site volume weather radar** data are available through the EUMETNET OPERA programme, both as a 24-hour rolling cache and as an extensive archive (TBD). The data supply is forwarded directly from the incoming OPERA radar volume data as they are collected from the EUMETNET radar data providers and released with the authorisation of each provider. The data generally include:

  - unfiltered reflectivity factor (TH)
  - Doppler-filtered and cleaned reflectivity factor, known as the “best possible” reflectivity (DBZH)
  - radial velocity data (VRADH)

Currently, EUMETNET OPERA **does not exchange dual-polarisation data**. These are planned for inclusion in the coming years within the OPERA data exchange, after which they will also be supplied through the ORD API.

The data are provided in **ODIM BUFR** format for older datasets and in **ODIM HDF5** format for more recent ones. Some encoders or links to encoders are planned (TBD), for example [xradar](https://github.com/openradar/xradar). **[ODIM](https://www.eumetnet.eu/wp-content/uploads/2026/01/ODIM_H5_v2.4.2_final.pdf)** data model versions 2.0 to 2.4 have been used, noting that these versions are not always backward compatible.

It should be noted that scanning strategies, data-processing chains (including thresholds and algorithms), definitions of scan time, spatial and temporal resolution, and file structures vary between OPERA Members, resulting in heterogeneous datasets. Dealiasing of VRADH is not performed consistently at the national level, and is currently not applied centrally within OPERA. Data may be transmitted either as full volumes or on a scan-by-scan basis, with radar variables either combined in a single file or distributed across multiple files.

Not all OPERA Members are part of the EU and therefore are not bound by the HVD regulation. As a result, not all OPERA Members share their data via the ORD API. In addition, some EU Member States have chosen not to use the ORD API and have instead developed their own interfaces, while others use both the ORD API and their national solutions.

### 2. EUMETNET OPERA composite products
**OPERA composite products (provided by OPERA production called ODYSSEY, CIRRUS, and NIMBUS)** are available both as a 24-hour rolling cache and as a long-term archive dating back to 2012. These products are provided by the EUMETNET OPERA programme in ODIM HDF5 and cloud-optimized GeoTIFF formats.  The composite products are based on incoming polar scans and volumes of filtered reflectivity. The composites cover the whole of Europe (area: 3,800 × 4,400 km2) in a Lambert Equal Area projection with approx. corner coordinates: (70 N 30 W), (70N 50E), (32N 15W), and (32 N 30E). 

Four quality filters are applied to the OPERA incoming volume data prior to compositing [(Saltikoff et al. 2019)](https://www.mdpi.com/478188). The national radar data providers can choose whether these filters are applied to their radar data.

There are three products on offer from the OPERA suite of products:

**OPERA Instantaneous Maximum Reflectivity (in dBZ)** 

  - In the maximum reflectivity composite each composite pixel contains the maximum of all polar cell values of the contributing radars at that location.
  - ODYSSEY production 2012-10/2024 and CIRRUS production 07/2024 –
  - In ODYSSEY production covering years of 01/2011- 10/2024, the composites are all updated every 15 minutes and issued ca. 15 minutes after data time with 2 x 2 km resolution. In the new production (07/2024 -) the CIRRUS products are with higher spatial resolution of 1 x 1 km and update cycle of 5 minutes.

**OPERA Instantaneous Surface Rain rate composite (in mm/h)** 
  
  - ODYSSEY production 2012-10/2024 and NIMBUS production 07/2024 -
  - In the ODYSSEY rain rate composite, each composite pixel is a weighted average of the valid pixels of the contributing radars, weighted by a quality index, the distance from center of the pixel and an exponential index related to inverse of the beam altitude. Whereas in NIMBUS production the compositing algorithm is based on the lowest elevation angle only.
  - Measured reflectivity values are converted to rainfall (mm/h) using the Marshall-Palmer equation.

**OPERA One Hour rainfall Accumulation (in mm)** 
  
  - Rainfall accumulation is the sum of the previous four 15-minute rain-rate products.
  - ODYSSEY production 2012-10/2024 and NIMBUS production 07/2024 -

The data sharing model used in OPERA is an in-house developed ODIM (OPERA Data Information Model) both in BUFR and HDF5 for older production, solely HDF5 for the new production. The current ODIM specifications can be found from EUMETNET OPERA weather radar information model for implementation with the HDF5 file format Version 2.42 (ODIM 2.42). 

### 3. National radar products
National radar products, e.g. national radar composites, rain rate composites, accumulation products, and echo tops. These are provided as a link to be downloaded from the national interfaces. This requires radar product providers to supply metadata in JSON format to the ORD API to ensure proper data cataloging and accessibility.

The datasets are provided in either **HDF5 ODIM** or **Cloud-optimized GeoTIFF (CoG)** formats.  

Only 24-hour links are provided. Users interested in bulk downloads or longer time series are advised to use the data-sharing interfaces of the respective NMSs.

Currently shared national products are:

**FMI precipitation accumulation composites of 1h, 3h, 6h, and 24 h (in mm) in CoG format**

**KNMI 2D- and 3D -reflectivity composites in HDF5 format** 

**Met Norway national reflectivity composites in in CoG format**

### 4. OPERA Database
**[OPERA Database](https://eumetnet.eu/wp-content/themes/aeron-child/observations-programme/current-activities/opera/database/OPERA_Database/index.html)** is manually maintained table by the OPERA radar data providers and by the Croatian Meteorological and Hydrological Service (DHMZ). It is sporadically updated, at least twice a year. The available formats are **json**, **xlsx** and **csv**. 

---

## Data Policy
In EUMETNET OPERA, volume radar data remains the property of the radar data provider. Therefore, the provider has the authority to define the conditions under which the data can be distributed from OPERA to ORD. Before radar data is ingested into EWC (European Weather Cloud) and stored in S3 buckets, any data without the necessary authorisation is excluded and are not supplied.

Most OPERA Members have agreed to share their data, with most opting for the CC BY 4.0 license with some exceptions to the used license. 

The property rights of OPERA composite products are held by EUMETNET, which has decided to distribute these products under the CC BY 4.0 license.

For the national products, the national practices are applied and these should be stated in the metadata. 

---
## Contacts
support.opera@eumetnet.eu
---






