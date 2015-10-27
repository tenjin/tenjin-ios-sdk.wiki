### Release notes

v1.0.0
----
- First release to measure app opens and installs

v1.0.1
----
- Bundle requirements into `.a` lib
- Include custom events
- Fix bugs 
- Include SDK Versioning

v1.0.2
----
- Include receipt validation => use StoreKit API to validate and pass transactions to Tenjin Server
- Standardize revenue event capture => Allow users to send revenue events manually (ProductID, Currency Locale, Quantity, Price). They can also send us a SKPaymentTransaction where we send our server the following on our own. Need to figure out a way to check and validate receipts.
- Change GET requests to POST

v1.1.0
----
- Add `device` parameter to request
- iAd attribution to pass `iad` and `iad_impression_ts` => requires developer to include iAd.framework

v1.1.1
----
- Update to build version 7.0

v1.1.2
----
- Update to build 6.0

v1.1.3
----
- Update settings to make iOS9 easier