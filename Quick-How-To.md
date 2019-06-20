The scraping template is in scraping_template.py, you will see a method named og_scrape.

The method takes in four necessary parameters, and then a **kwargs parameter for as many elements you would like to scrape on a website.

### url (String)
The url parameter is fairly self-explanatory, it is the url of the website you are trying to scrape. For example, here is a url for CPU Processors on Newegg.com: 'https://www.newegg.com/p/pl?N=100007671'

### file_name (String)
The file name is the name of the csv file you'd like to output, for example: 'newegg_cpus.csv'

### container_class (String)
The steps from here on out require a bit more manual labor. Using a modern browser like Google Chrome, we can inspect element on a website 

### container_tag (String)


### file_name (String)



**NOTE:** This scraping template does not yet work on sites that implement captchas and IP blocks such as Amazon.com