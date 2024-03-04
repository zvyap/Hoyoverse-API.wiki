# Before start
> [!NOTE]
> 1. Go to main page of the [Hoyolab](https://www.hoyolab.com/home) or for Mainland China [Miyoushe](https://www.miyoushe.com/)
> 2. _Make sure you logged in into your account_

> [!CAUTION]
> Make sure you keep your token properly, leak of the token may cause your account got access by others. <br>
> Log out the Hoyolab **AS FAST AS POSSIBLE** if you realize your token leaked.

## Proceed with [Easy Way](#Easy) or [Manual Way](#Manual)

# Easy
### `Right click` > `Inspect`
![image](https://github.com/zvyap/Hoyoverse-API/assets/52874570/d59b5516-f2b6-448d-989e-1686f9232076)
---
### Select `Console` tab
![image](https://github.com/zvyap/Hoyoverse-API/assets/52874570/42d86bdb-b7b3-434d-bfad-8847a29fe140)
---
### **Paste code below into your console**
```js
(()=>{if(document.cookie.includes('ltoken')&&document.cookie.includes('ltuid')){const e=document.createElement('input');try{e.value=`${t('ltuid')},${t('ltoken')}`}catch(o){console.warn('readCookie is still undefined');const t=e=>{const o=`; ${document.cookie}`.split(`; ${e}=`);if(2===o.length)return o.pop().split(';').shift()};e.value=`${t('ltuid')},${t('ltoken')}`}document.body.appendChild(e),e.select(),navigator.clipboard.writeText(e.value),prompt('Success! Token is copied to clipboard. You may manually copy the token below:\n',e.value)}else alert('Token has expired. Please signin again.')})();
```
> Credit: https://gist.github.com/blueaxis/77847e63522fc747450ef718b68719ee
---
![image](https://github.com/zvyap/Hoyoverse-API/assets/52874570/ff093bed-2da4-4e41-8ae2-b9f5a96d4066)
---
### Press `Enter`
---
## TADA~ You got the `id` and `token`
![image](https://github.com/zvyap/Hoyoverse-API/assets/52874570/b0bbb58e-329a-4221-a327-82c2921d36f8)
> [!NOTE]
> Your `id` is on the left side of the comma (Red Highlight) <br>
> Your `token` is on the right side of the comma (Green Highlight)



# Manual

### `Right click` > `Inspect`
![image](https://github.com/zvyap/Hoyoverse-API/assets/52874570/d59b5516-f2b6-448d-989e-1686f9232076)
---
### Select `Application` tab
![image](https://github.com/zvyap/Hoyoverse-API/assets/52874570/c27ef6a3-bccb-446e-b1ac-58e88e2d18f9)
---
### Select the URL of the website in the `Cookies` section
![image](https://github.com/zvyap/Hoyoverse-API/assets/52874570/2132bcda-97d1-45a2-bb9e-527f6041dd89)
![image](https://github.com/zvyap/Hoyoverse-API/assets/52874570/1dc8cccf-8649-4801-92f9-664a6d1f3d1b)
---
### Search for `ltuid` and `ltoken`, ***copy the value down***

***Note:*** If `ltuid` & `ltoken` is not exist, use `ltuid_v2` & `ltoken_v2` instead, just copy all value in the cookie without any change

***Note for developer:*** Use `HoyoToken#of` instead of manually create the HoyoToken object. If do, please make sure you are using the right object `HoyoToken / HoyoTokenV2`

![image](https://github.com/zvyap/Hoyoverse-API/assets/52874570/89251b0c-e1c0-4ba8-a05b-831aee5e9b99)
![image](https://github.com/zvyap/Hoyoverse-API/assets/52874570/d79ae95a-daf5-4475-b4ce-0cdea0f59ff1)
---

## TADA~ You got the `id` and `token`
