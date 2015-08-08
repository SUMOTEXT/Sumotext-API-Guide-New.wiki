# Sumotext API Guide

Use the SUMOTEXT HTTPS API to integrate SUMOTEXT events with your service.

## Finding your credentials

Contact Sumotext at 1-800-480-1248 to set up your account. Customers are provided a dedicated support matrix for their account. Our U.S. based help desk is available weekdays from 8:00 AM to 6:30 PM CST. For after hours emergency support 24/7/365, please call 501-313-3318.

## Security

We use a combination of HTTPS, IP Address white-listing, and dedicated shortcode/keyword. Please contact your account manager for assistance with initial configuration.

## 3 options for POSTing to the SUMOTEXT API
- xml
- json
- querystring

## The Http Request Header properties
The Content-Type and Accept header properties are required.

## Http Content-Type property

Sending an MT  | property value
------------- | -------------
xml  | application/xml/mt
json  | application/json/mt
querystring | application/string/mt

Carrier Lookup  | property value
------------- | -------------
xml  | application/xml
json  | application/json
querystring | application/string

