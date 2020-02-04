### Below is an example repository that uses Cypress logic to test Google Analytics

[example-repo](https://github.com/cypress-io/cypress-example-recipes/tree/master/examples/stubbing-spying__google-analytics/cypress/integration)

We can use 'stub' or 'spy' function to test calls

As an example from CTS on Cancer.gov:

`When('user is navigating to {string}', (a) => {`

  `cy.visit(a);`

  `Cypress.on('window:before:load', (win) => {`
    `// because this is called before any scripts`
    `// have loaded - the ga function is undefined`
    `// so we need to create it.`
    `win.ga = cy.stub().as('ga')`
      or
`win.ga = cy.spy().as('ga')`
    
  `})`
`});`

`Then('analytics should be captured', () => {`

  `cy.get('@ga').should('be.calledWith', 'create', 'UA-33523145-1');`

  `cy.get('@ga').should('be.calledWith', 'GSA_ENOR0.send', 'pageview','/about-cancer/treatment/clinical-trials/search/v?id=NCI-2014-01507&loc=0&rl=1');`
`});`

### Console output produced:

* function("create", "UA-33523145-1", "cancer.gov", ...)
* function("GSA_ENOR0.set", "transport", "xhr")
* function("GSA_ENOR0.set", "anonymizeIp", true)
* ......
* function("GSA_ENOR0.send", "pageview", "/publications/dictionaries/cancer-terms")
* (XHR) GET 200 /Dictionary.Service/v1/search?dictionary=term&searchText=A&language=English&searchType=exact&offset=0&maxResuts=0


_**Another way to see network requests is this: **_

`Then('I want to see the response', () => {`
  `cy.window().then((win) => {`
    `var networkrequests = win.performance.getEntries().map(r => r.name);`
    `cy.log(networkrequests);`

  `})`
`});`

### Console output produced:

* "https://www.cancer.gov/about-cancer/treatment/clinical-trials/search/r?loc=0&rl=1", 
* "https://assets.adobedtm.com/f1bfa9f7170c81b1a9a9ec…teLib-5ff92daf02fb17e3cde09f428916a8a5755a6d10.js", 
* ........
* https://script.crazyegg.com/pages/scripts/0076/4407.js", 
* "https://assets.adobedtm.com/f1bfa9f7170c81b1a9a9ec…tents-cbd237779a0378f9bd9c3365efea0f9199efb897.js", 



