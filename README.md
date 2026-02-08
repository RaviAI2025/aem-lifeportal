# AEM Lifeportal

Adobe Experience Manager project for Lifeportal site.

## Modules

- **core**: Java/OSGi bundle with Sling Models, Servlets, and Filters
- **ui.apps**: AEM components, templates, and clientlibs under `/apps/lifeportal`
- **ui.content**: Content pages under `/content/lifeportal`
- **ui.config**: OSGi configurations

## Build

```bash
mvn clean install
```

## Deploy to AEM

```bash
mvn clean install -PautoInstallSinglePackage
```
