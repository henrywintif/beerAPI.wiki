**Authentication:** API Token  
**HTTP Method:** POST  
**Endpoint:** /v0/beers  

**Required Parameters:**  
* name (string): name of the beer

**Optional Parameters:**  
* abv (float): Alcohol by Volume %
* ibu (int): International Bittering Units
* style (string): Type of beer (e.g. porter, ipa)
* description (string): This should be the official description of the beer given on the bottle
* brewery (string): Unique ID of the brewery

**Returns:**
* unique_id
* name
* _any other attributes that belong to the beer_