# Oxylabs’ Residential Proxies integration with MechanicalSoup

[![Oxylabs promo code](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/Affiliate-Universal-1090x275.png)](https://oxylabs.io/pages/gitoxy?utm_source=github&utm_medium=referral&utm_content=mechanicalsoup-proxy-integration&utm_campaign=banner&groupid=877)

<a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=mechanicalsoup-proxy-integration&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/🚀_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
<a href="https://developers.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=mechanicalsoup-proxy-integration&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📚_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
<a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=mechanicalsoup-proxy-integration&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📊_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
<a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/💬_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
<a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/▶️_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>

[<img src="https://img.shields.io/static/v1?label=&message=Python&color=brightgreen" />](https://github.com/topics/python) [<img src="https://img.shields.io/static/v1?label=&message=Mechanical%20Soup&color=orange" />](https://github.com/topics/mechanicalsoup) [<img src="https://img.shields.io/static/v1?label=&message=Web-Scraping&color=yellow" />](https://github.com/topics/web-scraping) [<img src="https://img.shields.io/static/v1?label=&message=Rotating%20Proxies&color=blueviolet" />](https://github.com/topics/rotating-proxies)

[Mechanical Soup](https://github.com/MechanicalSoup/MechanicalSoup) is a Python library designed
for automating web interactions such as submitting forms, following links and redirects. Since it
is built on using Python `requests` and `BeautifulSoup` libraries, `MechanicalSoup` 
is often used as a library to perform some web-scraping operations, such as image extraction,
due to the powerful integrated functions that comes in with it. In this tutorial, we're going
to cover how you can integrate [Oxylabs' Residential Proxies](https://oxylabs.io/products/residential-proxy-pool?utm_source=github&utm_medium=referral&utm_content=mechanicalsoup-proxy-integration&groupid=877) with 
MechanicalSoup and share a code sample for submitting an HTML form while using proxies.

- [What is MechanicalSoup?](#what-is-mechanicalsoup)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Contacts](#contacts)

## What is MechanicalSoup?

MechanicalSoup is a small Python library for interacting with websites the way a person would:
open a page, find a form, fill it in, submit it, follow the redirect. It is built on `requests` and
Beautiful Soup, so the request handling and the HTML parsing are both already familiar.

What it is not is a browser — there is no JavaScript engine. That makes it fast and light for the
large number of sites that still work with ordinary form posts, and it is why a proxy integration
is so simple here: the browser object exposes the same `session` that `requests` uses, so setting
proxies on it routes everything MechanicalSoup does through
[Oxylabs Residential Proxies](https://oxylabs.io/products/residential-proxy-pool?utm_source=github&utm_medium=referral&utm_content=mechanicalsoup-proxy-integration&groupid=877).

## Requirements

For the integration to work, you'll need to install it on your system. 
You can do it using `pip` command:
```bash
pip install mechanicalsoup
```

`Python 3` or higher

Residential Proxies: [oxylabs.io](https://oxylabs.io/products/residential-proxy-pool?utm_source=github&utm_medium=referral&utm_content=mechanicalsoup-proxy-integration&groupid=877)

## Proxy Authentication

For proxies to work, you'll need to specify your Oxylabs Residential Proxy access credentials inside the 
[main.py](https://github.com/oxylabs/mechanicalsoup-proxy-integration/blob/main/main.py) file.

```python
USERNAME = "your_username"
PASSWORD = "your_password"
ENDPOINT = "pr.oxylabs.io:7777"
```
Adjust the `your_username` and `your_password` values with the username and password 
of your Oxylabs Residential Proxy access credentials.

## Testing Proxy Connection

To see if the proxy is working, try visiting [ip.oxylabs.io/location](https://ip.oxylabs.io/location). <br>If everything is working correctly, 
it will return an IP address of a proxy that you're using.

## Locating an HTML Form

Locating an HTML form in MechanicalSoup is relatively easy - all you have to do is to select it
via CSS selector using a `select_form` method. It returns a `soup` object that can be later 
retrieved using `form` attribute. Here's an example of locating a form and printing its values in
the input fields.

```python
import mechanicalsoup

# Credentials of Oxylabs' Residential Proxy access.
USER = "your_username"
PASSWORD = "your_password"
ENDPOINT = "pr.oxylabs.io:7777"

proxies = {
    "http": f"http://{USER}:{PASSWORD}@{ENDPOINT}",
    "https": f"http://{USER}:{PASSWORD}@{ENDPOINT}",
}

def get_html_form(proxies):
    # Initiate a MechanicalSoup object.
    browser = mechanicalsoup.StatefulBrowser()
    browser.session.proxies = proxies 
    browser.open("https://httpbin.org/forms/post") 
    
    # Select a form in HTML using a CSS Selector.
    form = browser.select_form('form[action="/post"]')
    # Print the form field data.
    return form.print_summary()


if __name__ == "__main__":
    print(get_html_form(proxies))
```

## Full Code: Submitting an HTML Form with Proxies

```python
import mechanicalsoup

# Credentials for Oxylabs' Residential Proxy access.
USER = "your_username"
PASSWORD = "your_password"
ENDPOINT = "pr.oxylabs.io:7777"

proxies = {
    "http": f"http://{USER}:{PASSWORD}@{ENDPOINT}",
    "https": f"http://{USER}:{PASSWORD}@{ENDPOINT}",
}

def get_html_form(proxies):
    # Initiate a MechanicalSoup object.
    browser = mechanicalsoup.StatefulBrowser()
    browser.session.proxies = proxies 
    browser.open("https://httpbin.org/forms/post") 

    # Select a form in HTML using a CSS Selector.
    form = browser.select_form('form[action="/post"]')

    form_info = {
        "custname": "John",
        "custtel": "123",
        "custemail": "info@example.com",
        "size": "small",
        "topping": ("bacon", "cheese", "onion"),
        "delivery": "18:30",
        "comments": "I like pizza",
    }

    # Populate the form with values from the `form_info` dict.
    for key, value in form_info.items():
        form.set(key, value)

    # Launch a Browser.
    browser.launch_browser()
    response = browser.submit_selected()
    return response.text


if __name__ == "__main__":
    print(get_html_form(proxies))
```
If you're having any trouble integrating proxies with MechanicalSoup, the contact details at the
end of this page will reach the Oxylabs support team.

## Practical use cases

| Use case | What it covers |
| --- | --- |
| Proxy authentication | Username, password and endpoint set on a MechanicalSoup browser object |
| Connection testing | A request that prints the exit IP before any real work starts |
| Locating a form | The target form found in the page and its fields identified |
| Submitting a form | Values filled in and posted through the proxy, session preserved |
| Session handling | Cookies and redirects carried across requests by the underlying session |
| Full example | A complete runnable script combining all of the above |

## Why choose Oxylabs?

- **One of the largest proxy pools on the market:** 175M+ residential IPs across 195 countries, with country, city, state, ZIP, ASN and coordinate-level targeting.
- **Protocols you already use:** HTTP, HTTPS and SOCKS5, authenticated with a username and password or by whitelisting your IP.
- **Stability you can plan around:** an average 99.9% uptime, with 24/7 system maintenance by in-house engineers.
- **Ethically sourced:** the residential pool is built from informed, consenting participants, and Oxylabs is a founding member of the Ethical Web Data Collection Initiative.
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## FAQ

### Where do I put my proxy credentials?

In the `main.py` file shown below — `USERNAME`, `PASSWORD` and `ENDPOINT`. They are the credentials of a proxy user created in the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=mechanicalsoup-proxy-integration&groupid=877), not your account login.

### How do I check the proxy is working?

Request `https://ip.oxylabs.io/location` through the browser object. It returns the IP the request arrived from, which should be the proxy's rather than your own.

### Does MechanicalSoup run JavaScript?

No. It parses the HTML the server returns, so a form built by JavaScript after page load will not be there to find. For those pages use a browser automation tool, or have [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=mechanicalsoup-proxy-integration&groupid=877) render the page and return the finished HTML.

### Can I keep the same IP across a multi-step form?

Yes, and you usually should — a login followed by a form post on a different exit IP is often rejected. Use a sticky session through the proxy username so the whole sequence leaves from one address.

### Which proxy type suits form submission?

Residential proxies, in most cases: forms tend to sit behind logins and consumer-facing pages. [Datacenter Proxies](https://oxylabs.io/products/datacenter-proxies?utm_source=github&utm_medium=referral&utm_content=mechanicalsoup-proxy-integration&groupid=877) are cheaper and faster where the target does not scrutinise the address.

## Learn more

- [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=mechanicalsoup-proxy-integration&groupid=877) — managed fetching, rendering and parsing, and its [documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=mechanicalsoup-proxy-integration&groupid=877)
- [Residential Proxies](https://oxylabs.io/products/residential-proxy-pool?utm_source=github&utm_medium=referral&utm_content=mechanicalsoup-proxy-integration&groupid=877) and the [proxies documentation](https://developers.oxylabs.io/products/proxies?utm_source=github&utm_medium=referral&utm_content=mechanicalsoup-proxy-integration&groupid=877)
- [Proxy integration guides](https://github.com/oxylabs/proxy-integrations) — the same setup for Requests, Scrapy, Selenium and more
- [Pricing](https://oxylabs.io/pricing/residential-proxy-pool?utm_source=github&utm_medium=referral&utm_content=mechanicalsoup-proxy-integration&groupid=877)
- [Web scraping tutorials](https://github.com/oxylabs/web-scraping-tutorials) — the full index of Oxylabs tutorial repositories

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=mechanicalsoup-proxy-integration&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.
