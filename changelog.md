
# Change Log for service-api


# [0.14.0.0](https://github.com/davidsowerby/service-api/tree/) (2018-04-10)

## Summary

- Updated readme
- Previous commit missed a load of files
- Removed 'krail' from the package name
- Cloned from the original Krail library
- SerializationSupport added to test.  Kotlin, Gradle and KayTee updated
- Removed dependency on eventbus-mbassador.  Use MessageBus in place of MessageBusProvider
- Using new EventBus wrapper from eventbus-api and eventbus-mbassador
- Updated dependencies and gradle wrapper
- Updated krail-i18n-api
- Enabled changelog generation
- Moved in AbstractServiceModule and supporting classes, this needs to be in the API.  MockService implementations provided in the test package to assist testing
- ServiceEdgeTest added
- Initial extract from Krail core
- Initial commit


## Issues closed
   None

## Detail

Updated readme


---

Previous commit missed a load of files


---

Removed 'krail' from the package name


---

Cloned from the original Krail library


---

SerializationSupport added to test.  Kotlin, Gradle and KayTee updated


---

Removed dependency on eventbus-mbassador.  Use MessageBus in place of MessageBusProvider

AbstractService uses MessageBus.subscribe(this) in its constructor, in place of the MBassador specific @Listener, to enable drop in bus implementations.


---

Using new EventBus wrapper from eventbus-api and eventbus-mbassador


---

Updated dependencies and gradle wrapper


---

Updated krail-i18n-api


---

Enabled changelog generation


---

Moved in AbstractServiceModule and supporting classes, this needs to be in the API.  MockService implementations provided in the test package to assist testing


---

ServiceEdgeTest added


---

Initial extract from Krail core


---

Initial commit

---
---
