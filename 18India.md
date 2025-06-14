## Table of Contents

[General Information](https://github.com/tobymao/18xx/wiki/18India#general-information)  
[Rules Clarifications](https://github.com/tobymao/18xx/wiki/18India#rules-clarifications)  
[Implementation Notes](https://github.com/tobymao/18xx/wiki/18India#implementation-notes)  
[Known Problems](https://github.com/tobymao/18xx/wiki/18India#known-problems)  

## General Information

* Designed by Michael Carter, Anthony Fryer, John Harres, and Nick Neylon
* Published By [GMT Games](https://www.gmtgames.com/p-948-18-india.aspx)
* [Original Rules](https://gmtwebsiteassets.s3.us-west-2.amazonaws.com/18India/18-India_Rules_Final_lo-res.pdf)  
  NOTE: See draft revision below
* [Map](https://18xx.games/map/18India)
* [Tiles](https://18xx.games/tiles/18India/all)
* [Market](https://18xx.games/market/18India)
* [BoardGameGeek](https://boardgamegeek.com/boardgame/344937/18-india)

## Rules Clarifications

* [2024 Rules Revision (DRAFT)](https://docs.google.com/document/d/1VMFvRE37xYRjtBcyxGJe6BAA22SuDiA4CpvTmqSJKVU)
* [BGG FAQ Post](https://boardgamegeek.com/thread/3208484/official-living-faq-for-18-india)

## Implementation Notes

* Game implementation is currently in alpha development phase
* Note: Variable Value Cities on the map show the minimum value they would generate (i.e. it assumes a default non-city value of 20).
* <details open>
  <summary>Commodities</summary>
  
  | Commodity | Value | Destination |
  | --------- | ----: | ----------- |
  | Cotton    | 40    | Chennai, Karachi |
  | Gold      | 50    | Kochi            |
  | Oil       | 30    | Chennai, Mumbai  |
  | Opium     | 100   | Halida, Lahore   |
  | Ore       | 50    | Karachi          |
  | Rice      | 30    | Nepal, China     |
  | Spices    | 30    | Halida, Visakhapatnam, Karachi |
  | Spices    | 40    | Nepal, China, Mumbai, Lahore |
  | Spices    | 50    | Chennai, Columbo |
  | Spices    | 70    | Kochi            |
  | Tea       | 70    | Visakhapatnam    |
  | Jewelry   | 20    | Any of the above |
  
  </details>
* <details open>
  <summary>Connections</summary>
  
  | Connection        | Value |
  | ----------------- | ----: |
  | Delhi - Kochi     | +100  |
  | Karachi - Channai | +80   |
  | Lahore - Kolkata  | +80   |
  | Nepal - Mumbai    | +70   |
  
  </details>

## Known Problems

See [open issues for "18India"](https://github.com/tobymao/18xx/issues?q=is%3Aissue+is%3Aopen+18India) or [open issues for "18 India"](https://github.com/tobymao/18xx/issues?q=is%3Aissue+is%3Aopen+18%20India)