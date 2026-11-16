## Overview
After logging in with Khalis SSO, users gain access to shared user data, which is currently utilized by both sttm-desktop and sttm-web. We have the 'Favourite shabad' functionality, which is synchronized between sttm-web and sttm-desktop. For instance, if a user logs in and marks a shabad as a favourite on sttm-web, this preference will also be reflected in the sttm-desktop app upon logging in. As of now, the 'Favourite shabad' functionality is the only feature implemented in this manner. Moving forward, we plan to implement additional features that can be shared across applications

Two services are involved:
- **Khalis SSO Service Provider** handles login, logout and user info.
- **Khalis User Store** holds the shared user data, such as favourite shabads. It accepts the same user token issued by SSO.

## Process of Khalis SSO
- The Khalis App (in this case, sttm-desktop) initiates the process by sending a request to the Khalis SSO Service Provider.
- The Service Provider accepts this request and then redirects the user to the Khalis login page.
- Upon successful login, the user is redirected back to the Service Provider, along with a User token.
- The Service Provider then forwards the User token back to the app (sttm-desktop).

## Deployment links

Khalis SSO service provider: https://serviceprovider.khalis.net

Khalis User Store: https://users.khalis.net

(In the code snippets below, the `SP_API` variable refers to the service provider and the `USER_STORE_API` variable refers to the user store)

## Get the user token

**Step 1: Sending a Login Request**

To initiate a login request, redirect the user to the following URL: <br>
`https://serviceprovider.khalis.net/login/sso?redirect_url={your_app's_redirect_url}`

Upon successful login, the user will be redirected to the specified redirect URL.

For instance, in the case of sttm-desktop, the redirect URL is: `sttm-desktop://login`

**Ensure that you include the complete URL, along with the protocol**, when specifying the value of the redirect URL. For instance, if it's a web application, the redirect URL should begin with either `http://domain.com/` or `https://domain.com/`

Since sttm-desktop is a desktop application, we utilize a [custom protocol](https://www.electronjs.org/docs/latest/api/protocol) `sttm-desktop://` for the redirect URL.
<br><br>

**Step 2: Saving the User Token**

Following a successful login, the service provider will navigate to the redirect URL specified in Step 1.<br>
The user token will be transmitted as a parameter named `token`.

For instance, in the case of sttm-desktop, the service provider will redirect to the following URL:<br> `sttm-desktop://login?token={user_token_here}`

Retrieve the token from the above URL and ensure it is securely stored within the app.

## Logged in user info

To get the details of the logged in user, send request to the **`/user`** endpoint.
Send a **GET** request with the Authorization header as shown below. Don't forget to add `Bearer ` with the user token in header.

- JS implementation:
```javascript
const response = await fetch(`${SP_API}/user`, {
   headers: {
     Authorization: `Bearer ${userToken}`,
   },
});
const userData = response.json().then((data) => data);
```

- Data format
```
{
   email: "abc@xyz.com",
   firstname: "John",
   lastname: "Doe",
   exp: <token expiration>,
   iat: <token generation time>,
   nameID: "",
   nameIDFormat: ""
}
```

## Logout

Deleting the token stored in the app only logs the user out of that app. The SSO session stays alive and the token stays valid until it expires, so the next login is silently re-authenticated.

To log the user out fully, first remove the stored token, then redirect the user to the **`/logout/all`** endpoint:<br>
`https://serviceprovider.khalis.net/logout/all?token={user_token}&redirect_url={your_app's_redirect_url}`

- `token`: the user token to invalidate
- `redirect_url`: where the user is sent after logout. As with login, include the complete URL along with the protocol.

```javascript
const token = getStoredToken();
deleteStoredToken(); // remove it first, so the app is logged out even if the redirect never completes

window.location.href =
  `${SP_API}/logout/all?token=${encodeURIComponent(token)}` +
  `&redirect_url=${encodeURIComponent(redirectUrl)}`;
```

In sttm-desktop, open this URL with `shell.openExternal(...)` instead of setting `window.location.href`.

## Using the favourite shabad feature

Favourite shabads are stored in the **Khalis User Store** (`USER_STORE_API`), not on the SSO service provider.

> Note the US spelling in the endpoint: `/favorite-shabads`.

For any request related to fav shabad, we would need to send the Authorization header with the same SSO user token (`Bearer ${userToken}`).
<br><br>**Add a fav shabad**
- To add a new fav shabad, send a **POST** request to `/favorite-shabads`
- Parameters:
   - `shabadId`: id of the shabad to be marked as fav
   - `verseId` (optional): id of the verse to be used as title of fav shabad
   - `comment` (optional): free-text note about the favourite
- A favourite can also be a bani: send `baniId` instead of `shabadId`. Send exactly one of `shabadId` / `baniId`.
- Responses: `201` created, `400` validation failed, `401` missing/invalid/expired token, `409` shabad is already a favourite

```javascript
await fetch(`${USER_STORE_API}/favorite-shabads`, {
    method: 'POST',
    body: JSON.stringify({
      shabadId: 223,
      verseId: 12,
    }),
    headers: {
      'Content-Type': 'application/json',
       Authorization: `Bearer ${userToken}`,
    },
  });
```
<br><br>**Delete a fav shabad**
- To delete a fav shabad, send a **DELETE** request to `/favorite-shabads/[shabadId]`
- Send the shabad id in the endpoint to delete it from favourites.
- Responses: `204` deleted, `401` missing/invalid/expired token, `404` shabad is not a favourite

```javascript
await fetch(`${USER_STORE_API}/favorite-shabads/${shabadId}`, {
    method: 'DELETE',
    headers: {
      Authorization: `Bearer ${userToken}`,
    },
  });
```

To delete a bani favourite, send a **DELETE** request to `/favorite-shabads/bani/[baniId]`.
<br><br>
**List all fav shabads**
- To list all the fav shabads send a **GET** request to endpoint `/favorite-shabads`

```javascript
  const response = await fetch(`${USER_STORE_API}/favorite-shabads`, {
    headers: {
      Authorization: `Bearer ${userToken}`,
    },
  });
  const favShabadList = await response.json();
```
- The response is a plain array (not wrapped in an object) in the following format:
```
[
    {
        "id": 551,
        "shabadId": 957,
        "baniId": null,
        "verseId": 12303,
        "comment": null,
        "userId": "0f8fad5b-d9cb-469f-a165-70867728950e",
        "createdAt": "2026-06-04T12:00:00.000Z"
    },
    {
        "id": 552,
        "shabadId": null,
        "baniId": 11,
        "verseId": null,
        "comment": "morning paath note",
        "userId": "0f8fad5b-d9cb-469f-a165-70867728950e",
        "createdAt": "2026-06-04T12:05:00.000Z"
    }
]
```
- The list includes bani favourites added from the web app (`shabadId` is `null` for those). If your app only shows shabads, filter them out:
```javascript
const shabadsOnly = favShabadList.filter((row) => row.shabadId != null);
```
