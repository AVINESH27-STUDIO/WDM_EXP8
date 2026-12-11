### EX8 Web Scraping On E-commerce platform using BeautifulSoup
### AIM: To perform Web Scraping on Amazon using (beautifulsoup) Python.
### Description: 
<div align = "justify">
Web scraping is the process of extracting data from various websites and parsing it. In other words, it’s a technique 
to extract unstructured data and store that data either in a local file or in a database. 
There are many ways to collect data that involve a huge amount of hard work and consume a lot of time. Web scraping can save programmers many hours. Beautiful Soup is a Python web scraping library that allows us to parse and scrape HTML and XML pages. 
One can search, navigate, and modify data using a parser. It’s versatile and saves a lot of time.
<p>The basic steps involved in web scraping are:
<p>1) Loading the document (HTML content)
<p>2) Parsing the document
<p>3) Extraction
<p>4) Transformation

### Procedure:

1) Import necessary libraries (requests, BeautifulSoup, re, matplotlib.pyplot).
2) Define convert_price_to_float(price) Function: to Remove non-numeric characters from a price string and convert it to a float.
3) Define get_amazon_products(search_query) Function: to Scrape Amazon for product information based on the search query.
4) Fetch and parse the HTML content then Extract product names and prices from the search results and Sort product information based on converted prices in ascending order.
5) Return sorted product data as a list of dictionaries.
6) Call get_amazon_products(search_query) to get product data based on the user's search query.
7) Check if products are found; if not, display "No products found."
8) Visualize Product Data using a Bar Chart

### Program:
### Program:
# Display product data
if products:
    print("\nProducts found:")
    print("-" * 70)

    for product in products:
        print(f"Product: {product['Product']}")
        print(f"Price: ₹{product['Price']}")
        print("-" * 70)

    # Displaying product data using a bar chart
    product_names = [
        product['Product'][:30] if len(product['Product']) > 30
        else product['Product']
        for product in products
    ]

    product_prices = [
        convert_price_to_float(product['Price'])
        for product in products
    ]

    plt.figure(figsize=(10, 6))
    plt.barh(
        range(len(product_prices)),
        product_prices,
        color='blue'
    )

    plt.xlabel('Price')
    plt.ylabel('Product')
    plt.title(
        f'Products and their Prices on Amazon for '
        f'{search_query.capitalize()} (Ascending Order)'
    )

    plt.yticks(
        range(len(product_prices)),
        product_names
    )

    plt.tight_layout()
    plt.show()

else:
    print('No products found.')


```

### Output:
<img width="951" height="680" alt="image" src="https://github.com/user-attachments/assets/ab613b84-dd4e-4ca0-b5cf-8656b8763e48" />

<img width="938" height="625" alt="image" src="https://github.com/user-attachments/assets/d31eccfd-72cd-4d29-a5d8-3c43829a80a9" />

<img width="817" height="432" alt="image" src="https://github.com/user-attachments/assets/bc1b2fbb-7745-4dc5-94b8-c197cbee9e21" />

### Result:
Thus Web Scraping on Amazon using (beautifulsoup) Python is implemented.

