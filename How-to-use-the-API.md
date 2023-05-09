### The basic usage of the API library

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