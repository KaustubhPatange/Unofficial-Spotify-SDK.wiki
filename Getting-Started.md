> _In order to work with this API you must need some general understanding on how official [Spotify-Web-Api](https://developer.spotify.com/documentation/web-api/) works or at least you've used it one time._

## Registering Application

Before making any request to the API you need three things

- **CLIENT ID** - An unique ID which defines your application
- **CLIENT SECRET** - A secret key which will be used to generate access & refresh token
- **REDIRECT URI** - A website where the _Auth flow_ will redirect with the generated _auth code._

In order to obtain these three things, Spotify has an [excellent guide](https://developer.spotify.com/documentation/general/guides/app-settings/#register-your-app).

## Adding Dependency

In your top-level build.gradle file,

```gradle
allprojects {
    repositories {
        ...
        mavenCentral()
    }
}
```

In your app/module build.gradle file add the following dependency.

![maven-badge](https://maven-badges.herokuapp.com/maven-central/io.github.kaustubhpatange/spotifyapi/badge.png)

```gradle
dependencies {
    ...
    implementation 'io.github.kaustubhpatange:spotifyapi:$version'
}
```

## Creating a client

With this client, we can make then make a call to official API _(like TracksApi, AlbumsApi, etc)._

Below is a Kotlin excerpt _(can be converted into Java)_.

```kotlin
val client: SpotifyClient = SpotifyClient.Builder(this)
        .setClientId(CLIENT_ID)
        .setClientSecret(CLIENT_SECRET)
        .setRedirectUrl(REDIRECT_URI)
        .setScopes(Scopes.STREAMING)
        .setResultCallback(object : ResponseAction<AuthResponse> {
            override fun onComplete(t: AuthResponse) {
                Toast.makeText(this@MainActivity, "Token: ${t.accessToken}", Toast.LENGTH_SHORT).show()
            }
            override fun onError(e: Exception) {
                Toast.makeText(this@MainActivity, "Error: ${e.message}", Toast.LENGTH_SHORT).show()
            }
        })
        .build()
```

- **Builder** - You must pass an _activity_ as the constructor parameter.
- **SetScopes** - An authorization scope that will permit certain access. A list of scope and their description can be [found here](https://developer.spotify.com/documentation/general/guides/scopes/).
- **SetResultCallback** - This will be invoked whenever the Auth Flow completes (either _success_ or _error_).

## Making an API call

The library does provide some certain routes to make official calls using OkHttp client however, you can extend it to create other API.

The list of built-in API which the library provides. A complete list of other API Spotify provides can be [found here](https://developer.spotify.com/documentation/web-api/reference-beta/).

- TracksApi
- AlbumsApi
- EpisodeApi
- ShowsApi
- SearchApi

Below is a Kotlin excerpt demonstrating the usage of [_SearchApi_](https://developer.spotify.com/documentation/web-api/reference-beta/#category-search).

```kotlin
client.methods.searchApi.searchItem("trap", arrayOf(Type.TRACK), 2, 5,
        object : ResponseAction<Search> {
            override fun onComplete(t: Search) {
                Toast.makeText(this@MainActivity, "Name: ${t.tracks?.items?.get(0)?.name}", Toast.LENGTH_SHORT).show()
            }
            override fun onError(e: Exception) {
                Toast.makeText(this@MainActivity, "Error: ${e.message}", Toast.LENGTH_SHORT)
                    .show()
            }
        })
```

Another example in Kotlin demonstrating usage of [_TrackApi_](https://developer.spotify.com/documentation/web-api/reference-beta/#category-tracks).

```kotlin
client.methods.tracksApi.getTrack("7xGfFoTpQ2E7fRF5lN10tr",
    object : ResponseAction<com.kpstv.spotifyapi.data.models.Track> {
        override fun onComplete(t: Track) {
            Toast.makeText(this@MainActivity, "Name: ${t.name}", Toast.LENGTH_SHORT).show()
        }
        override fun onError(e: Exception) {
            Toast.makeText(this@MainActivity, "Error: ${e.message}", Toast.LENGTH_SHORT)
                .show()
        }
    })
```

> _If you want to understand more about how to use such API make sure to refer [spotify-web-api-reference](https://developer.spotify.com/documentation/web-api/reference-beta/)._
