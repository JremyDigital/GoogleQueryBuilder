This program allows you to use google's advanced query search without having to memorize the operators, you basically fill in a form and submit and get a link to view the google search.

Here are some of the rules google uses: 

# **Google Search Operators Cheat Sheet**

This is a practical cheat sheet for using Google's advanced search commands to find very specific information. These are called **Google Search Operators**.

Since you're learning JavaScript web scraping and eventually want to find product information, wholesale suppliers, websites, and specific page structures, I've included examples that will be useful for those projects.

## **1. Essential Google search commands**

| Command | What it does                           | Example                               |
| ------- | -------------------------------------- | ------------------------------------- |
| `" "`   | Exact phrase                           | `"wireless earbuds"`                  |
| `-`     | Exclude a word                         | `laptop -gaming`                      |
| `OR`    | Search for either term                 | `wholesale OR supplier`               |
| `AND`   | Require both terms (often implicit)    | `wholesale AND electronics`           |
| `*`     | Wildcard for unknown words in a phrase | `"best * for beginners"`              |
| `()`    | Group search terms                     | `(wholesale OR supplier) electronics` |
| `..`    | Search within a number range           | `laptop $200..$500`                   |

**Example:**

```
"wireless earbuds" -apple -samsung
```

Finds pages containing the exact phrase while excluding results about Apple and Samsung.

## **2. Search specific websites**

These are particularly useful when researching suppliers or scraping websites.

| Command           | What it does                | Example                           |
| ----------------- | --------------------------- | --------------------------------- |
| `site:`           | Search one website          | `site:aliexpress.com headphones`  |
| `site:.com`       | Search .com websites        | `site:.com wholesale electronics` |
| `site:.edu`       | Search educational websites | `site:.edu javascript scraping`   |
| `site:.gov`       | Search government websites  | `site:.gov business grants`       |
| `site:domain.com` | Search a specific domain    | `site:reddit.com web scraping`    |

Examples:

```
site:aliexpress.com "wireless headphones"
```

```
site:reddit.com "best wholesale websites"
```

```
site:github.com "cheerio" "web scraping"
```

```
site:amazon.com "product name"
```

## **3. Find specific file types**

Use `filetype:` when looking for downloadable documents, spreadsheets, and technical resources.

| Command         | What it does       |
| --------------- | ------------------ |
| `filetype:pdf`  | PDF documents      |
| `filetype:csv`  | CSV files          |
| `filetype:xlsx` | Excel spreadsheets |
| `filetype:docx` | Word documents     |
| `filetype:pptx` | PowerPoint files   |
| `filetype:txt`  | Text files         |
| `filetype:json` | JSON files         |

Examples:

```
wholesale supplier directory filetype:pdf
```

```
product catalog filetype:xlsx
```

```
javascript web scraping tutorial filetype:pdf
```

## **4. Find words in specific parts of a webpage**

| Command       | What it searches                  |
| ------------- | --------------------------------- |
| `intitle:`    | Page title                        |
| `allintitle:` | All specified words in page title |
| `inurl:`      | URL                               |
| `allinurl:`   | All specified words in URL        |
| `intext:`     | Page text                         |
| `allintext:`  | All specified words in page text  |

Examples:

**Find pages with a keyword in the title:**

```
intitle:"wholesale electronics"
```

**Find URLs containing a specific word:**

```
inurl:products wholesale
```

**Find pages mentioning a specific phrase:**

```
intext:"minimum order quantity"
```

**Find product catalog pages:**

```
intitle:catalog inurl:products
```

## **5. Find wholesale suppliers and products**

These are combinations of operators and search terms, rather than special Google commands.

| What you're looking for   | Google query                                |
| ------------------------- | ------------------------------------------- |
| Wholesale suppliers       | `"wholesale supplier" electronics`          |
| Low MOQ suppliers         | `"low MOQ" electronics`                     |
| No minimum order          | `"no minimum order" wholesale`              |
| Individual item wholesale | `"wholesale price" "single piece"`          |
| Product distributors      | `"authorized distributor" electronics`      |
| Supplier catalogs         | `electronics supplier catalog filetype:pdf` |
| Dropshipping suppliers    | `"dropshipping supplier" electronics`       |
| Factory direct products   | `"factory direct" electronics supplier`     |

Try combining them:

```
("wholesale" OR "distributor" OR "supplier") "no minimum order"
```

```
site:aliexpress.com "wireless earbuds" "$5"
```

## **6. Find JavaScript code and scraping examples**

This section is especially useful for your current project.

| What you're looking for | Query                                    |
| ----------------------- | ---------------------------------------- |
| Cheerio examples        | `site:github.com cheerio web scraping`   |
| Fetch examples          | `"fetch()" "cheerio.load()"`             |
| Scraping product prices | `"product price" "cheerio" javascript`   |
| Scraping product titles | `"product title" cheerio scraper`        |
| Puppeteer examples      | `site:github.com puppeteer scraper`      |
| Playwright examples     | `site:github.com playwright web scraper` |
| API endpoints           | `"api" "products" "application/json"`    |
| JSON product data       | `"productTitle" "productPrice" JSON`     |

## **7. Find pages with particular HTML elements**

You can search for HTML attributes, class names, and metadata that appear in indexed pages.

```
"product-container" "product-price"
```

```
"data-product-id"
```

```
"itemprop=\"price\""
```

```
"application/ld+json" "price"
```

```
"og:title" "og:price:amount"
```

These searches can help you discover common webpage structures, but Google doesn't index every HTML element. It is not a substitute for inspecting the actual page source.

## **8. Combine multiple commands**

This is where Google search operators become powerful.

**Example 1 — Find wholesale electronics suppliers without bulk requirements**

```
("wholesale" OR "supplier") electronics
"no minimum order" -amazon
```

**Example 2 — Find product pages on AliExpress**

```
site:aliexpress.com/item/ "wireless earbuds"
```

**Example 3 — Find JavaScript scraping projects**

```
site:github.com ("cheerio" OR "puppeteer")
"web scraper" language:JavaScript
```

**Example 4 — Find product data in structured formats**

```
"application/ld+json" "offers" "price"
```

**Example 5 — Find supplier catalogs**

```
("product catalog" OR "price list")
electronics filetype:pdf
```

## **9. Copy-and-use Google query builder**

Here is a small interactive builder. Choose a website, enter your keywords, and generate a search query.

## **Google query builder**

Website/domain

Search keywords

Search as an exact phrase

Exclude a word (optional)

Where should Google look?

Anywhere on the page

Page title

URL

File typeAny file type

**Your Google query**

site:aliexpress.com "wireless earbuds" -amazon

&#x20;Copy query Search Google

## **10. Important limitations**

A few things to remember:

- Google does not support every operator consistently.
- `site:` results are not a complete inventory of a website.
- Search results may be outdated.
- Google cannot reliably search through every website's hidden JavaScript data.
- Search operators help you discover pages; they don't automatically scrape them.

**One important distinction for your JavaScript project:** Google search operators help you find the right pages. Your JavaScript scraper then visits those pages and extracts the information.

I'd recommend eventually building a program that accepts a Google query, retrieves search results through an authorized search API, and sends the result URLs to your Cheerio scraper. That would combine what you're learning into one useful project.