
# Change Log for krail-service-api


# [0.15.2.0](https://github.com/davidsowerby/krail-service-api/tree/) (2018-04-15)

## Summary

- AbstractService.readObject() provides hooks for sub-classes


## Issues closed
   None

## Detail

AbstractService.readObject() provides hooks for sub-classes


---
---

# [0.15.1.0](https://github.com/davidsowerby/krail-service-api/tree/0.15.1.0) (2018-04-15)

## Summary

- stop() called from finalize().  Enables removal of AOP, see [683](https://github.com/KrailOrg/krail/issues/683)


## Issues closed
   None

## Detail

stop() called from finalize().  Enables removal of AOP, see [683](https://github.com/KrailOrg/krail/issues/683)

Gradle updated to 4.4.1


---
---

# [0.15.0.0](https://github.com/davidsowerby/krail-service-api/tree/0.15.0.0) (2018-04-15)

## Summary

- Simplified the API, and all dependency management removed.  Migrated fully to Kotlin
- Dependency management removed, tests disabled pre rewrite
- Removed dependency management


## Issues closed

### Quality
- [1](https://github.com/KrailOrg/krail-service-api/issues/1) Rename ServicesModule ServiceModule
 


## Detail

Simplified the API, and all dependency management removed.  Migrated fully to Kotlin

Also Fix [1](https://github.com/KrailOrg/krail-service-api/issues/1) as there is no ServiceModule any more


---

Dependency management removed, tests disabled pre rewrite


---

Removed dependency management


---
---

# [0.14.1.0](https://github.com/davidsowerby/krail-service-api/tree/0.14.1.0) (2018-04-09)

## Summary

- Getters added for SerializationSupport and Translate to make them accessible to sub-classes


## Issues closed
   None

## Detail

Getters added for SerializationSupport and Translate to make them accessible to sub-classes


---
---

# [0.14.0.0](https://github.com/davidsowerby/krail-service-api/tree/0.14.0.0) (2018-04-03)

## Summary

- SerializationSupport added to test.  Kotlin, Gradle and KayTee updated


## Issues closed
   None

## Detail

SerializationSupport added to test.  Kotlin, Gradle and KayTee updated


---
---

# [0.13.0.0](https://github.com/davidsowerby/krail-service-api/tree/0.13.0.0) (2018-01-10)

## Summary

- Removed dependency on eventbus-mbassador.  Use MessageBus in place of MessageBusProvider


## Issues closed
   None

## Detail

Removed dependency on eventbus-mbassador.  Use MessageBus in place of MessageBusProvider

AbstractService uses MessageBus.subscribe(this) in its constructor, in place of the MBassador specific @Listener, to enable drop in bus implementations.


---
---

# [0.12.0.0](https://github.com/davidsowerby/krail-service-api/tree/0.12.0.0) (2018-01-08)

## Summary

- Using new EventBus wrapper from eventbus-api and eventbus-mbassador


## Issues closed
   None

## Detail

Using new EventBus wrapper from eventbus-api and eventbus-mbassador


---
---

# [0.11.1.0](https://github.com/davidsowerby/krail-service-api/tree/0.11.1.0) (2017-10-18)

## Summary

- Updated dependencies and gradle wrapper


## Issues closed
   None

## Detail

Updated dependencies and gradle wrapper


---
---

# [0.11.0.0.27d7c61](https://github.com/davidsowerby/krail-service-api/tree/0.11.0.0.27d7c61) (2017-08-22)

## Summary

- Updated krail-i18n-api


## Issues closed
   None

## Detail

Updated krail-i18n-api


---
---

# [0.10.0.1.3402dcf](https://github.com/davidsowerby/krail-service-api/tree/0.10.0.1.3402dcf) (2017-08-19)

## Summary

- Enabled changelog generation
- Moved in AbstractServiceModule and supporting classes, this needs to be in the API.  MockService implementations provided in the test package to assist testing
- ServiceEdgeTest added


## Issues closed
   None

## Detail

Enabled changelog generation


---

Moved in AbstractServiceModule and supporting classes, this needs to be in the API.  MockService implementations provided in the test package to assist testing


---

ServiceEdgeTest added


---
---
