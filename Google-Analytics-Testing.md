Below is an example repository that uses Cypress logic to test Google Analytics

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

Console output produced:

`
(SPY-2)
function("create", "UA-33523145-1", "cancer.gov", ...)
ga
(SPY-2)
function("GSA_ENOR0.set", "transport", "xhr")
ga
(SPY-2)
function("GSA_ENOR0.set", "anonymizeIp", true)
ga
(SPY-2)
function("GSA_ENOR0.set", "forceSSL", true)
ga
(SPY-2)
function("GSA_ENOR0.set", "referrer", "")
ga
(SPY-2)
function("GSA_ENOR0.set", "dimension1", "HHS")
ga
(SPY-2)
function("GSA_ENOR0.set", "dimension2", "HHS - NCI")
ga
(SPY-2)
function("GSA_ENOR0.set", "dimension3", "20181010 v4.1 - Universal Analytics")
ga
(SPY-2)
function("GSA_ENOR0.set", "dimension4", "unspecified:cancer.gov")
ga
(SPY-2)
function("GSA_ENOR0.set", "dimension5", "unspecified:cancer.gov")
ga
(SPY-2)
function("GSA_ENOR0.set", "dimension6", "https://dap.digitalgov.gov/Universal-Federated-Analytics-Min.js")
ga
(SPY-2)
function("GSA_ENOR0.set", "dimension7", "https:")
ga
(SPY-2)
function("GSA_ENOR0.send", "pageview", "/publications/dictionaries/cancer-terms")
ga
(XHR)
GET 200 /Dictionary.Service/v1/search?dictionary=term&searchText=A&language=English&searchType=exact&offset=0&maxResuts=0`
_**Another way to see network requests is this: **_

`Then('I want to see the response', () => {`
  `cy.window().then((win) => {`
    `var networkrequests = win.performance.getEntries().map(r => r.name);`
    `cy.log(networkrequests);`

  `})`
`});`



