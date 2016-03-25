Welcome to the JS16_ProjectB_Group6 wiki!

The package consists of the below two main files   
1. main.js -  functions to get character PLOD and attribute ranking.   
2. to_arff.js - fetches chracter data for different attributes from database API and got-wikia. The data is then saved as an ARFF file.  

## main.js Functions  Usage  
* getCharPLOD    
`Input: Character name`    
`Returns: Character's PLOD`  

* getAllCharPLOD   
`Returns: all character name and PLOD `  

* getAttrRank   
`Input: Attribute Name`    
`Returns: Attribute's score`    

* getAllAttrRank    
`Returns: all attributes and their scores`   

## Dependencies  
1. promise
1. jsdom
1. cheerio