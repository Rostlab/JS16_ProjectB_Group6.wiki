Below are the list of features used

Unknown features have value '?'.

* **Name:** the name of the character.

### Features:
1. **Title:** Social status or nobility. 
1. **Male:** Gender, 1 - male, 0 - female.
1. **Culture:** Social group to which a character belongs.
1. **Date of Birth:** 
1. **Date of Death:**
1. **Mother:** Mother of the character 
1. **Father:** Father of the character
1. **Heir:** Heir of the character
1. **Place of Birth:** Region, where the character was born.
1. **Place of Death:** Region, where the character died.
1. **House:** House, to which the character belongs.
1. **Spouse:** Spouse of the character.
1. **Allegiance:**  House to which a character has allegiance. Not yet supported by database, but implemented.
1. **Books:** represents appearance of each character in the five books()
1. **placeOfLastVisit:** Region, which was last visited by teh character.
1. **isAliveMother:** Represents whether the mother of the character is dead or alive. Only if respective feature is defined.
1. **isAliveFather:** Represents whether the father of the character is dead or alive. Only if respective feature is defined.
1. **isAliveHeir:** Represents whether the heir of the character is dead or alive. Only if respective feature is defined.
1. **isAliveSpouse:** Represents whether the spouse of the character is dead or alive. Only if respective feature is defined.
1. **isAliveAllegiance:** Represents whether the allegiance of the character is dead or alive. Only if respective feature is defined.
1. **isMarried:** Represents whether the character is married. Only if respective feature (spouse) is defined.
1. **Age:** Time-reference: 305 AC. Characters born more than 100 years ago, which have not died yet have age 100.
1. **isNoble:** Represents nobility of the character based on Title.
1. **Popularity Score** The popularity score has been obtained based on the incoming and outgoing links to the characters webpage in http://awoiaf.westeros.org wiki
1. **Major/Minor character** The characters with a normalized popularity score greater than 0.34 has been considered as a major character.
1. **Related to Dead and Number of Dead Relations** Represents whether a character is related to another dead character. The data has been obtained from http://gameofthrones.wikia.com 

### Class Label:
* **isAlive:** Represents whether the character is dead or alive. Characters born more than 100 years ago are considered dead.