[Booking Scraper](https://apify.com/f4bz3/booking-scraper?fpr=data)

# What does Booking Property Scraper do?

This web scraping tool allows you to extract property data from Booking.com, one of the biggest platforms for hotels and apartments.

## What data can I scrape?

Hotel name, address, description, coordinates and full property content for AI models.

## Input

The input for Booking Property Scraper should be a property URL (hotel detail page) that you want to extract data from. The input will look something like this:

```
{
  "propertyUrl": "https://www.booking.com/hotel/at/studio-im-zentrum-nahe-bergbahn.de.html?label=gen173nr-10CAsoDkIfc3R1ZGlvLWltLXplbnRydW0tbmFoZS1iZXJnYmFobkgzWARoDogBAZgBM7gBF8gBDNgBA-gBAfgBAYgCAagCAbgC2sHMzwbAAgHSAiRjZGQ3OWJjNy1jYjc2LTQ5ZGEtODZhZC03MzkwYmY0OTcyOTfYAgHgAgE&sid=55fb1d8fe95bfabc304b957ddab7406c&dist=0&keep_landing=1&sb_price_type=total&type=total&"
}
```

## Output

The output for the Booking Property Scraper looks like:

```
[
    {
        "url": "https://www.booking.com/hotel/at/studio-im-zentrum-nahe-bergbahn.de.html?label=gen173nr-10CAsoDkIfc3R1ZGlvLWltLXplbnRydW0tbmFoZS1iZXJnYmFobkgzWARoDogBAZgBM7gBF8gBDNgBA-gBAfgBAYgCAagCAbgC2sHMzwbAAgHSAiRjZGQ3OWJjNy1jYjc2LTQ5ZGEtODZhZC03MzkwYmY0OTcyOTfYAgHgAgE&sid=55fb1d8fe95bfabc304b957ddab7406c&dist=0&keep_landing=1&sb_price_type=total&type=total&",
        "title": "Hike & Ski-in Ski-out Mountain View Apartment for Family & Friends, Hinterstoder (aktualisierte Preise für 2026)",
        "name": "Hike & Ski-in Ski-out Mountain View Apartment for Family & Friends",
        "address": "Hinterstoder 14, 4573 Hinterstoder, Österreich",
        "description": "Die Unterkunft Hike & Ski-in Ski-out Mountain View Apartment for Family & Friends mit Bergblick befindet sich in Hinterstoder, 11 km von Großer Priel und 48 km von Stift Kremsmünster entfernt. Sie ist 48 km von Stift Admont entfernt gelegen und bietet kostenloses WLAN und einen Geldautomaten.\n\nDiese Ferienwohnung mit Klimaanlage besticht durch Sitzplätze, eine Küche mit einem Kühlschrank und Flachbild-TV. In dieser Ferienwohnung werden Handtücher und Bettwäsche zur Verfügung gestellt.\n\nIn der Umgebung gibt es Möglichkeiten zum Wandern, Skifahren und Fahrradfahren. Die Unterkunft Hike & Ski-in Ski-out Mountain View Apartment for Family & Friends bietet einen direkten Zugang zur Skipiste.\n\nDer nächstgelegene Flughafen ist der Flughafen Linz, 75 km von der Unterkunft Hike & Ski-in Ski-out Mountain View Apartment for Family & Friends entfernt. Die Unterkunft bietet einen kostenpflichtigen Flughafentransfer.",
        "pageContent": "...",
        "latitude": 47.7000598,
        "longitude": 14.1558502
    }
]
```

The pageContent field can be used as context for AI models.