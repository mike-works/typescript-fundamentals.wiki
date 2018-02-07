# Setting up your google places API key.

The final exercises in this workshop depend on the google places API, and you'll need to generate a free API key in order to use it. It'll take about one minute to set this up.

## The Steps

### 1) Rename `apikeys.js.default`

```sh
mv apikeys.js.default apikeys.js
```
**Don't worry about putting private data here. [It won't be committed to git](https://github.com/mike-works/typescript-fundamentals/blob/b1d0bdd6ebff434db87a5130a91dd5af3aca0cba/.gitignore#L8)**

### 2) Generate a new API Key

Go to the [API key generation page](https://developers.google.com/places/web-service/get-api-key#if_you_are_using_the_standard_api_name_webservice_places) and click the "Get a Key" button

<p align="center">
  <img width="637" src="https://user-images.githubusercontent.com/558005/35940129-0931cade-0c03-11e8-9362-629b3db01ec6.png" />
</p>

### 3) Create a new Google Places project, or choose an existing one

<p align="center">
<img width="637" alt="screen shot 2018-02-07 at 12 36 23 pm" src="https://user-images.githubusercontent.com/558005/35940310-8a6fc25e-0c03-11e8-8110-70cee21b112b.png">
</p>

### 4) Click "Next" to generate the key (this can take 60 seconds or more) 

<p align="center">
<img width="637" alt="screen shot 2018-02-07 at 12 35 57 pm" src="https://user-images.githubusercontent.com/558005/35940308-8a58c586-0c03-11e8-9c28-a1c9830a6141.png">
</p>

### 5) Open `./apikeys.js` and paste your key into the correct place

```js
module.exports = {
  //google: `${'<PASTE YOUR API KEY HERE>' || process.env.GOOGLE_API_KEY}`
  google: `${"you-can't-see-my-key-hahahaha" || process.env.GOOGLE_API_KEY}`
};
```

### 6) Test your locally-proxied google places API

Start up the autocomplete-1 project
```sh
npm start autocomplete-1
```

And then then when visiting this url [http://localhost:3000/maps/api/place/autocomplete/json?types=establishment&input=coffee](http://localhost:3000/maps/api/place/autocomplete/json?types=establishment&input=coffee)

You should see a JSON response containing data about coffee shops