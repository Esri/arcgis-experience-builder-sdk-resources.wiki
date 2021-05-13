## [SDK repo](https://github.com/Esri/arcgis-experience-builder-sdk-resources/)

* Create a branch off master for the targeted release. For instance, 1.5.
* Update all the samples with the targeted version in the `manifest.json`. If there are any breaking changes, the samples will need to be refactored.
* Once the release has deployed in production, [create a new release](https://github.com/Esri/arcgis-experience-builder-sdk-resources/releases) for the latest version. 
  * Delete the previous branch from the repo. For example, if the release is targeting 1.5, delete the 1.4 branch.  
  * Create a new branch for the next release. 

## Experience Builder doc repo
* Create a new branch off master and call it exbv1.x-preview. This will allow you to view your changes every time a commit is made. This build process happens automatically unless there is an error. Generally, it takes between 10-15 minutes to build. Here is an example of the URL format https://exb1-5-preview.sites.afd.arcgis.com/experience-builder. Below are the most common updates in the doc for each release. However,  if there are any breaking changes for a release, the code snippets throughout the doc should also be checked or updated for consistency. 

### [Config.yml](https://github.com/ArcGIS/afd-experience-builder-doc/tree/master/config)

* Update the version in the search to the targeted release.
* Increment the number `en=5` in the `cmsGuideContentFolder` by 1. For example, `exb_dev_guide=en=5=GUID-B8667F66-E9C4-4C3A-873F-182915F78B2E`  will now become `exb_dev_guide=en=6=GUID-B8667F66-E9C4-4C3A-873F-182915F78B2E'. This number can be verified with Brandy Perkins or the current docs lead for the CMS for Experience Builder. 
* Under samples, change the branch to the targeted release. This branch will come from the [SDK repo](https://github.com/Esri/arcgis-experience-builder-sdk-resources/).

### [Index.tsx](https://github.com/ArcGIS/afd-experience-builder-doc/blob/master/src/pages/index.tsx)
* Update the `version number` and the `month` of the release in the `<section className="sdk-quick-links">`.

### [What's new](https://github.com/ArcGIS/afd-experience-builder-doc/blob/master/content/guide/whats-new.mdx)
* We have versioning implemented to track the what's new documents for every release. Under `content/guide` create a new folder for the previous version. For example, if the release is targeting 1.5 create a folder with the name 1.4. Copy the what's new file into this folder and follow this [format](https://github.com/ArcGIS/afd-experience-builder-doc/blob/master/content/guide/1.3/whats-new.mdx).

### [Instal guide](https://github.com/ArcGIS/afd-experience-builder-doc/blob/master/content/guide/install-guide.mdx)
* Update the offline install doc with the latest js API version. 

### [Widget manifest](https://github.com/ArcGIS/afd-experience-builder-doc/blob/master/content/guide/widget-manifest.mdx)
* Update the version #.

### [Upgrade](https://github.com/ArcGIS/afd-experience-builder-doc/blob/master/content/guide/upgrade.mdx)
* For each release make sure the upgrade document reflects any helpful information to help users migrate to the latest version. 

### API ref
* Junshan Liu provides the updated build for the developer doc. Make sure this is updated with the targeted release.  

### Local doc file
* Once all changes have been finalized and the samples are complete. The next step is to build the local doc of the developer site and deliver it to the release team. These instructions can be found here https://github.com/ArcGIS/afd-experience-builder-doc#starting-the-site-locally. The command to build the site locally is `npm run build:standalone`. This will produce a zip file of the developer doc in your local repo. **This process should be complete no later than Monday the week of the release.**

### Merge branch to master
* The last step is to merge the preview branch with master. **This process should be complete no later than Tuesday the week of the release.** Once this is merged and the daily build has run, you can find the build here https://master.sites.afd.arcgis.com/experience-builder. Confirm the build with the developer website team.  

