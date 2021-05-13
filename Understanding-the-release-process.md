### [SDK repo](https://github.com/Esri/arcgis-experience-builder-sdk-resources/)

* Create a branch off master for the targeted release. For instance, 1.5.
* Update all the samples with the targeted version in the `manifest.json`. If there are any breaking changes the samples will need to be refactored.
* Once the release has deployed in production, [create a new release](https://github.com/Esri/arcgis-experience-builder-sdk-resources/releases) for the latest version. 
  * Delete the previous branch from the repo. For example, if the release is targeting 1.5, delete the 1.4.  
  * Create a new branch for the next release. 

### [Config.yml](https://github.com/ArcGIS/afd-experience-builder-doc/blob/master/config/config.yml)

* Update the version in the search to the targeted release.
* Increment the number `en=5` in the `cmsGuideContentFolder` by 1. For example, `exb_dev_guide=en=5=GUID-B8667F66-E9C4-4C3A-873F-182915F78B2E`  will now become `exb_dev_guide=en=6=GUID-B8667F66-E9C4-4C3A-873F-182915F78B2E'. This number can be verified with Brandy Perkins or the current docs lead for the CMS for Experience Builder. 
* Under samples, change the branch to the targeted release. This branch will come from the [SDK repo](https://github.com/Esri/arcgis-experience-builder-sdk-resources/).

### [Index.tsx](https://github.com/ArcGIS/afd-experience-builder-doc/blob/master/src/pages/index.tsx)
* Update the version number of the month of the release in the `<section className="sdk-quick-links">`.
* 