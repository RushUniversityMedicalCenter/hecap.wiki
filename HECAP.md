# Health Equity Care and Analytics Platform (HECAP) Wiki

## Background

The HECAP Platform is a Cloud based platform that can be deployed in cloud platforms namely:
* Microsoft Azure
* Amazon Web Services (AWS)

HECAP with a mission for Health Equity brings together 
1. Clinical data (from Electronic Medical Record systems such as Epic) and 
1. Patient generated data from Social Determinants of Health (SDOH) surveys and 
1. Publicly Available Data

## Pre-Requisities

HECAP requires the following modules to be configured:
1. EMR such as Epic has been configured for Bulk FHIR export of clinical data. The clinical data in FHIR files format is transferred periodically (preferably daily) to a cloud storage bucket.
1. Application Programming Interfaces (API) are set up in the cloud environment to receive SDOH Screening responses as well as Patient Generated RPM data which are in the FHIR format.

## Details

[AWS Processing](https://github.com/RushUniversityMedicalCenter/hecap/wiki/AWS-Epic-Bulk-Data-Import)

[HECAP Web Application](https://github.com/RushUniversityMedicalCenter/hecap/wiki/HECAP-Application-Use-Cases)


## Components of the Project
Cloud Deployment Software to deploy Hecap

Machine Learning and Analytics Software to perform Risk Stratification for BP and SDOH

Backend Data Engineering Processes