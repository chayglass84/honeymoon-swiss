# Honeymoon 2027: Switzerland and friends

An interactive map for planning a May/June 2027 honeymoon by train (Switzerland, the Dolomites, and nearby Austria, Germany and Italy).

- Zoomable map with route lines for 22 scenic trains, 14 cable cars and funiculars, 10 lake boats and cruises, 6 scenic buses, 15 mountain and nature spots (with walking effort and car-vs-no-car access), 35 sights and landmark cafés/breweries (off by default), plus gateway airports.
- Filter by category and by rail-pass coverage (Eurail/Interrail vs Swiss Travel Pass).
- Condensed cards on the right; "Full details" opens a modal with costs (CHF/EUR with rough CAD), timing, seasons, reservations, tips and source links.
- Each train is marked as checked, partly checked or unverified. Prices are 2026 figures, checked 29 Sep 2026; 2027 fares are not published yet.

## Run it

It is a single static file, but map tiles need an `http://` origin (not `file://`):

```
python -m http.server 8000 --bind 127.0.0.1
```

Then open http://localhost:8000.

## Roadmap

Sightseeing, food and drink; itinerary building; a second verification pass on the items marked partly or mostly unverified.
