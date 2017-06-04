![model diagram](https://github.com/XianpengChen/chen-xianpeng-webdev/blob/master/project/diagram.png)

  As the diagram showed above, there is an interface to implement 4 kinds of methods: 
 
  A. get Summoner by summoner name, or summoner ID, or account ID:
  
  * Summoner getSummonerByName(String summonerName);

*   Summoner getSummonerByAccountId(long accountId);

*   Summoner getSummonerBySummonerId(long summonerId);

  B. get Rune pages by summoner ID:

 *  Runes getRunePagesBySummonerId(long summonerId);
  
  C. get Mastery pages by summoner ID:

 *  MasteryPages getMasteryPagesBySummonerId(long summonerId);
  
  D. get Champion Mastery by summoner ID:

  * List<ChampionMastery> getChampionMasteryBySummonerId(long summonerId);
  
  E. get recent game summary by summoner ID:

  * PlayerStatsSummaryList getPlayerStatsSummaryList(long summonerId);

  Therefore, an user is an implementation of that interface. other classes in the diagram are models of objects used in methods of that interface. 
  

  


