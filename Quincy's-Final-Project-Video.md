# Overview
This page provide's an overview of Quincy's contribution to the AESD Final Project.

# Video Outline
See [AESD Final Project Demo](https://drive.google.com/file/d/1a7cG79mbR-l0IZRDp_iqTsRiL2GHqWIs/view?usp=sharing)

The video demonstrates:
Python script `buildPortfolio.py` being executed on Raspberry Pi 3B+.
  - The script imports the RESTClient from the polygon package
  - Creates a new client with an user assigned API key
  - Requests data using the client methods and analyzes all S&P stock tickers to generate a diverse portfolio
    - Using a 50-day period simple moving average over the course of 2-years
    - Using the stocks with the greatest percentage in change using the simple moving average to invest no more than 5% of buying power for that specific sector.

## Challenges
My most difficult challenge when implementing this project were:
- Running polygon RESTClient with a properly configured buildroot 
  - The buildroot version we used for the AESD assignments did not support adding python packages that needed to be setup as `pep517`. This required updating buildroot to the latest version
  ```
  BR2_PACKAGE_HOST_LINUX_HEADERS_CUSTOM_6_1=y
  ```
  - The `poetry` tool for dependency management and packaging in Python was needed for installing the polygon-api-client. The only way I was able to get the package added was to include a python package that already called for it
  ```
  BR2_PACKAGE_PYTHON_TERMINALTABLES=y
  ```
  - Adding preexisting python3 packages proved easier than expected. One of the packages that was identified later for polygon was the SQLITE package that was not identified in the polygon documentation since it is assumed the package is installed by default with python3. This was of course not the case for buildroot python3 and required me to manual add the package.
  ```
  BR2_PACKAGE_PYTHON3_SQLITE=y
  ```
  - I had not located the Wiki that outlines the steps to add the ntpd software package in buildroot; figuring out how to do this without the reference took time during Sprint 2 and causes an unexpected delay.  
  ```
  BR2_PACKAGE_NTP=y
  BR2_PACKAGE_NTP_NTPDATE=y
  BR2_PACKAGE_NTP_NTPTIME=y
  ```
  - Concerning the ntpd software package I had assigned the timezone manually in the buildroot configuration. 
  ```
  BR2_TARGET_TZ_INFO=y
  BR2_TARGET_TZ_ZONELIST="northamerica"
  BR2_TARGET_LOCALTIME="America/Denver"
  ```

- Getting familiar with polygon.io capabilities and designing an algorithm to generate the portfolio.
  - The Basic tier of polygon.io only allows 5 API Call/Minute. This resulted in testing taking awhile and also hinders the demonstration of the project.
  - The Basic tier of polygon.io only allows 2-years of historical data.

## Lessons Learned
The most important topics I learned from this project were:
- Continued to build knowledge of configuring buildroot based on application needs and dependencies 
- Learned more about technical indicators of stocks
- Discovered a new investing strategy