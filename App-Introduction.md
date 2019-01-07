# Intake App

## Codebase + Google Cloud Project = App

- Codebase 1: [Keep-AHOPE](https://github.com/evandana/keep-ahope)
- Codebase 2: [Keep-AHOPE-GPC](https://github.com/evandana/keep-ahope-gcp)
- Google Cloud Project
    - [Set up your own](/#gcp-instructions)
    - See our Demo
        - [App](https://keep-ahope.appspot.com/)
        - [Data Dashboard](https://keep-ahope.appspot.com/dashboard)

## App Features

- HIPAA Compliant software stack
    - https://cloud.google.com/security/compliance/hipaa/
    - BAA to be signed between GCP representative and App Owner
- Mobile-friendly website
    - Mobile-first design (looks good on a phone)
    - Semi-offline usage though cached data/page requests (VIA ServiceWorkers)

## App Navigation

- Context: **Contact**
    - Contact search (by UID)
    - Intake form
        - Pre-populate form with profile data, when appropriate (HIV status, etc...)
    - Contact info
        - Persistent profile information updated appropriately (HIV status, drug pref, etc...)
        - Look up event log and details for each log
- Context: **Reports**

