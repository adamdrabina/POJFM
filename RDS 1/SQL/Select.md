**Musi se dodrzovat poradi**
1. `Select
2. `From
3. `Where
4. `Group by
5. `Having
6. `Order by
7.  `Limit

[[zaloha/RDS 1/SQL/DISTINCT]] -> odstraneni duplicitnich hodnot
**SELECT_EXPR** -> vyber sloupec
**HIGH PRIORITY** -> kdyz je nekolik select za sebou, vypise se nejdriv
**TABLE_REFERENCES** -> tabulka, seznam tabulek
**WHERE_CONDITION** -> podminka, pouzije se za `from` nebo `having`

Ukoly:
Příjmení, jméno a vzdělání zaměstnanců, jejichž příjmení má 5 znaků
![[zaloha/IMG 1/Pasted image 20250505104657.png]]
Jméno a příjmení zaměstnanců, jejichž příjmení začíná na N a nemají vyplněné vzdělání
![[zaloha/IMG 1/Pasted image 20250505105302.png]]
Příjmení zaměstnanců, jejichž příjmení má více než 5 znaků
![[zaloha/IMG 1/Pasted image 20250505110256.png]]
Všechny zaměstnance (všechny sloupce) s platem větším než 12 000 Kč
![[zaloha/IMG 1/Pasted image 20250505110418.png]]
Všechny zaměstnance s platem mezi 12 000 a 15 000 Kč
![[zaloha/IMG 1/Pasted image 20250505110505.png]]
Příjmení, jméno a vzdělání zaměstnanců
![[zaloha/IMG 1/Pasted image 20250505110557.png]]
Všechny zaměstnance, kteří nemají vyplněné vzdělání a datum nástupu
![[zaloha/IMG 1/Pasted image 20250505110905.png]]


