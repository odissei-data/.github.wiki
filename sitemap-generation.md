Dataverse can generate a sitemap, but it needs to be instructed to do so on a regular basis, so it wil produce the latest status. 

The guide for this functionality is here: https://guides.dataverse.org/en/latest/installation/config.html#creating-a-sitemap. 


For the ODISSEI portal a small shell script was being used to set  a 'cron job' that will iniatiate the sitemap generation every night. 
However, this can also be done 'manually'; all it does is using `crontab` to do a `POST` request on `http://localhost:8080/api/admin/sitemap`.   

The script on the GitHub repo: [install_sitemap_crontab.sh](https://github.com/odissei-data/odissei-dataverse-stack/blob/master/install_sitemap_crontab.sh)


