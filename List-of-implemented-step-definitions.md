Glossary
Common steps:
```gherkin
Then the page title is "pageTitle"

```
_Setting up the initialAppParams:_
```gherkin  
Background:
Given "dictionaryName " is set to "Cancer.gov"
Given "dictionaryName" is set to "Genetics"
And "language" is set to "en"
And "language" is set to "es"
And "altLanguageDictionaryBasePath" is set to "/espanol/publicaciones/diccionario"
And "altLanguageDictionaryBasePath" is set to "/publications/dictionaries/cancer-terms"
And "audience" is set to "Patient"
And "audience" is set to "HealthProfessional"
And "dictionaryTitle" is set to "Diccionario de cáncer"
And "dictionaryTitle" is set to "NCI Dictionary of Genetics Terms"
And "baseHost" is set to "http://localhost:3000"
And "canonicalHost" is set to "https://www.cancer.gov"
And "siteName" is set to "National Cancer Institute"
And "siteName" is set to "Instituto Nacional del Cáncer"
And "searchBoxTitle" is set to "Search NCI's Dictionary of Cancer Terms"  
And "searchBoxTitle" is set to "Buscar en el Diccionario de cáncer"  

```


_Navigation:_
```gherkin
Given the user is viewing the definition with the pretty url "metastatic"
Given the user is viewing the dictionary landing page
Given user is on landing page for the selected Dictionary
Given user appends "/ampliar" to the URL
When user tries to go to this URL, system should return the "No Matches Found" page for language "es"
```

**_Term page:_**

_Pronunciation:_
```gherkin
Then the pronunciation text "(A-kroh-KOR-dun)" appears on the page
Then the pronunciation text does not appear on the page
Then there is no audio player or icon
And there is an audio player with the url "pronunciationUrl" before the phonetic spelling
When the user clicks the audio speaker icon
Then the pronunciation for "metastatic" should play
And a pause button appears in place of the speaker icon
When user clicks pause
Then the audio track pauses and the play icon appears
When user clicks play icon
Then audio plays from where it was paused and the pause icon appears
When audio has finished playing, the button returns to the audio speaker icon
```

_**Media:**_

_Image:_
```gherkin
Then there should be a CGOV Image at position 1 with the following
         | src     |source   |                                                                                                                                                                                                        
         | caption | caption|
         | href    | href|
         | alt     | alt text|
When the user clicks the link of the image at position 1 with the href "href"
Then image at position 1 is opened in a new tab
Then there is no media under more information
Then there should be a CGOV Image at position 1 with the source "source”
```
_Video:_
```gherkin
      And a youtube video is displayed with the video id "fQwar_-QdiQ"
Then there is no video displayed
Then a video is displayed with the following
         | video_id | video id|
         | title    | video title|
         | caption  | caption|
      And there is a play button
      When the user clicks the play button
      Then the video begins playing
```

        
_**Term:**_
```gherkin
And the definition text "definition" appears on the page
Then there should be a "data-cdr-id" attribute on the definition title element
Then heading "Search NCI's Dictionary of Cancer Terms" appears
Then heading "Buscar en el Diccionario de cáncer" appears
And there is a link to a definition with the pretty url "breast-density" and the text "breast density" following the text "Definition of: "
Then there is a heading on the page with "More Information"
And there is an resource item with the following link and text
    |link|text|
Then More Information does not appear as a label
But media is displayed
```

_**Landing Page:**_
```gherkin
And the page is showing the expand results for letter "A"
And the URL does not include "/expand/A"
Then search options for "Starts with" and "Contains" appears
Then search options for "Empieza con" and "Contiene" appears
Then "keywords" search box appears
Then search button appears beside search box with "Search"
Then search button appears beside search box with "Buscar"
Then "Browse:" appears with A-Z List of Links beside it
Then "Ojear:" appears with A-Z List of Links beside it
And "#" appears at the end of the list
Then search bar contains a placeholder text "Enter keywords or phrases"
Then placeholder text disappears
And user submits their search clicking the "Search" button
And user submits their search clicking the "Buscar" button
When user clicks a letter in the A-Z list
When user selects letter "A" from A-Z list
Then the system returns users to the search results page for the search term
```

_**Search results list:**_
```gherkin
And introductory text appears below the page title
And "Starts with" radio is selected by default
When user types "<keyword>" in the search bar
Then the URL contains "/search"
And search results page displays results title "# results found for: " "<keyword>"
And each result in the results listing appears as a link to the term's page
And "Starts with" option is selected
And "Contains" option is selected
And search bar contains the "<keyword>" that user entered
And each option appears as a link
And each result in the results listing appears as a link to the term's page
And the audio icon and the pronunciation appear beside the term on the same line as the link
And each result displays its full definition below the link for the term
And the page is showing the expand results for letter "A"
And the URL does not include "/expand/A"
And URL has "/expand"
Then search results page displays results title "# results found for: "A""
Then the page displays "No matches were found for the word or phrase you entered. Please check your spelling, and try searching again. You can also type the first few letters of your word or phrase, or click a letter in the alphabet and browse through the list of terms that begin with that letter."

Then the page displays "No se encontraron resultados para lo que usted busca. Revise si escribió correctamente e inténtelo de nuevo. También puede escribir las primeras letras de la palabra o frase que busca o hacer clic en la letra del alfabeto y revisar la lista de términos que empiezan con esa letra."
```  
```gherkin 
Then '<meta name="robots" content="index" />' exists in the data for the page
Then the language toggle should have the URL path “url"
```

**_Meta Tags:_**
```gherkin
Then the title tag should be "its value"
And the page contains meta tags with the following properties
            | property | content  |  
And the page contains meta tags with the following names
            | name  | content | 
And there is a canonical link with the href "href"
And there are alternate links with the following
            | href      | hreflang |                                                           
And there are no alternate links
```