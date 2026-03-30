```
Matching Examples:
------------------
    Search: jira.com\/browse\/(.*)
     Title: JIRA - $1
   Tab URL: https://www.jira.com/browse/SOLDEF-843
    Result: JIRA - SOLDEF-843
   Comment: Matches and returns "SOLDEF-843" as match[1] ... using $1

    Search: https?:\/\/(www\.)?github\.com/([^/]+)/([^/]+)
     Title: Repo: $2/$3
   Tab URL: https://github.com/irvinm/Title-Tamer
    Result: Repo: irvinm/Title-Tamer
   Comment: Matches and returns "irvinm" as match[2] and "Title-Tamer" as match[3] ... using $2 and $3

    Search: https?:\/\/(www\.)?stackoverflow\.com\/questions\/\d+\/([^/]+)
     Title: SO: $2
   Tab URL: https://stackoverflow.com/questions/68646141/regex-matching-the-entire-string-and-nothing-else
    Result: SO: regex-matching-the-entire-string-and-nothing-else
   Comment: Matches and returns "regex-matching-the-entire-string-and-nothing-else" as match[2] ... using $2

    Search: https?:\/\/www\.google\.com\/.*[?&]q=([^&]+)
     Title: Google: $1
   Tab URL: https://www.google.com/search?client=firefox-b-1-d&q=url+regex+examples
    Result: Google: url+regex+examples
   Comment: Matches and returns "url+regex+examples" as match[1] ... using $1

    Search: https?:\/\/([a-zA-Z0-9-]+\.)*google\.[a-z]+(\/|$)
     Title: Google (Any)
   Tab URL: https://www.google.com/search?client=firefox-b-1-d&q=url+regex+examples
    Result: Google (Any)
   Comment: Matches (http/https)://*.google.* that matches any domain with google in it

 Specific Domain Example:
 ------------------------
    Search: google.com
     Title: Google (USA)
   Tab URL: https://www.google.com/search?client=firefox-b-1-d&q=url+regex+examples
    Result: Google (USA)
   Comment: Matches the domain "google.com" and replaces the title with "Google USA"

 Substring Example:
 ------------------
    Search: firefox
     Title: Firefox related
   Tab URL: https://www.mozilla.org/en-US/firefox/
   Tab URL: https://support.mozilla.org/en-US/kb/search-firefox-address-bar
   Tab URL: https://sigmaos.com/tips/browsers/how-to-copy-url-on-mozilla-firefox
   Tab URL: https://www.cnet.com/tech/computing/mozilla-streamlines-firefox-in-browser-rejuvenation-project/
   Tab URL: https://www.wikihow.com/Remove-Bing-from-Firefox <-- Will not match if "case sensitive" is on
    Result: Firefox related
   Comment: Matches the substring "firefox" and replaces the title with "Firefox related"

 Exact Match Example:
 --------------------
   Search: ^https:\/\/firefox-source-docs\.mozilla\.org\/$
    Title: Firefox Source Docs - Main Page
  Tab URL: https://firefox-source-docs.mozilla.org/ <-- Matches
  Tab URL: https://firefox-source-docs.mozilla.org/contributing/contribution_quickref.html <-- Does not match
   Result: Firefox Source Docs - Main Page
  Comment: Matches the exact URL "https://firefox-source-docs.mozilla.org/", no more no less

 Handling Quoted Search Phrases: (v0.9.4+)
 -------------------------------
   Search: q="([^"]+)"
    Title: $1
  Tab URL: https://somewebsite.com/?q=%22exact+phrase%22 <-- Matches
  Tab URL: https://somewebsite.com/?q=non-quoted-phrase <-- Does not match
   Result: exact+phrase
  Comment: Automatically decodes %22 into literal quotes (") for matching and capturing.

 Cleaner Titles for Spaces and Symbols: (v0.9.4+)
 --------------------------------------
   Search: topic=([^&]+)
    Title: Topic: $1
  Tab URL: https://docs.example.com/search?topic=My%20Project%2BDesign <-- Matches
  Tab URL: https://docs.example.com/search?q=something-else <-- Does not match
   Result: Topic: My Project+Design
  Comment: Decodes %20 (space) and %2B (+) in the captured group for a human-readable title.

 International/Unicode Support: (v0.9.4+)
 ------------------------------
   Search: q=(你好)
    Title: $1
  Tab URL: https://example.com/search?q=%E4%BD%A0%E5%A5%BD <-- Matches
  Tab URL: https://example.com/search?q=%E4%B8%96%E7%95%8C <-- Does not match
   Result: 你好
  Comment: Decodes UTF-8 encoding so you can use actual Unicode characters in your search patterns.
```