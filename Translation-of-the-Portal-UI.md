### Available files
A Dutch translation of the Dataverse User Interface has been made especially for the ODISSEI Portal. There are several files within the Dataverse code that contain UI texts and need a accompanying translation file.

* The bundle_en.properties file contains most of the UI texts.
* Each metadata block needs a translation file as well. 
    * Each metadata block should have a properties file. The properties file should be translated.

For ODISSEI the translated  files are stored in this Github Repository: https://github.com/odissei-data/TranslationDataverseUI. 
The translation was also saved in the Language Packs repository for the Global dataverse Community Consortium: https://github.com/GlobalDataverseCommunityConsortium/dataverse-language-packs.

### Current Status (August 2026)
The translation was based on the User Interface of Dataverse version 5.13. For version 6.1, a start has been made to update the translation to this version. As most of the UI is not used by users of the Portal, updating the translation has not been a priority. However, missing translations do create long errors in the logs. For now, the translation has been disabled. 

### Dataverse Guide on adding translations
For more info on how to include translations (+ adding the language switch in the drop down menu in the navbar) take a look at this section of the Guide: https://guides.dataverse.org/en/latest/installation/config.html#internationalization

### Translation Workflow
The translation of the bundle.properties file has been done with the help of Weblate software. A _Weblate_ service for CESSDA members was developed within the SHHOC-EU project. If you upload the file with all English strings, and your file with Dutch strings, it will indicate which string are not yet translated yet. 
Link to Weblate: https://weblate-sshoc.cessda.eu/projects/dataverse-6-1/-/nl/
Weblate can be configured to connect to a Github repository, for automatically updating files. This has never worked well, but you can easily downloaded the file with the translation and store it manually somewhere. To contribute to the translation, you will need a Weblate account and edit permissions for the Weblate project.
For the smaller metadata blocks, it might be easier to create the translation without Weblate. 

#### Custom Metadata blocks translation
If a new custom block is created for the Portal, meaning a new .tsv file is added to https://github.com/odissei-data/Custom-Metadata-Blocks,  an accompanying .properties file should be created in this folder: https://github.com/odissei-data/Custom-Metadata-Blocks/tree/main/ResourcesBundles/en_US. The English version of this file should be stored in the [translation repository](https://github.com/odissei-data/TranslationDataverseUI) with a file name such as 'nameblock_en.properties'. A dutch translation should also be stored in this repo, as 'nameblock_nl.properties. 


