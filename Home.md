# Welcome to the GXCSharp wiki!

This is just my ramblings for now. Sorry!

Every class in this library is implemented under the `GXCSharp` namespace, ok?

(almost) every action in this library is an asynchronous C# task.

Okay so you start by implementing `IGXCFileStorage` interface and the `DGXCOpenUrl` delegate.

## IGXCFileStorage

This interface is responsible for secure file storage of highly sensitive data, such as refresh tokens.

Please don't do like the console example (store everything in a JSON on disk), PLEASE, ENCRYPT THE DATA PROPERLY.

The library makes no effort to protect it, since it has no access to your disk, please, use crypt+salt approach or something.

The interface has only two methods:

```cs
/// <summary>
/// Puts an item into the secure file storage.
/// </summary>
/// <param name="prop">item to set</param>
/// <param name="value">value of an item</param>
/// <returns></returns>
Task SetProperty(EGXCFileProperty prop, string? value);

/// <summary>
/// Fetches an item from the secure file storage.
/// </summary>
/// <param name="prop">item to get</param>
/// <returns>the value as a string</returns>
Task<string?> GetProperty(EGXCFileProperty prop);
```

You are responsible for proper encryption and decryption of data, on failure, you may return `null`. The library will handle that as if the property wasn't found at all.

If the `value` argument is `null`, it means you have to reset/delete that property from your storage.

## DGXCOpenUrl

This delegate must open some kind of browser window with an OAuth URL. It's required to implement this delegate for proper authentication flow.

You don't have to run a separate browser process, if your app can embed a chrome frame inside itself, you are free to do that.

The delegate must not wait until the browser or the process exits, as that will be handled by the library.

You are NOT allowed to edit the url argument IN ANY WAY, as that may cause authentication issues.

```cs
/// <summary>
/// A delegate whose sole purpose is to open a URL so the httplistener can catch up.
/// </summary>
/// <param name="urlToOpen">URL to open, is never null.</param>
public delegate void DGXCOpenUrl(string urlToOpen);
```

## CGXCAuthenticator

After you implement these, it's time to make an instance of the `CGXCAuthenticator` class.


This class is responsible for authentication flow.

```cs
public CGXCAuthenticator(DOpenUrl openUrlDelegate, IGXCFileStorage? fileStorage = null, string? authServerString = null, string? replyMessage = null);
public async Task<CGXCApi?> Authenticate();
```

As you may have noticed, the only required argument is the open url delegate, since it is mandatory for proper auth flow.

The file storage *can* be `null`, a dummy storage that always fails to set properties will be used, but in that case you'd have to open the browser window on every run, fine for quick tests, awful for proper applications!

After you construct the class, you await for the `Authenticate` task.

This task is smart, it'll first try to poke the file storage, if a refresh token exists, it'll try to use that.

If the refresh token does not exist, it will start the auth flow from the very beginning, by poking the open url delegate.

If the task returns `null`, and there is a refresh token in the storage, it means it has been expired, you have to notify the user that they will have to authenticate through the browser, then **delete the refresh token from the file storage yourself,** and call the `Authenticate` task again.

If the return value of the task was not `null`, congrats, you have authenticated successfully, you can now use the `CGXCApi` class to do very funny stuff!

## CGXCApi

This class is responsible for communication with the GXC Api itself, it has a copy of the authentication data as a private property so no file storage will be used.

Okay so there are only three methods for now:

```cs
public async Task<CGXCResult<CGXCData<CGXCGame>>> UploadGame(Guid gameid, Stream zipstream);
public async Task<CGXCResult<CGXCData<CGXCGame>>> CreateGame(string lang, string gameName);
public async Task<CGXCResult<CGXCData<CGXCGame[]>>> ListGames();
```

TODO: later.

