## January 13th 2021

### Docker Setup 
* Downloaded docker from the BCB420 link 
* Open Terminal on local machine 
* ran the following command 

> `docker run -e PASSWORD=changeit --rm -v${PWD}:/home/rstudio/projects -p 8787:8787 risserlin/bcb420-base-image:winter2021`

* navigated to `localhost:8787`
* observed RStudio and the process of making notebooks 