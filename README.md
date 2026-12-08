This search engine cralws the wikipedia website "cognitive science" with a depth of ??
It features: an independent crawler, a woosh full-text index and a flask web interface 

## For the search algorithm to work you have to 
1. Run "pip install -r requirements.txt" to install all requirements
2. Execute "python crawler.py", crawls pages and creates the search index ("indexdir")
3. Open the website with executing "python frontent.py"


## Our Extras
## Our Extras
- **Search engine:**
  - Fuzzy search to tolerate typos (e.g. "lingustics" instead of "linguistics")
  - Word stemming to match word variations like singular/plural or verb tenses (e.g. searching "think" can give results with "thinking")
  - Highlighted text teasers showing matching snippets directly under each result
- **UI:**
  - Pre-filled search bar on result page allows to directly ask follow-up searches and allows little changes to be easily made
  - Custom domain-themed image on the start page
