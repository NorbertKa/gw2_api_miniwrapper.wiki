**How to install / require**
Installation
```javascript
npm install --save gw2_api_miniwrapper //locally for a project
npm install -g gw2_api_miniwrapper // globally

```
ES 5
```javascript
var gw2Api = require('gw2_api_miniwrapper').default'
```
ES 6
```javascript
import gw2Api from 'gw2_api_miniwrapper';
```
[_urlBuilder Wiki](https://github.com/mievstac/gw2_api_miniwrapper/wiki/_urlBuilder)


**Examples**
```javascript
import gw2Api from 'gw2_api_miniwrapper';

// Get all item Ids
gw2Api({
  endpoints: 'items'
}).then(function(items){
  console.log(items);
}).catch(function(error){
  console.log(error);
});

// Get items 1 and 2
gw2Api({
  endpoints: 'items'
  ids: [1,2]
}).then(function(items){
  console.log(items);
}).catch(function(error){
  console.log(error);
});

// Get guild permissions
gw2Api({
  endpoints: ['guild','permissions'] // you can write endpoints: 'guild/permissions'
}).then(function(permissions){
  console.log(permissions);
}).catch(function(error){
  console.log(error);
});

// Get account info (**requires apiKey**)
gw2Api({
  endpoints: 'account',
  apiKey: <APIKEY> // valid apiKey definitions, {access_token: <APIKEY>} OR {apikey: <APIKEY>}
}).then(function(account){
  console.log(account);
}).catch(function(error){
  console.log(error);
});

// Get Guild Members
gw2Api({
  endpoints: ['guild','<GUILD_ID>','members'] // Read _urlBuilder wiki page to understand how urls are generated.
}).then(function(members){
  console.log(members);
}).catch(function(error){
  console.log(error);
});
```

[_urlBuilder Wiki](https://github.com/mievstac/gw2_api_miniwrapper/wiki/_urlBuilder)