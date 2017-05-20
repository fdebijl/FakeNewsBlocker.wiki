Fake News Blocker can interpret two types of blocklists: simple and advanced.
 
# Simple  
Simple lists are a set of URL's delimited by a line break. Two additional parameters may be present for each URL, delimited by a comma (`,`), but are not required for the plugin to function. When making a simple blocklist it is advised to save it as A txt file, but any file that presents plain text can technically be imported into the master blocklist by the plugin. Support for file types other than txt is however not guaranteed. Because every optional argument may obviously be omitted the simple list can be a rudimentary list of just URL's.
 
### Syntax:  
`domain, type, proof, notes`  
All parameters need to be passed in order. If one is omitted, no further parameters can be given. For example: if proof is omitted but the list still wants to pass a note, the advanced list has to be used.

`domain` - string, required  
The domain and top level domain of the website that you want blocked. Do not include the protocol (https/http) or any leading subdomains or trailing directories. 

`type` - integer, optional (but highly recommended)  
The type as described on the page Types of fake news. Although optional, it's highly recommended to properly categorize every entry on your blocklist to enable users to specify which types they want filtered.

`proof` - string, optional  
Any URL which proves that this website publishes fake news. If not available, pass an empty string or null, and supply proof through `notes` instead.

`notes` - string, optional  
Additional notes about the website. Will be shown in the pop-up when the Fake News Blocker icon is clicked.

### Examples:  
fakenewswebsite.com,https://wikipedia.org/List_of_fake_news_websites,1,Published fake news pertaining to Angela Merkel

Note that simple lists are hard to maintain and may become unreadable for humans as size of the list grows. Consider using an advanced list when you want to specify more parameters than just URL and type.

# Advanced (JSON) 
Advanced lists allow key-value pairs and arbitrary omission of arguments. Recommended for larger or more comprehensive lists. Check the repository for an example blocklist file.
