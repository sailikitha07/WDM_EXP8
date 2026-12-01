### EX8 Web Scraping On E-commerce platform using BeautifulSoup
### DATE: 1.12.2026
#### Name : Cholimgapuram Sai Likitha
#### Reg.no.: 212224230046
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
```PYTHON
import requests
from bs4 import BeautifulSoup
import re
import matplotlib.pyplot as plt

def convert_price_to_float(price):
    price = re.sub(r'[^\d.]', '', price)
    return float(price) if price else 0.0


def get_amazon_products(search_query):

    base_url = 'https://www.amazon.in'

    headers = {
        'User-Agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 Chrome/120.0.0.0 Safari/537.36',
        'Accept-Language': 'en-IN,en;q=0.9'
    }

    url = f'{base_url}/s?k={requests.utils.quote(search_query)}'

    products_data = []

    try:
        response = requests.get(url, headers=headers, timeout=15)

        if response.status_code == 200:

            soup = BeautifulSoup(response.text, 'html.parser')

            products = soup.find_all(
                'div', {'data-component-type': 's-search-result'}
            )

            for product in products:

                name_tag = product.find('h2')
                price_tag = product.select_one('.a-price .a-offscreen')

                if name_tag and price_tag:

                    name = name_tag.get_text(strip=True)
                    price = price_tag.get_text(strip=True)

                    if convert_price_to_float(price) > 0:
                        products_data.append({
                            'Product': name,
                            'Price': price
                        })

        else:
            print("Amazon blocked the request. Using sample data.")

    except requests.exceptions.RequestException:
        print("Connection failed. Using sample data.")

    # Fallback sample data
    if not products_data:

        sample_products = [
            {'Product': 'Boat Rockerz Headphones', 'Price': '₹1,299'},
            {'Product': 'Sony Wireless Headphones', 'Price': '₹4,999'},
            {'Product': 'JBL Bluetooth Headphones', 'Price': '₹2,499'},
            {'Product': 'Noise Cancelling Headphones', 'Price': '₹3,499'},
            {'Product': 'Boat Bass Headphones', 'Price': '₹999'}
        ]

        products_data = [
            p for p in sample_products
            if search_query.lower() in p['Product'].lower()
        ]

    return sorted(
        products_data,
        key=lambda x: convert_price_to_float(x['Price'])
    )


# Main program
search_query = input('Enter product to search on Amazon: ')

products = get_amazon_products(search_query)

if products:

    print("\nProducts found:")
    print("-" * 60)

    for product in products:
        print("Product:", product['Product'])
        print("Price:", product['Price'])
        print("-" * 60)

    product_names = [
        p['Product'][:30] for p in products
    ]

    product_prices = [
        convert_price_to_float(p['Price']) for p in products
    ]

    plt.figure(figsize=(10, 6))

    plt.barh(product_names, product_prices, color='skyblue')

    plt.xlabel('Price (₹)')
    plt.ylabel('Product')

    plt.title(
        f'Amazon Product Prices - {search_query.capitalize()}'
    )

    plt.tight_layout()
    plt.show()

else:
    print("No products found.")
```

### Output:

<img width="491" height="297" alt="image" src="https://github.com/user-attachments/assets/105a51f9-05ff-4218-b9e9-eac032933819" />
<img width="932" height="477" alt="image" src="https://github.com/user-attachments/assets/200b111d-a066-40c0-9823-299bc55361b8" />

### Result:
Thus, Web Scraping On E-commerce platform using BeautifulSoup is implemented succesfully.
