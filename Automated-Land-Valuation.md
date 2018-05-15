Upon completion of the LandRush crowdsale, LandRush will move to a Automated Land Valuation that is similar to how the prices fluctuate in real-estate.

Using locality of tokens and peer-to-peer sales, we can accurately calculate a market price for a tile in a given region.

When a tile sells on the open market, that will establish a market price in the surrounding area. 

The Automated Land Valuation specification:

* Take the 16 surrounding local quadkeys around tile of interest.  
* If the surrounding tiles contain a minimum number of previous sales at, we average the sales, discarding sales outside standard deviation.  
* If the surrounding tiles don't contain a minimum number of sales, continue to check taking more tiles into account.  
* If we have over the nearest 100,000 tiles with no results, price the tile at 1 Finney.

In this model, the prices will dramatically adjust to local market areas in early days, but will level out as the distribution of tiles matches scarcity and desirability of given areas on the map!
