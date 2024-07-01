## 🔔Feed Subscriptions
### File naming and location
Sources for the feed as well as the filters for those sources are fully customizable. Just modify the file at `UserData\FeedSubscriptions.JSON`.

### File structure example
This is the default subscriptions file:
```json
{
   "subscriptions":[
      {
         "readableName":"Dangerous Things Forum",
         "rssUrl":"https://forum.dangerousthings.com/latest.rss",
         "categoryFilters":[
            "Dangerous Announcements",
            "DT Info",
            "Community Projects",
            "VivoKey Apex",
            "Projects"
         ],
         "brands":[
            "Dangerous Things"
         ]
      },
      {
         "readableName":"Biohack.me Forum",
         "rssUrl":"https://forum.biohack.me/index.php?p=/discussions/feed.rss",
         "categoryFilters":[
            "Announcements",
            "Magnets",
            "RFID/NFC",
            "Coatings, transdermals, other implants",
            "Prosthetics, wearables, and haptics",
            "Genetic and biology based mods",
            "Supplements, pharmaceuticals, and nootropics"
         ],
         "brands":[
            "Biohack.me"
         ]
      },
      {
         "readableName":"Walletmor",
         "rssUrl":"https://walletmor.com/blogs/news.atom",
         "categoryFilters":[
            
         ],
         "brands":[
            "Walletmor"
         ]
      },
      {
         "readableName":"Vivokey",
         "rssUrl":"https://vivokey.com/feed/",
         "categoryFilters":[
            
         ],
         "brands":[
            "Vivokey"
         ]
      },
      {
         "readableName":"Dangerous Things Website",
         "rssUrl":"https://dangerousthings.com/feed/",
         "categoryFilters":[
            
         ],
         "brands":[
            "Dangerous Things"
         ]
      },
      {
         "readableName":"Dsruprive",
         "rssUrl":"https://dsruptive.com/feed/",
         "categoryFilters":[
            
         ],
         "brands":[
            "Dsruptive"
         ]
      }
   ]
}
```
 - `readableName`: The source name that will be displayed when necessary in the app
 - `rssUrl`: The RSS or Atom feed url of the source
 - `categoryFilters`: These filters will apply on the category field of the items coming from said source, leave empty for no filtering
 - `brands`: A list of references to the `readableName` field of the internal brand database. Used to decorate feed items with icons representing the source.
