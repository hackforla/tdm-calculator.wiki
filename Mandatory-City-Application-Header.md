### Mandatory City Application Header
- This is a City-mandated header that should appear on all Los Angeles City web applications. It appears as the top-most header of the application with a black background.
- When user click on LADOT, 311 City Service, LA City Directory and Glossary, they are redirected on the external websites or documents which provide more information.

### URLS
- Dev URL:
- Prod URL: 
- GitHub location: 
- Figma Design: 

### Issue label
- Issue Label on Issue tab: https://github.com/hackforla/tdm-calculator/issues?q=is%3Aopen+is%3Aissue+label%3A%22p-feature%3A+navigation%22
- Issue label on Project Board: https://github.com/hackforla/tdm-calculator/projects/1?card_filter_query=label%3A%22p-feature%3A+navigation%22

### Screen shots of page (The top-most black header bar in this screen shot)
<img width="956" alt="image" src="https://github.com/hackforla/tdm-calculator/assets/167944477/f24102f0-71fc-4ccc-abdd-c4fd25e9a906">

### Technical Details
This is included in the application by including the script tag
```<script src="//navbar.lacity.org/global_nav.js"></script>```
just below the opening `<body>` tag on the [index.html page.](https://github.com/hackforla/tdm-calculator/blob/develop/client/public/index.html). Functionally, it just contains three external links to the corresponding web pages. The city is responsible for maintaining the referenced script.