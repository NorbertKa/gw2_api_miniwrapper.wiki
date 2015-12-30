**Function _urlBuilder**

```javascript
import { _urlBuilder } from 'gw2_api_miniwrapper';
_urlBuilder({
  endpoints: ['a','b','c'],
  a: [1,2,3,4,5],
  b: ['a','b','c','d']
}).then(function(url){
  console.log(url);
}).catch(function(error){
  console.log(error);
})
```
Returns https://api.guildwars2.com/v2/a/b/c?a=1,2,3,4,5&b=a,b,c,d

{endpoints} becomes a/b/c

and the rest {a} and {b} are converted to query parameters (a=1,2,3,4,5) and (b=a,b,c,d)

![UrlBuilderIllustration](http://i.imgur.com/QEHh1cT.png)

**More Examples**
```javascript
import { _urlBuilder } from 'gw2_api_miniwrapper';

_urlBuilder({
  endpoints: ['wvw','matches']
}).then(function(url){
  console.log(url); // https://api.guildwars2.com/v2/wvw/matches
}).catch(function(error){
  console.log(error);
})

_urlBuilder({
    endpoints: ['wvw','matches'],
    ids: '2-7'
}).then(function(url){
    console.log(url); // https://api.guildwars2.com/v2/wvw/matches?ids=2-7
}).catch(function(error){
    console.log(error);
})

_urlBuilder({
    endpoints: ['recipes','search'],
    input: 46731
}).then(function(url){
    console.log(url); // https://api.guildwars2.com/v2/recipes/search?input=46731
}).catch(function(error){
    console.log(error);
})
```