# Quick How-To

The scraping template is in scraping_template.py, you will see a method named og_scrape. This serves as a streamlined template so you do not have to create separate python scripts for every website you scrape (see the **manual-scrapes** folder for two full separate scrapes on two separate sites and compare to using the template that produces the exact same csv file output in **template_scrapes.py**

![](https://user-images.githubusercontent.com/16705258/59819774-302a8a00-92de-11e9-98a9-1ee06a2e4aac.png)

The method takes in four necessary parameters, and then a **kwargs parameter for as many elements you would like to scrape on a website.

### url (String)
The url parameter is fairly self-explanatory, it is the url of the website you are trying to scrape. **For example, here is a url for CPU processors on Newegg.com:** `'https://www.newegg.com/p/pl?N=100007671'`

### file_name (String)
The file name is the name of the csv file you'd like to output, **for example:** `'newegg_cpus.csv'`

### container_class (String)
The steps from here on out require a bit more manual labor. Using a modern browser like Google Chrome, we can inspect element on a website. Find the container (usually a div tag) that encompasses all the information from one container/article/product you want to scrape in one "box" and find the name of the class. If no class attribute exists, input None in the method call. **In the example below, the container_class is** `'item-container'`.

![](https://user-images.githubusercontent.com/16705258/59819861-83044180-92de-11e9-9ea4-00a453e068de.png)

### container_tag (String)
The container tag will default to 'div' (in most well-functioning websites, the container will likely be a div tag) but you can change the tag as you wish (see the coreyms blog example in template_scrapes.py, where I use an `'article'` tag). **In the example above, the container_tag was indeed** `'div'`.

### targeting elements with **kwargs (variable_name=String)
For a refresher on Python **kwargs visit this link: https://www.programiz.com/python-programming/args-and-kwargs

The rest of the arguments are a bit difficult to understand, but for each element you want to scrape, you must provide instructions for the scraper to know which HTML tag to get the value from. BeautifulSoup has a method named "find" that allows you to easily target the element you want from inside of your container. 

![](https://user-images.githubusercontent.com/16705258/59819883-99aa9880-92de-11e9-9b8f-ddc12ea9934a.png)

It is important that we generate a String, or else the csv file will not render. To get the String (in the example above, we want to get the brand name of the CPU - 'Intel'), use the method `c.find([tag_name], class_=[class_name])` to target any tag within the container. To step into a child of a tag, use dot notation such as `.img`. Finally, because the title tag in the example above is not a child of the image tag but rather "inside" of it, it is treated like an element of a python dictionary and its value can be evoked as such `img['title']`. The code to target this entire sequence is `"c.find('div', class_='item-branding').a.img['title']"`, of course, wrapping the entire sequence as a String. Because a good website has consistency in each of its containers, we can assume we can target the rest of the containers/articles/products on a site with the same code. 

We can add as many targeted elements as we want, in the form **variable_name=String**, for example: `brand="c.find('div', class_='item-branding').a.img['title']"`. variable_name should be the names of the columns of your csv. Below are more examples of how I targeted String values, some of which include String concatenation and splicing.

![](https://user-images.githubusercontent.com/16705258/59819907-b050ef80-92de-11e9-8894-82cac9294fd2.png)

After you set up all the elements you want to target, call the method as shown above (I wanted to keep track of 6 values for CPU processors.) - `og_scrape(url, csv_name, 'item-container', brand=brand_value, product=product_value, price=price_value, rating=rating_value, num_ratings=num_ratings_value, shipping=shipping_value)`

![](https://user-images.githubusercontent.com/16705258/59887750-708b1600-9379-11e9-90c8-43c56e756146.png)

Your csv file will be output in the same directory you called the method in. It can be opened by any program that is made for tabular data, such as Excel, Numbers, etc. (The above picture shows the file opened in Apple Numbers)

Visit template_scrapes.py to view full method calls and more examples of targeted elements on various websites. I will look further into how to make the template easier to use.

**NOTE:** This scraping template does not yet work on sites that implement captchas and IP blocks such as Amazon.com