# Usage

## Running the Shiny interactive web application

The following command will start the rascal Shiny app within a web browser.

```
Rscript -e "rascal::start_shiny_app()"
```

Click on the Help page in the application, which can be found under the 'More' tab, for a guide on how to use the application. This also provides details of formats supported for copy number data that can be uploaded.

Note that some sample copy number data for a couple of high grade serous ovarian cancer samples are loaded by default. The `load_sample_data` argument can be used to prevent this.

```
Rscript -e "rascal::start_shiny_app(load_sample_data = FALSE)"
```

The Shiny app will only be available on the local host, e.g. desktop or laptop computer, that it is started on using the `start_shiny_app` function as given above. Setting the `host` argument to "0.0.0.0" will allow access to other clients, as shown in the following command that also specifies the port number and does not launch a web browser.

```
Rscript -e "rascal::start_shiny_app(launch_browser = FALSE, host = '0.0.0.0', port = 8080)"
```

## Running the batch fitting script

