The scraping template is in scraping_template.py, you will see a method named og_scrape. This serves as a streamlined template so you do not have to create separate python scripts for every website you scrape (see the **manual-scrapes** folder for two full separate scrapes on two separate sites and compare to using the template that produces the exact same csv file output in **template_scrapes.py**

The method takes in four necessary parameters, and then a **kwargs parameter for as many elements you would like to scrape on a website.

### url (String)
The url parameter is fairly self-explanatory, it is the url of the website you are trying to scrape. **For example, here is a url for CPU processors on Newegg.com: '> https://www.newegg.com/p/pl?N=100007671'**

### file_name (String)
The file name is the name of the csv file you'd like to output, **for example: 'newegg_cpus.csv'**

### container_class (String)
The steps from here on out require a bit more manual labor. Using a modern browser like Google Chrome, we can inspect element on a website. Find the container (usually a div tag) that encompasses all the information from one container/article/product you want to scrape in one "box" and find the name of the class. If no class attribute exists, input None in the method call. **In the example below, the container_class is 'item-container'**.

### container_tag (String)
The container tag will default to 'div' (in most well-functioning websites, the container will likely be a div tag) but you can change the tag as you wish (see the coreyms blog example in template_scrapes.py, where I use an 'article' tag). **In the example above, the container_tag was indeed 'div'**.

### targeting elements with **kwargs (variable_name=String)
For a refresher on Python **kwargs visit this link: https://www.programiz.com/python-programming/args-and-kwargs



Visit template_scrapes.py to view full method calls and more examples of targeted elements on various websites.

**NOTE:** This scraping template does not yet work on sites that implement captchas and IP blocks such as Amazon.com