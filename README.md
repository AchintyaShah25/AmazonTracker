# AmazonTracker

## TL;DR
A small script that scrapes the current price of one Amazon.in product and tells you whether it has dropped to your target price.

## What
`main.py` fetches a hard-coded Amazon.in product page, reads the whole-rupee price and asks you for a target price. If the current price is at or below that target, it prints `Cop ASAP!!!!!`.

## Why
A learning project built while following Angela Yu's *100 Days of Code: The Complete Python Pro Bootcamp*, to practise web scraping with requests and BeautifulSoup.

## How

### Data
- A live product page (the `URL` variable in `main.py`). No stored data.

### Approach
1. Send a `GET` request to the product URL with a browser-like `User-Agent` and an Accept-Language header.
2. Parse the page with BeautifulSoup and read the first `span.a-price-whole`.
3. Strip `,` and `.` from the price, convert it to `int`, and compare it with the target you typed in.

### Tech stack
Python 3.11 (from the PyCharm project config), requests, BeautifulSoup4.

## Results
No saved output. The script prints a message only when the price is at or below your target, and prints nothing otherwise.

## How to run
There is no requirements file in the repo. These dependencies come from the imports:

```bash
pip install requests beautifulsoup4
python main.py
# Enter Your Set Price:  <type a number in INR>
```

To track a different product, edit `URL` in `main.py`. The script depends on Amazon's page markup (`a-price-whole`). If Amazon blocks the request or changes the markup, `soup.find(...)` returns `None` and the script crashes.

## Links
- Repo: https://github.com/AchintyaShah25/AmazonTracker
