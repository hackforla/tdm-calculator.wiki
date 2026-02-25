### Terms and Condition Form
- Terms and condition page allows user to read the agreement between The Los Angeles Department of Transportation (LADOT), the Department of City 
  Planning and Hack for LA.
- User do not need access to view terms and condition page

### URLS
- Dev URL: [http://tdm-dev.azurewebsites.net/termsandconditions](https://tdm-dev.azurewebsites.net/termsandconditions)
- Prod URL: [https://tdm.ladot.lacity.org/termsandconditions](https://tdm.ladot.lacity.org/termsandconditions)
- GitHub location: 
- Figma Design: 
  - WIKI [TDM Calculator Figma Pages and Structure](https://github.com/hackforla/tdm-calculator/wiki/Figma) 
  - Figma [TDM Calculator Figma Pages and Structure, User-Facing Screens, Terms & Conditions]
  - Figma [TDM Calculator Handoff, User-Facing Screens, Terms & Conditions]

### User Access
- Requires sign in: FALSE
- Can access page directly from URL: TRUE
- User Profile Required for Terms and Conditions page: visitor (not logged in)
   - to see all pages that user types can access [TDM: Page Access by Role](https://docs.google.com/spreadsheets/d/1kzIV46hBB7IULKxaB0aY15sCRHa3j_Ksa9fj96BKaWI/preview)



### Issue label
- Issue Label on Issue tab: [p-feature: Terms and Conditions](https://github.com/hackforla/tdm-calculator/issues?q=is%3Aopen+is%3Aissue+label%3A%22p-feature%3A+Terms+and+Conditions%22)
- Issue label on Project Board: [p-feature: Terms and Conditions](https://github.com/orgs/hackforla/projects/68/views/1?filterQuery=label%3A%22p-feature%3A+Terms+and+Conditions%22+)

### Screen shots of page
<img width="959" alt="image" src="https://github.com/hackforla/tdm-calculator/assets/167944477/0cd893b6-08f4-491b-bb15-11c2458d2ec1">

### Technical Details
This is [static JSX content](https://github.com/hackforla/tdm-calculator/blob/develop/client/src/components/TermsAndConditions/TermsAndConditionsContent.jsx).

When the user accesses the site for the first time, it is presented inside a modal dialog, with "Accept" and "Decline and Exit Site" buttons. If the user accepts the terms, an entry named `termsAndConditions` is written to local storage with the value "Accepted", so on subsequent visits to the site from the same machine and browser, they will not see the dialog again.  If they choose "Decline and Exit Site", their browser will be redirected to https://ladot.lacity.gov/

At any time, the user can also see this information by clicking on the "Terms and Conditions" link in the application footer. This will show them the same content as a page with a blank sidebar and no buttons (since they are already accessing the site, they have already accepted the Terms and Conditions.)