> [!NOTE]
> Most of the request make by this libray is *synchronize*. May apply async method in the future. <br>
> If anything break (api call error / bug), feel free to open a [Issue](https://github.com/zvyap/Hoyoverse-API/issues).
>
> **HoyoverseHttpRequestException** is thrown on the line that call request to Hoyoverse official API <br>
> Example below just show some example usage of the API, more usage feel free to refer to *source code* or *auto completion of the IDE* <br>
> Exspecially those `response object` after calling the API

# The basic usage of the API library

```java
public class HoyoAPIExample {
        private static final HoyoverseAPI api = new HoyoverseAPI(APIEnvironment.OVERSEA);
        //private static final HoyoverseAPI api = new HoyoverseAPI(APIEnvironment.OVERSEA, APILocale.ZH_CN); //Custom language

        public static void main(String[] args) {
            HoyoToken token = HoyoToken.of("your_ltuid", "your_ltoken");

            //Get basic account info with sensitive data being blurred
            System.out.println(api.getAccountInfo(token));

            //Get basic ingame data, such as: nickname, level, in game uid
            System.out.println(api.getGameRoles(token, GameType.GENSHIN_IMPACT));
            System.out.println(api.getGameRoles(token, GameType.GENSHIN_IMPACT, ServerRegion.ASIA));
            System.out.println(api.getGameRoles(token, GameType.GENSHIN_IMPACT, ServerRegion.BILIBILI)); //Some region for China Mainland's server
            System.out.println(api.getGameRoles(token, GameType.GENSHIN_IMPACT, "InGameUID"));

            //Get forum user profile data
            System.out.println(api.getForumUser(token));
            System.out.println(api.getForumUser("otherUserAccountId"));
        }
    }
```

# Features
## Daily Check In Feature
```java
DailyCheckInFeature feature = new DailyCheckInFeature(api); //Create feature instance

//Get all reward
HoyoDailyCheckInRewardResponse response = feature.getAllReward(GameType.GENSHIN_IMPACT);
List<AwardsItem> rewards = response.getData().getAwards(); //Reward of this month, index 0 mean Day 1.
AwardsItem itemDayOne = rewards.get(0); //Unsafe, although it will exist in any circumstance, validate before getting the element in the List is still a good practice
String iconUrl = itemDayOne.getIcon(); //Icon URL of reward
String name = itemDayOne.getName(); //Beware of your reward item name given is according the locale you request to the API (locale is set when creating HoyoverseAPI instance)
int count = itemDayOne.getCount(); //Amount of the reward/item

//BEWARE OF REPEATED VARIABLE SINCE THIS IS JUST A EXAMPLE

//Get 'TODAY & CURRENT STATUS' info for daily check in
HoyoDailyCheckInInfoResponse response = feature.getDailyInfo(GameType.GENSHIN_IMPACT);
response.getData()
response.getData()


```

# Advanced
All functions of this library is test in unit test, more advanced/details usage can be found inside.
https://github.com/zvyap/Hoyoverse-API/tree/master/src/test/java/com/zvyap/hoyoapi/test