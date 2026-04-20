# Awesome Browser Automation [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of awesome browser automation tools, frameworks, libraries, and resources

Browser automation enables programmatic control of web browsers for testing, scraping, monitoring, and workflow automation. This list covers everything from modern frameworks to AI-powered tools.

## Contents

- [Frameworks](#frameworks)
- [AI-Powered Automation](#ai-powered-automation)
- [Testing Tools](#testing-tools)
- [Web Scraping](#web-scraping)
- [Cloud Services](#cloud-services)
- [Languages & Libraries](#languages--libraries)
- [Browser Extensions](#browser-extensions)
- [Recording & Codegen](#recording--codegen)
- [Monitoring & Analytics](#monitoring--analytics)
- [Utilities](#utilities)
- [Learning Resources](#learning-resources)
- [Use Cases](#use-cases)
- [Commercial Tools](#commercial-tools)

---

## Frameworks

### Modern Frameworks (Recommended)

- **[Playwright](https://playwright.dev/)** ⭐ 65k+ - Microsoft's modern automation framework
  - Multi-browser (Chrome, Firefox, Safari)
  - Auto-wait, powerful selectors, network interception
  - Excellent documentation and TypeScript support
  - **Best for:** E2E testing, modern web apps

- **[Puppeteer](https://pptr.dev/)** ⭐ 88k+ - Google's headless Chrome automation
  - Chrome DevTools Protocol
  - Fast, reliable, battle-tested
  - Great for PDF generation and screenshots
  - **Best for:** Chrome-specific automation, scraping

- **[Selenium](https://www.selenium.dev/)** ⭐ 30k+ - Industry standard since 2004
  - Most mature, widest language support
  - Huge community and ecosystem
  - WebDriver protocol
  - **Best for:** Cross-browser testing, legacy support

### Emerging Frameworks

- **[Cypress](https://www.cypress.io/)** ⭐ 46k+ - JavaScript E2E testing framework
  - Time-travel debugging
  - Real-time reloads
  - Automatic waiting
  - **Best for:** Frontend testing, developer experience

- **[TestCafe](https://testcafe.io/)** ⭐ 9.8k+ - No-WebDriver testing
  - Works on any browser
  - Easy setup, no dependencies
  - Parallel testing
  - **Best for:** Quick setup, cross-browser tests

---

## AI-Powered Automation

### Intelligent Automation

- **[Stagehand MCP](https://github.com/browserbase/stagehand)** ⭐ 2k+ - AI-powered browser automation
  - Natural language commands
  - Self-healing selectors
  - Claude Code integration via MCP
  - **Best for:** Complex workflows, AI-driven testing

- **[OpenMagic](https://github.com/Kalmuraee/OpenMagic)** - AI-powered coding toolbar for any web app. Captures element context, previews diffs, and applies approved changes through a reverse proxy.

- **[Autogen Browser](https://github.com/microsoft/autogen)** - Multi-agent browser automation
  - AI agent coordination
  - Complex task decomposition
  - Microsoft Research project
  - **Best for:** Research, multi-step automation

- **[BrowserGym](https://github.com/ServiceNow/BrowserGym)** - Browser environment for AI agents
  - Reinforcement learning
  - Benchmarking automation agents
  - Research-focused
  - **Best for:** AI training, benchmarking

### Computer Use / Vision

- **[Gemini 2.5 Computer Use](https://deepmind.google/technologies/gemini/)** - Google's browser control AI
  - Visual understanding
  - Natural language to actions
  - Multi-modal reasoning
  - **Best for:** Vision-based automation

- **[Claude Computer Use](https://www.anthropic.com/news/claude-computer-use)** - Anthropic's computer control
  - Screenshot-based automation
  - Natural language interface
  - Tool use capabilities
  - **Best for:** Complex automation tasks

---

## Testing Tools

### End-to-End Testing

- **[Playwright Test](https://playwright.dev/docs/test-intro)** - Built-in test runner for Playwright
- **[Selenium Grid](https://www.selenium.dev/documentation/grid/)** - Distributed testing
- **[WebDriverIO](https://webdriver.io/)** ⭐ 9k+ - Next-gen WebDriver framework
- **[Nightwatch.js](https://nightwatchjs.org/)** ⭐ 11.8k+ - E2E testing solution
- **[Protractor](https://www.protractortest.org/)** - Angular E2E framework (deprecated, use Playwright)

### Visual Testing

- **[Percy](https://percy.io/)** - Visual regression testing
- **[Applitools](https://applitools.com/)** - AI-powered visual testing
- **[Chromatic](https://www.chromatic.com/)** - Storybook visual testing
- **[BackstopJS](https://github.com/garris/BackstopJS)** ⭐ 6.7k+ - Visual regression testing

### Cross-Browser Testing

- **[BrowserStack](https://www.browserstack.com/)** - Cloud testing platform
- **[Sauce Labs](https://saucelabs.com/)** - Continuous testing cloud
- **[LambdaTest](https://www.lambdatest.com/)** - Online cross-browser testing
- **[CrossBrowserTesting](https://crossbrowsertesting.com/)** - SmartBear platform

---

## Web Scraping

### Scraping Frameworks

- **[Scrapy](https://scrapy.org/)** ⭐ 52k+ - Python scraping framework
  - Fast, powerful, extensible
  - Built-in selectors and pipelines
  - Async architecture
  - **Best for:** Large-scale scraping

- **[BeautifulSoup](https://www.crummy.com/software/BeautifulSoup/)** ⭐ 13k+ - HTML/XML parser
  - Simple, pythonic API
  - Great for beginners
  - Works with requests
  - **Best for:** Simple scraping, data extraction

- **[Cheerio](https://cheerio.js.org/)** ⭐ 28k+ - jQuery for Node.js
  - Fast, flexible parsing
  - Familiar syntax
  - Server-side HTML manipulation
  - **Best for:** Node.js scraping

### Advanced Scraping

- **[Crawlee](https://crawlee.dev/)** ⭐ 15k+ - Web scraping and browser automation library
  - Previously Apify SDK
  - Playwright and Puppeteer support
  - Queue management, proxy rotation
  - **Best for:** Production scraping

- **[Pyppeteer](https://github.com/pyppeteer/pyppeteer)** ⭐ 3.6k+ - Python port of Puppeteer
- **[Playwright-Python](https://playwright.dev/python/)** - Official Python API
- **[Selenium-Python](https://selenium-python.readthedocs.io/)** - Python Selenium bindings

### Anti-Detection

- **[Puppeteer-Extra](https://github.com/berstend/puppeteer-extra)** ⭐ 6.4k+ - Plugin framework
  - Stealth plugin (avoid detection)
  - Ad blocker, user preferences
  - Recaptcha solver

- **[Playwright-Extra](https://github.com/berstend/playwright-extra)** - Playwright plugin framework
- **[Undetected ChromeDriver](https://github.com/ultrafunkamsterdam/undetected-chromedriver)** ⭐ 10k+ - Anti-bot bypass

---

## Cloud Services

### Hosted Automation

- **[Browserless](https://www.browserless.io/)** - Headless browser as a service
  - Chrome, Firefox support
  - Screenshot, PDF generation
  - Scalable infrastructure

- **[Browserbase](https://browserbase.com/)** - Browser automation platform
  - Stagehand integration
  - Serverless browsers
  - Built for AI agents

- **[Bright Data](https://brightdata.com/)** - Web scraping infrastructure
  - Proxy network
  - CAPTCHA solving
  - Data collection tools

### Serverless

- **[Apify](https://apify.com/)** - Web scraping and automation platform
  - Pre-built actors
  - Proxy rotation
  - Data storage

- **[Morph.io](https://morph.io/)** - Cloud scraping platform
- **[ScrapingBee](https://www.scrapingbee.com/)** - API for web scraping
- **[ScraperAPI](https://www.scraperapi.com/)** - Proxy API for scraping

---

## Languages & Libraries

### JavaScript/TypeScript

- **[Playwright](https://playwright.dev/)** - Multi-browser automation
- **[Puppeteer](https://pptr.dev/)** - Chrome automation
- **[Selenium WebDriver](https://www.npmjs.com/package/selenium-webdriver)** - Official bindings
- **[WebDriverIO](https://webdriver.io/)** - Next-gen test framework

### Python

- **[Selenium](https://pypi.org/project/selenium/)** - Python bindings
- **[Playwright-Python](https://playwright.dev/python/)** - Official Python API
- **[Pyppeteer](https://github.com/pyppeteer/pyppeteer)** - Puppeteer port
- **[Scrapy](https://scrapy.org/)** - Scraping framework

### Java

- **[Selenium Java](https://www.selenium.dev/selenium/docs/api/java/)** - Official bindings
- **[Playwright Java](https://playwright.dev/java/)** - Official Java API
- **[HtmlUnit](https://htmlunit.sourceforge.io/)** - Headless browser for Java

### C# / .NET

- **[Selenium .NET](https://www.selenium.dev/selenium/docs/api/dotnet/)** - Official bindings
- **[Playwright .NET](https://playwright.dev/dotnet/)** - Official .NET API
- **[PuppeteerSharp](https://www.puppeteersharp.com/)** - Puppeteer port

### Ruby

- **[Watir](http://watir.com/)** - Ruby browser automation
- **[Capybara](https://github.com/teamcapybara/capybara)** - Acceptance test framework
- **[Selenium Ruby](https://www.selenium.dev/selenium/docs/api/rb/)** - Official bindings

### Go

- **[Rod](https://go-rod.github.io/)** - Chrome DevTools Protocol driver
- **[Chromedp](https://github.com/chromedp/chromedp)** - Chrome automation
- **[Selenium Go](https://github.com/tebeka/selenium)** - Selenium bindings

---

## Browser Extensions

### Recorder Extensions

- **[Playwright Codegen](https://playwright.dev/docs/codegen)** - Built-in recorder
- **[Selenium IDE](https://www.selenium.dev/selenium-ide/)** - Record and playback
- **[Katalon Recorder](https://www.katalon.com/resources-center/blog/katalon-recorder/)** - Free recorder
- **[Testim.io](https://www.testim.io/)** - AI-powered test recorder

### Development Tools

- **[Selector Gadget](https://selectorgadget.com/)** - CSS selector finder
- **[ChroPath](https://autonomiq.io/chropath)** - XPath/CSS selector tool
- **[XPath Helper](https://chrome.google.com/webstore/detail/xpath-helper/)** - XPath query tool

---

## Recording & Codegen

- **[Playwright Codegen](https://playwright.dev/docs/codegen-intro)** - Generate code from actions
- **[Puppeteer Recorder](https://github.com/puppeteer/recorder)** - Chrome extension
- **[Headless Recorder](https://github.com/checkly/headless-recorder)** - Puppeteer/Playwright recorder
- **[Selenium IDE](https://www.selenium.dev/selenium-ide/)** - Classic recorder

---

## Monitoring & Analytics

### Synthetic Monitoring

- **[Checkly](https://www.checklyhq.com/)** - Playwright-based monitoring
- **[Datadog Synthetics](https://www.datadoghq.com/product/synthetic-monitoring/)** - Full-stack monitoring
- **[New Relic Synthetics](https://newrelic.com/platform/synthetics)** - Browser monitoring
- **[Pingdom](https://www.pingdom.com/)** - Website monitoring

### Performance Testing

- **[Lighthouse](https://github.com/GoogleChrome/lighthouse)** ⭐ 28k+ - Performance audits
- **[WebPageTest](https://www.webpagetest.org/)** - Performance analysis
- **[SpeedCurve](https://www.speedcurve.com/)** - Performance monitoring

---

## Utilities

### Helper Libraries

- **[Polly.js](https://netflix.github.io/pollyjs/)** - HTTP recording/replay
- **[Nock](https://github.com/nock/nock)** ⭐ 12.6k+ - HTTP server mocking
- **[Mock Service Worker](https://mswjs.io/)** ⭐ 15k+ - API mocking
- **[Faker.js](https://github.com/faker-js/faker)** ⭐ 13k+ - Fake data generation

### Proxy & Network

- **[Proxyman](https://proxyman.io/)** - HTTP debugging proxy
- **[mitmproxy](https://mitmproxy.org/)** - Interactive HTTPS proxy
- **[Charles Proxy](https://www.charlesproxy.com/)** - Web debugging proxy

### Browser Management

- **[@playwright/test](https://www.npmjs.com/package/@playwright/test)** - Test runner
- **[Puppeteer Cluster](https://github.com/thomasdondorf/puppeteer-cluster)** ⭐ 3.3k+ - Parallel execution
- **[Xvfb](https://www.x.org/releases/X11R7.6/doc/man/man1/Xvfb.1.xhtml)** - Virtual framebuffer

---

## Learning Resources

### Official Documentation

- [Playwright Docs](https://playwright.dev/docs/intro)
- [Puppeteer Docs](https://pptr.dev/)
- [Selenium Documentation](https://www.selenium.dev/documentation/)
- [WebDriver W3C Spec](https://w3c.github.io/webdriver/)

### Tutorials & Courses

- [Test Automation University](https://testautomationu.applitools.com/) - Free courses
- [Playwright YouTube](https://www.youtube.com/c/Playwrightdev) - Official videos
- [Selenium Guidebook](https://seleniumguidebook.com/) - Comprehensive guide
- [Web Scraping with Python](https://realpython.com/tutorials/web-scraping/) - Real Python

### Books

- **"Hands-On Web Scraping with Python"** - Anish Chapagain
- **"Web Scraping with Python"** - Ryan Mitchell
- **"Selenium Testing Tools Cookbook"** - Unmesh Gundecha
- **"The Selenium Guidebook"** - Dave Haeffner

### Community

- [r/selenium](https://www.reddit.com/r/selenium/) - Selenium community
- [Playwright Discord](https://aka.ms/playwright/discord) - Official Discord
- [Stack Overflow](https://stackoverflow.com/questions/tagged/browser-automation) - Q&A

---

## Use Cases

### E2E Testing
```javascript
// Playwright example
const { test, expect } = require('@playwright/test');

test('basic test', async ({ page }) => {
  await page.goto('https://example.com');
  await expect(page).toHaveTitle(/Example/);
});
```

### Web Scraping
```python
# Playwright Python example
from playwright.sync_api import sync_playwright

with sync_playwright() as p:
    browser = p.chromium.launch()
    page = browser.new_page()
    page.goto('https://example.com')
    data = page.locator('.data').all_text_contents()
    browser.close()
```

### Screenshot Generation
```javascript
// Puppeteer example
const puppeteer = require('puppeteer');

(async () => {
  const browser = await puppeteer.launch();
  const page = await browser.newPage();
  await page.goto('https://example.com');
  await page.screenshot({ path: 'screenshot.png' });
  await browser.close();
})();
```

### Form Automation
```python
# Selenium example
from selenium import webdriver
from selenium.webdriver.common.by import By

driver = webdriver.Chrome()
driver.get('https://example.com/form')
driver.find_element(By.ID, 'email').send_keys('test@example.com')
driver.find_element(By.ID, 'submit').click()
```

---

## Commercial Tools

### No-Code Platforms

- **[Zapier](https://zapier.com/)** - Workflow automation
- **[Make (Integromat)](https://www.make.com/)** - Visual automation
- **[UI.Vision](https://ui.vision/)** - Free RPA software
- **[Robocorp](https://robocorp.com/)** - Python-based RPA

### Enterprise RPA

- **[UiPath](https://www.uipath.com/)** - Leading RPA platform
- **[Blue Prism](https://www.blueprism.com/)** - Intelligent automation
- **[Automation Anywhere](https://www.automationanywhere.com/)** - Cloud RPA
- **[Microsoft Power Automate](https://powerautomate.microsoft.com/)** - Low-code RPA

### Testing Platforms

- **[BrowserStack](https://www.browserstack.com/)** - $39+/month - Cross-browser testing
- **[Sauce Labs](https://saucelabs.com/)** - $39+/month - Continuous testing
- **[LambdaTest](https://www.lambdatest.com/)** - $15+/month - Cloud testing
- **[Testim](https://www.testim.io/)** - $450+/month - AI-powered testing

---

## Revenue Opportunities

### Freelance Services
- **Browser automation setup** - $500-2,000 per project
- **E2E test development** - $1,000-5,000 per project
- **Web scraping solutions** - $500-5,000 per project
- **Consulting** - $100-300/hour

### SaaS Products
- **Monitoring service** - $29-299/month per customer
- **Data extraction platform** - $99-999/month
- **Testing automation** - $199-999/month
- **RPA solutions** - $499-2,999/month

### Digital Products
- **Course on Playwright** - $99-299
- **Test automation templates** - $29-99
- **Scraping scripts library** - $49-199
- **E-book / guidebook** - $19-79

### Open Source
- **Sponsored features** - $500-5,000
- **Enterprise support** - $1,000-10,000/year
- **Training workshops** - $1,000-5,000 per session

---

## Comparison Matrix

| Tool | Language | Browsers | Speed | Learning Curve | Best For |
|------|----------|----------|-------|----------------|----------|
| Playwright | JS/TS/Python/C#/Java | All | ⚡⚡⚡ | Medium | Modern apps, E2E testing |
| Puppeteer | JS/TS | Chrome | ⚡⚡⚡ | Easy | Chrome automation, scraping |
| Selenium | All major | All | ⚡⚡ | Medium-Hard | Cross-browser, legacy |
| Cypress | JS/TS | Chrome-based | ⚡⚡ | Easy | Frontend testing, DX |
| Scrapy | Python | N/A | ⚡⚡⚡ | Medium | Large-scale scraping |

---

## Best Practices

### General
- ✅ Use explicit waits instead of sleep()
- ✅ Implement retry logic for flaky selectors
- ✅ Run tests in headless mode for CI/CD
- ✅ Use page object model pattern
- ✅ Mock network responses when possible
- ✅ Implement proper error handling
- ✅ Use data-testid attributes for selectors

### Performance
- ✅ Run tests in parallel when possible
- ✅ Use browser contexts instead of new browsers
- ✅ Disable images/fonts for faster scraping
- ✅ Use connection pooling
- ✅ Implement rate limiting
- ✅ Cache static resources

### Security
- ✅ Never hardcode credentials
- ✅ Use environment variables
- ✅ Respect robots.txt
- ✅ Implement user-agent rotation
- ✅ Use HTTPS proxies
- ✅ Sanitize scraped data

---

## Cost Breakdown

### Free Tier Options
| Service | Free Tier | Limitations |
|---------|-----------|-------------|
| BrowserStack | Yes | 100 min/month |
| LambdaTest | Yes | 100 min/month |
| Playwright | Yes | Unlimited (self-hosted) |
| Puppeteer | Yes | Unlimited (self-hosted) |
| Selenium | Yes | Unlimited (self-hosted) |

### Self-Hosted vs Cloud
**Self-Hosted:**
- Cost: $0/month (compute costs only)
- Maintenance: Required
- Scalability: Manual
- Best for: Development, small projects

**Cloud:**
- Cost: $39-999/month
- Maintenance: None
- Scalability: Automatic
- Best for: Production, enterprise

---

## Contributing

Contributions welcome! Please read the [contribution guidelines](CONTRIBUTING.md) first.

### How to Contribute
1. Fork this repository
2. Add your resource with description
3. Ensure alphabetical order within categories
4. Submit a pull request

### Criteria for Inclusion
- Must be actively maintained
- Must have good documentation
- Must be widely used or innovative
- Must be relevant to browser automation

---

## License

[![CC0](https://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the contributors have waived all copyright and related rights to this work.

---

## Star History

If you find this list useful, please star the repo! ⭐

---

**Related Awesome Lists:**
- [Awesome Playwright](https://github.com/mxschmitt/awesome-playwright)
- [Awesome Puppeteer](https://github.com/transitive-bullshit/awesome-puppeteer)
- [Awesome Selenium](https://github.com/christian-bromann/awesome-selenium)
- [Awesome Web Scraping](https://github.com/lorien/awesome-web-scraping)
- [Awesome Testing](https://github.com/TheJambo/awesome-testing)

---

**Maintained with ❤️ by the community**
