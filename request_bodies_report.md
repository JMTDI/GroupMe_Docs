# GroupMe 16.42.3 - Comprehensive API Reference

Extracted from `GroupMe_16.42.3.apk` (decompiled with jadx + baksmali).

- **306 HTTP request classes** cataloged (Volley `BaseRequest` hierarchy + call-site recovery), **13 additional non-request classes** (notification models / helpers) in the appendix.
- No Retrofit, no GraphQL anywhere in the app; all first-party traffic goes through the Volley stack (`com/groupme/net/`) plus a few direct OkHttp/HttpURLConnection surfaces documented in [Non-Volley HTTP surfaces](#non-volley-http-surfaces).

## First-party hosts

| Host | Purpose |
|---|---|
| `https://api.groupme.com` | Main REST API: `/v3`, `/v4` (calendar events), `/v1` (copilot), `/oauth`, `/token` |
| `https://api.groupme-b.com` | Staging API (`/v3`, staging) |
| `https://v2.groupme.com` | Legacy v2 REST API |
| `https://image.groupme.com` | Picture upload / CDN (`/pictures`, `/pictures/...`) |
| `https://video.groupme.com` | Video upload & transcode (`/transcode`) |
| `https://document.groupme.com` | Document upload (via `Endpoints.Documents`) |
| `https://push.groupme.com:443` | Bayeux/Faye realtime push (`/faye` WebSocket) |
| `https://cdn.groupme.com`, `https://s.groupme.com` | Static assets |
| `https://media-proxy.groupme.com` | Media proxy |

Auth: `OAuth access token` sent as `X-Access-Token` header (or `access_token` query param on image/video/document services). Volley method codes: `0`=GET `1`=POST `2`=PUT `3`=DELETE `4`=PATCH.

## Non-Volley HTTP surfaces

These bypass the `BaseRequest`/Volley catalog and were found by sweeping OkHttp, HttpURLConnection and WebSocket usage:

| Class | Endpoint | Method | Notes |
|---|---|---|---|
| `image/ImageServiceUploader.java` | `https://image.groupme.com/pictures` | POST | multipart/form-data, file field `file.jpg`; header `X-Access-Token` (OkHttp; also an HttpURLConnection fallback to the same URL) |
| `video/VideoServiceUploader.java` | `https://video.groupme.com/transcode` | POST | multipart upload; headers `X-Access-Token`, `X-Conversation-ID` |
| `document/DocumentServiceUploader.java` | `Endpoints.Documents.getDocumentUploadUrl(...)` (+ `/status` poll) | POST/GET | upload then poll status via `HttpClient.buildAuthorizedConnection` |
| `bayeux/BayeuxClient.java` (used by `push/FayeService.java`) | `wss://push.groupme.com:443/faye` | WebSocket | Bayeux protocol: `/meta/connect`, `/meta/subscribe`, `/service/{topic}` messages for realtime events |
| `net/HttpClient.java`, `net/ObsoleteUrlFactory.java` | various | GET/POST | low-level HttpURLConnection helpers used by uploaders and sync |
| `sync/ContactSyncAdapter.java`, `sync/ProfileSyncAdapter.java` | v3 endpoints | GET | Android sync-framework pulls (contacts, profile) |

## Third-party services

Hosts observed in the dex (strings/constants), with the code that references them:

| Service | Hosts | Used by |
|---|---|---|
| Giphy | `api.giphy.com`, `x-qa.giphy.com` (staging) | `image/picker/media_search/giphy/GiphySearchRequest.java` (GIF picker search, in catalog below) |
| ESPN | `site.api.espn.com`, `a.espncdn.com` | `group/directory/sports/espn/EspnScoreProvider.java` (campus sports scores) |
| Microsoft (Office mode / SSO / telemetry) | `login.live.com`, `login.microsoftonline.com`, `graph.microsoft.com`, `petrol.office.microsoft.com` (+`-int`), `mobile.events.data.microsoft.com`, `*.pipe.aria.microsoft.com`, `clients.config.*.office.net` | Office-mode group features, Azure AD social login (`welcome/microsoft/`), telemetry |
| Google / Firebase | `accounts.google.com`, `firebaseinstallations.googleapis.com`, `firebase.google.com`, `maps.googleapis.com`, `www.googleapis.com` | Google social login (`welcome/google/`), Firebase Installation SDK, maps links |
| Facebook / Snap | `facebook.com`, `developers.facebook.com`, `accounts.snapchat.com`, `api.snapkit.com` | Facebook login/share, Snapchat profile links |
| Analytics / attribution | `api.mixpanel.com`, `app.adjust.com`, `api.onesignal.com` | Mixpanel events, Adjust install attribution, OneSignal push |
| Misc links | `open.spotify.com`, `go.skype.com`, `join.skype.com`, `config.edge.skype.com`, `www.bing.com`, `aka.ms`, `teams.live.com` | Shared-link previews and deep links |

## Request catalog by feature area

| Area | Requests |
|---|---|
| account | 3 |
| album | 11 |
| api | 2 |
| calling | 8 |
| change_password | 1 |
| coco | 3 |
| contactranking | 7 |
| copilot | 11 |
| document | 1 |
| event | 15 |
| findfriends | 3 |
| group | 99 |
| image | 8 |
| location | 1 |
| login | 4 |
| media | 1 |
| message | 10 |
| multi_factor_auth | 4 |
| net | 4 |
| notification | 17 |
| p002chat | 15 |
| p003conversation | 6 |
| p004groupinvite | 7 |
| p007util | 1 |
| postregistration | 4 |
| powerup | 1 |
| profile | 15 |
| push | 1 |
| recap | 2 |
| registration | 5 |
| relationship | 2 |
| rewards | 3 |
| settings | 4 |
| shape | 5 |
| unreadsync | 4 |
| usercalendar | 1 |
| verification | 1 |
| welcome | 16 |

### Area: account (3)

#### MuteNotificationsRequest

- File: `com/groupme/android/account/MuteNotificationsRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `Profile.LegacyResponse`
- Method: `POST`
- URL: `https://v2.groupme.com/users/{var}`
- Endpoint builders: `Endpoints.Users.getUpdateUrl(`
- JSON fields:
  - `sleep_until`: `Integer.valueOf(this.mNumHours)`
  - `user`: `jsonObject`
- Body source:
```java
public final byte[] getBody() {
        JsonObject jsonObject = new JsonObject();
        jsonObject.addProperty(Integer.valueOf(this.mNumHours), KEY_SLEEP_UNTIL);
        JsonObject jsonObject2 = new JsonObject();
        jsonObject2.add(jsonObject, "user");
        return jsonObject2.toString().getBytes();
    }
```

#### SmsModeRequest

- File: `com/groupme/android/account/SmsModeRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `POST`
- URL: `https://api.groupme.com/v3/users/sms_mode`
- Endpoint builders: `Endpoints.Users.getDeleteSmsModeUrl(`
- JSON fields:
  - `registration_id`: `this.mRegistrationId`
  - `duration`: `always`
  - `duration`: `Integer.valueOf(i)`
- Body source:
```java
public final byte[] getBody() {
        JsonObject jsonObject = new JsonObject();
        jsonObject.addProperty(KEY_PUSH_REGISTRATION, this.mRegistrationId);
        int i = this.mNumHours;
        if (i == 0) {
            jsonObject.addProperty("duration", ALWAYS);
        } else if (i != -1) {
            jsonObject.addProperty(Integer.valueOf(i), "duration");
        }
        return jsonObject.toString().getBytes();
    }
```

#### UpdateUserSettingsRequest

- File: `com/groupme/android/account/UpdateUserSettingsRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `POST`
- URL: `https://api.groupme.com/v3/users/me/settings`
- Body source:
```java
public final byte[] getBody() {
        byte[] bytes = this.payload.toString().getBytes(Charsets.UTF_8);
        bytes.getClass();
        return bytes;
    }
```


### Area: album (11)

#### DeleteAlbumRequest

- File: `com/groupme/android/album/request/DeleteAlbumRequest.java`
- Extends: `BaseCorrelatedAuthenticationRequest`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/album/repository/AlbumRepository.java`; method=`DELETE`; url=https://api.groupme.com/v3/conversations/{var}/albums/{var}; nearby path fragments: `https://`, `/conversations/`, `/albums/`

#### DeleteMediaRequest

- File: `com/groupme/android/album/request/DeleteMediaRequest.java`
- Extends: `BaseCorrelatedAuthenticationRequest`
- Method: `POST`
- URL: `https://api.groupme.com/v3/conversations/{var}/albums/media/delete`
- JSON fields:
  - `media_urls`: `jsonArray`
- Gson-serialized: `(JsonElement) jsonObject`
- Body source:
```java
public final byte[] getBody() {
        JsonObject jsonObject = new JsonObject();
        JsonArray jsonArray = new JsonArray();
        for (String str : this.mediaUrls) {
            jsonArray.add(str);
        }
        jsonObject.add(jsonArray, "media_urls");
        byte[] bytes = GsonHelper.getInstance().getGson().toJson((JsonElement) jsonObject).getBytes(Charsets.UTF_8);
        bytes.getClass();
        return bytes;
    }
```

#### DetachMediaFromAlbumRequest

- File: `com/groupme/android/album/request/DetachMediaFromAlbumRequest.java`
- Extends: `BaseCorrelatedAuthenticationRequest`
- Method: `POST`
- URL: `https://api.groupme.com/v3/conversations/{var}/albums/media/detach`
- JSON fields:
  - `album_id`: `this.albumId`
  - `media_urls`: `jsonArray`
- Gson-serialized: `(JsonElement) jsonObject`
- Body source:
```java
public final byte[] getBody() {
        JsonObject jsonObject = new JsonObject();
        JsonArray jsonArray = new JsonArray();
        for (String str : this.mediaUrls) {
            jsonArray.add(str);
        }
        jsonObject.addProperty("album_id", this.albumId);
        jsonObject.add(jsonArray, "media_urls");
        byte[] bytes = GsonHelper.getInstance().getGson().toJson((JsonElement) jsonObject).getBytes(Charsets.UTF_8);
        bytes.getClass();
        return bytes;
    }
```

#### GetAlbumDetailsRequest

- File: `com/groupme/android/album/request/GetAlbumDetailsRequest.java`
- Extends: `BaseCorrelatedAuthenticationRequest`
- Response model(s): `AlbumDetailsResponse`
- Method: `GET`
- URL: `https://api.groupme.com/v3/conversations/{var}/albums/{var}`

#### GetAlbumMediaRequest

- File: `com/groupme/android/album/request/GetAlbumMediaRequest.java`
- Extends: `BaseCorrelatedAuthenticationRequest`
- Response model(s): `AlbumMediaResponse`
- Method: `GET`
- URL: `https://api.groupme.com/v3/conversations/{var}/albums/{var}/media`
- Query params: `page`, `per_page`

#### GetAlbumUnfurlRequest

- File: `com/groupme/android/album/request/GetAlbumUnfurlRequest.java`
- Extends: `BaseCorrelatedAuthenticationRequest`
- Response model(s): `AlbumDetailsResponse`
- Method: `GET`
- URL: `https://api.groupme.com/v3/conversations/{var}/album/unfurl`
- Query params: `album_id`

#### GetAlbumsListRequest

- File: `com/groupme/android/album/request/GetAlbumsListRequest.java`
- Extends: `BaseCorrelatedAuthenticationRequest`
- Response model(s): `AlbumsResponse`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/album/repository/AlbumRepository.java`; method=`GET`; url=https://api.groupme.com/v3/conversations/{var}/albums; nearby path fragments: `https://`, `/conversations/`, `/albums`

#### PostAddMediaToAlbumRequest

- File: `com/groupme/android/album/request/PostAddMediaToAlbumRequest.java`
- Extends: `BaseCorrelatedAuthenticationRequest`
- Response model(s): `List<? extends MediaItemResponse>`
- Method: `POST`
- URL: `https://api.groupme.com/v3/conversations/{var}/albums/media`
- Query params: `album_id`
- JSON fields:
  - `media_source`: `addMediaToAlbumItem.getSource()`
  - `media_url`: `addMediaToAlbumItem.getUploadedUrl()`
  - `media_type`: `addMediaToAlbumItem.getMediaType()`
  - `blur_hash`: `addMediaToAlbumItem.getBlurHash()`
  - `preview_url`: `addMediaToAlbumItem.getPreviewUrl()`
- Gson-serialized: `(JsonElement) jsonArray`
- Body source:
```java
public final byte[] getBody() {
        JsonArray jsonArray = new JsonArray();
        Gson gson = GsonHelper.getInstance().getGson();
        for (AddMediaToAlbumItem addMediaToAlbumItem : this.addMediaToAlbumItems) {
            JsonObject jsonObject = new JsonObject();
            jsonObject.addProperty("media_source", addMediaToAlbumItem.getSource());
            jsonObject.addProperty("media_url", addMediaToAlbumItem.getUploadedUrl());
            jsonObject.addProperty("media_type", addMediaToAlbumItem.getMediaType());
            String blurHash = addMediaToAlbumItem.getBlurHash();
            if (blurHash != null && blurHash.length() > 0) {
                jsonObject.addProperty("blur_hash", addMediaToAlbumItem.getBlurHash());
            }
            if (addMediaToAlbumItem.getPreviewUrl().length() > 0) {
                jsonObject.addProperty("preview_url", addMediaToAlbumItem.getPreviewUrl());
            }
            jsonArray.add(jsonObject);
        }
        byte[] bytes = gson.toJson((JsonElement) jsonArray).getBytes(Charsets.UTF_8);
        bytes.getClass();
        return bytes;
    }
```

#### PostAlbumCreateRequest

- File: `com/groupme/android/album/request/PostAlbumCreateRequest.java`
- Extends: `BaseCorrelatedAuthenticationRequest`
- Response model(s): `AlbumDetailsResponse`
- Method: `POST`
- URL: `https://api.groupme.com/v3/conversations/{var}/albums/create`
- JSON fields:
  - `title`: `this.name`
- Gson-serialized: `(JsonElement) jsonObject`
- Body source:
```java
public final byte[] getBody() {
        JsonObject jsonObject = new JsonObject();
        jsonObject.addProperty("title", this.name);
        byte[] bytes = GsonHelper.getInstance().getGson().toJson((JsonElement) jsonObject).getBytes(Charsets.UTF_8);
        bytes.getClass();
        return bytes;
    }
```

#### PostAlbumMediaViewCountRequest

- File: `com/groupme/android/album/request/PostAlbumMediaViewCountRequest.java`
- Extends: `BaseCorrelatedAuthenticationRequest`
- Response model(s): `Unit`
- Method: `PUT`
- URL: `https://api.groupme.com/v3/conversations/{var}/albums/media/update?album_id={var}`
- JSON fields:
  - `media_url`: `this.mediaURL`
  - `views`: `(Number) 1`
- Gson-serialized: `(JsonElement) jsonArray`
- Body source:
```java
public final byte[] getBody() {
        JsonArray jsonArray = new JsonArray();
        JsonObject jsonObject = new JsonObject();
        jsonObject.addProperty("media_url", this.mediaURL);
        jsonObject.addProperty((Number) 1, VIEWS);
        jsonArray.add(jsonObject);
        byte[] bytes = GsonHelper.getInstance().getGson().toJson((JsonElement) jsonArray).getBytes(Charsets.UTF_8);
        bytes.getClass();
        return bytes;
    }
```

#### UpdateAlbumRequest

- File: `com/groupme/android/album/request/UpdateAlbumRequest.java`
- Extends: `BaseCorrelatedAuthenticationRequest`
- Response model(s): `AlbumDetailsResponse`
- Method: `PUT`
- URL: `https://api.groupme.com/v3/conversations/{var}/albums/update`
- Query params: `album_id`
- JSON fields:
  - `title`: `this.albumTitle`
  - `cover_image_url`: `this.albumCoverImageURL`
- Gson-serialized: `(JsonElement) jsonObject`
- Body source:
```java
public final byte[] getBody() {
        JsonObject jsonObject = new JsonObject();
        if (!TextUtils.isEmpty(this.albumTitle)) {
            jsonObject.addProperty("title", this.albumTitle);
        }
        if (!TextUtils.isEmpty(this.albumCoverImageURL)) {
            jsonObject.addProperty("cover_image_url", this.albumCoverImageURL);
        }
        byte[] bytes = GsonHelper.getInstance().getGson().toJson((JsonElement) jsonObject).getBytes(Charsets.UTF_8);
        bytes.getClass();
        return bytes;
    }
```


### Area: api (2)

#### RecapNotificationPayload

- File: `com/groupme/api/RecapNotificationPayload.java`
- Body source:
```java
public final String getBody() {
            return this.body;
        }
```

#### SportsEventTimelineEntry

- File: `com/groupme/api/SportsEventTimelineEntry.java`
- Body source:
```java
public final String getBody() {
        return this.body;
    }
```


### Area: calling (8)

#### CallDisconnectRequest

- File: `com/groupme/android/calling/request/CallDisconnectRequest.java`
- Extends: `BaseAuthenticationRequestWithRetry`
- Method: `POST`
- URL: `https://api.groupme.com/v1/conversations/{var}/call/disconnect`
- JSON fields:
  - `meeting_type`: `CallType.Companion.toStringValue(type)`
  - `meeting_id`: `this.callDetails.getCallId()`
- Gson-serialized: `(JsonElement) jsonObject`
- Body source:
```java
public final byte[] getBody() {
        Gson gson = GsonHelper.getInstance().getGson();
        JsonObject jsonObject = new JsonObject();
        CallType.Companion companion = CallType.INSTANCE;
        CallType type = this.callDetails.getType();
        companion.getClass();
        jsonObject.addProperty(CallingConstantsKt.MEETING_TYPE_REQUEST_BODY_KEY, CallType.Companion.toStringValue(type));
        jsonObject.addProperty(CallingConstantsKt.MEETING_ID_REQUEST_BODY_KEY, this.callDetails.getCallId());
        byte[] bytes = gson.toJson((JsonElement) jsonObject).getBytes(Charsets.UTF_8);
        bytes.getClass();
        return bytes;
    }
```

#### CallHeartbeatRequest

- File: `com/groupme/android/calling/request/CallHeartbeatRequest.java`
- Extends: `BaseAuthenticationRequestWithRetry`
- Method: `PUT`
- URL: `https://api.groupme.com/v1/conversations/{var}/call/heartbeat`
- JSON fields:
  - `meeting_type`: `CallType.Companion.toStringValue(type)`
  - `meeting_id`: `this.callDetails.getCallId()`
- Gson-serialized: `(JsonElement) jsonObject`
- Body source:
```java
public final byte[] getBody() {
        Gson gson = GsonHelper.getInstance().getGson();
        JsonObject jsonObject = new JsonObject();
        CallType.Companion companion = CallType.INSTANCE;
        CallType type = this.callDetails.getType();
        companion.getClass();
        jsonObject.addProperty(CallingConstantsKt.MEETING_TYPE_REQUEST_BODY_KEY, CallType.Companion.toStringValue(type));
        jsonObject.addProperty(CallingConstantsKt.MEETING_ID_REQUEST_BODY_KEY, this.callDetails.getCallId());
        byte[] bytes = gson.toJson((JsonElement) jsonObject).getBytes(Charsets.UTF_8);
        bytes.getClass();
        return bytes;
    }
```

#### CallRefreshTokenRequest

- File: `com/groupme/android/calling/request/CallRefreshTokenRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `CallRefreshToken`
- Method: `POST`
- URL: `https://api.groupme.com/v1/conversations/{var}/call/token/refresh`
- Request body: none observed

#### DMCallDisconnectRequest

- File: `com/groupme/android/calling/request/DMCallDisconnectRequest.java`
- Extends: `BaseAuthenticationRequestWithRetry`
- Method: `POST`
- URL: `https://api.groupme.com/v1/call/disconnect`
- JSON fields:
  - `callee_user_id`: `this.calleeUserId`
- Gson-serialized: `(JsonElement) jsonObject`
- Body source:
```java
public final byte[] getBody() {
        Gson gson = GsonHelper.getInstance().getGson();
        JsonObject jsonObject = new JsonObject();
        jsonObject.addProperty(CallingConstantsKt.DM_CALLEE_USER_ID_REQUEST_BODY_KEY, this.calleeUserId);
        byte[] bytes = gson.toJson((JsonElement) jsonObject).getBytes(Charsets.UTF_8);
        bytes.getClass();
        return bytes;
    }
```

#### GetACSIdentitiesRequest

- File: `com/groupme/android/calling/request/GetACSIdentitiesRequest.java`
- Extends: `BaseAuthenticationRequestWithRetry`
- Response model(s): `ACSUserMapResponse`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/calling/ui/presentationlogic/CallingViewModel.java`; method=`GET`; url=https://api.groupme.com/v1/conversations/{var}/identities

#### GetCallDetailsRequest

- File: `com/groupme/android/calling/request/GetCallDetailsRequest.java`
- Extends: `BaseAuthenticationRequestWithRetry`
- Response model(s): `CallDetails`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/calling/repository/CallingRepository.java`; method=`GET`; url=https://api.groupme.com/v3/conversations/{var}/call

#### GetDMCallDetailsRequest

- File: `com/groupme/android/calling/request/GetDMCallDetailsRequest.java`
- Extends: `BaseAuthenticationRequestWithRetry`
- Response model(s): `DMCallDetails`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/calling/repository/CallingRepository.java`; method=`GET`; url=https://api.groupme.com/v1/identity/lookup?user_id={var}

#### GetEventCallDetailsRequest

- File: `com/groupme/android/calling/request/GetEventCallDetailsRequest.java`
- Extends: `BaseAuthenticationRequestWithRetry`
- Response model(s): `CallDetails`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/calling/repository/CallingRepository.java`; method=`GET`; url=https://api.groupme.com/v2/conversations/{var}/call/{var}/event


### Area: change_password (1)

#### ChangePasswordRequest

- File: `com/groupme/android/change_password/ChangePasswordRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `MfaChannelEnvelope`
- Method: `POST`
- URL: `https://api.groupme.com/v3/users/password`
- JSON fields:
  - `password_current`: `this.mCurrentPassword`
  - `password`: `this.mNewPassword`
- Body source:
```java
public final byte[] getBody() {
        JsonObject jsonObject = new JsonObject();
        jsonObject.addProperty(KEY_CURRENT_PASSWORD, this.mCurrentPassword);
        jsonObject.addProperty("password", this.mNewPassword);
        return jsonObject.toString().getBytes();
    }
```


### Area: coco (3)

#### CreateCocoSummaryRequest

- File: `com/groupme/android/coco/CreateCocoSummaryRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `POST`
- URL: `https://api.groupme.com/v3/messages/{var}/draft`
- Endpoint builders: `Endpoints.Chats.getCocoSummarizationUrl(`
- JSON fields:
  - `type`: `chat_summary`
  - `last_read_message_id`: `this.lastReadMessageId`
  - `locale`: `Locale.getDefault().toLanguageTag()`
  - `time_zone`: `TimeZone.getDefault().getID()`
  - `attachments`: `jsonArray`
- Gson-serialized: `(JsonElement) jsonObject`
- Body source:
```java
public final byte[] getBody() {
        Gson gson = GsonHelper.getInstance().getGson();
        JsonObject jsonObject = new JsonObject();
        JsonObject jsonObject2 = new JsonObject();
        JsonArray jsonArray = new JsonArray();
        JsonObject jsonObject3 = new JsonObject();
        jsonObject3.addProperty("type", "chat_summary");
        jsonObject3.addProperty("last_read_message_id", this.lastReadMessageId);
        jsonArray.add(jsonObject3);
        jsonObject2.add(jsonArray, "attachments");
        jsonObject.add(jsonObject2, AbuseReportUtils.ENTRY_MESSAGE);
        jsonObject.addProperty("locale", Locale.getDefault().toLanguageTag());
        jsonObject.addProperty("time_zone", TimeZone.getDefault().getID());
        byte[] bytes = gson.toJson((JsonElement) jsonObject).getBytes(Charsets.UTF_8);
        bytes.getClass();
        return bytes;
    }
```

#### DeleteCocoSummaryRequest

- File: `com/groupme/android/coco/DeleteCocoSummaryRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/coco/CocoSummarizationViewModel.java`; method=`DELETE`; url=https://api.groupme.com/v3/messages/{var}/draft

#### GetCocoSummaryRequest

- File: `com/groupme/android/coco/GetCocoSummaryRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `DraftMessageResponse.Message`, `DraftMessageResponse.GetSummaryResponse`
- Method: `GET`
- URL: `https://api.groupme.com/v3/messages/{var}/draft`
- Endpoint builders: `Endpoints.Chats.getCocoSummarizationUrl(`


### Area: contactranking (7)

#### BatchWaveContactsRequest

- File: `com/groupme/android/contactranking/requests/BatchWaveContactsRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `BatchWaveResponse`, `BatchWaveResponse.Envelope`
- Method: `POST`
- URL: `https://api.groupme.com/v4/contacts/waves/batch`
- Gson-serialized: `MapsKt.mapOf(new Pair[]{new Pair("candidate_ids", this.candidateIds), new Pair("intent", this.intent.getValue()), new Pair("weight_version", this.weightVersion)})`
- Body source:
```java
public final byte[] getBody() {
        byte[] bytes = GsonHelper.getInstance().getGson().toJson(MapsKt.mapOf(new Pair[]{new Pair("candidate_ids", this.candidateIds), new Pair("intent", this.intent.getValue()), new Pair("weight_version", this.weightVersion)})).getBytes(Charsets.UTF_8);
        bytes.getClass();
        return bytes;
    }
```

#### DeleteSyncedContactsRequest

- File: `com/groupme/android/contactranking/requests/DeleteSyncedContactsRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `Unit`
- Method: `DELETE`
- URL: `https://api.groupme.com/v4/contacts/sync`
- Request body: none observed

#### DismissSuggestionRequest

- File: `com/groupme/android/contactranking/requests/DismissSuggestionRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `Unit`
- Method: `POST`
- URL: `https://api.groupme.com/v4/contacts/suggestions/{var}/dismiss`
- Gson-serialized: `MapsKt.mapOf(new Pair[]{new Pair("intent", this.intent.getValue()), new Pair("weight_version", this.weightVersion)})`
- Body source:
```java
public final byte[] getBody() {
        byte[] bytes = GsonHelper.getInstance().getGson().toJson(MapsKt.mapOf(new Pair[]{new Pair("intent", this.intent.getValue()), new Pair("weight_version", this.weightVersion)})).getBytes(Charsets.UTF_8);
        bytes.getClass();
        return bytes;
    }
```

#### GetContactSuggestionsRequest

- File: `com/groupme/android/contactranking/requests/GetContactSuggestionsRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `ContactSuggestionsResponse`, `ContactSuggestionsResponse.Envelope`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/contactranking/ContactRankingRepository.java`; method=`GET`; url=https://api.groupme.com/v4/contacts/suggestions; nearby path fragments: `https://`, `/contacts/suggestions`

#### RecordImpressionRequest

- File: `com/groupme/android/contactranking/requests/RecordImpressionRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `Unit`
- Method: `POST`
- URL: `https://api.groupme.com/v4/contacts/suggestions/{var}/impression`
- Gson-serialized: `MapsKt.mapOf(new Pair[]{new Pair("intent", this.intent.getValue()), new Pair("weight_version", this.weightVersion), new Pair(OnboardFragment.ARG_POSITION, Integer.valueOf(this.position))})`
- Body source:
```java
public final byte[] getBody() {
        byte[] bytes = GsonHelper.getInstance().getGson().toJson(MapsKt.mapOf(new Pair[]{new Pair("intent", this.intent.getValue()), new Pair("weight_version", this.weightVersion), new Pair(OnboardFragment.ARG_POSITION, Integer.valueOf(this.position))})).getBytes(Charsets.UTF_8);
        bytes.getClass();
        return bytes;
    }
```

#### SyncContactsRequest

- File: `com/groupme/android/contactranking/requests/SyncContactsRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `SyncContactsResponse`, `SyncContactsResponse.Envelope`
- Method: `POST`
- URL: `https://api.groupme.com/v4/contacts/sync`
- Gson-serialized: `this.payload`
- Body source:
```java
public final byte[] getBody() {
        byte[] bytes = GsonHelper.getInstance().getGson().toJson(this.payload).getBytes(Charsets.UTF_8);
        bytes.getClass();
        return bytes;
    }
```

#### WaveContactRequest

- File: `com/groupme/android/contactranking/requests/WaveContactRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `WaveResponse`, `WaveResponse.Envelope`
- Method: `POST`
- URL: `https://api.groupme.com/v4/contacts/suggestions/{var}/wave`
- Gson-serialized: `MapsKt.mapOf(new Pair[]{new Pair("intent", this.intent.getValue()), new Pair("weight_version", this.weightVersion)})`
- Body source:
```java
public final byte[] getBody() {
        byte[] bytes = GsonHelper.getInstance().getGson().toJson(MapsKt.mapOf(new Pair[]{new Pair("intent", this.intent.getValue()), new Pair("weight_version", this.weightVersion)})).getBytes(Charsets.UTF_8);
        bytes.getClass();
        return bytes;
    }
```


### Area: copilot (11)

#### AnswerCardImpressionRequest

- File: `com/groupme/android/copilot/cards/AnswerCardImpressionRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `POST`
- URL: `https://api.groupme.com/v1/copilot/card-impression`
- JSON fields:
  - `cardId`: `this.cardId`
  - `cardType`: `this.cardType`
  - `conversationId`: `this.conversationId`
  - `messageId`: `this.messageId`
- Gson-serialized: `(JsonElement) jsonObject`
- Body source:
```java
public final byte[] getBody() {
        Gson gson = GsonHelper.getInstance().getGson();
        JsonObject jsonObject = new JsonObject();
        jsonObject.addProperty("cardId", this.cardId);
        jsonObject.addProperty("cardType", this.cardType);
        jsonObject.addProperty(GroupMeLinkInlineContent.MATCHER_CONVERSATION_ID, this.conversationId);
        jsonObject.addProperty("messageId", this.messageId);
        byte[] bytes = gson.toJson((JsonElement) jsonObject).getBytes(Charsets.UTF_8);
        bytes.getClass();
        return bytes;
    }
```

#### CreateCopilotSessionRequest

- File: `com/groupme/android/copilot/askcopilot/request/CreateCopilotSessionRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `CreateSessionResponse`
- Method: `POST`
- URL: `https://api.groupme.com/v1/copilot/sessions`
- JSON fields:
  - `conversationId`: `this.conversationId`
  - `sourceMessageId`: `this.sourceMessageId`
  - `timeZone`: `TimeZone.getDefault().getID()`
  - `locale`: `Locale.getDefault().toLanguageTag()`
  - `sourceMessageText`: `this.sourceMessageText`
  - `type`: `image`
  - `url`: `str2`
  - `sourceMessageAttachments`: `jsonArray`
- Gson-serialized: `(JsonElement) jsonObject`
- Body source:
```java
public final byte[] getBody() {
        Gson gson = GsonHelper.getInstance().getGson();
        JsonObject jsonObject = new JsonObject();
        jsonObject.addProperty(GroupMeLinkInlineContent.MATCHER_CONVERSATION_ID, this.conversationId);
        jsonObject.addProperty("sourceMessageId", this.sourceMessageId);
        jsonObject.addProperty("timeZone", TimeZone.getDefault().getID());
        jsonObject.addProperty("locale", Locale.getDefault().toLanguageTag());
        String str = this.sourceMessageText;
        if (str != null && str.length() != 0) {
            jsonObject.addProperty("sourceMessageText", this.sourceMessageText);
        }
        List<String> list = this.sourceMessageAttachments;
        if (list != null && !list.isEmpty()) {
            JsonArray jsonArray = new JsonArray();
            for (String str2 : this.sourceMessageAttachments) {
                JsonObject jsonObject2 = new JsonObject();
                jsonObject2.addProperty("type", "image");
                jsonObject2.addProperty(EventLinkBottomSheetFragment.RESULT_URL, str2);
                jsonArray.add(jsonObject2);
            }
            jsonObject.add(jsonArray, "sourceMessageAttachments");
        }
        byte[] bytes = gson.toJson((JsonElement) jsonObject).getBytes(Charsets.UTF_8);
        bytes.getClass();
        return bytes;
    }
```

#### DeleteCopilotSessionRequest

- File: `com/groupme/android/copilot/askcopilot/request/DeleteCopilotSessionRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `DELETE`
- URL: `https://api.groupme.com/v1/copilot/sessions`
- Request body: none observed

#### GetPromptSuggestionsRequest

- File: `com/groupme/android/copilot/GetPromptSuggestionsRequest.java`
- Extends: `AssetRequest`
- Inherits: `AssetRequest` (method/URL from base class constructor)
- Response model(s): `List<? extends PromptSuggestion>`
- Method: `GET`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/p007util/GroupMeAssetManager.java`; url=https://cdn.groupme.com/assets/copilot-hints/copilot-hints.{var}.json?version={var}; nearby path fragments: `https://`, `/assets/copilot-hints/copilot-hints.`

#### GetStyleSuggestionsRequest

- File: `com/groupme/android/copilot/GetStyleSuggestionsRequest.java`
- Extends: `AssetRequest`
- Inherits: `AssetRequest` (method/URL from base class constructor)
- Response model(s): `List<? extends ImageStyleRemixSuggestion>`
- Method: `GET`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/p007util/GroupMeAssetManager.java`; url=https://cdn.groupme.com/assets/image-remix/image-remix.{var}.json?version={var}; nearby path fragments: `https://`, `/assets/image-remix/image-remix.`

#### LeaderboardFetchRequest

- File: `com/groupme/android/copilot/cards/leaderboard/LeaderboardFetchRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `LeaderboardResponse`, `LeaderboardResponseEnvelope`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/copilot/cards/leaderboard/LeaderboardRepository.java`; method=`GET`; url=https://api.groupme.com/v1/copilot/study-sets/{var}/leaderboard

#### ScoreReportRequest

- File: `com/groupme/android/copilot/cards/leaderboard/ScoreReportRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `ScoreResponse`, `ScoreResponseEnvelope`
- Method: `POST`
- URL: `https://api.groupme.com/v1/copilot/study-sets/{var}/score`
- JSON fields:
  - `groupId`: `scoreReportParams.getGroupId()`
  - `recipientId`: `this.params.getRecipientId()`
  - `messageId`: `messageId`
  - `cardType`: `this.params.getCardType()`
  - `title`: `this.params.getTitle()`
  - `correct`: `Integer.valueOf(this.params.getCorrect())`
  - `total`: `Integer.valueOf(this.params.getTotal())`
  - `score`: `jsonObject2`
- Gson-serialized: `(JsonElement) jsonObject`
- Body source:
```java
public final byte[] getBody() {
        Gson gson = GsonHelper.getInstance().getGson();
        JsonObject jsonObject = new JsonObject();
        String groupId = this.params.getGroupId();
        ScoreReportParams scoreReportParams = this.params;
        if (groupId != null) {
            jsonObject.addProperty("groupId", scoreReportParams.getGroupId());
        } else if (scoreReportParams.getRecipientId() != null) {
            jsonObject.addProperty("recipientId", this.params.getRecipientId());
        }
        String messageId = this.params.getMessageId();
        if (messageId != null) {
            jsonObject.addProperty("messageId", messageId);
        }
        jsonObject.addProperty("cardType", this.params.getCardType());
        jsonObject.addProperty("title", this.params.getTitle());
        JsonObject jsonObject2 = new JsonObject();
        jsonObject2.addProperty(Integer.valueOf(this.params.getCorrect()), "correct");
        jsonObject2.addProperty(Integer.valueOf(this.params.getTotal()), "total");
        jsonObject.add(jsonObject2, "score");
        byte[] bytes = gson.toJson((JsonElement) jsonObject).getBytes(Charsets.UTF_8);
        bytes.getClass();
        return bytes;
    }
```

#### SendCopilotMessageRequest

- File: `com/groupme/android/copilot/askcopilot/request/SendCopilotMessageRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `SendMessageResponse`
- Method: `POST`
- URL: `https://api.groupme.com/v1/copilot/sessions`
- JSON fields:
  - `text`: `this.text`
  - `type`: `image`
  - `url`: `str2`
  - `attachments`: `jsonArray`
- Gson-serialized: `(JsonElement) jsonObject`
- Body source:
```java
public final byte[] getBody() {
        Gson gson = GsonHelper.getInstance().getGson();
        JsonObject jsonObject = new JsonObject();
        String str = this.text;
        if (str != null && str.length() != 0) {
            jsonObject.addProperty("text", this.text);
        }
        List<String> list = this.attachments;
        if (list != null && !list.isEmpty()) {
            JsonArray jsonArray = new JsonArray();
            for (String str2 : this.attachments) {
                JsonObject jsonObject2 = new JsonObject();
                jsonObject2.addProperty("type", "image");
                jsonObject2.addProperty(EventLinkBottomSheetFragment.RESULT_URL, str2);
                jsonArray.add(jsonObject2);
            }
            jsonObject.add(jsonArray, "attachments");
        }
        byte[] bytes = gson.toJson((JsonElement) jsonObject).getBytes(Charsets.UTF_8);
        bytes.getClass();
        return bytes;
    }
```

#### ShareCardRequest

- File: `com/groupme/android/copilot/cards/share/ShareCardRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `POST`
- URL: `https://api.groupme.com/v3/groups/{var}/messages`
- Endpoint builders: `Endpoints.Messages.postUrl(`
- JSON fields:
  - `type`: `Message.Attachment.TYPE_COPILOT_CARD`
  - `card_type`: `this.attachment.card_type`
  - `card_id`: `this.attachment.card_id`
  - `state`: `ready`
  - `title`: `this.attachment.title`
  - `source_user_id`: `userId`
  - `source_user_name`: `userName`
  - `source_guid`: `UUID.randomUUID().toString()`
  - `text`: `strM`
  - `recipient_id`: `this.conversationId`
  - `payload`: `gson.toJsonTree(this.attachment.payload)`
  - `source_score`: `gson.toJsonTree(copilotCardScore)`
  - `attachments`: `jsonArray`
  - `direct_message`: `jsonObject2`
- Gson-serialized: `(JsonElement) jsonObject3`
- Body source:
```java
public final byte[] getBody() {
        String strM;
        Gson gson = GsonHelper.getInstance().getGson();
        String userId = AccountUtils.getUserId(getContext());
        String userName = AccountUtils.getUserName(getContext());
        JsonObject jsonObject = new JsonObject();
        jsonObject.addProperty("type", Message.Attachment.TYPE_COPILOT_CARD);
        jsonObject.addProperty("card_type", this.attachment.card_type);
        jsonObject.addProperty("card_id", this.attachment.card_id);
        jsonObject.addProperty("state", "ready");
        jsonObject.addProperty("title", this.attachment.title);
        jsonObject.add(gson.toJsonTree(this.attachment.payload), "payload");
        jsonObject.addProperty("source_user_id", userId);
        jsonObject.addProperty("source_user_name", userName);
        CopilotCardScore copilotCardScore = this.score;
        if (copilotCardScore != null) {
            jsonObject.add(gson.toJsonTree(copilotCardScore), "source_score");
        }
        JsonArray jsonArray = new JsonArray();
        jsonArray.add(jsonObject);
        String str = this.attachment.card_type;
        if (Intrinsics.areEqual(str, CopilotCardPayload.TYPE_QUIZ)) {
            CopilotCardScore copilotCardScore2 = this.score;
            strM = copilotCardScore2 != null ? IntIntPair$.ExternalSyntheticOutline0.m(copilotCardScore2.getCorrect(), this.score.getTotal(), "I scored ", "/", "! Can you beat me?") : "Can you beat me?";
        } else {
            strM = Intrinsics.areEqual(str, CopilotCardPayload.TYPE_FLASHCARD) ? "Study with me?" : "Check this out!";
        }
        JsonObject jsonObject2 = new JsonObject();
        jsonObject2.addProperty("source_guid", UUID.randomUUID().toString());
        jsonObject2.addProperty("text", strM);
        jsonObject2.add(jsonArray, "attachments");
        JsonObject jsonObject3 = new JsonObject();
        if (this.conversationType == 0) {
            jsonObject3.add(jsonObject2, AbuseReportUtils.ENTRY_MESSAGE);
        } else {
            jsonObject2.addProperty("recipient_id", this.conversationId);
            jsonObject3.add(jsonObject2, "direct_message");
        }
        byte[] bytes = gson.toJson((JsonElement) jsonObject3).getBytes(Charsets.UTF_8);
        bytes.getClass();
        return bytes;
    }
```

#### ShareRequest

- File: `com/groupme/android/copilot/askcopilot/request/ShareRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `POST`
- URL: `https://api.groupme.com/v1/copilot/sessions`
- JSON fields:
  - `conversationId`: `this.conversationId`
  - `copilotMessageId`: `this.copilotMessageId`
  - `partId`: `this.partId`
  - `text`: `this.text`
- Gson-serialized: `(JsonElement) jsonObject`
- Body source:
```java
public final byte[] getBody() {
        Gson gson = GsonHelper.getInstance().getGson();
        JsonObject jsonObject = new JsonObject();
        jsonObject.addProperty(GroupMeLinkInlineContent.MATCHER_CONVERSATION_ID, this.conversationId);
        jsonObject.addProperty("copilotMessageId", this.copilotMessageId);
        jsonObject.addProperty("partId", this.partId);
        jsonObject.addProperty("text", this.text);
        byte[] bytes = gson.toJson((JsonElement) jsonObject).getBytes(Charsets.UTF_8);
        bytes.getClass();
        return bytes;
    }
```

#### SubmitFeedbackRequest

- File: `com/groupme/android/copilot/askcopilot/request/SubmitFeedbackRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `POST`
- URL: `https://api.groupme.com/v1/copilot/sessions`
- JSON fields:
  - `messageId`: `this.messageId`
  - `partId`: `this.partId`
  - `reaction`: `this.reaction.getValue()`
- Gson-serialized: `(JsonElement) jsonObject`
- Body source:
```java
public final byte[] getBody() {
        Gson gson = GsonHelper.getInstance().getGson();
        JsonObject jsonObject = new JsonObject();
        jsonObject.addProperty("messageId", this.messageId);
        jsonObject.addProperty("partId", this.partId);
        jsonObject.addProperty(GroupMeContract.MessageReactionColumns.REACTION, this.reaction.getValue());
        byte[] bytes = gson.toJson((JsonElement) jsonObject).getBytes(Charsets.UTF_8);
        bytes.getClass();
        return bytes;
    }
```


### Area: document (1)

#### DocumentMetadataRequest

- File: `com/groupme/android/document/DocumentMetadataRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `GET`
- URL: `https://file.https://api.groupme.com/v1/{var}/fileData/{var}`
- Gson-serialized: `singleResponse2.file_data`


### Area: event (15)

#### DeleteRSVPRequest

- File: `com/groupme/android/event/request/DeleteRSVPRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `Event`, `Event.SingleResponse`
- Method: `DELETE`
- URL: `https://api.groupme.com/v3/conversations/{var}/events/rsvp/delete?event_id={var}`
- Gson-serialized: `new DeleteRSVPRequestBody(Boolean.TRUE)`
- Body source:
```java
public final byte[] getBody() {
        return (byte[]) this.requestBodyBytes.getValue();
    }
```

#### EventCreateRequest

- File: `com/groupme/android/event/request/EventCreateRequest.java`
- Extends: `BaseCorrelatedAuthenticationRequest`
- Response model(s): `Event.SingleResponse`
- Method: `POST`
- URL: `https://api.groupme.com/v3/conversations/{var}/events/create`
- Gson-serialized: `this.mMessage.getEvent()`; `event`
- Body source:
```java
public final byte[] getBody() {
        if (this.mMessage.getEvent().image_url != null) {
            MessageUtils.saveMessage(getContext(), this.mMessage.getConversationType(), this.mMessage.getConversationId(), this.mMessage.toContentValues());
            ConversationUtils.notifyChanges(getContext(), this.mMessage.getConversationId());
        }
        if (TextUtils.equals(this.mMessage.getEvent().visibility, Event.CampusEventVisibility.HIDDEN.getValue())) {
            this.mMessage.getEvent().visibility = null;
        }
        if (this.mMessage.getEvent().album != null && TextUtils.isEmpty(this.mMessage.getEvent().album.title)) {
            this.mMessage.getEvent().album.title = this.mMessage.getEvent().name;
        }
        String json = sGon.toJson(this.mMessage.getEvent());
        LogUtils.d(json);
        byte[] bytes = json.getBytes();
        UUID uuid = this.mScenarioId;
        if (uuid != null) {
            TelemetryProvider.sScenarioManagerInstance.addScenarioStep(uuid, "Event Create API Invoked", ScenarioEvent.StepStatus.OK, (HashMap) null);
        }
        AttachmentEvent.setServerSendingStartTime(this.mMessage.getSourceGuid());
        return bytes;
    }
```

#### EventDeleteRequest

- File: `com/groupme/android/event/request/EventDeleteRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `DELETE`
- URL: `{var}`
- Endpoint builders: `Endpoints.Events.deleteUrl(`
- Request body: none observed
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/event/repository/EventRepository.java`

#### EventUpdateRequest

- File: `com/groupme/android/event/request/EventUpdateRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `Event.SingleResponse`
- Method: `POST`
- URL: `https://api.groupme.com/v3/conversations/{var}/events/update?event_id={var}`
- Endpoint builders: `Endpoints.Events.updateUrl(`
- JSON fields:
  - `image_url`: `this.mUpdatedEvent.image_url`
  - `image_url`: ``
  - `name`: `this.mUpdatedEvent.name`
  - `description`: `this.mUpdatedEvent.description`
  - `timezone`: `this.mUpdatedEvent.timezone`
  - `is_all_day`: `this.mUpdatedEvent.is_all_day`
  - `start_at`: `this.mUpdatedEvent.start_at`
  - `end_at_set`: `this.mUpdatedEvent.end_at_set`
  - `end_at`: `this.mUpdatedEvent.end_at`
  - `rsvp_deadline`: ``
  - `rsvp_deadline`: `str4`
  - `lat`: `this.mUpdatedEvent.location.lat`
  - `lng`: `this.mUpdatedEvent.location.lng`
  - `name`: `this.mUpdatedEvent.location.name`
  - `scheduled_call`: `bool3`
  - `visibility`: `this.mUpdatedEvent.visibility`
  - `title`: `event3.name`
  - `title`: `event3.album.title`
  - `location`: `new JsonObject()`
  - `location`: `jsonObject2`
  - `album`: `jsonObject3`
- Body source:
```java
public final byte[] getBody() {
        String str;
        String str2;
        Double d;
        Double d2;
        JsonObject jsonObject = new JsonObject();
        String str3 = this.mUpdatedEvent.image_url;
        AttachmentEvent.AttachmentCalendarField attachmentCalendarField = AttachmentEvent.AttachmentCalendarField.Photo;
        if (str3 != null && !str3.equals(this.mOriginalEvent.image_url)) {
            jsonObject.addProperty("image_url", this.mUpdatedEvent.image_url);
            AttachmentEvent attachmentEvent = this.mAttachmentEvent;
            AttachmentEvent.AttachmentCalendarPhoto attachmentCalendarPhoto = this.mEventAnalyticsWrapper.getAttachmentCalendarPhoto();
            attachmentEvent.getClass();
            attachmentEvent.addValue(attachmentCalendarPhoto.mValue, "Attachment Calendar Photo");
            addCalendarField(attachmentCalendarField);
        } else if (this.mOriginalEvent.image_url != null && this.mUpdatedEvent.image_url == null) {
            jsonObject.addProperty("image_url", "");
            AttachmentEvent attachmentEvent2 = this.mAttachmentEvent;
            attachmentEvent2.getClass();
            attachmentEvent2.addValue("Not Set", "Attachment Calendar Photo");
            addCalendarField(attachmentCalendarField);
        }
        if (!this.mOriginalEvent.name.equals(this.mUpdatedEvent.name)) {
            jsonObject.addProperty("name", this.mUpdatedEvent.name);
            addCalendarField(AttachmentEvent.AttachmentCalendarField.Name);
        }
        if (!TextUtils.equals(this.mOriginalEvent.description, this.mUpdatedEvent.description)) {
            jsonObject.addProperty("description", this.mUpdatedEvent.description);
            addCalendarField(AttachmentEvent.AttachmentCalendarField.Description);
        }
        if (!this.mUpdatedEvent.end_at_set.booleanValue()) {
            this.mUpdatedEvent.end_at = "";
        }
        Event event = this.mOriginalEvent;
        Boolean bool = event.is_all_day;
        Event event2 = this.mUpdatedEvent;
        if (bool != event2.is_all_day || !event.start_at.equals(event2.start_at) || !this.mOriginalEvent.end_at.equals(this.mUpdatedEvent.end_at) || !this.mOriginalEvent.end_at_set.equals(this.mUpdatedEvent.end_at_set)) {
            jsonObject.addProperty(GroupMeContract.EventColumns.TIMEZONE, this.mUpdatedEvent.timezone);
            jsonObject.addProperty(GroupMeContract.EventColumns.IS_ALL_DAY, this.mUpdatedEvent.is_all_day);
            jsonObject.addProperty(GroupMeContract.EventColumns.START_AT, this.mUpdatedEvent.start_at);
            jsonObject.addProperty("end_at_set", this.mUpdatedEvent.end_at_set);
            if (this.mUpdatedEvent.end_at_set.booleanValue()) {
                jsonObject.addProperty(GroupMeContract.EventColumns.END_AT, this.mUpdatedEvent.end_at);
            }
            if (this.mOriginalEvent.is_all_day != this.mUpdatedEvent.is_all_day) {
                addCalendarField(AttachmentEvent.AttachmentCalendarField.AllDay);
            }
            if (!this.mOriginalEvent.start_at.equals(this.mUpdatedEvent.start_at)) {
                addCalendarField(AttachmentEvent.AttachmentCalendarField.StartTime);
            }
            if (!this.mOriginalEvent.end_at.equals(this.mUpdatedEvent.end_at)) {
                addCalendarField(AttachmentEvent.AttachmentCalendarField.EndTime);
            }
            if (!this.mOriginalEvent.end_at_set.equals(this.mUpdatedEvent.end_at_set)) {
                addCalendarField(AttachmentEvent.AttachmentCalendarField.OptionalEndTime);
            }
        }
        if (!this.mOriginalEvent.rsvp_deadline.equals(this.mUpdatedEvent.rsvp_deadline)) {
            String str4 = this.mUpdatedEvent.rsvp_deadline;
            if (str4 == null) {
                jsonObject.addProperty(GroupMeContract.EventColumns.RSVP_DEADLINE, "");
            } else {
                jsonObject.addProperty(GroupMeContract.EventColumns.RSVP_DEADLINE, str4);
            }
            addCalendarField(AttachmentEvent.AttachmentCalendarField.RSVPDeadline);
        }
        Event.Location location = this.mOriginalEvent.location;
        if (location != null || this.mUpdatedEvent.location != null) {
            Event.Location location2 = this.mUpdatedEvent.location;
            if (location2 == null) {
                jsonObject.add(new JsonObject(), "location");
            } else if (location == null || (((str = location.name) != null && !str.equals(location2.name)) || (((str2 = this.mOriginalEvent.location.address) != null && !str2.equals(this.mUpdatedEvent.location.address)) || (((d = this.mOriginalEvent.location.lat) != null && !d.equals(this.mUpdatedEvent.location.lat)) || ((d2 = this.mOriginalEvent.location.lng) != null && !d2.equals(this.mUpdatedEvent.location.lng)))))) {
                JsonObject jsonObject2 = new JsonObject();
                jsonObject2.addProperty(PlaceTypes.ADDRESS, this.mUpdatedEvent.location.address);
                jsonObject2.addProperty(this.mUpdatedEvent.location.lat, "lat");
                jsonObject2.addProperty(this.mUpdatedEvent.location.lng, "lng");
                jsonObject2.addProperty("name", this.mUpdatedEvent.location.name);
                jsonObject.add(jsonObject2, "location");
                addCalendarField(AttachmentEvent.AttachmentCalendarField.Location);
                AttachmentEvent attachmentEvent3 = this.mAttachmentEvent;
                AttachmentEvent.AttachmentCalendarLocation attachmentCalendarLocation = this.mEventAnalyticsWrapper.getAttachmentCalendarLocation();
                attachmentEvent3.getClass();
                attachmentEvent3.addValue(attachmentCalendarLocation.mValue, "Attachment Calendar Location");
            }
        }
        int[] iArr = this.mOriginalEvent.reminders;
        if (iArr != null) {
            Arrays.sort(iArr);
        }
        int[] iArr2 = this.mUpdatedEvent.reminders;
        if (iArr2 != null) {
            Arrays.sort(iArr2);
        }
        if (!Arrays.equals(this.mOriginalEvent.reminders, this.mUpdatedEvent.reminders)) {
            JsonArray jsonArray = new JsonArray();
            int[] iArr3 = this.mUpdatedEvent.reminders;
            if (iArr3 != null) {
                for (int i : iArr3) {
                    jsonArray.add(new JsonPrimitive(Integer.valueOf(i)));
                }
            }
            jsonObject.add(jsonArray, GroupMeContract.EventColumns.REMINDERS);
            try {
                addTelemetryForReminderUpdate();
            } catch (Exception e) {
                LogUtils.e("UpdateEventRequest", "Error adding telemetry for reminder update", e);
            }
        }
        Boolean bool2 = this.mOriginalEvent.scheduled_call;
        Boolean bool3 = this.mUpdatedEvent.scheduled_call;
        if (bool2 != bool3) {
            jsonObject.addProperty(GroupMeContract.EventColumns.SCHEDULED_CALL, bool3);
            this.mAttachmentEvent.setAttachmentVideoCall(this.mUpdatedEvent.scheduled_call.booleanValue() ? AttachmentEvent.AttachmentCalendarVideoCall.Set : AttachmentEvent.AttachmentCalendarVideoCall.NotSet);
            addCalendarField(AttachmentEvent.AttachmentCalendarField.ScheduledCall);
        }
        if (!this.mOriginalEvent.visibility.equals(this.mUpdatedEvent.visibility)) {
            if (!this.mIsTopLevelEvent.booleanValue()) {
                jsonObject.addProperty("visibility", this.mUpdatedEvent.visibility);
            }
            addCalendarField(AttachmentEvent.AttachmentCalendarField.CampusVisibility);
        }
        Event.Album album = this.mOriginalEvent.album;
        if ((album == null || TextUtils.isEmpty(album.albumId)) && this.mUpdatedEvent.album != null) {
            JsonObject jsonObject3 = new JsonObject();
            boolean zIsEmpty = TextUtils.isEmpty(this.mUpdatedEvent.album.title);
            Event event3 = this.mUpdatedEvent;
            if (zIsEmpty) {
                jsonObject3.addProperty("title", event3.name);
            } else {
                jsonObject3.addProperty("title", event3.album.title);
            }
            jsonObject.add(jsonObject3, "album");
            addCalendarField(AttachmentEvent.AttachmentCalendarField.Album);
        }
        List<EventLinkPayload> list = this.mUpdatedEvent.links;
        if (list != null) {
            List<EventLinkPayload> list2 = this.mOriginalEvent.links;
            if (list2 == null) {
                list2 = Collections.EMPTY_LIST;
            }
            if (!Objects.equals(list2, list)) {
                Gson gson = GsonHelper.getInstance().getGson();
                JsonArray jsonArray2 = new JsonArray();
                Iterator<EventLinkPayload> it = list.iterator();
                while (it.hasNext()) {
                    JsonElement jsonTree = gson.toJsonTree(it.next());
                    if (jsonTree != null) {
                        jsonArray2.add(jsonTree);
                    }
                }
                jsonObject.add(jsonArray2, GroupMeContract.EventColumns.LINKS);
                addCalendarField(AttachmentEvent.AttachmentCalendarField.Links);
            }
        }
        if (!Objects.equals(this.mOriginalEvent.aesthetics, this.mUpdatedEvent.aesthetics)) {
            if (this.mUpdatedEvent.aesthetics == null) {
                jsonObject.add(new JsonObject(), GroupMeContract.EventColumns.AESTHETICS);
            } else {
                jsonObject.add(GsonHelper.getInstance().getGson().toJsonTree(this.mUpdatedEvent.aesthetics), GroupMeContract.EventColumns.AESTHETICS);
            }
        }
        AttachmentEvent attachmentEvent4 = this.mAttachmentEvent;
        attachmentEvent4.setAttachmentCalendarFields(this.mCalendarFields);
        EventAesthetics eventAesthetics = this.mUpdatedEvent.aesthetics;
        attachmentEvent4.setEventAestheticsFont(eventAesthetics == null ? null : eventAesthetics.getFont());
        attachmentEvent4.setEventLinkInfo(EventUtils.linkTypesForTelemetry(this.mUpdatedEvent));
        attachmentEvent4.addValue(Boolean.valueOf(Event.CampusEventVisibility.COMMUNITY.getValue().equals(this.mUpdatedEvent.visibility)), "Is Directory Event");
        attachmentEvent4.setAttachmentType(AttachmentEvent.AttachmentType.Event);
        attachmentEvent4.addValue(this.mEventAnalyticsWrapper.getConversationType().value, "Attachment Chat Type");
        attachmentEvent4.addValue(this.mEventAnalyticsWrapper.getConversationType().value, "Chat Type");
        attachmentEvent4.setAttachmentOperation(AttachmentEvent.AttachmentOperationType.Update);
        attachmentEvent4.addValue(this.mEventAnalyticsWrapper.getUpdatedBy().updatedBy, "Updated By");
        EventAesthetics eventAesthetics2 = this.mUpdatedEvent.aesthetics;
        String theme = eventAesthetics2 != null ? eventAesthetics2.getTheme() : null;
        EventAesthetics eventAesthetics3 = this.mUpdatedEvent.aesthetics;
        attachmentEvent4.setEventAesthetics(theme, eventAesthetics3 != null ? eventAesthetics3.getEffect() : null);
        if (!jsonObject.members.entrySet().isEmpty()) {
            return jsonObject.toString().getBytes();
        }
        if (!this.mOriginalEvent.visibility.equals(this.mUpdatedEvent.visibility) && this.mIsTopLevelEvent.booleanValue()) {
            this.mAttachmentEvent.fireAsAttachmentSelectedEvent();
        }
        cancel();
        return null;
    }
```

#### EventVisibilityUpdateRequest

- File: `com/groupme/android/event/request/EventVisibilityUpdateRequest.java`
- Extends: `BaseCorrelatedAuthenticationRequest`
- Response model(s): `Event.SingleResponse`
- Method: `POST`
- URL: `https://api.groupme.com/v3/conversations/{var}/events/update?event_id={var}`
- Endpoint builders: `Endpoints.Events.updateUrl(`
- JSON fields:
  - `visibility`: `this.visibility`
- Body source:
```java
public final byte[] getBody() {
        JsonObject jsonObject = new JsonObject();
        jsonObject.addProperty("visibility", this.visibility);
        byte[] bytes = jsonObject.toString().getBytes(Charsets.UTF_8);
        bytes.getClass();
        return bytes;
    }
```

#### GetDirectoryDetailsRequest

- File: `com/groupme/android/event/request/GetDirectoryDetailsRequest.java`
- Extends: `BaseCorrelatedAuthenticationRequest`
- Response model(s): `DirectoryDetailsResponse.DirectoryDetails`, `DirectoryDetailsResponse`
- Method: `GET`
- URL: `https://api.groupme.com/v3/directories/{var}`

#### GetEventBannerListRequest

- File: `com/groupme/android/event/request/GetEventBannerListRequest.java`
- Extends: `AssetRequest`
- Inherits: `AssetRequest` (method/URL from base class constructor)
- Response model(s): `List<? extends EventBannerList>`
- Method: `GET`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/p007util/GroupMeAssetManager.java`; url=https://cdn.groupme.com/assets/event-banners.json; nearby path fragments: `https://`, `/assets/event-banners.json`

#### GetEventCreateTemplateListRequest

- File: `com/groupme/android/event/request/GetEventCreateTemplateListRequest.java`
- Extends: `AssetRequest`
- Inherits: `AssetRequest` (method/URL from base class constructor)
- Response model(s): `List<? extends CampusEventCreateTemplateList>`
- Method: `GET`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/p007util/GroupMeAssetManager.java`; url=https://cdn.groupme.com/assets/event-templates/event-templates.{var}.json?version={var}; nearby path fragments: `https://`, `/assets/event-templates/event-templates.`

#### GetEventDetailsNonMembersRequest

- File: `com/groupme/android/event/request/GetEventDetailsNonMembersRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `EventNonMembers`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/event/viewModel/EventViewModel.java`; method=`GET`; url=https://api.groupme.com/v3/conversations/{var}/events/show?event_id={var}&membership_state=true

#### GetEventDetailsRequest

- File: `com/groupme/android/event/request/GetEventDetailsRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `Event`, `Event.SingleResponse`
- Method: `GET`
- URL: `https://api.groupme.com/v3/conversations/{var}/events/show?event_id={var}`
- Endpoint builders: `Endpoints.Events.showUrl(`

#### GetEventListRequest

- File: `com/groupme/android/event/request/GetEventListRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `Event.Response`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/event/repository/EventRepository.java`; method=`GET`

#### GetSeriesInfoRequest

- File: `com/groupme/android/event/request/GetSeriesInfoRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `SeriesInfo`, `SeriesInfo.Response`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/event/viewModel/EventViewModel.java`; method=`GET`; url=https://api.groupme.com/v3/conversations/{var}/events/series?series_id={var}; nearby path fragments: `https://`, `/conversations/`, `/events/series?series_id=`

#### JoinEventPreviewRequest

- File: `com/groupme/android/event/request/JoinEventPreviewRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `EventPreview`
- Method: `GET`
- URL: `https://api.groupme.com/v3/groups/{var}/{var}/preview/{var}`

#### PostEventAndGroupJoinRequest

- File: `com/groupme/android/event/request/PostEventAndGroupJoinRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `EventNonMembers`
- Method: `POST`
- JSON fields:
  - `response`: `this.joinQuestionResponse`
  - `answer`: `jsonObject2`
- Body source:
```java
public final byte[] getBody() {
        JsonObject jsonObject = new JsonObject();
        String str = this.joinQuestionResponse;
        if (str != null && str.length() != 0) {
            JsonObject jsonObject2 = new JsonObject();
            jsonObject2.addProperty(KEY_JOIN_QUESTION, this.joinQuestionResponse);
            jsonObject.add(jsonObject2, KEY_ANSWER);
        }
        byte[] bytes = jsonObject.toString().getBytes(Charsets.UTF_8);
        bytes.getClass();
        return bytes;
    }
```
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/group/JoinQuestionViewModel.java`; method=`GET`

#### PostRSVPRequest

- File: `com/groupme/android/event/request/PostRSVPRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `Event`, `Event.SingleResponse`
- URL: `https://api.groupme.com/v4/conversations/{var}/events/{var}/rsvp`
- URL: `https://api.groupme.com/v3/conversations/{var}/events/rsvp?event_id={var}&going={var}`
- Gson-serialized: `z4 ? new RSVPRequestBody(rSVPStatusAPI2.getValue(), Boolean.TRUE) : new RSVPRequestBody(rSVPStatusAPI2.getValue(), null)`
- Body source:
```java
public final byte[] getBody() {
        return (byte[]) this.requestBodyBytes.getValue();
    }
```
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/event/viewModel/EventViewModel.java`


### Area: findfriends (3)

#### GetBlockedUsersRequest

- File: `com/groupme/android/findfriends/friends/GetBlockedUsersRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `List<? extends String>`, `Block.BlockIndexResponse`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/findfriends/friends/BlockedUsersRepository.java`; method=`GET`; url=https://api.groupme.com/v3/blocks?user={var}

#### GetFindFriendsRequestsRequest

- File: `com/groupme/android/findfriends/requests/GetFindFriendsRequestsRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `FindFriendsRequests`, `FindFriendsRequests.Envelope`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/findfriends/FindFriendsRequestsRepository.java`; method=`GET`; url=https://api.groupme.com/v4/requests

#### GetRequestsCountRequest

- File: `com/groupme/android/findfriends/requests/GetRequestsCountRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `RequestCounts`, `RequestCountsResponse.Envelope`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/findfriends/FindFriendsRequestsRepository.java`; method=`GET`; url=https://api.groupme.com/v4/requests/count


### Area: group (99)

#### AddGroupLocationRequest

- File: `com/groupme/android/group/AddGroupLocationRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `POST`
- URL: `https://api.groupme.com/v3/groups/{var}/locations`
- Endpoint builders: `Endpoints.Groups.getGroupLocationsUrl(`
- JSON fields:
  - `location`: `new Gson().toJsonTree(this.mLocation)`
- Body source:
```java
public final byte[] getBody() {
        JsonObject jsonObject = new JsonObject();
        jsonObject.add(new Gson().toJsonTree(this.mLocation), "location");
        return jsonObject.toString().getBytes();
    }
```

#### AddMemberRequest

- File: `com/groupme/android/group/member/AddMemberRequest.java`
- Extends: `BaseCorrelatedAuthenticationRequest`
- Response model(s): `AddMemberResult`, `Member.AddMemberResponse`
- Method: `POST`
- URL: `https://api.groupme.com/v3/groups/{var}/members/add`
- Gson-serialized: `(JsonElement) jsonObject`
- Body source:
```java
public final byte[] getBody() {
        Gson gson = GsonHelper.getInstance().getGson();
        JsonObject jsonObject = new JsonObject();
        jsonObject.add(gson.toJsonTree(this.mMembers), GroupMeDatabaseHelper.Tables.MEMBERS);
        return gson.toJson((JsonElement) jsonObject).getBytes();
    }
```

#### AddMemberResultsRequest

- File: `com/groupme/android/group/member/AddMemberResultsRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `AddMemberResult`, `Member.AddMemberResults`
- Method: `GET`
- URL: `https://api.groupme.com/v4/groups/{var}/members/results/{var}`

#### AmericanFootballKeyPlay

- File: `com/groupme/android/group/directory/sports/americanfootball/scoredetail/AmericanFootballKeyPlay.java`
- Body source:
```java
public final String getBody() {
        return this.body;
    }
```
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/group/directory/sports/americanfootball/NcaaBasketballDetailMapper.java`

#### AmericanFootballWinnerData

- File: `com/groupme/android/group/directory/sports/americanfootball/moment/AmericanFootballWinnerData.java`
- Body source:
```java
public final String getBody() {
        return this.body;
    }
```
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/group/directory/sports/SportsMomentCardFactory.java`

#### AmericanFootballWinnerViewData

- File: `com/groupme/android/group/directory/sports/americanfootball/moment/AmericanFootballWinnerViewData.java`
- Body source:
```java
public final String getBody() {
        return this.body;
    }
```
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/group/directory/sports/SportsMomentCardFactory.java`

#### BanMemberRequest

- File: `com/groupme/android/group/member/BanMemberRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `POST`
- URL: `https://v2.groupme.com/groups/{var}/memberships/{var}/destroy?force=true`
- Request body: none observed

#### ChangeBotSettingsRequest

- File: `com/groupme/android/group/ChangeBotSettingsRequest.java`
- Extends: `ModifyGroupRequest`
- Method: `POST`
- URL: `https://api.groupme.com/v3/groups/{group_id}/update`
- Request body: none observed

#### ChangeCopilotPermissionRequest

- File: `com/groupme/android/group/ChangeCopilotPermissionRequest.java`
- Extends: `ModifyGroupRequest`
- Method: `POST`
- URL: `https://api.groupme.com/v3/groups/{group_id}/update`
- JSON fields:
  - `message_permission`: `this.messagePermission`
  - `copilot`: `jsonObject3`
  - `bot_settings`: `jsonObject2`

#### ChangeJoinQuestionRequest

- File: `com/groupme/android/group/ChangeJoinQuestionRequest.java`
- Extends: `ModifyGroupRequest`
- Method: `POST`
- URL: `https://api.groupme.com/v3/groups/{group_id}/update`
- JSON fields:
  - `join_question`: `(String) null`
  - `type`: `join_reason/questions/text`
  - `text`: `this.mJoinQuestion`
  - `join_question`: `jsonObject2`

#### ChangeMessageDeletionModeRequest

- File: `com/groupme/android/group/ChangeMessageDeletionModeRequest.java`
- Extends: `ModifyGroupRequest`
- Method: `POST`
- URL: `https://api.groupme.com/v3/groups/{group_id}/update`
- JSON fields:
  - `message_deletion_mode`: `jsonArray`

#### ChangeModeRequest

- File: `com/groupme/android/group/ChangeModeRequest.java`
- Extends: `ModifyGroupRequest`
- Method: `POST`
- URL: `https://api.groupme.com/v3/groups/{group_id}/update`
- JSON fields:
  - `type`: `this.mNewType`

#### ChangeOwnerRequest

- File: `com/groupme/android/group/ChangeOwnerRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `ChangeOwnerResponse`, `Group.ChangeOwnerResponse`
- Method: `POST`
- URL: `https://api.groupme.com/v3/groups/change_owners`
- JSON fields:
  - `group_id`: `this.mGroupId`
  - `owner_id`: `this.mUserId`
  - `requests`: `jsonArray`
- Body source:
```java
public final byte[] getBody() {
        JsonObject jsonObject = new JsonObject();
        jsonObject.addProperty("group_id", this.mGroupId);
        jsonObject.addProperty("owner_id", this.mUserId);
        JsonArray jsonArray = new JsonArray();
        jsonArray.add(jsonObject);
        JsonObject jsonObject2 = new JsonObject();
        jsonObject2.add(jsonArray, "requests");
        return jsonObject2.toString().getBytes();
    }
```

#### ChangeRequiresApprovalRequest

- File: `com/groupme/android/group/ChangeRequiresApprovalRequest.java`
- Extends: `ModifyGroupRequest`
- Method: `POST`
- URL: `https://api.groupme.com/v3/groups/{group_id}/update`
- JSON fields:
  - `requires_approval`: `Boolean.valueOf(this.mRequireAproval)`

#### ChangeShowJoinQuestionRequest

- File: `com/groupme/android/group/ChangeShowJoinQuestionRequest.java`
- Extends: `ModifyGroupRequest`
- Method: `POST`
- URL: `https://api.groupme.com/v3/groups/{group_id}/update`
- JSON fields:
  - `show_join_question`: `Boolean.valueOf(this.mRequireJoinQuestion)`

#### ChangeVisibilityRequest

- File: `com/groupme/android/group/ChangeVisibilityRequest.java`
- Extends: `ModifyGroupRequest`
- Method: `POST`
- URL: `https://api.groupme.com/v3/groups/{group_id}/update`
- JSON fields:
  - `visibility`: `this.mVisibility`

#### ClaimInviteRequest

- File: `com/groupme/android/group/ClaimInviteRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `Group`
- Method: `POST`
- URL: `https://v2.groupme.com/invites/{var}/claim`
- Body source:
```java
public final byte[] getBody() {
        RequestFuture requestFutureNewFuture = RequestFuture.newFuture();
        Context context = getContext();
        String str = this.mInviteToken;
        String version2Host = Configuration.getInstance().getVersion2Host();
        Locale locale = Locale.US;
        VolleyClient.getInstance().getRequestQueue(getContext()).add(new InviteRequest(context, 0, ExternalSyntheticOutline0.m("https://", version2Host, "/invites/", str), requestFutureNewFuture, requestFutureNewFuture));
        try {
            this.mGroup = (Group) requestFutureNewFuture.get(5L, TimeUnit.SECONDS);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
            LogUtils.e(e);
            deliverError(new VolleyError(e));
        } catch (ExecutionException e2) {
            LogUtils.e(e2);
            Throwable cause = e2.getCause();
            deliverError(cause instanceof VolleyError ? (VolleyError) cause : new VolleyError(e2));
        } catch (TimeoutException e3) {
            LogUtils.e(e3);
            deliverError(new VolleyError(e3));
        }
        return super.getBody();
    }
```

#### CreateTopicRequest

- File: `com/groupme/android/group/CreateTopicRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `Topic`, `Topic.TopicCreateResponse`
- Method: `POST`
- URL: `https://api.groupme.com/v3/groups/{var}/subgroups`
- JSON fields:
  - `topic`: `this.mTopic`
  - `description`: `this.mDescription`
  - `avatar_url`: `this.mImageServiceUrl`
  - `group_type`: `this.mType`
- Body source:
```java
public final byte[] getBody() {
        JsonObject jsonObject = new JsonObject();
        jsonObject.addProperty("topic", this.mTopic);
        jsonObject.addProperty("description", this.mDescription);
        if (!TextUtils.isEmpty(this.mImageServiceUrl)) {
            jsonObject.addProperty("avatar_url", this.mImageServiceUrl);
        }
        if (!TextUtils.isEmpty(this.mType)) {
            jsonObject.addProperty("group_type", this.mType);
        }
        return jsonObject.toString().getBytes();
    }
```

#### CreateVerificationRequest

- File: `com/groupme/android/group/directory/requests/CreateVerificationRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `NetworkResponse`
- Method: `POST`
- URL: `https://api.groupme.com/v3/directories/{var}/verifications `
- JSON fields:
  - `school_email`: `this.mEmail`
- Body source:
```java
public final byte[] getBody() {
        JsonObject jsonObject = new JsonObject();
        jsonObject.addProperty("school_email", this.mEmail);
        return jsonObject.toString().getBytes();
    }
```

#### DeletePinnedMatchRequest

- File: `com/groupme/android/group/directory/sports/pin/DeletePinnedMatchRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `Unit`
- Method: `DELETE`
- URL: `https://api.groupme.com/v3/groups/{var}/pinned_match`
- Endpoint builders: `Endpoints.Matchups.getPinnedMatchUrl(`
- Request body: none observed
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/group/directory/sports/pin/PinnedMatchRepository.java`

#### DeleteTopicRequest

- File: `com/groupme/android/group/DeleteTopicRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `DELETE`
- URL: `https://api.groupme.com/v3/groups/{var}/subgroups/{var}?include={var}`
- Endpoint builders: `Endpoints.Groups.getTopicUrl(`
- Request body: none observed

#### DirectoryMemberProfileUpdateRequest

- File: `com/groupme/android/group/directory/requests/DirectoryMemberProfileUpdateRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `DirectoryMemberProfileResponse`
- Method: `PUT`
- URL: `https://api.groupme.com/v3/directories/user/membership`
- JSON fields:
  - `graduation_year`: `this.memberProfile.getGraduationYear()`
  - `campus_profile_visibility`: `this.memberProfile.getCampusProfileVisibility()`
- Gson-serialized: `(JsonElement) jsonObject`
- Body source:
```java
public final byte[] getBody() {
        Gson gson = GsonHelper.getInstance().getGson();
        JsonObject jsonObject = new JsonObject();
        if (this.memberProfile.getGraduationYear() != null) {
            jsonObject.addProperty(KEY_GRAD_YEAR, this.memberProfile.getGraduationYear());
        }
        String campusProfileVisibility = this.memberProfile.getCampusProfileVisibility();
        if (campusProfileVisibility != null && campusProfileVisibility.length() != 0) {
            jsonObject.addProperty(KEY_VISIBILITY, this.memberProfile.getCampusProfileVisibility());
        }
        byte[] bytes = gson.toJson((JsonElement) jsonObject).getBytes(Charsets.UTF_8);
        bytes.getClass();
        return bytes;
    }
```

#### DirectoryPreviewRequest

- File: `com/groupme/android/group/directory/requests/DirectoryPreviewRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `Directory`, `Directory.DirectoryPreviewEnvelope`
- Method: `GET`
- URL: `https://api.groupme.com/v3/directories/{var}/preview/{var}`

#### DiscoverSportsRequest

- File: `com/groupme/android/group/directory/sports/discover/DiscoverSportsRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `SportsDiscoveryEnvelope`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/group/directory/sports/discover/FifaDiscoverNetworkDataSource.java`; method=`GET`

#### EmailToDirectoryRequest

- File: `com/groupme/android/group/directory/requests/EmailToDirectoryRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `Directory`, `Directory.DirectoryEnvelope`
- Method: `POST`
- URL: `https://api.groupme.com/v3/directories/search`
- JSON fields:
  - `school_email`: `this.mEmail`
- Body source:
```java
public final byte[] getBody() {
        JsonObject jsonObject = new JsonObject();
        jsonObject.addProperty("school_email", this.mEmail);
        return jsonObject.toString().getBytes();
    }
```

#### EndGroupRequest

- File: `com/groupme/android/group/EndGroupRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `POST`
- URL: `https://api.groupme.com/v3/groups/{var}/destroy`
- Request body: none observed

#### FormerGroupRequest

- File: `com/groupme/android/group/FormerGroupRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `Group[]`, `Group.IndexResponse`
- Method: `GET`
- URL: `https://api.groupme.com/v3/groups/former`
- Query params: `include_all`

#### GetCategoryGroupsRequest

- File: `com/groupme/android/group/directory/search/GetCategoryGroupsRequest.java`
- Extends: `BaseCorrelatedAuthenticationRequest`
- Response model(s): `DirectoryGroup.GroupEnvelope`
- Method: `GET`
- URL: `https://api.groupme.com/v3/categories/{var}/groups?page={var}&per_page={var}`

#### GetDirectoryGroupsRequest

- File: `com/groupme/android/group/directory/requests/GetDirectoryGroupsRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `DirectoryGroup.GroupEnvelope`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/group/directory/DirectoryController.java`; method=`GET`

#### GetDiscoverableGroupPreviewRequest

- File: `com/groupme/android/group/directory/search/GetDiscoverableGroupPreviewRequest.java`
- Extends: `BaseCorrelatedAuthenticationRequest`
- Response model(s): `Group.GroupPreviewResponse`
- Method: `GET`
- URL: `https://api.groupme.com/v3/groups/{var}/preview`

#### GetDiscoverableGroupsRequest

- File: `com/groupme/android/group/directory/search/GetDiscoverableGroupsRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `Group.SearchGroupsResponse`
- Gson-serialized: `searchGroupsResponse`; `searchGroupsResponse`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/group/directory/DiscoverViewModel.java`; method=`GET`; url=https://api.groupme.com/v1/search?per_page=16; nearby path fragments: `https://`, `/search?latitude=`, `https://`, `/search?per_page=16`

#### GetFootballMatchupsRequest

- File: `com/groupme/android/group/directory/sports/americanfootball/campus/GetFootballMatchupsRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `FootballMatchupsEnvelope`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/group/directory/sports/americanfootball/campus/FootballMatchupsNetworkDataSource.java`; method=`GET`; url=https://api.groupme.com/v2/matchups

#### GetFormerMembersRequest

- File: `com/groupme/android/group/member/GetFormerMembersRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `Member[]`, `Member.FormerMembersResult`
- Method: `GET`
- URL: `https://api.groupme.com/v3/groups/{var}/members?filter=inactive`

#### GetGroupAvatarListRequest

- File: `com/groupme/android/group/request/GetGroupAvatarListRequest.java`
- Extends: `AssetRequest`
- Inherits: `AssetRequest` (method/URL from base class constructor)
- Response model(s): `List<? extends EventBannerList>`
- Method: `GET`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/p007util/GroupMeAssetManager.java`; url=https://cdn.groupme.com/assets/avatar/group/avatar.json; nearby path fragments: `https://`, `/assets/avatar/group/avatar.json`

#### GetGroupLocationsRequest

- File: `com/groupme/android/group/GetGroupLocationsRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `Location.GetGroupLocationsResponse`
- Method: `GET`
- URL: `https://api.groupme.com/v3/groups/{var}/locations`
- Endpoint builders: `Endpoints.Groups.getGroupLocationsUrl(`

#### GetGroupRequest

- File: `com/groupme/android/group/GetGroupRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `Group`, `Group.SingleResponse`
- Method: `GET`
- URL: `https://api.groupme.com/v3/groups/{var}?include={var}`
- Endpoint builders: `Endpoints.Groups.getUrl(`

#### GetGroupSportsEventRequest

- File: `com/groupme/android/group/directory/sports/soccer/GetGroupSportsEventRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `ParsedSportsEvents`, `SportsEventEnvelope`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/group/directory/sports/soccer/SoccerSportsEventProvider.java`; method=`GET`; url=https://api.groupme.com/v3/groups/{var}/sports_events

#### GetGroupTopicsRequest

- File: `com/groupme/android/group/GetGroupTopicsRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `Topic.TopicIndexResponse`
- Method: `GET`
- Endpoint builders: `Endpoints.Groups.isUnreadSyncEnabled(`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/p003conversation/ConversationSyncUtils.java`; method=`GET`; url=https://api.groupme.com/v3/groups/{var}/subgroups; nearby path fragments: `https://`, `/groups/`, `/subgroups`

#### GetMajorListRequest

- File: `com/groupme/android/group/directory/requests/GetMajorListRequest.java`
- Extends: `AssetRequest`
- Inherits: `AssetRequest` (method/URL from base class constructor)
- Response model(s): `List<? extends CampusUserMajor>`
- Method: `GET`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/p007util/GroupMeAssetManager.java`; url=https://cdn.groupme.com/assets/majors/majors.{var}.json?version={var}; nearby path fragments: `https://`, `/assets/majors/majors.`

#### GetMatchupsRequest

- File: `com/groupme/android/group/directory/requests/GetMatchupsRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `Matchup.MatchupsEnvelope`
- Method: `GET`
- URL: `https://api.groupme.com/v1/matchups`

#### GetMembershipStatesRequest

- File: `com/groupme/android/group/member/GetMembershipStatesRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `MembershipState.MembershipStatesResponse`
- Method: `GET`
- URL: `https://api.groupme.com/v3/memberships/states?page={var}`

#### GetPendingMembersRequest

- File: `com/groupme/android/group/join_requests/GetPendingMembersRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `ArrayList<JoinRequest>`, `JoinRequest.JoinRequestList`
- Method: `GET`
- URL: `https://api.groupme.com/v3/groups/{var}/pending_memberships`

#### GetPendingMembershipStatusRequest

- File: `com/groupme/android/group/join_requests/GetPendingMembershipStatusRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `StatusResponse`, `ProcessPendingMembersResponse`
- Method: `GET`
- URL: `https://api.groupme.com/v3/groups/{var}/members/approvals/{var}`

#### GetPendingRequestSummaryRequest

- File: `com/groupme/android/group/join_requests/GetPendingRequestSummaryRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `PendingRequestSummaryResponse`
- Method: `GET`
- URL: `https://api.groupme.com/v3/groups/pending_memberships`

#### GetPinnedMatchRequest

- File: `com/groupme/android/group/directory/sports/pin/GetPinnedMatchRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `PinnedMatchEnvelope`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/group/directory/sports/pin/PinnedMatchRepository.java`; method=`GET`; url=https://api.groupme.com/v3/groups/{var}/pinned_match

#### GetTopicRequest

- File: `com/groupme/android/group/GetTopicRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `Topic.TopicGetResponse`
- Method: `GET`
- URL: `https://api.groupme.com/v3/groups/{var}/subgroups/{var}?include={var}`
- Endpoint builders: `Endpoints.Groups.getTopicUrl(`

#### GroupAvatarRequest

- File: `com/groupme/android/group/GroupAvatarRequest.java`
- Extends: `ModifyGroupRequest`
- Response model(s): `Uri`
- Method: `POST`
- URL: `https://api.groupme.com/v3/groups/{group_id}/update`
- JSON fields:
  - `image_url`: `this.mNewAvatarUrl`

#### GroupLikeIconRequest

- File: `com/groupme/android/group/GroupLikeIconRequest.java`
- Extends: `ModifyGroupRequest`
- Response model(s): `Emoji`
- Method: `POST`
- URL: `https://api.groupme.com/v3/groups/{group_id}/update`
- JSON fields:
  - `type`: `emoji`
  - `pack_id`: `Integer.valueOf(this.mEmoji.getPackId())`
  - `pack_index`: `Integer.valueOf(this.mEmoji.getPackOffset())`
  - `like_icon`: `jsonObject`

#### GroupLikeIconResetRequest

- File: `com/groupme/android/group/GroupLikeIconResetRequest.java`
- Extends: `GroupLikeIconRequest`
- Inherits: `GroupLikeIconRequest` (method/URL from base class constructor)
- Method: `POST`
- URL: `https://api.groupme.com/v3/groups/{group_id}/update`
- Request body: none observed
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/group/EditGroupDetailsFragment.java`

#### HighlightsRequest

- File: `com/groupme/android/group/popular/HighlightsRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `Message.IndexResponse`
- Method: `GET`
- URL: `https://api.groupme.com/v3/groups/{var}/likes?period={week|day}`
- URL: `{var}https://api.groupme.com/v3/pinned/groups/{var}/messages`
- URL: `{var}https://api.groupme.com/v3/pinned/direct_messages?other_user_id={var}`
- URL: `https://api.groupme.com/v3/groups/{var}/likes/mine`
- Endpoint builders: `Endpoints.PinnedMessages.appendProfileCurrentIfEnabled(`

#### InviteRequest

- File: `com/groupme/android/group/InviteRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `Group`, `Group.JoinGroupResponse`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/group/ClaimInviteRequest.java`; method=`GET`; url=https://v2.groupme.com/invites/{var}; nearby path fragments: `https://`, `/invites/`, `/claim`

#### JoinDirectoryRequest

- File: `com/groupme/android/group/directory/requests/JoinDirectoryRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `Directory[]`, `Directory.UserDirectoriesEnvelope`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/campusverification/repo/CampusVerificationRepository.java`; method=`PUT`; url=https://api.groupme.com/v3/directories/verifications/{var}

#### JoinGroupPreviewRequest

- File: `com/groupme/android/group/JoinGroupPreviewRequest.java`
- Extends: `BaseCorrelatedAuthenticationRequest`
- Response model(s): `Group`, `Group.JoinGroupPreviewResponse`
- Method: `GET`
- URL: `https://api.groupme.com/v3/groups/{var}/preview/{var}`

#### JoinGroupRequest

- File: `com/groupme/android/group/JoinGroupRequest.java`
- Extends: `BaseCorrelatedAuthenticationRequest`
- Response model(s): `JoinGroupResult`, `Group.JoinGroupResponse`
- Method: `POST`
- URL: `https://api.groupme.com/v3/groups/{var}/join`
- JSON fields:
  - `response`: `this.mJoinQuestionResponse`
  - `share_token`: `this.mShareToken`
  - `directory_id`: `this.mDirectoryId`
  - `answer`: `jsonObject2`
- Body source:
```java
public final byte[] getBody() {
        JsonObject jsonObject = new JsonObject();
        if (!TextUtils.isEmpty(this.mJoinQuestionResponse)) {
            JsonObject jsonObject2 = new JsonObject();
            jsonObject2.addProperty("response", this.mJoinQuestionResponse);
            jsonObject.add(jsonObject2, "answer");
        }
        if (!TextUtils.isEmpty(this.mShareToken)) {
            jsonObject.addProperty(KEY_SHARE_TOKEN, this.mShareToken);
        }
        if (!TextUtils.isEmpty(this.mDirectoryId)) {
            jsonObject.addProperty("directory_id", this.mDirectoryId);
        }
        return jsonObject.toString().getBytes();
    }
```

#### LeaveDirectoryRequest

- File: `com/groupme/android/group/directory/requests/LeaveDirectoryRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `DELETE`
- URL: `https://api.groupme.com/v3/directories/{var}/membership`
- Request body: none observed

#### LeaveGroupRequest

- File: `com/groupme/android/group/LeaveGroupRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `POST`
- URL: `https://v2.groupme.com/groups/{var}/memberships/{var}/destroy`
- Request body: none observed

#### ModifyGroupDirectoryRequest

- File: `com/groupme/android/group/ModifyGroupDirectoryRequest.java`
- Extends: `BaseAuthenticatedRequest`
- JSON fields:
  - `directory_id`: `this.mNewDirectoryId`
- Body source:
```java
public final byte[] getBody() {
        JsonObject jsonObject = new JsonObject();
        jsonObject.addProperty("directory_id", this.mNewDirectoryId);
        return jsonObject.toString().getBytes();
    }
```

#### ModifyGroupRequest

- File: `com/groupme/android/group/ModifyGroupRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `T`, `Group.SingleResponse`
- Method: `POST`
- URL: `https://api.groupme.com/v3/groups/{var}/update`
- Endpoint builders: `Endpoints.Groups.getUpdateGroupUrl(`
- Gson-serialized: `group.message_deletion_mode`
- Body source:
```java
public final byte[] getBody() {
        ContentValues contentValuesUpdateContentValues = updateContentValues();
        if (contentValuesUpdateContentValues != null) {
            this.mContext.getContentResolver().update(GroupMeContract.Groups.buildUri(this.mGroupId), contentValuesUpdateContentValues, null, null);
        }
        return buildRequestBody().getBytes();
    }
```

#### ModifyTopicRequest

- File: `com/groupme/android/group/ModifyTopicRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `T`
- Method: `PUT`
- URL: `https://api.groupme.com/v3/groups/{var}/subgroups/{var}?include={var}`
- Endpoint builders: `Endpoints.Groups.getTopicUrl(`
- Body source:
```java
public final byte[] getBody() {
        ContentValues contentValuesUpdateContentValues = updateContentValues();
        if (contentValuesUpdateContentValues != null) {
            this.mContext.getContentResolver().update(GroupMeContract.Groups.buildUri(this.mTopicId), contentValuesUpdateContentValues, null, null);
        }
        return buildRequestBody().getBytes();
    }
```

#### MuteAllRequest

- File: `com/groupme/android/group/MuteAllRequest.java`
- Extends: `MuteGroupRequest`
- Inherits: `MuteGroupRequest` (method/URL from base class constructor)
- Response model(s): `Group.MembershipResponse`
- Method: `POST`
- URL: `https://api.groupme.com/v3/groups/{var}/subgroups/{var}/{mute|unmute}`
- URL: `https://api.groupme.com/v3/groups/{var}/memberships/{mute_all|unmute_all}`
- URL: `https://v2.groupme.com/groups/{var}/memberships/{mute|unmute}`
- Request body: none observed
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/p003conversation/GroupTopicsInterstitialFragment.java`

#### MuteGroupRequest

- File: `com/groupme/android/group/MuteGroupRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `Group.MembershipResponse`
- Method: `POST`
- URL: `https://api.groupme.com/v3/groups/{var}/subgroups/{var}/{mute|unmute}`
- URL: `https://api.groupme.com/v3/groups/{var}/memberships/{mute_all|unmute_all}`
- URL: `https://v2.groupme.com/groups/{var}/memberships/{mute|unmute}`
- JSON fields:
  - `recap_enabled`: `Boolean.TRUE`
  - `duration`: `Integer.valueOf(i)`
- Gson-serialized: `(JsonElement) jsonObject`
- Body source:
```java
public final byte[] getBody() {
        JsonObject jsonObject = new JsonObject();
        if (this.mRecapEnabled) {
            jsonObject.addProperty("recap_enabled", Boolean.TRUE);
        } else {
            int i = this.mDuration;
            if (i > 0) {
                jsonObject.addProperty(Integer.valueOf(i), "duration");
            }
        }
        return GsonHelper.getInstance().getGson().toJson((JsonElement) jsonObject).getBytes();
    }
```

#### MuteTopicRequest

- File: `com/groupme/android/group/MuteTopicRequest.java`
- Extends: `MuteGroupRequest`
- Inherits: `MuteGroupRequest` (method/URL from base class constructor)
- Response model(s): `Group.MembershipResponse`
- Method: `POST`
- URL: `https://api.groupme.com/v3/groups/{var}/subgroups/{var}/{mute|unmute}`
- URL: `https://api.groupme.com/v3/groups/{var}/memberships/{mute_all|unmute_all}`
- URL: `https://v2.groupme.com/groups/{var}/memberships/{mute|unmute}`
- Request body: none observed
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/p003conversation/InterstitialActionModeCallback.java`

#### NearbyDirectoriesRequest

- File: `com/groupme/android/group/directory/requests/NearbyDirectoriesRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `List<? extends Directory>`, `Directory.NearbyDirectoriesEnvelope`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/group/directory/validation/schoolfirst/SchoolDirectoryRepository.java`; method=`GET`; url=https://api.groupme.com/v1/search/directories/nearby; nearby path fragments: `https://`, `/search/directories/nearby`

#### OfficeModeRequest

- File: `com/groupme/android/group/OfficeModeRequest.java`
- Extends: `ModifyGroupRequest`
- Method: `POST`
- URL: `https://api.groupme.com/v3/groups/{group_id}/update`
- JSON fields:
  - `office_mode`: `Boolean.FALSE`

#### PendingMembershipApprovalRequest

- File: `com/groupme/android/group/join_requests/PendingMembershipApprovalRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `POST`
- URL: `{var}`
- JSON fields:
  - `approval`: `Boolean.valueOf(this.mApprove)`
- Body source:
```java
public final byte[] getBody() {
        JsonObject jsonObject = new JsonObject();
        jsonObject.addProperty(KEY_APPROVAL, Boolean.valueOf(this.mApprove));
        return jsonObject.toString().getBytes();
    }
```

#### PostCreateUpdateRequest

- File: `com/groupme/android/group/PostCreateUpdateRequest.java`
- Extends: `ModifyGroupRequest`
- Response model(s): `Group`
- Method: `POST`
- URL: `https://api.groupme.com/v3/groups/{group_id}/update`
- JSON fields:
  - `visibility`: `this.visibility`
  - `requires_approval`: `Boolean.valueOf(this.requireApproval)`
  - `show_join_question`: `Boolean.TRUE`
  - `type`: `join_reason/questions/text`
  - `text`: `this.joinQuestion`
  - `join_question`: `jsonObject2`

#### ProcessPendingMembersRequest

- File: `com/groupme/android/group/join_requests/ProcessPendingMembersRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `ProcessPendingMembersResponse`
- Method: `POST`
- URL: `https://api.groupme.com/v3/groups/{var}/members/approvals`
- JSON fields:
  - `approval`: `this.mIsApprove ? "approve" : "deny"`
  - `membership_ids`: `jsonArray`
- Body source:
```java
public final byte[] getBody() {
        JsonObject jsonObject = new JsonObject();
        jsonObject.addProperty(ApprovalKey, this.mIsApprove ? ApprovedValue : DeniedValue);
        JsonArray jsonArray = new JsonArray();
        for (Long l : this.mMembershipIds) {
            l.getClass();
            jsonArray.elements.add(new JsonPrimitive(l));
        }
        jsonObject.add(jsonArray, MembershipIdsKey);
        return jsonObject.toString().getBytes();
    }
```

#### PutPinnedMatchRequest

- File: `com/groupme/android/group/directory/sports/pin/PutPinnedMatchRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `Unit`
- Method: `PUT`
- URL: `https://api.groupme.com/v3/groups/{var}/pinned_match`
- Endpoint builders: `Endpoints.Matchups.getPinnedMatchUrl(`
- JSON fields:
  - `sports_chat_id`: `this.sportsChatId`
- Body source:
```java
public final byte[] getBody() {
        JsonObject jsonObject = new JsonObject();
        jsonObject.addProperty("sports_chat_id", this.sportsChatId);
        byte[] bytes = jsonObject.toString().getBytes(Charsets.UTF_8);
        bytes.getClass();
        return bytes;
    }
```

#### RecommendDirectoryRequest

- File: `com/groupme/android/group/directory/requests/RecommendDirectoryRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `Directory`, `Directory.DirectoryPreviewEnvelope`
- Method: `GET`
- URL: `https://api.groupme.com/v3/directories/recommend`

#### RejoinGroupRequest

- File: `com/groupme/android/group/RejoinGroupRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `Group`
- Method: `POST`
- URL: `https://v2.groupme.com/groups/{var}/memberships/activate`
- Request body: none observed

#### RemoveGroupLocationRequest

- File: `com/groupme/android/group/RemoveGroupLocationRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `DELETE`
- URL: `https://api.groupme.com/v3/groups/{var}/locations/{var}`
- Request body: none observed

#### RemoveMemberRequest

- File: `com/groupme/android/group/member/RemoveMemberRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `POST`
- URL: `https://api.groupme.com/v3/groups/{var}/members/{var}/remove`
- Request body: none observed

#### ResetGroupLinkRequest

- File: `com/groupme/android/group/ResetGroupLinkRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `Group`, `Group.SingleResponse`
- Method: `POST`
- URL: `https://api.groupme.com/v3/groups/{var}/share_link/reset`
- Endpoint builders: `Endpoints.Groups.getUrl(`
- Body source:
```java
public final byte[] getBody() {
        return null;
    }
```

#### SaveUserMajorsRequest

- File: `com/groupme/android/group/directory/requests/SaveUserMajorsRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `PUT`
- URL: `https://api.groupme.com/v3/directories/user/majors`
- JSON fields:
  - `codes`: `jsonArray`
- Body source:
```java
public final byte[] getBody() {
        JsonObject jsonObject = new JsonObject();
        JsonArray jsonArray = new JsonArray();
        Iterator<Integer> it = this.listOfMajorCodesSelected.iterator();
        it.getClass();
        while (it.hasNext()) {
            Integer next = it.next();
            next.getClass();
            jsonArray.elements.add(new JsonPrimitive(Integer.valueOf(next.intValue())));
        }
        jsonObject.add(jsonArray, KEY_MAJOR_CODES);
        byte[] bytes = jsonObject.toString().getBytes(Charsets.UTF_8);
        bytes.getClass();
        return bytes;
    }
```

#### SearchCampusDirectoryUsersRequest

- File: `com/groupme/android/group/directory/search/SearchCampusDirectoryUsersRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `CampusUserInfo.Response`, `CampusUserInfo.UsersResponse`
- Method: `GET`
- URL: `https://api.groupme.com/v1/search/directory/users?from={var}&per_page=20`

#### SearchCampusEventRequest

- File: `com/groupme/android/group/directory/events/SearchCampusEventRequest.java`
- Extends: `BaseCorrelatedAuthenticationRequest`
- Response model(s): `CampusEventsResponse`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/group/directory/viewmodels/CampusEventsViewModel.java`; method=`GET`; url=https://api.groupme.com/v1/search/directories_events?; nearby path fragments: `https://`, `/search/directories_events?`

#### SearchCampusRequest

- File: `com/groupme/android/group/directory/search/SearchCampusRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `SearchCampusResponse`, `SearchCampusResponseEnvelope`
- Gson-serialized: `searchCampusResponseEnvelope.getResponse()`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/group/directory/CampusViewModel.java`; method=`GET`; url=https://api.groupme.com/v1/search/directory

#### SearchDirectoryGroupsRequest

- File: `com/groupme/android/group/directory/search/SearchDirectoryGroupsRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `Group.SearchGroupsResponse.Response`, `Group.SearchGroupsResponse`
- Method: `GET`
- URL: `https://api.groupme.com/v1/search/directories?query={var}&from={var}&per_page={var}`

#### SearchDiscoverableGroupsRequest

- File: `com/groupme/android/group/directory/search/SearchDiscoverableGroupsRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `Group.SearchGroupsResponse`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/group/directory/search/DiscoverSearchFragment.java`; method=`GET`; url=https://api.groupme.com/v1/search?query={var}&from={var}&latitude={var}&longitude={var}&per_page=11; nearby path fragments: `https://`, `/search?query=`, `https://`, `/search?query=`

#### SearchDiscoverableLocationsRequest

- File: `com/groupme/android/group/SearchDiscoverableLocationsRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `Location.SearchLocationResponse`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/group/settings/AddGroupLocationSearchFragment.java`; method=`GET`; url=https://api.groupme.com/v1/location/locations?query={var}

#### SearchNearbyGroupsRequest

- File: `com/groupme/android/group/directory/search/SearchNearbyGroupsRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `Group.SearchGroupsResponse`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/group/directory/search/DiscoverSearchFragment.java`; method=`GET`; url=https://api.groupme.com/v1/search/nearby?query={var}&from={var}&latitude={var}&longitude={var}&per_page=12; nearby path fragments: `https://`, `/search/nearby?from=`, `https://`, `/search/nearby?query=`

#### SearchNearbyLocationsRequest

- File: `com/groupme/android/group/SearchNearbyLocationsRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `Location.SearchLocationResponse`
- Method: `GET`
- URL: `https://api.groupme.com/v1/location/nearby?latitude={var}&longitude={var}`
- Endpoint builders: `Endpoints.Location.getNearbyLocationsUrl(`

#### SearchPopularGroupsRequest

- File: `com/groupme/android/group/directory/search/SearchPopularGroupsRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `Group.SearchGroupsResponse`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/group/directory/search/DiscoverSearchFragment.java`; method=`GET`; nearby path fragments: `https://`, `/search/popular?from=`, `https://`, `/search/popular?query=`

#### SearchTrendingGroupsRequest

- File: `com/groupme/android/group/directory/search/SearchTrendingGroupsRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `Group.SearchGroupsResponse.Response`, `Group.SearchGroupsResponse`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/group/directory/search/DiscoverSearchFragment.java`; method=`GET`; url=https://api.groupme.com/v1/search?query={var}&from={var}&latitude={var}&longitude={var}&per_page=11; nearby path fragments: `https://`, `/search/trending?from=`, `https://`, `/search/trending?query=`

#### SetSportsChatTeamRequest

- File: `com/groupme/android/group/directory/sports/soccer/SetSportsChatTeamRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `PUT`
- URL: `https://api.groupme.com/v3/groups/{var}/sports_team`
- JSON fields:
  - `team`: `this.packedTeam`
- Body source:
```java
public final byte[] getBody() {
        JsonObject jsonObject = new JsonObject();
        jsonObject.addProperty(KEY_TEAM, this.packedTeam);
        byte[] bytes = jsonObject.toString().getBytes(Charsets.UTF_8);
        bytes.getClass();
        return bytes;
    }
```

#### ShareableGroupRequest

- File: `com/groupme/android/group/ShareableGroupRequest.java`
- Extends: `ModifyGroupRequest`
- Response model(s): `Group`, `Group.SingleResponse`
- Method: `POST`
- URL: `https://api.groupme.com/v3/groups/{group_id}/update`
- JSON fields:
  - `share`: `Boolean.valueOf(this.mShareable)`

#### SportsMomentData

- File: `com/groupme/android/group/directory/sports/soccer/moment/SportsMomentData.java`
- Body source:
```java
public final String getBody() {
        return this.body;
    }
```
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/group/directory/sports/SportsMomentCardFactory.java`

#### StartGroupRequest

- File: `com/groupme/android/group/StartGroupRequest.java`
- Extends: `BaseCorrelatedAuthenticationRequest`
- Response model(s): `Group`, `Group.SingleResponse`
- Method: `POST`
- URL: `https://api.groupme.com/v3/groups`
- JSON fields:
  - `name`: `this.mGroupName`
  - `image_url`: `this.mImageServiceUrl`
  - `description`: `this.mGroupTopic.trim()`
  - `type`: `this.mGroupType`
  - `share`: `Boolean.valueOf(this.mIsShareEnabled)`
  - `directory_id`: `this.mDirectoryId`
  - `visibility`: `this.mVisibility`
  - `expires_in_hours`: `num`
  - `chaos`: `Boolean.TRUE`
  - `event_details`: `asJsonObject`
- Body source:
```java
public final byte[] getBody() {
        JsonObject asJsonObject;
        Event.Album album;
        JsonObject jsonObject = new JsonObject();
        jsonObject.addProperty("name", this.mGroupName);
        if (!TextUtils.isEmpty(this.mImageServiceUrl)) {
            jsonObject.addProperty("image_url", this.mImageServiceUrl);
        }
        if (!TextUtils.isEmpty(this.mGroupTopic)) {
            jsonObject.addProperty("description", this.mGroupTopic.trim());
        }
        jsonObject.addProperty("type", this.mGroupType);
        jsonObject.addProperty(KEY_SHARE, Boolean.valueOf(this.mIsShareEnabled));
        if (ConversationUtils.isDirectoryGroup(this.mDirectoryId)) {
            jsonObject.addProperty("directory_id", this.mDirectoryId);
        }
        jsonObject.addProperty("visibility", this.mVisibility);
        Integer num = this.mExpiresInHours;
        if (num != null) {
            jsonObject.addProperty(num, KEY_EXPIRES_IN_HOURS);
        }
        if (this.mChaos) {
            jsonObject.addProperty(KEY_CHAOS, Boolean.TRUE);
        }
        Event event = this.mEventDetails;
        if (event != null && (album = event.album) != null && TextUtils.isEmpty(album.title)) {
            this.mEventDetails.album.title = this.mGroupName;
        }
        Event event2 = this.mEventDetails;
        if (event2 == null) {
            asJsonObject = null;
        } else {
            asJsonObject = GsonHelper.getInstance().getGson().toJsonTree(event2).getAsJsonObject();
            asJsonObject.remove("name");
            asJsonObject.remove("description");
            asJsonObject.remove("imageUri");
            asJsonObject.remove("image_url");
            asJsonObject.remove("creator_id");
        }
        if (asJsonObject != null) {
            jsonObject.add(asJsonObject, KEY_EVENT_DETAILS);
        }
        return jsonObject.toString().getBytes();
    }
```

#### TopicLikeIconRequest

- File: `com/groupme/android/group/TopicLikeIconRequest.java`
- Extends: `ModifyTopicRequest`
- Response model(s): `Emoji`
- Method: `PUT`
- URL: `https://api.groupme.com/v3/groups/{group_id}/subgroups/{topic_id}`
- JSON fields:
  - `type`: `emoji`
  - `pack_id`: `Integer.valueOf(this.mEmoji.getPackId())`
  - `pack_index`: `Integer.valueOf(this.mEmoji.getPackOffset())`
  - `like_icon`: `jsonObject`

#### TopicLikeIconResetRequest

- File: `com/groupme/android/group/TopicLikeIconResetRequest.java`
- Extends: `TopicLikeIconRequest`
- Inherits: `TopicLikeIconRequest` (method/URL from base class constructor)
- Method: `PUT`
- URL: `https://api.groupme.com/v3/groups/{group_id}/subgroups/{topic_id}`
- Request body: none observed
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/group/EditGroupDetailsFragment.java`

#### UnSendJoinGroupRequest

- File: `com/groupme/android/group/join_requests/UnSendJoinGroupRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `DELETE`
- URL: `https://api.groupme.com/v3/groups/{var}/revoke_join`
- Request body: none observed

#### UnbanMemberRequest

- File: `com/groupme/android/group/member/UnbanMemberRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `POST`
- URL: `https://v2.groupme.com/groups/{var}/memberships/{var}/activate`
- Request body: none observed

#### UpdateGroupRequest

- File: `com/groupme/android/group/UpdateGroupRequest.java`
- Extends: `ModifyGroupRequest`
- Response model(s): `GroupUpdateInfo`
- Method: `POST`
- URL: `https://api.groupme.com/v3/groups/{group_id}/update`
- JSON fields:
  - `name`: `this.mGroup.getName()`
  - `description`: `this.mGroup.getDesc()`
  - `image_url`: `this.mGroup.getAvatarUrl()`

#### UpdateMemberInfoRequest

- File: `com/groupme/android/group/UpdateMemberInfoRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `Member.UpdateMemberResponse`
- Method: `POST`
- URL: `https://api.groupme.com/v3/groups/{var}/memberships/update`
- JSON fields:
  - `nickname`: `str`
  - `avatar_url`: `(String) null`
  - `avatar_url`: `this.mAvatarUrl`
  - `membership`: `jsonObject2`
- Body source:
```java
public final byte[] getBody() {
        JsonObject jsonObject = new JsonObject();
        JsonObject jsonObject2 = new JsonObject();
        String str = this.mNickname;
        if (str != null) {
            jsonObject2.addProperty("nickname", str);
        }
        String str2 = this.mAvatarUrl;
        if (str2 != null) {
            if (str2.equals("")) {
                jsonObject2.addProperty("avatar_url", (String) null);
            } else {
                jsonObject2.addProperty("avatar_url", this.mAvatarUrl);
            }
        }
        jsonObject.add(jsonObject2, KEY_MEMBERSHIP);
        return jsonObject.toString().getBytes();
    }
```

#### UpdateRollRequest

- File: `com/groupme/android/group/UpdateRollRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `UpdateRollResponse`, `Group.UpdateRollResponse`
- Method: `POST`
- URL: `https://api.groupme.com/v3/groups/{var}/members/{var}/update`
- JSON fields:
  - `role`: `this.mRole`
- Gson-serialized: `(JsonElement) jsonObject`
- Body source:
```java
public final byte[] getBody() {
        JsonObject jsonObject = new JsonObject();
        jsonObject.addProperty("role", this.mRole);
        return GsonHelper.getInstance().getGson().toJson((JsonElement) jsonObject).getBytes();
    }
```

#### UpdateSystemMessageSettingsRequest

- File: `com/groupme/android/group/UpdateSystemMessageSettingsRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `SystemMessageSettings`, `Group.SingleResponse`
- Method: `PUT`
- URL: `https://api.groupme.com/v3/groups/{var}/settings`
- JSON fields:
  - `all_notifications`: `Boolean.valueOf(this.allNotifications)`
  - `categories`: `jsonObject3`
  - `system_message_settings`: `jsonObject2`
- Gson-serialized: `categories`
- Body source:
```java
public final byte[] getBody() {
        JsonObject jsonObject = new JsonObject();
        JsonObject jsonObject2 = new JsonObject();
        jsonObject2.addProperty(KEY_ALL_NOTIFICATIONS, Boolean.valueOf(this.allNotifications));
        Map<String, List<String>> map = this.categories;
        if (map != null) {
            JsonObject jsonObject3 = new JsonObject();
            for (Map.Entry<String, List<String>> entry : map.entrySet()) {
                String key = entry.getKey();
                List<String> value = entry.getValue();
                JsonArray jsonArray = new JsonArray();
                Iterator<T> it = value.iterator();
                while (it.hasNext()) {
                    jsonArray.add((String) it.next());
                }
                jsonObject3.add(jsonArray, key);
            }
            jsonObject2.add(jsonObject3, KEY_CATEGORIES);
        }
        jsonObject.add(jsonObject2, KEY_SYSTEM_MESSAGE_SETTINGS);
        byte[] bytes = jsonObject.toString().getBytes(Charsets.UTF_8);
        bytes.getClass();
        return bytes;
    }
```

#### UpdateThemeRequest

- File: `com/groupme/android/group/UpdateThemeRequest.java`
- Extends: `BaseAuthenticatedRequest`
- JSON fields:
  - `Title`: `this.title`
  - `Copyright`: `this.copyright`
  - `BackstageUrl`: `str`
  - `theme_id`: `str2`
  - `theme_custom_url`: `str3 != null ? str3 : ""`
  - `theme_id`: ``
  - `theme_custom_url`: ``
  - `theme_id`: `this.themeId`
  - `theme_custom_url`: `this.themeUrl`
  - `chat_theme_data`: `this.metaData.toJson()`
- Gson-serialized: ``; ``
- Body source:
```java
public final byte[] getBody() {
        String str;
        JsonObject jsonObject = new JsonObject();
        ThemeMetaData themeMetaData = this.metaData;
        String str2 = this.themeId;
        if (themeMetaData != null) {
            if (str2 == null) {
                str2 = "";
            }
            jsonObject.addProperty("theme_id", str2);
            String str3 = this.themeUrl;
            jsonObject.addProperty("theme_custom_url", str3 != null ? str3 : "");
            jsonObject.add(this.metaData.toJson(), KEY_THEME_META_DATA);
        } else if ((str2 == null || str2.length() == 0) && ((str = this.themeUrl) == null || str.length() == 0)) {
            jsonObject.addProperty("theme_id", "");
            jsonObject.addProperty("theme_custom_url", "");
        } else {
            String str4 = this.themeUrl;
            if (str4 == null || !StringsKt.startsWith(str4, "http", false)) {
                jsonObject.addProperty("theme_id", this.themeId);
            } else {
                jsonObject.addProperty("theme_custom_url", this.themeUrl);
            }
        }
        byte[] bytes = jsonObject.toString().getBytes(Charsets.UTF_8);
        bytes.getClass();
        return bytes;
    }
```
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/p002chat/theme/ChatThemePreviewViewModel.java`; url=https://api.groupme.com/v3/groups/{var}/update; nearby path fragments: `https://`, `/groups/`, `/subgroups/`, `https://`, `/conversations/`, `/theme`

#### UpdateTopicRequest

- File: `com/groupme/android/group/UpdateTopicRequest.java`
- Extends: `ModifyTopicRequest`
- Response model(s): `UpdateGroupRequest.GroupUpdateInfo`, `TopicResponse`
- Method: `PUT`
- URL: `https://api.groupme.com/v3/groups/{group_id}/subgroups/{topic_id}`
- JSON fields:
  - `topic`: `this.mGroup.getName()`
  - `description`: `this.mGroup.getDesc()`
  - `avatar_url`: `this.mGroup.getAvatarUrl()`
  - `group_type`: `this.mGroup.getType()`

#### UserDirectoriesRequest

- File: `com/groupme/android/group/directory/requests/UserDirectoriesRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `Directory[]`, `Directory.UserDirectoriesEnvelope`
- Gson-serialized: `userDirectoriesEnvelope`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/group/directory/DirectoryController.java`; method=`GET`; url=https://api.groupme.com/v3/directories


### Area: image (8)

#### BingImageRequest

- File: `com/groupme/android/image/picker/media_search/bing/BingImageRequest.java`
- Extends: `BaseRequest`
- Response model(s): `BingResponse`
- Method: `GET`
- URL: `https://media-proxy.groupme.com/json.aspx?Sources={var}image&Query={var}&Image.Offset={var}`

#### BingVideoRequest

- File: `com/groupme/android/image/picker/media_search/bing/BingVideoRequest.java`
- Extends: `BaseRequest`
- Response model(s): `BingResponse`
- Method: `GET`
- URL: `https://media-proxy.groupme.com/json.aspx?Sources=video&Query={var}&Video.Offset={var}`

#### CuratedMediaRequest

- File: `com/groupme/android/image/picker/media_search/CuratedMediaRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `CuratedMedia`
- Method: `GET`
- URL: `https://api.groupme.com/v1/curated-media`

#### ErrorResponseCache

- File: `com/groupme/android/image/ErrorResponseCache.java`
- Response model(s): `String, String`
- JSON fields:
  - `cache_version`: `Integer.valueOf(i)`
  - `keys`: `gson.toJsonTree(snapshot())`
- Gson-serialized: `jsonObject, fileWriter`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/image/UILImageLoader.java`

#### GifFetchRequest

- File: `com/groupme/android/image/GifFetchRequest.java`
- Extends: `BaseRequest`
- Response model(s): `byte[]`
- Method: `GET`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/image/ImageServiceUploader.java`

#### GifLoadRequest

- File: `com/groupme/android/image/GifLoadRequest.java`
- Extends: `BaseRequest`
- Response model(s): `byte[]`
- Method: `GET`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/image/GifLoader.java`

#### GifvRequest

- File: `com/groupme/android/image/GifvRequest.java`
- Extends: `BaseRequest`
- Response model(s): `File`
- Method: `GET`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/widget/GifvView.java`

#### GiphySearchRequest

- File: `com/groupme/android/image/picker/media_search/giphy/GiphySearchRequest.java`
- Extends: `BaseRequest`
- Response model(s): `GiphyResult`
- Method: `GET`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/image/picker/media_search/giphy/GiphySearchFragment.java`


### Area: location (1)

#### CurrentLocationRequest

- File: `com/groupme/android/location/CurrentLocationRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `Location.Point`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/location/LocationManagerKt.java`; method=`GET`


### Area: login (4)

#### CancelAccountDeletionRequest

- File: `com/groupme/android/login/CancelAccountDeletionRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `CancelEvictionEnvelope`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/login/LoginActivity$$ExternalSyntheticLambda0.java`; method=`POST`

#### InstallationRequest

- File: `com/groupme/android/login/InstallationRequest.java`
- Extends: `BaseAuthenticatedRequest`
- JSON fields:
  - `client_id`: `this.mClientId`
  - `platform`: `Endpoints.PLATFORM`
  - `model`: `Build.MODEL`
  - `manufacturer`: `Build.MANUFACTURER`
  - `os_version`: `Build.VERSION.RELEASE`
  - `app_version`: `Configuration.getInstance().getVersionString()`
  - `locale`: `Locale.getDefault().toString()`
  - `language`: `Locale.getDefault().getLanguage()`
  - `installation`: `jsonObject`
- Body source:
```java
public final byte[] getBody() {
        JsonObject jsonObject = new JsonObject();
        jsonObject.addProperty("client_id", this.mClientId);
        jsonObject.addProperty("platform", Endpoints.PLATFORM);
        jsonObject.addProperty("model", Build.MODEL);
        jsonObject.addProperty("manufacturer", Build.MANUFACTURER);
        jsonObject.addProperty("os_version", Build.VERSION.RELEASE);
        jsonObject.addProperty("app_version", Configuration.getInstance().getVersionString());
        jsonObject.addProperty("locale", Locale.getDefault().toString());
        jsonObject.addProperty(PlaceTypes.COUNTRY, Locale.getDefault().getCountry());
        jsonObject.addProperty("language", Locale.getDefault().getLanguage());
        JsonObject jsonObject2 = new JsonObject();
        jsonObject2.add(jsonObject, "installation");
        return jsonObject2.toString().getBytes();
    }
```
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/login/InstallationRequest.java`; method=`POST`; url=https://api.groupme.com/v3/installations

#### LoginRequest

- File: `com/groupme/android/login/LoginRequest.java`
- Extends: `BaseRequest`
- Response model(s): `LoginResponse`
- Method: `POST`
- URL: `https://v2.groupme.com/access_tokens`
- Endpoint builders: `Endpoints.Users.getDeleteSmsModeUrl(`
- Request body: none observed

#### MfaLoginRequest

- File: `com/groupme/android/login/MfaLoginRequest.java`
- Extends: `BaseRequest`
- Response model(s): `LoginResponse`
- Method: `POST`
- URL: `https://v2.groupme.com/access_tokens`
- Endpoint builders: `Endpoints.Users.getDeleteSmsModeUrl(`
- JSON fields:
  - `username`: `this.mEmail.trim()`
  - `password`: `this.mPassword`
  - `grant_type`: `UpdateProfileRequest.KEY_PASSWORD`
  - `app_id`: `Installation.getPlatformId()`
  - `app_version`: `Integer.toString(Configuration.getInstance().getVersionCode())`
  - `device_id`: `Installation.getOrCreateDeviceId(this.mContext)`
  - `code`: `this.mCode`
  - `verification`: `jsonObject2`
- Body source:
```java
public final byte[] getBody() {
        JsonObject jsonObject = new JsonObject();
        jsonObject.addProperty("username", this.mEmail.trim());
        jsonObject.addProperty(UpdateProfileRequest.KEY_PASSWORD, this.mPassword);
        jsonObject.addProperty("grant_type", UpdateProfileRequest.KEY_PASSWORD);
        jsonObject.addProperty("app_id", Installation.getPlatformId());
        jsonObject.addProperty("app_version", Integer.toString(Configuration.getInstance().getVersionCode()));
        jsonObject.addProperty("device_id", Installation.getOrCreateDeviceId(this.mContext));
        JsonObject jsonObject2 = new JsonObject();
        jsonObject.add(jsonObject2, KEY_VERIFICATION);
        jsonObject2.addProperty(KEY_CODE, this.mCode);
        return jsonObject.toString().getBytes();
    }
```


### Area: media (1)

#### MediaUploadUrlRequest

- File: `com/groupme/android/media/MediaUploadUrlRequest.java`
- Extends: `BaseAuthenticationRequestWithRetry`
- Response model(s): `UploadUrlsModel`
- Method: `POST`
- URL: `https://m.groupme.com{var}/uploads`
- JSON fields:
  - `extension`: `this.uploadRequestModel.getExtension()`
  - `senderId`: `this.uploadRequestModel.getSenderId()`
  - `fileSize`: `this.uploadRequestModel.getFileSize()`
  - `width`: `Integer.valueOf(resolution.getWidth())`
  - `height`: `Integer.valueOf(resolution.getHeight())`
  - `groupId`: `this.uploadRequestModel.getGroupId()`
- Gson-serialized: `(JsonElement) jsonObject`
- Body source:
```java
public final byte[] getBody() {
        Gson gson = GsonHelper.getInstance().getGson();
        JsonObject jsonObject = new JsonObject();
        jsonObject.addProperty("extension", this.uploadRequestModel.getExtension());
        jsonObject.addProperty("senderId", this.uploadRequestModel.getSenderId());
        jsonObject.addProperty(this.uploadRequestModel.getFileSize(), "fileSize");
        MediaResolution resolution = this.uploadRequestModel.getResolution();
        if (resolution != null) {
            jsonObject.addProperty(Integer.valueOf(resolution.getWidth()), "width");
            jsonObject.addProperty(Integer.valueOf(resolution.getHeight()), "height");
        }
        String groupId = this.uploadRequestModel.getGroupId();
        if (groupId != null && groupId.length() != 0) {
            jsonObject.addProperty("groupId", this.uploadRequestModel.getGroupId());
        }
        byte[] bytes = gson.toJson((JsonElement) jsonObject).getBytes(Charsets.UTF_8);
        bytes.getClass();
        return bytes;
    }
```


### Area: message (10)

#### ApproveMessageRequest

- File: `com/groupme/android/message/ApproveMessageRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `POST`
- URL: `https://api.groupme.com/v3/chats/{var}/approve`
- Request body: none observed

#### DeleteMessageRequest

- File: `com/groupme/android/message/DeleteMessageRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `DELETE`
- URL: `https://api.groupme.com/v3/conversations/{var}/messages/{var}`
- Request body: none observed

#### EditMessageRequest

- File: `com/groupme/android/message/EditMessageRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `Message.SingleMessageResponse`
- Method: `PUT`
- URL: `https://api.groupme.com/v4/groups/{var}/messages/{var}`
- URL: `https://api.groupme.com/v4/direct_messages/{var}/messages/{var}`
- Gson-serialized: `(JsonElement) editMessagePayloadBuilder.build()`; `this.newMessage.getMentions()`; `this.newMessage.getEmojiCharMap()`
- Body source:
```java
public final byte[] getBody() {
        updateMessageLocally(false);
        EditMessagePayloadBuilder editMessagePayloadBuilder = new EditMessagePayloadBuilder();
        editMessagePayloadBuilder.setMessageText(this.newMessage.getMessageText());
        editMessagePayloadBuilder.setMentions(this.newMessage.getMentions());
        editMessagePayloadBuilder.setEmojiCharMap(this.newMessage.getEmojiCharMap(), this.newMessage.getEmojiPlaceholder());
        byte[] bytes = GsonHelper.getInstance().getGson().toJson((JsonElement) editMessagePayloadBuilder.build()).getBytes(Charsets.UTF_8);
        bytes.getClass();
        return bytes;
    }
```

#### FavoriteRequest

- File: `com/groupme/android/message/FavoriteRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `POST`
- URL: `https://api.groupme.com/v3/messages/{var}/{var}/{var}`
- Endpoint builders: `Endpoints.Messages.postFavoritesUrl(`
- Request body: none observed

#### GetMessagesRequest

- File: `com/groupme/android/message/GetMessagesRequest.java`
- Extends: `BaseCorrelatedAuthenticationRequest`
- Response model(s): `Message.IndexResponse`, `Message.DirectMessageIndexResponse`, `Message.GroupIndexResponse`
- Method: `GET`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/message/MessageService.java`

#### GetReactionsListRequest

- File: `com/groupme/android/message/GetReactionsListRequest.java`
- Extends: `AssetRequest`
- Inherits: `AssetRequest` (method/URL from base class constructor)
- Response model(s): `List<? extends MessageReaction>`
- Method: `GET`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/p007util/GroupMeAssetManager.java`; url=https://cdn.groupme.com/assets/reactions.json?version={var}; nearby path fragments: `https://`, `/assets/reactions.json?version=`

#### PinMessageRequest

- File: `com/groupme/android/message/PinMessageRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `POST`
- Request body: none observed
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/p007util/PinMessageUtils.java`

#### PostMessageRequest

- File: `com/groupme/android/message/PostMessageRequest.java`
- Extends: `BaseCorrelatedAuthenticationRequest`
- Response model(s): `Message.SendMessageResponse`
- Method: `POST`
- URL: `https://api.groupme.com/v3/groups/{var}/messages`
- Endpoint builders: `Endpoints.Messages.postUrl(`
- JSON fields:
  - `type`: `Message.Attachment.TYPE_AUDIO`
  - `url`: `mediaAttachment.getMediaUrl()`
  - `peaks`: `mediaAttachment.getWaveform()`
  - `transcript_url`: `mediaAttachment.getTranscriptUrl()`
  - `type`: `Message.Attachment.TYPE_FILE`
  - `file_id`: `str`
  - `type`: `emoji`
  - `placeholder`: `str`
  - `type`: `image`
  - `url`: `str`
  - `blur_hash`: `str3`
  - `source_url`: `str2`
  - `locale`: `locale.toLanguageTag()`
  - `type`: `location`
  - `name`: `venue.name`
  - `lat`: `Double.valueOf(venue.latitude)`
  - `lng`: `Double.valueOf(venue.longitude)`
  - `text`: `str`
  - `recipient_id`: `str`
  - `type`: `Message.Attachment.TYPE_REPLY`
  - `reply_id`: `reply.id`
  - `base_reply_id`: `reply.base_id`
  - `source_guid`: `str`
  - `time_zone`: `timeZone.getID()`
  - `type`: `Message.Attachment.TYPE_VIDEO`
  - `preview_url`: `str2`
  - `attachments`: `this.mAttachmentArray`
  - `charmap`: `gson.toJsonTree(iArr)`
  - `supported_cards`: `jsonArray`
- Gson-serialized: `(JsonElement) messagePayloadBuilder.build()`
- Body source:
```java
public final byte[] getBody() {
        try {
            if (this.mMessage.getVideoUri() != null && this.mMessage.getVideoServiceUrl() == null) {
                AttachmentEvent.setAttachmentStartTime(this.mMessage.getSourceGuid());
                VideoServiceUploader.VideoTranscodeResponse videoTranscodeResponseUploadVideo = uploadVideo();
                AttachmentEvent.setAttachmentCompleteTime(this.mMessage.getSourceGuid());
                if (!cleanupVideoAfterMessageSend) {
                    this.mMessage.setVideoUri(null);
                }
                this.mMessage.setVideoServiceUrl(videoTranscodeResponseUploadVideo.url);
                this.mMessage.setVideoPreview(videoTranscodeResponseUploadVideo.thumbnail_url);
                ECSManager.get().getClass();
                if (ECSManager.getEcsConfigs().getMediaVNext().getCombinedMediaCarousel().getEnabled() && !this.mMessage.getMediaAttachments().isEmpty()) {
                    String sourceGuid = this.mMessage.getSourceGuid();
                    MediaAttachmentRepository.INSTANCE.getClass();
                    if (MediaAttachmentRepository.Companion.hasCancelledUploads(sourceGuid)) {
                        File file = new File(this.mMessage.getVideoUri());
                        if (file.exists()) {
                            cleanUpTempFile(file);
                        }
                        this.mMessage.setVideoUri("");
                        this.mMessage.setVideoServiceUrl("");
                        this.mMessage.setVideoPreview("");
                        if (!this.mMessage.getMediaAttachments().isEmpty()) {
                            this.mMessage.getMediaAttachments().remove(0);
                        }
                        this.hasDeletedMedia = MediaAttachmentRepository.Companion.hasCancelledUploads(this.mMessage.getSourceGuid());
                        MediaAttachmentRepository.removeAllCancelledUploads(this.mMessage.getSourceGuid());
                        return new byte[0];
                    }
                    MediaAttachmentRepository.updateFinalUploadState(2, getContext(), this.mMessage.getSourceGuid(), ((MediaAttachment) this.mMessage.getMediaAttachments().get(0)).getId());
                    ((MediaAttachment) this.mMessage.getMediaAttachments().get(0)).setPreviewUrl(videoTranscodeResponseUploadVideo.thumbnail_url);
                    ((MediaAttachment) this.mMessage.getMediaAttachments().get(0)).setMediaUrl(videoTranscodeResponseUploadVideo.url);
                    MediaAttachmentRepository.batchInflightMessageMediaAttachments(this.mContext, this.mMessage);
                }
            } else if (this.mMessage.getDocumentUri() != null && this.mMessage.getDocumentFileId() == null) {
                AttachmentEvent.setAttachmentStartTime(this.mMessage.getSourceGuid());
                String conversationId = this.mMessage.getConversationId();
                if (this.mMessage.getConversationType() == 1) {
                    conversationId = MessageUtils.getCombinedConversationIdForDM(AccountUtils.getUserId(getContext()), conversationId);
                }
                DocumentServiceUploader.DocumentUploadResponse documentUploadResponseUploadDocument = DocumentServiceUploader.uploadDocument(getContext(), this.mMessage, conversationId, this.mScenarioId);
                AttachmentEvent.setAttachmentCompleteTime(this.mMessage.getSourceGuid());
                if (documentUploadResponseUploadDocument != null) {
                    DocumentServiceUploader.DocumentUploadStatusResponse uploadStatus = DocumentServiceUploader.getUploadStatus(getContext(), conversationId, documentUploadResponseUploadDocument.getJobId());
                    this.mScenarioProps.put("fileSize", String.valueOf(this.mMessage.getDocument().file_size));
                    this.mScenarioProps.put("mimeType", this.mMessage.getDocument().mime_type);
                    if (uploadStatus != null) {
                        this.mMessage.setDocumentFileId(uploadStatus.file_id);
                        trackStep("Document Upload Ended", ScenarioEvent.StepStatus.OK, null);
                    } else {
                        trackStep("Document Upload Ended", ScenarioEvent.StepStatus.ERROR, "Error getting document upload status");
                    }
                } else {
                    LogUtils.e("Error uploading document");
                }
            }
            String blurHash = !this.mMessage.getMediaAttachments().isEmpty() ? ((MediaAttachment) this.mMessage.getMediaAttachments().get(0)).getBlurHash() : null;
            MessagePayloadBuilder messagePayloadBuilder = new MessagePayloadBuilder();
            messagePayloadBuilder.setSourceGuid(this.mMessage.getSourceGuid());
            messagePayloadBuilder.setMessageText(this.mMessage.getMessageText());
            messagePayloadBuilder.setLocation(this.mMessage.getLocation());
            messagePayloadBuilder.setMentions(this.mMessage.getMentions());
            messagePayloadBuilder.setEmojiCharMap(this.mMessage.getEmojiCharMap(), this.mMessage.getEmojiPlaceholder());
            messagePayloadBuilder.setVideoUrl(this.mMessage.getVideoServiceUrl(), this.mMessage.getVideoPreview(), blurHash);
            messagePayloadBuilder.setAudioUrl(this.mContext, this.mMessage);
            messagePayloadBuilder.setDocumentId(this.mMessage.getDocumentFileId());
            messagePayloadBuilder.setReply(this.mMessage.getReply());
            String[] imageServiceUriList = this.mMessage.getImageServiceUriList();
            if (!ArrayUtils.isArrayEmpty(imageServiceUriList)) {
                for (int i = 0; i < this.mMessage.getOriginalImageUrlList().length; i++) {
                    messagePayloadBuilder.setImageUrl(imageServiceUriList[i], this.mMessage.getOriginalImageUrlList()[i], ((MediaAttachment) this.mMessage.getMediaAttachments().get(i)).getBlurHash());
                    if (!this.mMessage.getMediaAttachments().isEmpty() && this.mMessage.getMediaAttachments().size() > i) {
                        ((MediaAttachment) this.mMessage.getMediaAttachments().get(i)).setMediaUrl(imageServiceUriList[i]);
                    }
                }
                MediaAttachmentRepository.batchInflightMessageMediaAttachments(this.mContext, this.mMessage);
            }
            if (this.mMessage.getConversationType() == 1) {
                messagePayloadBuilder.setRecipientId(this.mMessage.getConversationId());
                if (CopilotV2State.isCopilotChat(this.mMessage.getConversationId())) {
                    messagePayloadBuilder.setLocale(Locale.getDefault());
                    messagePayloadBuilder.setTimeZone(TimeZone.getDefault());
                    if (CopilotV2State.isStudyToolsEnabled()) {
                        ArrayList arrayListSupportedCardTypes = CopilotCardRegistry.INSTANCE.getInstance().supportedCardTypes();
                        if (!arrayListSupportedCardTypes.isEmpty()) {
                            messagePayloadBuilder.setSupportedCards(arrayListSupportedCardTypes);
                        }
                    }
                }
            }
            byte[] bytes = GsonHelper.getInstance().getGson().toJson((JsonElement) messagePayloadBuilder.build()).getBytes();
            trackStep("Message Send API Invoked", ScenarioEvent.StepStatus.OK, null);
            AttachmentEvent.setServerSendingStartTime(this.mMessage.getSourceGuid());
            return bytes;
        } catch (Exception e) {
            failMessage(e, null, e.toString());
            -Requests$.ExternalSyntheticBUOutline0.m("Failed uploading service", e);
            return null;
        }
    }
```

#### ReactionRequest

- File: `com/groupme/android/message/ReactionRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `POST`
- URL: `https://api.groupme.com/v3/messages/{var}/{var}/{var}`
- Endpoint builders: `Endpoints.Messages.postFavoritesUrl(`
- JSON fields:
  - `type`: `this.reaction.type`
  - `pack_id`: `Integer.valueOf(reaction.pack_id)`
  - `pack_index`: `Integer.valueOf(this.reaction.pack_index)`
  - `code`: `reaction.code`
  - `like_icon`: `jsonObject`
- Body source:
```java
public final byte[] getBody() {
        if (this.isLiked) {
            return super.getBody();
        }
        JsonObject jsonObject = new JsonObject();
        jsonObject.addProperty("type", this.reaction.type);
        boolean zEquals = this.reaction.type.equals("emoji");
        Message.Reaction reaction = this.reaction;
        if (zEquals) {
            jsonObject.addProperty(Integer.valueOf(reaction.pack_id), "pack_id");
            jsonObject.addProperty(Integer.valueOf(this.reaction.pack_index), "pack_index");
        } else {
            jsonObject.addProperty("code", reaction.code);
        }
        JsonObject jsonObject2 = new JsonObject();
        jsonObject2.add(jsonObject, "like_icon");
        byte[] bytes = jsonObject2.toString().getBytes(Charsets.UTF_8);
        bytes.getClass();
        return bytes;
    }
```

#### SingleMessageRequest

- File: `com/groupme/android/message/SingleMessageRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `Message`, `Message.SingleMessageResponse`
- Method: `GET`
- Query params: `profile`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/likes/LikesLoader.java`


### Area: multi_factor_auth (4)

#### CheckVerificationStatusRequest

- File: `com/groupme/android/multi_factor_auth/CheckVerificationStatusRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `LongPinState`, `MfaChannelEnvelope`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/multi_factor_auth/MfaPollingService.java`; method=`GET`; url=https://api.groupme.com/v3/verifications/{var}

#### ConfirmPinRequest

- File: `com/groupme/android/multi_factor_auth/ConfirmPinRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `POST`
- URL: `https://api.groupme.com/v3/verifications/{var}/confirm`
- JSON fields:
  - `pin`: `this.mPin`
  - `verification`: `jsonObject2`
- Body source:
```java
public final byte[] getBody() {
        JsonObject jsonObject = new JsonObject();
        JsonObject jsonObject2 = new JsonObject();
        jsonObject.add(jsonObject2, KEY_VERIFICATION);
        jsonObject2.addProperty(KEY_PIN, this.mPin);
        return jsonObject.toString().getBytes();
    }
```

#### CreateMfaChannelRequest

- File: `com/groupme/android/multi_factor_auth/CreateMfaChannelRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `MfaChannelEnvelope`
- Method: `POST`
- URL: `https://api.groupme.com/v3/user/mfa/channel`
- JSON fields:
  - `method`: `phone_number`
  - `code`: `this.mCode`
  - `channel`: `jsonObject2`
  - `verification`: `jsonObject3`
- Body source:
```java
public final byte[] getBody() {
        JsonObject jsonObject = new JsonObject();
        JsonObject jsonObject2 = new JsonObject();
        jsonObject.add(jsonObject2, KEY_CHANNEL);
        jsonObject2.addProperty(KEY_METHOD, "phone_number");
        if (!TextUtils.isEmpty(this.mCode)) {
            JsonObject jsonObject3 = new JsonObject();
            jsonObject.add(jsonObject3, KEY_VERIFICATION);
            jsonObject3.addProperty(KEY_CODE, this.mCode);
        }
        return jsonObject.toString().getBytes();
    }
```

#### InitiateVerificationRequest

- File: `com/groupme/android/multi_factor_auth/InitiateVerificationRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `POST`
- URL: `https://api.groupme.com/v3/verifications/{var}/initiate`
- JSON fields:
  - `client_id`: `this.mClientId`
  - `method`: `sms`
  - `method`: `email`
  - `verification`: `jsonObject2`
- Body source:
```java
public final byte[] getBody() {
        JsonObject jsonObject = new JsonObject();
        JsonObject jsonObject2 = new JsonObject();
        jsonObject.add(jsonObject2, KEY_VERIFICATION);
        jsonObject2.addProperty(KEY_CLIENT_ID, this.mClientId);
        int iOrdinal = this.mSendMethod.ordinal();
        if (iOrdinal == 0) {
            jsonObject2.addProperty(KEY_METHOD, VALUE_SMS);
        } else if (iOrdinal == 1) {
            jsonObject2.addProperty(KEY_METHOD, VALUE_EMAIL);
        }
        return jsonObject.toString().getBytes();
    }
```


### Area: net (4)

#### BaseAuthenticatedRequest

- File: `com/groupme/android/net/BaseAuthenticatedRequest.java`
- Extends: `BaseRequest`
- Response model(s): `T`, `Map`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/login/LoginRequest.java`; method=`POST`; url=https://api.groupme.com/v3/users/sms_mode/delete

#### GetGroupMembersPresenceRequest

- File: `com/groupme/android/net/presence/GetGroupMembersPresenceRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `GroupMembersPresenceResponse`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/group/member/MembersFragment.java`; method=`GET`; url=https://api.groupme.com/v1/presence/groups/{var}/members

#### GetUserPresenceRequest

- File: `com/groupme/android/net/presence/GetUserPresenceRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `UserPresenceResponse`
- Method: `GET`
- URL: `https://api.groupme.com/v1/presence/users/{var}`
- Query params: `directory_id`, `group_id`

#### UpdateUserPresenceRequest

- File: `com/groupme/android/net/presence/UpdateUserPresenceRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `JSONObject`
- Method: `PUT`
- URL: `https://api.groupme.com/v1/presence/status`
- Gson-serialized: `new UpdatePresenceRequestBody(this.status, this.manual ? Boolean.TRUE : null)`
- Body source:
```java
public final byte[] getBody() {
        byte[] bytes = GsonHelper.getInstance().getGson().toJson(new UpdatePresenceRequestBody(this.status, this.manual ? Boolean.TRUE : null)).getBytes(Charsets.UTF_8);
        bytes.getClass();
        return bytes;
    }
```


### Area: notification (17)

#### AlbumUploadNotification

- File: `com/groupme/android/notification/AlbumUploadNotification.java`
- Body source:
```java
public final CharSequence getBody() {
        String string = this.mContext.getString(R.string.uploading_content_text);
        string.getClass();
        return string;
    }
```
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/album/work/AlbumAddWorker.java`

#### AlertNotification

- File: `com/groupme/android/notification/AlertNotification.java`
- Body source:
```java
public final CharSequence getBody() {
        return this.mText;
    }
```
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/push/GroupMeFcmListenerService.java`

#### CallNotification

- File: `com/groupme/android/notification/CallNotification.java`
- Body source:
```java
public final CharSequence getBody() {
        return this.notificationText;
    }
```
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/push/GroupMeFcmListenerService.java`

#### CampaignNotification

- File: `com/groupme/android/notification/CampaignNotification.java`
- Body source:
```java
public final CharSequence getBody() {
        return this.body;
    }
```
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/push/GroupMeFcmListenerService.java`

#### ConversationMentionNotification

- File: `com/groupme/android/notification/ConversationMentionNotification.java`
- Body source:
```java
public final CharSequence getBody() {
        Spanned spannedFromHtml = Html.fromHtml(this.mContext.getString(R.string.notif_mentioned_you_in, TextUtils.htmlEncode(this.conversationName)), 0);
        spannedFromHtml.getClass();
        return spannedFromHtml;
    }
```
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/notification/NotificationController.java`

#### ConversationMessageNotification

- File: `com/groupme/android/notification/ConversationMessageNotification.java`
- Body source:
```java
public final CharSequence getBody() {
        NotificationMessage notificationMessage = this.latestMessage;
        Context context = this.mContext;
        CharSequence formattedMessageText = notificationMessage.getFormattedMessageText(context, AccountUtils.getUserId(context));
        if (formattedMessageText == null) {
            formattedMessageText = notificationMessage.getSharedSomethingText(this.mContext);
            if (formattedMessageText == null && (formattedMessageText = notificationMessage.getMessageText()) == null) {
                formattedMessageText = "";
            }
        } else {
            if (formattedMessageText.length() <= 0) {
                formattedMessageText = null;
            }
            if (formattedMessageText == null) {
                formattedMessageText = notificationMessage.getSharedSomethingText(this.mContext);
                if (formattedMessageText == null) {
                    formattedMessageText = "";
                }
            }
        }
        if (this.conversationType != 0) {
            return formattedMessageText;
        }
        return notificationMessage.getSenderName() + ": " + ((Object) formattedMessageText);
    }
```
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/notification/NotificationController.java`

#### DirectMessageRequestNotification

- File: `com/groupme/android/notification/DirectMessageRequestNotification.java`
- Body source:
```java
public final CharSequence getBody() {
        String string = this.mContext.getString(R.string.dm_request_notif_text, this.conversationName);
        string.getClass();
        return string;
    }
```
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/message/MessageService.java`

#### FileUploadNotification

- File: `com/groupme/android/notification/FileUploadNotification.java`
- Body source:
```java
public final CharSequence getBody() {
        String string = this.mContext.getString(R.string.uploading_content_text);
        string.getClass();
        return string;
    }
```

#### InboxMentionNotification

- File: `com/groupme/android/notification/InboxMentionNotification.java`
- Body source:
```java
public final CharSequence getBody() {
        return this.mInboxLines.get(0);
    }
```
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/notification/NotificationController.java`

#### InboxMessageNotification

- File: `com/groupme/android/notification/InboxMessageNotification.java`
- Body source:
```java
public CharSequence getBody() {
        return this.mInboxLines.get(0);
    }
```
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/notification/NotificationController.java`

#### IncomingCallNotification

- File: `com/groupme/android/notification/IncomingCallNotification.java`
- Body source:
```java
public final CharSequence getBody() {
        String str = this.notificationText;
        return str != null ? str : "";
    }
```
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/calling/sdk/acssdk/ACSConnector.java`

#### JoinRequestNotification

- File: `com/groupme/android/notification/JoinRequestNotification.java`
- Body source:
```java
public final CharSequence getBody() {
        return this.mNotificationText;
    }
```
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/push/GroupMeFcmListenerService.java`

#### LikeNotification

- File: `com/groupme/android/notification/LikeNotification.java`
- Body source:
```java
public final CharSequence getBody() {
        return getMessageText();
    }
```
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/notification/NotificationController.java`

#### MessageFailedNotification

- File: `com/groupme/android/notification/MessageFailedNotification.java`
- Body source:
```java
public final CharSequence getBody() {
        if (this.mInProgress) {
            return this.mContext.getString(R.string.notif_sending);
        }
        boolean zIsEmpty = TextUtils.isEmpty(this.mMessage.getMessageText());
        InflightMessage inflightMessage = this.mMessage;
        if (zIsEmpty) {
            return this.mContext.getString(R.string.notif_message_failed_no_text, inflightMessage.getMessageText());
        }
        return this.mContext.getString(R.string.notif_message_failed, inflightMessage.getMessageText());
    }
```
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/event/request/EventCreateRequest.java`

#### RecapNotification

- File: `com/groupme/android/notification/RecapNotification.java`
- Body source:
```java
public final CharSequence getBody() {
        String string = this.mContext.getString(R.string.recap_notification_subtitle);
        string.getClass();
        return string;
    }
```
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/push/GroupMeFcmListenerService.java`

#### SingleMentionNotification

- File: `com/groupme/android/notification/SingleMentionNotification.java`
- Body source:
```java
public final CharSequence getBody() {
        String strHtmlEncode = TextUtils.htmlEncode(this.mMessage.getConversationName());
        return Html.fromHtml(this.mContext.getString(R.string.notif_mentioned_you_in, strHtmlEncode), 0);
    }
```
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/notification/NotificationController.java`

#### SingleMessageNotification

- File: `com/groupme/android/notification/SingleMessageNotification.java`
- Body source:
```java
public CharSequence getBody() {
        if (TextUtils.isEmpty(this.mTextHeader)) {
            return this.mMessage.getConversationType() == 0 ? TextUtils.concat(this.mMessage.getSenderName(), ": ", this.mText) : this.mText;
        }
        return TextUtils.concat(this.mTextHeader, ": ", this.mText);
    }
```
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/notification/LikeMessageReceiver.java`


### Area: p002chat (15)

#### CastMultiVoteRequest

- File: `com/groupme/android/p002chat/poll/CastMultiVoteRequest.java`
- Extends: `CastVoteRequest`
- Method: `POST`
- URL: `https://api.groupme.com/v3/poll/{var}/{var}`
- Body source:
```java
public final byte[] getBody() {
        JsonObject jsonObject = new JsonObject();
        JsonArray jsonArray = new JsonArray();
        for (String str : this.mOptionIds) {
            jsonArray.add(str);
        }
        jsonObject.add(jsonArray, GroupMeContract.PollOptionColumns.VOTES);
        return jsonObject.toString().getBytes();
    }
```

#### CastVoteRequest

- File: `com/groupme/android/p002chat/poll/CastVoteRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `Poll`
- Gson-serialized: `pollEnvelope`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/p002chat/poll/PollOptionsAdapter.java`; method=`POST`; url=https://api.groupme.com/v3/poll/{var}/{var}/{var}

#### ClearHistoryRequest

- File: `com/groupme/android/p002chat/settings/ClearHistoryRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `POST`
- URL: `https://v2.groupme.com/groups/{var}/clear_history`
- URL: `https://v2.groupme.com/direct_messages/clear_history?other_user_id={var}`
- Request body: none observed

#### CreatePollRequest

- File: `com/groupme/android/p002chat/poll/CreatePollRequest.java`
- Extends: `BaseCorrelatedAuthenticationRequest`
- Response model(s): `Poll.CreatePollResponse`
- Method: `POST`
- URL: `https://api.groupme.com/v3/poll/{var}`
- Gson-serialized: `this.mPoll.data`; `pollEnvelope`
- Body source:
```java
public final byte[] getBody() {
        String json = sGson.toJson(this.mPoll.data);
        LogUtils.d(json);
        byte[] bytes = json.getBytes();
        UUID uuid = this.mScenarioId;
        if (uuid != null) {
            TelemetryProvider.sScenarioManagerInstance.addScenarioStep(uuid, "Poll Create API Invoked", ScenarioEvent.StepStatus.OK, (HashMap) null);
        }
        AttachmentEvent.setServerSendingStartTime(this.mMessage.getSourceGuid());
        return bytes;
    }
```

#### DeleteChatRequest

- File: `com/groupme/android/p002chat/DeleteChatRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `DELETE`
- URL: `https://api.groupme.com/v3/chats/{var}`
- Request body: none observed

#### EndPollRequest

- File: `com/groupme/android/p002chat/poll/EndPollRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `Poll`
- Method: `POST`
- URL: `https://api.groupme.com/v3/poll/{var}/{var}/end`
- Gson-serialized: `pollEnvelope`

#### EventRefreshRequest

- File: `com/groupme/android/p002chat/calendar/EventRefreshRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `Event`, `Event.SingleResponse`
- Method: `GET`
- URL: `https://api.groupme.com/v3/conversations/{var}/events/show?event_id={var}`
- Endpoint builders: `Endpoints.Events.showUrl(`

#### GalleryRequest

- File: `com/groupme/android/p002chat/gallery/GalleryRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `Gallery.GalleryResponse`
- Method: `GET`
- URL: `https://api.groupme.com/v3/conversations/{var}/gallery`
- Query params: `before`, `since`
- Endpoint builders: `Endpoints.Gallery.getUrlBuilder(`
- Gson-serialized: `attachment.charmap`; `attachment2.charmap`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/p002chat/mediacanvas/MediaCanvasActivity.java`; method=`PUT`

#### GetAllPollsRequest

- File: `com/groupme/android/p002chat/poll/GetAllPollsRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `GET`
- URL: `https://api.groupme.com/v3/poll/{var}`
- Endpoint builders: `Endpoints.Polls.getAllUrl(`

#### InlineDownloaderRequest

- File: `com/groupme/android/p002chat/inline/InlineDownloaderRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `InlineContentModel`
- Method: `GET`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/p002chat/inline/InlineContentLoader.java`

#### NearbyVenuesRequest

- File: `com/groupme/android/p002chat/attachment/location/NearbyVenuesRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `ArrayList<Venue>`, `Venue.VenuesResponse`
- Method: `GET`
- URL: `https://api.groupme.com/v1/location/nearby?latitude={var}&longitude={var}`
- Endpoint builders: `Endpoints.Location.getNearbyLocationsUrl(`

#### PollRefreshRequest

- File: `com/groupme/android/p002chat/poll/PollRefreshRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `Poll`
- Method: `GET`
- URL: `https://api.groupme.com/v3/poll/{var}/{var}`

#### ReadReceiptRequest

- File: `com/groupme/android/p002chat/ReadReceiptRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `POST`
- URL: `https://v2.groupme.com/read_receipts`
- JSON fields:
  - `chat_id`: `strM`
  - `message_id`: `string`
  - `read_receipt`: `jsonObject`
- Body source:
```java
public final byte[] getBody() {
        String strM;
        JsonObject jsonObject = new JsonObject();
        String userId = AccountUtils.getUserId(this.mContext);
        if (Long.parseLong(this.mUserId) < Long.parseLong(userId)) {
            Locale locale = Locale.US;
            strM = IntIntPair$.ExternalSyntheticOutline0.m(this.mUserId, RelationshipUtils.SEPARATOR_API, userId);
        } else {
            Locale locale2 = Locale.US;
            strM = IntIntPair$.ExternalSyntheticOutline0.m(userId, RelationshipUtils.SEPARATOR_API, this.mUserId);
        }
        jsonObject.addProperty("chat_id", strM);
        Locale locale3 = Locale.US;
        Cursor cursorQuery = this.mContext.getContentResolver().query(GroupMeContract.Conversations.buildMessagesUri(this.mUserId), new String[]{"message_id"}, "user_id <> ? AND message_id IS NOT NULL", new String[]{AccountUtils.getUserId(this.mContext)}, "created_at DESC LIMIT 1");
        String string = null;
        try {
            if (cursorQuery != null) {
                try {
                    string = cursorQuery.moveToFirst() ? cursorQuery.getString(0) : null;
                    cursorQuery.close();
                } catch (RuntimeException e) {
                    AndroidUtils.logAndRethrow(e);
                    throw null;
                }
            }
            jsonObject.addProperty("message_id", string);
            JsonObject jsonObject2 = new JsonObject();
            jsonObject2.add(jsonObject, "read_receipt");
            return jsonObject2.toString().getBytes();
        } catch (Throwable th) {
            cursorQuery.close();
            throw th;
        }
    }
```

#### TranscriptFetchRequest

- File: `com/groupme/android/p002chat/voice/TranscriptFetchRequest.java`
- Extends: `BaseRequest`
- Response model(s): `TranscriptResponse`
- Method: `GET`

#### VenuesRequest

- File: `com/groupme/android/p002chat/attachment/location/VenuesRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `ArrayList<Venue>`, `Venue.VenuesResponse`
- Method: `GET`
- URL: `https://api.groupme.com/v1/location/places?`
- Query params: `limit`, `ll`, `near`, `query`


### Area: p003conversation (6)

#### GetChatsRequest

- File: `com/groupme/android/p003conversation/GetChatsRequest.java`
- Extends: `BaseAuthenticationRequestWithRetry`
- Response model(s): `Chat.IndexResponse`
- Method: `GET`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/p003conversation/ConversationUtils.java`; url=https://api.groupme.com/v3/chats?page={var}&per_page={var}&include=unread_count

#### GetGroupsRequest

- File: `com/groupme/android/p003conversation/GetGroupsRequest.java`
- Extends: `BaseAuthenticationRequestWithRetry`
- Response model(s): `Group.IndexResponse`
- Method: `GET`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/p003conversation/ConversationUtils.java`; url=https://api.groupme.com/v3/groups?page={var}&per_page={var}&omit=memberships&include=unread_count; nearby path fragments: `v3/groups`

#### GetPinnedConversationsRequest

- File: `com/groupme/android/p003conversation/GetPinnedConversationsRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `PinnedConversationsResponse.Response`, `PinnedConversationsResponse`
- Gson-serialized: `(JsonElement) new JsonObject()`
- Body source:
```java
public final byte[] getBody() {
        return GsonHelper.getInstance().getGson().toJson((JsonElement) new JsonObject()).getBytes();
    }
```
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/HomeActivity.java`; method=`GET`; url=https://api.groupme.com/v4/pinned_conversations

#### HideFormerGroupRequest

- File: `com/groupme/android/p003conversation/archive/request/HideFormerGroupRequest.java`
- Extends: `BaseCorrelatedAuthenticationRequest`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/p003conversation/archive/repository/FormerGroupsRepository.java`; method=`POST`; url=https://api.groupme.com/v3/groups/{var}/memberships/hide_former

#### MarkAllAsReadRequest

- File: `com/groupme/android/p003conversation/MarkAllAsReadRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `MarkAllReadResponse`
- JSON fields:
  - `read_at`: `Long.valueOf(this.readAt)`
  - `conversation_ids`: `jsonArray`
- Body source:
```java
public final byte[] getBody() {
        JsonObject jsonObject = new JsonObject();
        JsonArray jsonArray = new JsonArray();
        Iterator<T> it = this.convIds.iterator();
        while (it.hasNext()) {
            jsonArray.add((String) it.next());
        }
        jsonObject.add(jsonArray, "conversation_ids");
        jsonObject.addProperty(Long.valueOf(this.readAt), "read_at");
        byte[] bytes = jsonObject.toString().getBytes(Charsets.UTF_8);
        bytes.getClass();
        return bytes;
    }
```

#### UpdatePinnedConversationsRequest

- File: `com/groupme/android/p003conversation/UpdatePinnedConversationsRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `PUT`
- URL: `https://api.groupme.com/v4/pinned_conversations`
- JSON fields:
  - `pinned_conversation_ids`: `jsonArray`
- Gson-serialized: `(JsonElement) jsonObject`
- Body source:
```java
public final byte[] getBody() {
        JsonArray jsonArray = new JsonArray();
        Iterator<String> it = this.mPinnedList.iterator();
        while (it.hasNext()) {
            jsonArray.add(it.next());
        }
        JsonObject jsonObject = new JsonObject();
        jsonObject.add(jsonArray, PINS_NAME);
        return GsonHelper.getInstance().getGson().toJson((JsonElement) jsonObject).getBytes();
    }
```


### Area: p004groupinvite (7)

#### DeclineGroupInviteRequest

- File: `com/groupme/android/p004groupinvite/DeclineGroupInviteRequest.java`
- Extends: `GroupInviteRequest`
- Response model(s): `GroupInviteDeclineOutcome`, `GroupInviteDeclineEnvelope`
- Method: `POST`
- URL: `https://api.groupme.com/v3/group_invites/{var}/decline?invite_version={var}`
- Query params: `invite_version`
- Endpoint builders: `Endpoints.GroupInvites.appendCardHint(`
- Body source:
```java
public final byte[] getBody() {
        if (!this.block) {
            return null;
        }
        String string = new JSONObject().put(BLOCK_KEY, true).toString();
        string.getClass();
        byte[] bytes = string.getBytes(Charsets.UTF_8);
        bytes.getClass();
        return bytes;
    }
```

#### DirectAddSettingsRepository

- File: `com/groupme/android/p004groupinvite/p005settings/DirectAddSettingsRepository.java`
- JSON fields:
  - `permission`: `Integer.valueOf(wireValue)`
  - `direct_add`: `jsonObject`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/DaggerGroupMeApplication_HiltComponents_SingletonC.java`

#### GetGroupInviteDetailRequest

- File: `com/groupme/android/p004groupinvite/GetGroupInviteDetailRequest.java`
- Extends: `GroupInviteRequest`
- Response model(s): `GroupInviteDetail`, `GroupInviteDetailEnvelope`
- Method: `GET`
- URL: `https://api.groupme.com/v3/group_invites/{var}?invite_version={var}`
- Query params: `invite_version`
- Endpoint builders: `Endpoints.GroupInvites.appendCardHint(`

#### GetGroupInvitesRequest

- File: `com/groupme/android/p004groupinvite/GetGroupInvitesRequest.java`
- Extends: `GroupInviteRequest`
- Response model(s): `GroupInvitePage`, `GroupInviteListEnvelope`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/p004groupinvite/GroupInviteRepository.java`; method=`GET`; url=https://api.groupme.com/v3/group_invites?page={var}&limit={var}; nearby path fragments: `https://`

#### GetInvitedMembersRequest

- File: `com/groupme/android/p004groupinvite/roster/GetInvitedMembersRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `InvitedRosterPage`
- Method: `GET`
- URL: `https://api.groupme.com/v3`
- Query params: `page`

#### JoinGroupInviteRequest

- File: `com/groupme/android/p004groupinvite/JoinGroupInviteRequest.java`
- Extends: `GroupInviteRequest`
- Response model(s): `GroupInviteJoinOutcome`, `GroupInviteMembershipEnvelope`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/p004groupinvite/GroupInviteRepository.java`; method=`POST`; url=https://api.groupme.com/v3/group_invites/{var}/join?invite_version={var}; nearby path fragments: `https://`

#### UndoInvitedMemberRequest

- File: `com/groupme/android/p004groupinvite/roster/UndoInvitedMemberRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `Unit`
- Method: `DELETE`
- URL: `https://api.groupme.com/v3`
- Query params: `invite_version`
- Request body: none observed


### Area: p007util (1)

#### AssetRequest

- File: `com/groupme/android/p007util/GroupMeAssetManager.java`
- Extends: `BaseRequest`
- Response model(s): `T`
- Method: `GET`


### Area: postregistration (4)

#### ContactsBatchResultRequest

- File: `com/groupme/android/postregistration/repository/ContactsBatchResultRequest.java`
- Extends: `BaseAuthenticationRequestWithRetry`
- Response model(s): `Relationship.IndexResponse`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/postregistration/repository/PostRegistrationRepository.java`; method=`GET`; url=https://api.groupme.com/v4/relationships/batch/{var}?is_active_last_30_days=true

#### GroupSuggestionsRequest

- File: `com/groupme/android/postregistration/repository/GroupSuggestionsRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `List<? extends SuggestedGroup>`, `SuggestedGroup.IndexResponse`
- Method: `POST`
- URL: `https://api.groupme.com/v3/groups/suggestions`
- Body source:
```java
public final byte[] getBody() {
        byte[] bytes = this.payload.getBytes(Charsets.UTF_8);
        bytes.getClass();
        return bytes;
    }
```

#### PostRegistrationRepository

- File: `com/groupme/android/postregistration/repository/PostRegistrationRepository.java`
- Method: `PUT`
- URL: `https://api.groupme.com/v4/relationships/batch/{var}?is_active_last_30_days=true`
- Endpoint builders: `Endpoints.Relationships.getBatchResultsUrl(`
- JSON fields:
  - `user_id`: `userId`
  - `contact_score`: `Double.valueOf(rankedContact.getClientScore())`
  - `action_boost`: `Double.valueOf(rankedContact.getServerBoost())`
- Gson-serialized: `(JsonElement) jsonObject2`; `relationship, Relationship.class, jsonTreeWriter`; `(JsonElement) jsonArray`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/DaggerGroupMeApplication_HiltComponents_SingletonC.java`

#### PostRegistrationViewModel

- File: `com/groupme/android/postregistration/viewmodel/PostRegistrationViewModel.java`
- Method: `PUT`
- Body source:
```java
public final String getBody() {
                return this.body;
            }
```
```java
public final String getBody() {
                return this.body;
            }
```
```java
public final String getBody() {
                return this.body;
            }
```
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/DaggerGroupMeApplication_HiltComponents_SingletonC.java`


### Area: powerup (1)

#### EmojiRequest

- File: `com/groupme/android/powerup/emoji/EmojiRequest.java`
- Extends: `ImageRequest`
- Endpoint builders: `Endpoints.PowerUps.getEmojiStickerUrl(`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/powerup/emoji/EmojiLoader.java`


### Area: profile (15)

#### ChangePhoneNumberRequest

- File: `com/groupme/android/profile/change_phone_number/ChangePhoneNumberRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `ChangePhoneNumberResult`, `ChangePhoneNumber`
- Method: `POST`
- URL: `https://v2.groupme.com/phone_number_changes`
- JSON fields:
  - `phone_number`: `this.mPhoneNumber`
  - `client_id`: `this.mClientId`
- Gson-serialized: `(JsonElement) jsonObject`
- Body source:
```java
public final byte[] getBody() {
        JsonObject jsonObject = new JsonObject();
        jsonObject.addProperty("phone_number", this.mPhoneNumber);
        jsonObject.addProperty(KEY_CLIENT_ID, this.mClientId);
        return GsonHelper.getInstance().getGson().toJson((JsonElement) jsonObject).getBytes();
    }
```

#### ConfirmEmailVerificationRequest

- File: `com/groupme/android/profile/verify_email/ConfirmEmailVerificationRequest.java`
- Extends: `EmailVerificationRequest`
- Response model(s): `ConfirmResult`, `EmailVerificationConfirmEnvelope`
- Method: `POST`
- URL: `https://api.groupme.com/v3/verifications/confirm/email`
- JSON fields:
  - `pin`: `StringsKt.trim(this.pin).toString()`
  - `email_change_id`: `str`
- Gson-serialized: `(JsonElement) jsonObject`
- Body source:
```java
public final byte[] getBody() {
        JsonObject jsonObject = new JsonObject();
        jsonObject.addProperty("pin", StringsKt.trim(this.pin).toString());
        String str = this.emailChangeId;
        if (str != null) {
            jsonObject.addProperty("email_change_id", str);
        }
        byte[] bytes = GsonHelper.getInstance().getGson().toJson((JsonElement) jsonObject).getBytes(Charsets.UTF_8);
        bytes.getClass();
        return bytes;
    }
```

#### ConfirmNpsSurveyShownRequest

- File: `com/groupme/android/profile/ConfirmNpsSurveyShownRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/p003conversation/ConversationListFragment.java`; method=`POST`; url=https://api.groupme.com/v3/users/me/survey

#### DeleteAccountRequest

- File: `com/groupme/android/profile/DeleteAccountRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `POST`
- URL: `https://api.groupme.com/v3/user/evict`
- JSON fields:
  - `password`: `this.mPassword.trim()`
- Body source:
```java
public final byte[] getBody() {
        JsonObject jsonObject = new JsonObject();
        jsonObject.addProperty("password", this.mPassword.trim());
        return jsonObject.toString().getBytes();
    }
```

#### DisableMultiFactorAuthRequest

- File: `com/groupme/android/profile/DisableMultiFactorAuthRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `POST`
- URL: `https://api.groupme.com/v3/user/mfa`
- JSON fields:
  - `status`: `disable`
  - `mfa`: `jsonObject2`
- Body source:
```java
public final byte[] getBody() {
        JsonObject jsonObject = new JsonObject();
        JsonObject jsonObject2 = new JsonObject();
        jsonObject.add(jsonObject2, KEY_MFA);
        jsonObject2.addProperty("status", VALUE_DISABLE);
        return jsonObject.toString().getBytes();
    }
```

#### EmailVerificationProfileRequest

- File: `com/groupme/android/profile/verify_email/EmailVerificationProfileRequest.java`
- Extends: `EmailVerificationRequest`
- Response model(s): `Profile`, `JsonObject`, `Profile.Response`
- Method: `GET`
- URL: `https://api.groupme.com/v3/users/me`

#### EnableMultiFactorAuthRequest

- File: `com/groupme/android/profile/EnableMultiFactorAuthRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `MfaEnvelope`
- Method: `POST`
- URL: `https://api.groupme.com/v3/user/mfa`
- JSON fields:
  - `status`: `enable`
  - `mfa`: `jsonObject2`
- Body source:
```java
public final byte[] getBody() {
        JsonObject jsonObject = new JsonObject();
        JsonObject jsonObject2 = new JsonObject();
        jsonObject.add(jsonObject2, KEY_MFA);
        jsonObject2.addProperty("status", VALUE_ENABLE);
        return jsonObject.toString().getBytes();
    }
```

#### GenerateBackupCodeRequest

- File: `com/groupme/android/profile/GenerateBackupCodeRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `MfaEnvelope`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/profile/ProfileFragment.java`; method=`POST`; url=https://api.groupme.com/v3/user/mfa/backup

#### GetInterestsListRequest

- File: `com/groupme/android/profile/GetInterestsListRequest.java`
- Extends: `AssetRequest`
- Inherits: `AssetRequest` (method/URL from base class constructor)
- Response model(s): `List<? extends InterestCategory>`
- Method: `GET`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/p007util/GroupMeAssetManager.java`; url=https://cdn.groupme.com/assets/interestCharms/interestCharms.{var}.json?version={var}; nearby path fragments: `https://`, `/assets/interestCharms/interestCharms.`

#### GetUserProfileRequest

- File: `com/groupme/android/profile/GetUserProfileRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `Profile.LegacyResponse.Response`, `Profile.LegacyResponse`
- Method: `GET`
- URL: `https://v2.groupme.com/users/{var}`
- Endpoint builders: `Endpoints.Users.getUpdateUrl(`

#### InitiateEmailVerificationRequest

- File: `com/groupme/android/profile/verify_email/InitiateEmailVerificationRequest.java`
- Extends: `EmailVerificationRequest`
- Response model(s): `InitiateResult`, `EmailVerificationInitiateEnvelope`
- Method: `POST`
- URL: `https://api.groupme.com/v3/verifications/initiate/email`
- JSON fields:
  - `email_change_id`: `str`
  - `email`: `InitiateEmailVerificationRequestKt.normalizeVerificationEmail(str2)`
- Gson-serialized: `(JsonElement) jsonObject`
- Body source:
```java
public final byte[] getBody() {
        JsonObject jsonObject = new JsonObject();
        String str = this.emailChangeId;
        if (str != null) {
            jsonObject.addProperty("email_change_id", str);
        } else {
            String str2 = this.email;
            if (str2 != null) {
                jsonObject.addProperty("email", InitiateEmailVerificationRequestKt.normalizeVerificationEmail(str2));
            }
        }
        byte[] bytes = GsonHelper.getInstance().getGson().toJson((JsonElement) jsonObject).getBytes(Charsets.UTF_8);
        bytes.getClass();
        return bytes;
    }
```

#### InitiatePhoneVerificationRequest

- File: `com/groupme/android/profile/verify_phone/InitiatePhoneVerificationRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `InitiateResult`, `PhoneVerificationInitiateEnvelope`
- Method: `POST`
- URL: `https://api.groupme.com/v3/verifications/initiate/phone`
- Body source:
```java
public final byte[] getBody() {
        byte[] bytes = EMPTY_JSON_BODY.getBytes(Charsets.UTF_8);
        bytes.getClass();
        return bytes;
    }
```

#### UpdateProfileRequest

- File: `com/groupme/android/profile/UpdateProfileRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `Profile.LegacyResponse`
- Method: `POST`
- URL: `https://v2.groupme.com/users/{var}`
- Endpoint builders: `Endpoints.Users.getUpdateUrl(`
- JSON fields:
  - `user`: `gson.toJsonTree(this.mProperties)`
- Gson-serialized: `(JsonElement) jsonObject`
- Body source:
```java
public final byte[] getBody() {
        Gson gson = GsonHelper.getInstance().getGson();
        JsonObject jsonObject = new JsonObject();
        jsonObject.add(gson.toJsonTree(this.mProperties), "user");
        return gson.toJson((JsonElement) jsonObject).getBytes();
    }
```

#### UpdateProfileShareStatusRequest

- File: `com/groupme/android/profile/UpdateProfileShareStatusRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `ProfileSharingResponse`, `ProfileSharingResponse.Response`
- Method: `POST`
- URL: `https://api.groupme.com/v3/users/features/share`
- JSON fields:
  - `status`: `this.mEnabled ? "enable" : "disable"`
- Body source:
```java
public final byte[] getBody() {
        JsonObject jsonObject = new JsonObject();
        jsonObject.addProperty("status", this.mEnabled ? "enable" : "disable");
        return jsonObject.toString().getBytes();
    }
```

#### VerifyPhoneNumberRequest

- File: `com/groupme/android/profile/change_phone_number/VerifyPhoneNumberRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `POST`
- URL: `https://v2.groupme.com/phone_number_changes/{var}/confirm`
- JSON fields:
  - `pin`: `this.mPin.trim()`
- Body source:
```java
public final byte[] getBody() {
        JsonObject jsonObject = new JsonObject();
        jsonObject.addProperty(KEY_PIN, this.mPin.trim());
        return jsonObject.toString().getBytes();
    }
```


### Area: push (1)

#### UnregisterGroupmePushRequest

- File: `com/groupme/android/push/UnregisterGroupmePushRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `POST`
- URL: `https://v2.groupme.com/push_registrations/destroy`
- JSON fields:
  - `registration_id`: `this.mRegistrationId`
- Body source:
```java
public final byte[] getBody() {
        JsonObject jsonObject = new JsonObject();
        jsonObject.addProperty("registration_id", this.mRegistrationId);
        return jsonObject.toString().getBytes();
    }
```


### Area: recap (2)

#### GetLatestRecapRequest

- File: `com/groupme/android/recap/request/GetLatestRecapRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `RecapPayload.Recap`, `RecapPayload`
- Method: `GET`
- URL: `{var}`

#### TriggerRecapRequest

- File: `com/groupme/android/recap/request/TriggerRecapRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `RecapTriggerResponse`
- Method: `POST`
- URL: `https://api.groupme.com/v3/recaps{var}/schedule`
- JSON fields:
  - `group_id`: `this.groupId`
  - `last_read_message_id`: `this.lastReadMessageId`
- Body source:
```java
public final byte[] getBody() {
        JsonObject jsonObject = new JsonObject();
        jsonObject.addProperty("group_id", this.groupId);
        jsonObject.addProperty("last_read_message_id", this.lastReadMessageId);
        byte[] bytes = jsonObject.toString().getBytes(Charsets.UTF_8);
        bytes.getClass();
        return bytes;
    }
```


### Area: registration (5)

#### AgeVerifyRequest

- File: `com/groupme/android/registration/api/AgeVerifyRequest.java`
- Extends: `BaseRequest`
- Response model(s): `AgeVerifyEnvelope`
- Method: `POST`
- URL: `https://api.groupme.com/v3/registrations/age/verify`
- JSON fields:
  - `date_of_birth`: `this.dateOfBirth`
- Gson-serialized: `(JsonElement) jsonObject`
- Body source:
```java
public final byte[] getBody() {
        JsonObject jsonObject = new JsonObject();
        jsonObject.addProperty(KEY_DATE_OF_BIRTH, this.dateOfBirth);
        byte[] bytes = GsonHelper.getInstance().getGson().toJson((JsonElement) jsonObject).getBytes(Charsets.UTF_8);
        bytes.getClass();
        return bytes;
    }
```

#### EmailValidateRequest

- File: `com/groupme/android/registration/api/EmailValidateRequest.java`
- Extends: `BaseRequest`
- Response model(s): `EmailValidateEnvelope`
- Method: `POST`
- URL: `https://api.groupme.com/v4/emails/validate`
- JSON fields:
  - `email`: `this.email`
  - `verification_token`: `this.verificationToken`
- Gson-serialized: `(JsonElement) jsonObject`
- Body source:
```java
public final byte[] getBody() {
        JsonObject jsonObject = new JsonObject();
        jsonObject.addProperty(KEY_EMAIL, this.email);
        jsonObject.addProperty(KEY_VERIFICATION_TOKEN, this.verificationToken);
        byte[] bytes = GsonHelper.getInstance().getGson().toJson((JsonElement) jsonObject).getBytes(Charsets.UTF_8);
        bytes.getClass();
        return bytes;
    }
```

#### OtpConfirmRequest

- File: `com/groupme/android/registration/api/OtpConfirmRequest.java`
- Extends: `BaseRequest`
- Response model(s): `OtpConfirmEnvelope`
- Method: `POST`
- URL: `https://api.groupme.com/v4/verifications/{var}/confirm`
- JSON fields:
  - `code`: `this.code`
- Gson-serialized: `(JsonElement) jsonObject`
- Body source:
```java
public final byte[] getBody() {
        JsonObject jsonObject = new JsonObject();
        jsonObject.addProperty(KEY_CODE, this.code);
        byte[] bytes = GsonHelper.getInstance().getGson().toJson((JsonElement) jsonObject).getBytes(Charsets.UTF_8);
        bytes.getClass();
        return bytes;
    }
```

#### PhoneVerifyRequest

- File: `com/groupme/android/registration/api/PhoneVerifyRequest.java`
- Extends: `BaseRequest`
- Response model(s): `PhoneVerifyEnvelope`
- Method: `POST`
- URL: `https://api.groupme.com/v3/registrations/phone/verify`
- JSON fields:
  - `phone_number`: `this.phoneNumber`
  - `age_token`: `this.ageToken`
  - `client_id`: `this.clientId`
  - `force_create`: `Boolean.TRUE`
- Gson-serialized: `(JsonElement) jsonObject`
- Body source:
```java
public final byte[] getBody() {
        JsonObject jsonObject = new JsonObject();
        jsonObject.addProperty("phone_number", this.phoneNumber);
        jsonObject.addProperty(KEY_AGE_TOKEN, this.ageToken);
        jsonObject.addProperty(KEY_CLIENT_ID, this.clientId);
        if (this.forceCreate) {
            jsonObject.addProperty(KEY_FORCE_CREATE, Boolean.TRUE);
        }
        byte[] bytes = GsonHelper.getInstance().getGson().toJson((JsonElement) jsonObject).getBytes(Charsets.UTF_8);
        bytes.getClass();
        return bytes;
    }
```

#### UserCreateRequest

- File: `com/groupme/android/registration/api/UserCreateRequest.java`
- Extends: `BaseRequest`
- Response model(s): `UserCreateEnvelope`
- Method: `POST`
- URL: `https://api.groupme.com/v4/users/create`
- JSON fields:
  - `phone_number`: `this.phoneNumber`
  - `name`: `this.name`
  - `email`: `this.email`
  - `password`: `this.password`
  - `verification_token`: `this.verificationToken`
  - `device_id`: `this.deviceId`
  - `force_create`: `Boolean.TRUE`
  - `date_of_birth`: `str3`
  - `registration_id`: `this.registrationId`
- Gson-serialized: `(JsonElement) jsonObject`
- Body source:
```java
public final byte[] getBody() {
        JsonObject jsonObject = new JsonObject();
        jsonObject.addProperty("phone_number", this.phoneNumber);
        jsonObject.addProperty("name", this.name);
        jsonObject.addProperty(KEY_EMAIL, this.email);
        String str = this.password;
        if (str != null && str.length() != 0) {
            jsonObject.addProperty("password", this.password);
        }
        jsonObject.addProperty(KEY_VERIFICATION_TOKEN, this.verificationToken);
        jsonObject.addProperty(KEY_DEVICE_ID, this.deviceId);
        if (this.forceCreate) {
            jsonObject.addProperty(KEY_FORCE_CREATE, Boolean.TRUE);
        }
        String str2 = this.dateOfBirth;
        if (str2 != null && str2.length() != 0) {
            boolean zMatches = UserCreateRequestKt.DOB_PATTERN.matches(this.dateOfBirth);
            String str3 = this.dateOfBirth;
            if (!zMatches) {
                Utf8$.ExternalSyntheticBUOutline0.m(ExternalSyntheticOutline0.m("dateOfBirth must be yyyy-MM-dd, got: ", str3));
                return null;
            }
            jsonObject.addProperty(KEY_DATE_OF_BIRTH, str3);
        }
        String str4 = this.registrationId;
        if (str4 != null && str4.length() != 0) {
            jsonObject.addProperty(KEY_REGISTRATION_ID, this.registrationId);
        }
        byte[] bytes = GsonHelper.getInstance().getGson().toJson((JsonElement) jsonObject).getBytes(Charsets.UTF_8);
        bytes.getClass();
        return bytes;
    }
```


### Area: relationship (2)

#### BlockUserRequest

- File: `com/groupme/android/relationship/BlockUserRequest.java`
- Extends: `BaseAuthenticatedRequest`
- URL: `https://api.groupme.com/v3/blocks?user={var}&otherUser={var}`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/support/ReportAbuseActivity.java`

#### UserInfoRequest

- File: `com/groupme/android/relationship/UserInfoRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `Relationship.UserResponse.Response`, `Relationship.UserResponse`
- Method: `GET`
- URL: `https://v2.groupme.com/users/{var}?include_shared_groups={var}`


### Area: rewards (3)

#### ClaimRewardsCouponRequest

- File: `com/groupme/android/rewards/network/ClaimRewardsCouponRequest.java`
- Extends: `RewardsCouponRequest`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/rewards/RewardsRepository.java`; method=`POST`; url=https://api.groupme.com/v3/rewards/coupon{var}/claim

#### GetRewardsCouponRequest

- File: `com/groupme/android/rewards/network/GetRewardsCouponRequest.java`
- Extends: `RewardsCouponRequest`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/rewards/RewardsRepository.java`; method=`GET`; url=https://api.groupme.com/v3/rewards/coupon; nearby path fragments: `https://`, `/rewards/coupon`, `/claim`

#### RewardsCouponRequest

- File: `com/groupme/android/rewards/network/RewardsCouponRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `RewardCoupon`
- Body source:
```java
public final byte[] getBody() {
        return null;
    }
```


### Area: settings (4)

#### GetAccessTokensRequest

- File: `com/groupme/android/settings/sessions/GetAccessTokensRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `List<? extends AccessTokenDto>`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/settings/sessions/ActiveSessionsRepository.java`; method=`GET`; url=https://v2.groupme.com/access_tokens

#### GlobalPreferences

- File: `com/groupme/android/settings/GlobalPreferences.java`
- JSON fields:
  - `friend_suggestable`: `bool3`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/settings/GlobalSettingsFragment.java`

#### InvalidateSessionRequest

- File: `com/groupme/android/settings/InvalidateSessionRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `POST`
- URL: `https://v2.groupme.com/access_tokens/current/destroy`
- Request body: none observed

#### RevokeAccessTokenRequest

- File: `com/groupme/android/settings/sessions/RevokeAccessTokenRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `Unit`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/settings/sessions/ActiveSessionsRepository.java`; method=`POST`; url=https://v2.groupme.com/access_tokens/{var}/destroy


### Area: shape (5)

#### AddContactRequest

- File: `com/groupme/android/shape/AddContactRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `POST`
- URL: `https://api.groupme.com/v4/relationships/create`
- JSON fields:
  - `user_id`: `this.mUserId`
  - `token`: `this.mToken`
- Body source:
```java
public final byte[] getBody() {
        JsonObject jsonObject = new JsonObject();
        jsonObject.addProperty("user_id", this.mUserId);
        jsonObject.addProperty("token", this.mToken);
        return jsonObject.toString().getBytes();
    }
```

#### CheckIfBlockedRequest

- File: `com/groupme/android/shape/CheckIfBlockedRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `Block.BlockIndexResponse`
- Method: `GET`
- URL: `https://api.groupme.com/v3/blocks?user={var}`
- Endpoint builders: `Endpoints.Blocks.getUrl(`

#### GetContactRequest

- File: `com/groupme/android/shape/GetContactRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `ContactData`, `ContactData.Response`
- Method: `GET`
- URL: `https://api.groupme.com/v4/users/{var}/share_token/{var}`

#### ImportContactsRequest

- File: `com/groupme/android/shape/ImportContactsRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `Relationship.ImportContactResponse`
- Method: `POST`
- URL: `https://api.groupme.com/v4/relationships/import_contacts`
- Body source:
```java
public final byte[] getBody() {
        JSONArray jSONArray = new JSONArray();
        try {
            jSONArray = new JSONArray(this.mPayload);
        } catch (JSONException e) {
            e.printStackTrace();
        }
        return jSONArray.toString().getBytes();
    }
```

#### RemoveContactRequest

- File: `com/groupme/android/shape/RemoveContactRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `DELETE`
- URL: `https://api.groupme.com/v4/relationships/{var}`
- Request body: none observed


### Area: unreadsync (4)

#### BatchReadReceiptPostRequest

- File: `com/groupme/android/unreadsync/BatchReadReceiptPostRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `BatchReadReceiptResponse`
- Method: `POST`
- URL: `https://api.groupme.com/v4/read_receipts`
- Gson-serialized: `this.batchRequest`
- Body source:
```java
public final byte[] getBody() {
        byte[] bytes = GsonHelper.getInstance().getGson().toJson(this.batchRequest).getBytes(Charsets.UTF_8);
        bytes.getClass();
        return bytes;
    }
```

#### GetReadReceiptsRequest

- File: `com/groupme/android/unreadsync/GetReadReceiptsRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `ReadReceiptsResponse.ReadReceipt[]`, `ReadReceiptsResponse`
- Method: `GET`
- URL: `https://api.groupme.com/v4/read_receipts`

#### MarkAllReadV4Request

- File: `com/groupme/android/unreadsync/MarkAllReadV4Request.java`
- Extends: `BaseAuthenticatedRequest`
- Body source:
```java
public final byte[] getBody() {
        byte[] bytes = "{}".getBytes(Charsets.UTF_8);
        bytes.getClass();
        return bytes;
    }
```
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/unreadsync/ReadCursorManager.java`; method=`POST`; url=https://api.groupme.com/v4/conversations/mark_all_read

#### UpdateReadCursorRequest

- File: `com/groupme/android/unreadsync/UpdateReadCursorRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `ReadReceiptResponse.Response`, `ReadReceiptResponse`
- Method: `POST`
- URL: `https://api.groupme.com/v4/read_receipts/{var}`
- JSON fields:
  - `last_read_message_id`: `this.lastReadMessageId`
- Body source:
```java
public final byte[] getBody() {
        JsonObject jsonObject = new JsonObject();
        jsonObject.addProperty("last_read_message_id", this.lastReadMessageId);
        byte[] bytes = jsonObject.toString().getBytes(Charsets.UTF_8);
        bytes.getClass();
        return bytes;
    }
```


### Area: usercalendar (1)

#### GetUserCalendarEventsRequest

- File: `com/groupme/android/usercalendar/request/GetUserCalendarEventsRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `UserCalendarEventsResponse`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/usercalendar/repository/UserCalendarRepository.java`; method=`GET`; url=https://api.groupme.com/v4/user/events?start_date={var}&end_date={var}&limit=50; nearby path fragments: `https://`, `/user/events?start_date=`


### Area: verification (1)

#### GetVerificationNonceRequest

- File: `com/groupme/android/verification/GetVerificationNonceRequest.java`
- Extends: `BaseRequest`
- Response model(s): `NonceResponse`
- Method: `GET`
- URL: `https://api.groupme.com/v1/nonce`


### Area: welcome (16)

#### BaseSocialLoginCreateRequest

- File: `com/groupme/android/welcome/BaseSocialLoginCreateRequest.java`
- Extends: `BaseRequest`
- Response model(s): `RequestResponse`, `Profile.LegacyResponse`, `MfaChannelEnvelope`, `Registration.Response`
- Method: `POST`
- Request body: none observed

#### CompleteRegistrationRequest

- File: `com/groupme/android/welcome/CompleteRegistrationRequest.java`
- Extends: `BaseRequest`
- Response model(s): `Registration.Response.ActualResponse`, `Registration.Response`
- Method: `GET`
- URL: `https://v2.groupme.com/registrations/{var}/{var}`

#### ConfirmAgeRequest

- File: `com/groupme/android/welcome/ConfirmAgeRequest.java`
- Extends: `BaseRequest`
- Response model(s): `AgeConfirmEnvelope`
- Method: `POST`
- URL: `https://api.groupme.com/v3/verifications/{var}/confirm/dob`
- JSON fields:
  - `date_of_birth`: `this.mBirthday`
  - `verification`: `jsonObject2`
- Gson-serialized: `(JsonElement) jsonObject`
- Body source:
```java
public final byte[] getBody() {
        JsonObject jsonObject = new JsonObject();
        JsonObject jsonObject2 = new JsonObject();
        jsonObject2.addProperty(KEY_DATE_OF_BIRTH, this.mBirthday);
        jsonObject.add(jsonObject2, KEY_VERIFICATION);
        return GsonHelper.getInstance().getGson().toJson((JsonElement) jsonObject).getBytes();
    }
```

#### ConfirmNewRegistrationRequest

- File: `com/groupme/android/welcome/ConfirmNewRegistrationRequest.java`
- Extends: `BaseRequest`
- Response model(s): `Profile.LegacyResponse.Response`, `Profile.LegacyResponse`
- Method: `POST`
- URL: `https://v2.groupme.com/registrations/{var}/{var}/confirm_new`
- Request body: none observed

#### ConfirmPinRequest

- File: `com/groupme/android/welcome/ConfirmPinRequest.java`
- Extends: `BaseRequest`
- Response model(s): `Profile.LegacyResponse.Response`, `Profile.LegacyResponse`
- Method: `POST`
- URL: `https://v2.groupme.com/registrations/{var}/{var}/confirm`
- JSON fields:
  - `pin`: `this.mPin`
  - `registration`: `jsonObject2`
- Gson-serialized: `(JsonElement) jsonObject`
- Body source:
```java
public final byte[] getBody() {
        JsonObject jsonObject = new JsonObject();
        JsonObject jsonObject2 = new JsonObject();
        jsonObject2.addProperty(KEY_PIN, this.mPin);
        jsonObject.add(jsonObject2, "registration");
        return GsonHelper.getInstance().getGson().toJson((JsonElement) jsonObject).getBytes();
    }
```

#### CreateEmailRegistrationRequest

- File: `com/groupme/android/welcome/CreateEmailRegistrationRequest.java`
- Extends: `BaseRequest`
- Response model(s): `Registration`, `Registration.Response`
- Method: `POST`
- URL: `https://v2.groupme.com/registrations/email_create`
- JSON fields:
  - `email`: `this.mEmail.trim()`
  - `platform`: `Installation.getPlatformId()`
  - `registration`: `jsonObject2`
- Gson-serialized: `(JsonElement) jsonObject`
- Body source:
```java
public final byte[] getBody() {
        JsonObject jsonObject = new JsonObject();
        JsonObject jsonObject2 = new JsonObject();
        jsonObject2.addProperty(KEY_EMAIL, this.mEmail.trim());
        jsonObject2.addProperty(KEY_PLATFORM, Installation.getPlatformId());
        jsonObject.add(jsonObject2, "registration");
        return GsonHelper.getInstance().getGson().toJson((JsonElement) jsonObject).getBytes();
    }
```

#### FacebookCreateRequest

- File: `com/groupme/android/welcome/facebook/FacebookCreateRequest.java`
- Extends: `BaseSocialLoginCreateRequest`
- Inherits: `BaseSocialLoginCreateRequest` (method/URL from base class constructor)
- Method: `POST`
- URL: `https://v2.groupme.com/registrations/facebook_create`
- JSON fields:
  - `facebook_access_token`: `this.mAccessToken`
  - `platform`: `Installation.getPlatformId()`
  - `app_version`: `Integer.toString(Configuration.getInstance().getVersionCode())`
  - `device_id`: `Installation.getOrCreateDeviceId(getContext())`
  - `code`: `this.mVerificationCode`
  - `verification`: `jsonObject3`
  - `registration`: `jsonObject2`
- Gson-serialized: `(JsonElement) jsonObject`
- Body source:
```java
public final byte[] getBody() {
        JsonObject jsonObject = new JsonObject();
        JsonObject jsonObject2 = new JsonObject();
        jsonObject2.addProperty(KEY_ACCESS_TOKEN, this.mAccessToken);
        jsonObject2.addProperty(KEY_PLATFORM, Installation.getPlatformId());
        jsonObject2.addProperty(KEY_APP_VERSION, Integer.toString(Configuration.getInstance().getVersionCode()));
        jsonObject2.addProperty(KEY_DEVICE_ID, Installation.getOrCreateDeviceId(getContext()));
        if (!TextUtils.isEmpty(this.mVerificationCode)) {
            JsonObject jsonObject3 = new JsonObject();
            jsonObject3.addProperty(KEY_CODE, this.mVerificationCode);
            jsonObject2.add(jsonObject3, KEY_VERIFICATION);
        }
        jsonObject.add(jsonObject2, "registration");
        return GsonHelper.getInstance().getGson().toJson((JsonElement) jsonObject).getBytes();
    }
```
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/login/LoginFragment.java`

#### GoogleCreateRequest

- File: `com/groupme/android/welcome/google/GoogleCreateRequest.java`
- Extends: `BaseSocialLoginCreateRequest`
- Inherits: `BaseSocialLoginCreateRequest` (method/URL from base class constructor)
- Method: `POST`
- URL: `https://v2.groupme.com/registrations/google_plus`
- JSON fields:
  - `device_id`: `Installation.getOrCreateDeviceId(getContext())`
  - `auth_token`: `this.mAccessToken`
  - `platform`: `Installation.getPlatformId()`
  - `app_version`: `Integer.toString(Configuration.getInstance().getVersionCode())`
  - `code`: `this.mVerificationCode`
  - `email`: `this.mEmail`
  - `verification`: `jsonObject3`
  - `registration`: `jsonObject2`
- Gson-serialized: `(JsonElement) jsonObject`
- Body source:
```java
public final byte[] getBody() {
        JsonObject jsonObject = new JsonObject();
        JsonObject jsonObject2 = new JsonObject();
        jsonObject2.addProperty(KEY_DEVICE_ID, Installation.getOrCreateDeviceId(getContext()));
        jsonObject2.addProperty(KEY_AUTH_TOKEN, this.mAccessToken);
        jsonObject2.addProperty(KEY_PLATFORM, Installation.getPlatformId());
        jsonObject2.addProperty(KEY_APP_VERSION, Integer.toString(Configuration.getInstance().getVersionCode()));
        JsonObject jsonObject3 = new JsonObject();
        if (!TextUtils.isEmpty(this.mVerificationCode)) {
            jsonObject3.addProperty(KEY_CODE, this.mVerificationCode);
        }
        jsonObject3.addProperty(KEY_EMAIL, this.mEmail);
        jsonObject2.add(jsonObject3, KEY_VERIFICATION);
        jsonObject.add(jsonObject2, "registration");
        return GsonHelper.getInstance().getGson().toJson((JsonElement) jsonObject).getBytes();
    }
```
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/login/LoginFragment.java`

#### GoogleCreateV3Request

- File: `com/groupme/android/welcome/google/GoogleCreateV3Request.java`
- Extends: `BaseSocialLoginCreateRequest`
- Inherits: `BaseSocialLoginCreateRequest` (method/URL from base class constructor)
- Response model(s): `GoogleV3Response`, `MfaChannelEnvelope`
- Method: `POST`
- URL: `https://api.groupme.com/v3/registrations/google`
- JSON fields:
  - `google_access_token`: `this.mIdToken`
  - `nonce`: `this.mNonce`
  - `device_id`: `Installation.getOrCreateDeviceId(getContext())`
  - `platform`: `Installation.getPlatformId()`
  - `app_version`: `Integer.toString(Configuration.getInstance().getVersionCode())`
  - `age_token`: `this.mAgeToken`
  - `code`: `this.mVerificationCode`
  - `verification`: `jsonObject2`
  - `registration`: `jsonObject`
- Gson-serialized: `(JsonElement) jsonObject3`
- Body source:
```java
public final byte[] getBody() {
        JsonObject jsonObject = new JsonObject();
        jsonObject.addProperty(KEY_GOOGLE_ACCESS_TOKEN, this.mIdToken);
        jsonObject.addProperty(KEY_NONCE, this.mNonce);
        jsonObject.addProperty(KEY_DEVICE_ID, Installation.getOrCreateDeviceId(getContext()));
        jsonObject.addProperty(KEY_PLATFORM, Installation.getPlatformId());
        jsonObject.addProperty(KEY_APP_VERSION, Integer.toString(Configuration.getInstance().getVersionCode()));
        if (!TextUtils.isEmpty(this.mAgeToken)) {
            jsonObject.addProperty(KEY_AGE_TOKEN, this.mAgeToken);
        }
        if (!TextUtils.isEmpty(this.mVerificationCode)) {
            JsonObject jsonObject2 = new JsonObject();
            jsonObject2.addProperty(KEY_CODE, this.mVerificationCode);
            jsonObject.add(jsonObject2, KEY_VERIFICATION);
        }
        JsonObject jsonObject3 = new JsonObject();
        jsonObject3.add(jsonObject, "registration");
        return GsonHelper.getInstance().getGson().toJson((JsonElement) jsonObject3).getBytes();
    }
```
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/login/signin/SignInViewModel.java`

#### InitiateDobRequest

- File: `com/groupme/android/welcome/InitiateDobRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Response model(s): `LoginResponse`
- Method: `POST`
- URL: `https://api.groupme.com/v3/verifications/initiate_dob`
- Request body: none observed

#### MicrosoftCreateRequest

- File: `com/groupme/android/welcome/microsoft/MicrosoftCreateRequest.java`
- Extends: `BaseSocialLoginCreateRequest`
- Inherits: `BaseSocialLoginCreateRequest` (method/URL from base class constructor)
- Response model(s): `MicrosoftResponse`, `MfaChannelEnvelope`
- Method: `POST`
- JSON fields:
  - `ticket`: `this.mAuthToken`
  - `device_id`: `Installation.getOrCreateDeviceId(getContext())`
  - `platform`: `Installation.getPlatformId()`
  - `app_version`: `Integer.toString(Configuration.getInstance().getVersionCode())`
  - `app_id`: `Installation.getPlatformId()`
  - `token_provider`: `graph`
  - `code`: `this.mVerificationCode`
  - `microsoft_access_token`: `this.mAuthToken`
  - `microsoft_refresh_token`: `skip`
  - `verification`: `jsonObject2`
  - `verification`: `jsonObject4`
- Gson-serialized: `(JsonElement) jsonObject`; `(JsonElement) jsonObject5`
- Body source:
```java
public final byte[] getBody() {
        if (!this.mUseV3) {
            JsonObject jsonObject = new JsonObject();
            jsonObject.addProperty(KEY_TICKET, this.mAuthToken);
            jsonObject.addProperty(KEY_DEVICE_ID, Installation.getOrCreateDeviceId(getContext()));
            jsonObject.addProperty(KEY_PLATFORM, Installation.getPlatformId());
            jsonObject.addProperty(KEY_APP_VERSION, Integer.toString(Configuration.getInstance().getVersionCode()));
            jsonObject.addProperty(KEY_APP_ID, Installation.getPlatformId());
            jsonObject.addProperty(KEY_TOKEN_PROVIDER, VALUE_GRAPH);
            if (!TextUtils.isEmpty(this.mVerificationCode)) {
                JsonObject jsonObject2 = new JsonObject();
                jsonObject2.addProperty(KEY_CODE, this.mVerificationCode);
                jsonObject.add(jsonObject2, KEY_VERIFICATION);
            }
            return GsonHelper.getInstance().getGson().toJson((JsonElement) jsonObject).getBytes();
        }
        JsonObject jsonObject3 = new JsonObject();
        jsonObject3.addProperty("microsoft_access_token", this.mAuthToken);
        jsonObject3.addProperty("microsoft_refresh_token", "skip");
        jsonObject3.addProperty(KEY_DEVICE_ID, Installation.getOrCreateDeviceId(getContext()));
        jsonObject3.addProperty(KEY_PLATFORM, Installation.getPlatformId());
        jsonObject3.addProperty(KEY_APP_VERSION, Integer.toString(Configuration.getInstance().getVersionCode()));
        jsonObject3.addProperty(KEY_APP_ID, Installation.getPlatformId());
        if (!TextUtils.isEmpty(this.mVerificationCode)) {
            JsonObject jsonObject4 = new JsonObject();
            jsonObject4.addProperty(KEY_CODE, this.mVerificationCode);
            jsonObject3.add(jsonObject4, KEY_VERIFICATION);
        }
        JsonObject jsonObject5 = new JsonObject();
        jsonObject5.add(jsonObject3, ConversationSyncConstants.SYNC_TRIGGER_REGISTRATION);
        return GsonHelper.getInstance().getGson().toJson((JsonElement) jsonObject5).getBytes();
    }
```
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/login/LoginHelper$$ExternalSyntheticLambda3.java`

#### PasswordResetRequest

- File: `com/groupme/android/welcome/PasswordResetRequest.java`
- Extends: `BaseRequest`
- Response model(s): `Result`, `PasswordResetResponse`
- Method: `POST`
- URL: `https://v2.groupme.com/email_password_resets`
- JSON fields:
  - `email`: `str`
  - `phone_number`: `str`
- Gson-serialized: `(JsonElement) jsonObject`
- Body source:
```java
public final byte[] getBody() {
        JsonObject jsonObject = new JsonObject();
        boolean zIsProbablyEmailAddress = ContactUtils.isProbablyEmailAddress(this.mUsername);
        String str = this.mUsername;
        if (zIsProbablyEmailAddress) {
            jsonObject.addProperty(KEY_EMAIL, str);
        } else {
            jsonObject.addProperty("phone_number", str);
        }
        return GsonHelper.getInstance().getGson().toJson((JsonElement) jsonObject).getBytes();
    }
```

#### RecoverAccountRequest

- File: `com/groupme/android/welcome/create_account/RecoverAccountRequest.java`
- Extends: `BaseRequest`
- Response model(s): `AccountRecoveryEnvelope.Response`, `AccountRecoveryEnvelope`, `LoginResponse`
- Method: `POST`
- URL: `https://v2.groupme.com/registrations/change_number`
- Endpoint builders: `Endpoints.Users.getDeleteSmsModeUrl(`
- JSON fields:
  - `code`: `this.mAccountRecoveryCode`
  - `phone_number`: `this.mNewPhoneNumber`
  - `app_id`: `Installation.getPlatformId()`
  - `device_id`: `Installation.getOrCreateDeviceId(this.mContext)`
- Gson-serialized: `(JsonElement) jsonObject`
- Body source:
```java
public final byte[] getBody() {
        JsonObject jsonObject = new JsonObject();
        jsonObject.addProperty(KEY_CODE, this.mAccountRecoveryCode);
        jsonObject.addProperty("phone_number", this.mNewPhoneNumber);
        jsonObject.addProperty(KEY_APP_ID, Installation.getPlatformId());
        jsonObject.addProperty(KEY_DEVICE_ID, Installation.getOrCreateDeviceId(this.mContext));
        return GsonHelper.getInstance().getGson().toJson((JsonElement) jsonObject).getBytes();
    }
```

#### RegistrationUpdateRequest

- File: `com/groupme/android/welcome/RegistrationUpdateRequest.java`
- Extends: `BaseRequest`
- Response model(s): `Registration`, `Registration.Response`
- Method: `POST`
- URL: `https://v2.groupme.com/v2/registrations/{var}/{var}`
- JSON fields:
  - `registration`: `gson.toJsonTree(this.mRegistration)`
- Gson-serialized: `(JsonElement) jsonObject`
- Body source:
```java
public final byte[] getBody() {
        Gson gson = GsonHelper.getInstance().getGson();
        JsonObject jsonObject = new JsonObject();
        jsonObject.add(gson.toJsonTree(this.mRegistration), "registration");
        return gson.toJson((JsonElement) jsonObject).getBytes();
    }
```

#### SendPinRequest

- File: `com/groupme/android/welcome/SendPinRequest.java`
- Extends: `BaseRequest`
- Response model(s): `Registration`, `Registration.Response`
- Method: `POST`
- URL: `https://v2.groupme.com/registrations/{var}/{var}/send_pin`
- JSON fields:
  - `phone_number`: `this.mRegistration.phone_number`
  - `client_id`: `this.mClientId`
  - `registration`: `jsonObject2`
- Gson-serialized: `(JsonElement) jsonObject`
- Body source:
```java
public final byte[] getBody() {
        JsonObject jsonObject = new JsonObject();
        JsonObject jsonObject2 = new JsonObject();
        jsonObject2.addProperty("phone_number", this.mRegistration.phone_number);
        jsonObject2.addProperty(KEY_CLIENT_ID, this.mClientId);
        jsonObject.add(jsonObject2, "registration");
        return GsonHelper.getInstance().getGson().toJson((JsonElement) jsonObject).getBytes();
    }
```

#### VerifyAgeRequest

- File: `com/groupme/android/welcome/VerifyAgeRequest.java`
- Extends: `BaseRequest`
- Response model(s): `AgeVerificationEnvelope`
- Method: `POST`
- URL: `https://api.groupme.com/v3/verifications/{var}/verify/dob`
- JSON fields:
  - `date_of_birth`: `this.mBirthday`
  - `verification`: `jsonObject2`
- Gson-serialized: `(JsonElement) jsonObject`
- Body source:
```java
public final byte[] getBody() {
        JsonObject jsonObject = new JsonObject();
        JsonObject jsonObject2 = new JsonObject();
        jsonObject2.addProperty(KEY_DATE_OF_BIRTH, this.mBirthday);
        jsonObject.add(jsonObject2, KEY_VERIFICATION);
        return GsonHelper.getInstance().getGson().toJson((JsonElement) jsonObject).getBytes();
    }
```


## Calling API surface (8 classes)

| Class | Method | URL | Body keys |
|---|---|---|---|
| `CallDisconnectRequest` | POST | `https://api.groupme.com/v1/conversations/{var}/call/disconnect` | `meeting_type`, `meeting_id` |
| `CallHeartbeatRequest` | PUT | `https://api.groupme.com/v1/conversations/{var}/call/heartbeat` | `meeting_type`, `meeting_id` |
| `CallRefreshTokenRequest` | POST | `https://api.groupme.com/v1/conversations/{var}/call/token/refresh` | — |
| `DMCallDisconnectRequest` | POST | `https://api.groupme.com/v1/call/disconnect` | `callee_user_id` |
| `GetACSIdentitiesRequest` | — | `https://api.groupme.com/v1/conversations/{var}/identities` | — |
| `GetCallDetailsRequest` | — | `https://api.groupme.com/v3/conversations/{var}/call` | — |
| `GetDMCallDetailsRequest` | — | `https://api.groupme.com/v1/identity/lookup?user_id={var}` | — |
| `GetEventCallDetailsRequest` | — | `https://api.groupme.com/v2/conversations/{var}/call/{var}/event` | — |

- Actual call audio/video does **not** go through GroupMe servers: the media plane runs on the Azure Communication Services (ACS) Calling SDK (`com.azure.android.communication.*`, wired up in `calling/sdk/acssdk/ACSConnector.java`). The REST endpoints above are only the control plane.
- Incoming-call signaling arrives via the Faye/Bayeux push channel (`IncomingCallActivity`), then the client calls `/call/token/refresh` to obtain an ACS token.
- Body keys come from `calling/common/CallingConstantsKt`: `callee_user_id`, `server_call_id`, `meeting_id`, `meeting_type`.
- `GetACSIdentitiesRequest` maps GroupMe user IDs to ACS identities for the conversation; `GetDMCallDetailsRequest` resolves a DM callee via `/v1/identity/lookup`.

## Copilot API surface (12 classes)

| Class | Method | URL | Body keys |
|---|---|---|---|
| `AnswerCardImpressionRequest` | POST | `https://api.groupme.com/v1/copilot/card-impression` | `cardId`, `cardType`, `conversationId`, `messageId` |
| `ChangeCopilotPermissionRequest` | POST | `https://api.groupme.com/v3/groups/{group_id}/update` | `message_permission`, `copilot`, `bot_settings` |
| `CreateCopilotSessionRequest` | POST | `https://api.groupme.com/v1/copilot/sessions` | `conversationId`, `sourceMessageId`, `timeZone`, `locale`, `sourceMessageText`, `type`, `url`, `sourceMessageAttachments` |
| `DeleteCopilotSessionRequest` | DELETE | `https://api.groupme.com/v1/copilot/sessions` | — |
| `GetPromptSuggestionsRequest` | GET | `https://cdn.groupme.com/assets/copilot-hints/copilot-hints.{var}.json?version={var}` | — |
| `GetStyleSuggestionsRequest` | GET | `https://cdn.groupme.com/assets/image-remix/image-remix.{var}.json?version={var}` | — |
| `LeaderboardFetchRequest` | — | `https://api.groupme.com/v1/copilot/study-sets/{var}/leaderboard` | — |
| `ScoreReportRequest` | POST | `https://api.groupme.com/v1/copilot/study-sets/{var}/score` | `groupId`, `recipientId`, `messageId`, `cardType`, `title`, `correct`, `total`, `score` |
| `SendCopilotMessageRequest` | POST | `https://api.groupme.com/v1/copilot/sessions` | `text`, `type`, `url`, `attachments` |
| `ShareCardRequest` | POST | `https://api.groupme.com/v3/groups/{var}/messages` | `type`, `card_type`, `card_id`, `state`, `title`, `source_user_id`, `source_user_name`, `source_guid`, `text`, `recipient_id`, `payload`, `source_score`, `attachments`, `direct_message` |
| `ShareRequest` | POST | `https://api.groupme.com/v1/copilot/sessions` | `conversationId`, `copilotMessageId`, `partId`, `text` |
| `SubmitFeedbackRequest` | POST | `https://api.groupme.com/v1/copilot/sessions` | `messageId`, `partId`, `reaction` |

- All Copilot REST endpoints live under `https://api.groupme.com/v1/copilot/` (`sessions`, `study-sets/...`, `card-impression`).
- Live session updates stream in over Faye on channel prefix `/copilot/session/` (`bayeux/BayeuxClient.java`), not via polling.
- `GetPromptSuggestionsRequest` / `GetStyleSuggestionsRequest` load APK/CDN-bundled hint assets (`https://cdn.groupme.com/assets/copilot-hints/...`), not the GroupMe API.
- `ChangeCopilotPermissionRequest` toggles the per-group Copilot permission via the v3 groups update endpoint (group package, listed here for completeness).

## Appendix: classes with no directly-recoverable HTTP evidence (13)

These matched the request-name scan but contain no method/URL/body/call-site evidence in the decompiled output. Three groups appear here:

1. **Push/notification payload models and response data classes** — not outbound API requests.
2. **Intermediate abstract bases** (e.g. `BaseAuthenticatedRequest`, `GroupInviteRequest`, `EmailVerificationRequest`) — their subclasses carry the method/URL and are cataloged above.
3. **Request classes whose constructors jadx stripped** (Kotlin classes with no `super()` in the decompiled body and no visible instantiation) — these ARE outbound API requests; their URL can be inferred from sibling classes in the same package (noted per-class below when applicable).

- `PreferenceStorage`; `com/groupme/android/account/PreferenceStorage.java`; response model(s): `LinkedHashSet`; sibling URLs in package: `https://api.groupme.com/v3/users/me/settings`; `https://api.groupme.com/v3/users/sms_mode`; `https://v2.groupme.com/users/{var}`
- `GetCopilotSessionRequest`; `com/groupme/android/copilot/askcopilot/request/GetCopilotSessionRequest.java`; extends `BaseAuthenticatedRequest`; response model(s): `GetSessionResponse`; sibling URLs in package: `https://api.groupme.com/v1/copilot/sessions`
- `GetPinnedMessagesPreviewRequest`; `com/groupme/android/group/GetPinnedMessagesPreviewRequest.java`; extends `BaseAuthenticatedRequest`; response model(s): `Message.PinnedPreviewResponse`, `Message.PinnedPreviewGroupResponse`, `Message.PinnedPreviewDMResponse`; sibling URLs in package: `https://api.groupme.com/v1/location/nearby?latitude={var}&longitude={var}`; `https://api.groupme.com/v3/groups`; `https://api.groupme.com/v3/groups/change_owners`; `https://api.groupme.com/v3/groups/former`
- `EditMessagePayloadBuilder`; `com/groupme/android/message/EditMessagePayloadBuilder.java`; sibling URLs in package: `https://api.groupme.com/v3/chats/{var}/approve`; `https://api.groupme.com/v3/conversations/{var}/messages/{var}`; `https://api.groupme.com/v3/groups/{var}/messages`; `https://api.groupme.com/v3/messages/{var}/{var}/{var}`
- `BaseAuthenticationRequestWithRetry`; `com/groupme/android/net/BaseAuthenticationRequestWithRetry.java`; extends `BaseCorrelatedAuthenticationRequest`; response model(s): `T`, `Map`
- `BaseCorrelatedAuthenticationRequest`; `com/groupme/android/net/BaseCorrelatedAuthenticationRequest.java`; extends `BaseAuthenticatedRequest`; response model(s): `T`
- `BaseRequest`; `com/groupme/android/net/BaseRequest.java`; extends `Request`; response model(s): `T`
- `GetUsersPresenceRequest`; `com/groupme/android/net/presence/GetUsersPresenceRequest.java`; extends `BaseAuthenticatedRequest`; response model(s): `UsersPresenceResponse`; sibling URLs in package: `https://api.groupme.com/v1/presence/status`; `https://api.groupme.com/v1/presence/users/{var}`
- `GroupInviteRequest`; `com/groupme/android/p004groupinvite/GroupInviteRequest.java`; extends `BaseAuthenticatedRequest`; response model(s): `T`; sibling URLs in package: `https://api.groupme.com/v3/group_invites/{var}/decline?invite_version={var}`; `https://api.groupme.com/v3/group_invites/{var}?invite_version={var}`
- `EmailVerificationRequest`; `com/groupme/android/profile/verify_email/EmailVerificationRequest.java`; extends `BaseAuthenticatedRequest`; response model(s): `T`; sibling URLs in package: `https://api.groupme.com/v3/users/me`; `https://api.groupme.com/v3/verifications/confirm/email`; `https://api.groupme.com/v3/verifications/initiate/email`
- `PushRegistrationHelper`; `com/groupme/android/push/PushRegistrationHelper.java`; response model(s): `PushRegistration.Response`; gson: `pushRegistration2`, `pushRegistration2`, `pushRegistration2`, `pushRegistration2`; sibling URLs in package: `https://v2.groupme.com/push_registrations/destroy`
- `GroupInviteAttachmentProjection`; `com/groupme/api/GroupInviteAttachmentProjection.java`; response model(s): `Message.Attachment`; gson: ``, `(JsonElement) toJsonObject()`
- `Request`; `com/groupme/net/Request.java`; extends `Request`; response model(s): `T`

## Response formats and endpoint clarifications

Hand-verified against the decompiled sources for endpoints whose responses the
request catalog above does not fully describe.

### DM conversation key (the `a+b` path segment)

`RelationshipUtils.SEPARATOR_API = "+"` and
`RelationshipUtils.buildConversationId(context, otherUserId)` sort the two
numeric user ids ascending and join them with `+`:

```
dm_conversation_id = str(min(user_a, user_b)) + "+" + str(max(user_a, user_b))
```

This key is the `{var}` conversation segment on every DM route, including:

- `PUT https://api.groupme.com/v4/direct_messages/{dm_conversation_id}/messages/{message_id}` (`EditMessageRequest`; group variant is `/v4/groups/{group_id}/messages/{message_id}`)
- `POST https://api.groupme.com/v3/messages/{dm_conversation_id}/{message_id}/like|unlike` (`ReactionRequest` via `Endpoints.Messages.postFavoritesUrl`, which re-sorts the parsed user id and conversation id the same way; group variant is `/v3/messages/{conversation_id}/{message_id}/like|unlike`)
- Any other DM route whose path carries a conversation id.

### Reactions: no per-message HTTP endpoint in this app

The app never issues `GET /messages/{id}/reactions` (or any equivalent
per-message reactions HTTP call). The "See reactions" UI
(`ReactionsBottomSheetFragment` -> `ReactionsPanelFragment`) receives an
already-embedded `Message.Reaction[]` through bundle arguments; reactions
arrive with the message payloads from the messages endpoints and the local
store. The `messages/*/reactions` URI in `GroupMeProvider` /
`GroupMeContract` is a local ContentProvider query, not a network call.

`Message.Reaction` fields (`com/groupme/api/Message.java`):

| field | type | notes |
|---|---|---|
| `code` | string | glyph / unicode character |
| `pack_id` | int | emoji pack id |
| `pack_index` | int | index within the pack |
| `type` | string | `"emoji"` or `"unicode"` (`REACTION_TYPE_EMOJI` / `REACTION_TYPE_UNICODE`) |
| `user_ids` | string[] | users who reacted |

Constants: default like value `❤️`, like `👍`, dislike `👎`.
The emoji-picker asset catalog is separate: `GET
https://cdn.groupme.com/assets/reactions.json` (`GetReactionsListRequest`)
returns `{assetId, glyph}` pairs (`com/groupme/api/MessageReaction`).

### Response formats for the list endpoints

**Messages / pinned messages / highlights** (`HighlightsRequest`:
`GET /v3/groups/{id}/likes?period={week|day}`, `/v3/groups/{id}/likes/mine`,
`/v3/pinned/groups/{id}/messages`, `/v3/pinned/direct_messages?other_user_id={id}`;
also `GetMessagesRequest`) — `Message.GroupIndexResponse`:

```json
{"error": "string?", "response": {"count": 0, "messages": ["Message"]}}
```

DM variant `Message.DirectMessageIndexResponse` — note the messages key is
`direct_messages` (`@SerializedName`):

```json
{"error": "string?", "response": {
  "count": 0,
  "message_request": {"user_id": "string", "user_nickname": "string",
                      "shared_groups": ["SharedGroup"]},
  "direct_messages": ["Message"],
  "read_receipt": {"message_id": "string", "read_at": 0, "user_id": "string"}}}
```

`Message` object fields: `id`, `text`, `sender_id`, `sender_type`
(`user|system|bot|oauth|service`), `sender_name`-adjacent `name`,
`avatar_url`, `picture_url`, `group_id`, `group_name`, `conversation_id`,
`chat_id`, `recipient_id`, `parent_id`, `source_guid`, `created_at` (epoch s),
`updated_at`, `deleted_at`, `deletion_actor` (`sender|admin|system`),
`favorited_by[]`, `favorited`-adjacent `read`, `hidden`, `system`,
`pinned_at`, `pinned_by`, `location`, `event`, `attachments[]`,
`reactions[]` (`Message.Reaction`, see above), `user_id`.

**Topics** (`GetGroupTopicsRequest`) — `Topic.TopicIndexResponse`:
`{"meta": ..., "response": [Topic]}`. `Topic` fields: `id`, `topic`,
`description`, `type`, `parent_id`, `avatar_url`, `theme_id`,
`theme_custom_url`, `creator_user_id`, `created_at`, `updated_at`,
`last_read_at`, `last_read_message_id`, `unread_count`, `muted_until`,
`recap_enabled`, `message_edit_period`, `like_icon`
(`{pack_id, pack_index, type}`), `messages`
(`{count, last_message_id, last_message_created_at, last_message_updated_at, preview}`).

**Join requests** (`GetPendingMembersRequest` and friends) —
`JoinRequest.JoinRequestList`: `{"response": [JoinRequest]}`. `JoinRequest`
fields: `id` (long), `user_id`, `nickname`, `image_url`, `method`,
`timestamp` (long), `reason` = `{type, method, answer: {response, type},
question}` (question is a `Group.JoinQuestion`).

**Events** (`GetEventListRequest`) — `Event.Response`:
`{"response": {"events": [Event], "next": "string"}}` (`next` is the
pagination cursor). `Event` fields: `event_id`, `name`, `description`,
`created_at`, `updated_at`, `deleted_at`, `start_at`, `end_at`,
`end_at_set`, `is_all_day`, `is_top_level`, `timezone`, `rrule`,
`recurrence_end`, `rsvp_deadline`, `creator_id`, `conversation_id`,
`directory_id`, `capacity`, `visibility`, `share_url`, `share_qr_code`,
`image_url`, `imageUri`, `album`, `aesthetics`, `location`, `links[]`,
`going[]`, `maybe_going[]`, `not_going[]`, `waitlisted[]`, `waitlist_enabled`,
`scheduled_call`, `series_id`, `instance_index`, `reminders[]`,
`rsvp_list` (map).

**Banned / former members** (`GetFormerMembersRequest`:
`GET /v3/groups/{id}/members?filter=inactive`) —
`Member.FormerMembersResult`: `{"response": {"memberships": [Member]}}`.
The app's former-members and banned lists are the same endpoint; the UI
separates them by `Member.state` (e.g. `"exited_removed"`). `Member` fields:
`id`, `user_id`, `name`, `nickname`, `image_url`, `email`, `phone_number`,
`guid`, `state`, `roles[]`, `muted`, `muted_until`, `recap_enabled`,
`directory_color`, `directory_short_name`, `already_member`,
`already_pending`, `autokicked`, `created`-adjacent `updated_at`,
`add_result`, `child_state` (map), `sports_chat_team`, `caller_user_id`,
`callee_user_id` (+ `_name` variants).

**Gallery** (`GalleryRequest`) — `Gallery.GalleryResponse`:
`{"response": {"messages": [Gallery]}}`. `Gallery extends Message` and adds
`gallery_ts` (string).

**Former groups** (`FormerGroupRequest`: `GET /v3/groups/former`) —
`Group.IndexResponse`: `{"groups": [Group]}`. Key `Group` fields: `id`,
`name`, `description`, `type`, `image_url`, `avatar_url`, `creator_id`,
`creator_user_id`, `created_at`, `updated_at`, `group_size`, `max_members`,
`members[]`, `membership_state`, `muted_until`, `unread_count`,
`last_read_at`, `last_read_message_id`, `like_icon`, `messages` (preview
object above), `share_url`, `share_qr_code_url`, `join_question`,
`show_join_question`, `requires_approval`, `rejoin_requires_approval`,
`can_rejoin`, `is_hidden`, `kicked`, `office_mode`, `recap_enabled`,
`theme_id`, `theme_custom_url`, `visibility`, `group_category`,
`message_edit_period`, `message_deletion_mode[]`, `message_deletion_period`,
`directories[]`, `invited_members[]` (+ counts/has_more), `pinned_match`,
`matchup`, `locations[]`, `sport_type`, `sms_user_count`, `expires_at`,
`join_available_at`, `children_count`, `muted_children_count`,
`active_call_participants`, `chaos`, `selected`, `bot_settings`,
`system_message_settings`.

**Pinned conversations** (`GetPinnedConversationsRequest`:
`GET /v4/pinned_conversations`) — `PinnedConversationsResponse`:
`{"meta": ..., "response": {"pinned_conversation_ids": ["string"]}}`.

### Clear-history, ban and unban: POST with no body (confirmed)

All three send **no request body**; the server response is not parsed as
JSON — only the HTTP status matters (200 = success):

- `ClearHistoryRequest` — group: `POST https://v2.groupme.com/groups/{chat_id}/clear_history`;
  DM: `POST https://v2.groupme.com/direct_messages/clear_history?other_user_id={user_id}`.
  On success the app deletes the local message rows via `ContentResolver`
  and resets the local `message_count` to 0.
- `BanMemberRequest` — `POST https://v2.groupme.com/groups/{group_id}/memberships/{member_id}/destroy?force=true`.
  HTTP 403 surfaces a "block forbidden" toast; on success the app broadcasts
  the `GROUP_MEMBER_BANNED` intent.
- `UnbanMemberRequest` — `POST https://v2.groupme.com/groups/{group_id}/memberships/{member_id}/activate`.
  Same status-only handling; success removes the member from the former/banned list.

### Mute durations, poll length, event duration, and the unread-count-of-1

Hand-verified client-side constants and fallbacks that the request catalog
above does not show.

**Mute (`MuteUtils`, `MuteGroupRequest`/`MuteAllRequest`/`MuteTopicRequest`)**

- Snooze options come from remote config `mute-durations-in-minutes` with
  built-in default `[60, 480, 7200]` minutes (1 hour / 8 hours / 5 days),
  plus `-1` ("Always") and a custom date picker capped at now + 1 year.
- Request body: `{"duration": <minutes>}` for any positive duration; for
  `-1` ("Always") the client sends an **empty body** `{}` (no duration key);
  with the recap flag enabled the body is `{"recap_enabled": true}` instead.
  `MuteAllRequest` and `MuteTopicRequest` reuse the same body logic.
- `muted_until` (server responses and local DB) is Unix epoch **seconds**.
- "Always" mute of a DM is **local only**: no server request; the app writes
  `chats.muted_until = 253402300800` (= 9999-12-31T00:00:00Z,
  `SERVER_MUTE_ALWAYS_TIMESTAMP`); unmute writes 0. Group/topic "always"
  mutes do hit the server (with the empty body above).
- UI treats `muted_until >= 253402300800` as "muted always".
- **There is no 10-year value anywhere in the APK.** No constant for
  10 years (5,256,000 minutes / 3,650 days) exists; the only far-future
  sentinel is the 9999-12-31 timestamp above. If a 10-year-ish `muted_until`
  is ever observed, it is server-chosen, not client-sent.

**Poll length (`CreatePollFragment` / `CreatePollRequest`)**

- `expiration` is sent as Unix epoch **seconds**.
- Default end time = current time rounded up to the next boundary
  (`DateUtils.ceiling`) **plus 24 hours** — a freshly created poll defaults
  to ~24 hours.
- Allowed range: the end must be **after now + 15 minutes** and **before
  now + 14 days**; the date picker enforces the same bounds (min = now,
  max = now + 14 days) and Save stays disabled outside the range.

**Event duration (`EventCreateUpdateFragment` / `EventCreateRequest`)**

- `start_at` / `end_at` are RFC 3339 strings; `is_all_day` and `end_at_set`
  are booleans (`end_at_set` marks whether an explicit end time was set —
  optional end time is ECS-gated).
- Default start = current time rounded up to the next minute; default end =
  **start + 1 hour**. If the start is moved to or past the end, the end
  resets to start + 1 hour. Default event duration = 1 hour.

**Unread count of 1 when the server sends no count**

*General chats — the "1" is a real local count, not a constant.* There is no
explicit `max(count, 1)` fallback anywhere in the APK for ordinary chats.
The unread count shown for a chat with no server-supplied count comes from
the app's local SQLite state:

- Every `messages` row defaults to `read = 0`. A SQL trigger
  `message_insert_trigger` (`AFTER INSERT ON messages ... WHEN new.read = 0`)
  runs `UPDATE groups SET unread_count = unread_count + 1` /
  `UPDATE chats SET unread_count = unread_count + 1` for the new message's
  conversation. Receiving one unread message therefore makes the chat's
  stored count 1 even if the server never sent a count.
- With the unread-sync remote config (ECS `unreadSync`) enabled — the current
  production path — conversation-list requests **omit**
  `include=unread_count` entirely, and the ingestion code skips writing any
  server count at all; unread state is derived purely from local messages and
  the read cursor.
- When the read cursor advances (chat opened, mark-as-read),
  `ReadCursorManager.applyCursorForKey` marks local messages
  (`read = 0 AND message_id <= cursor`) as read and recomputes
  `unread_count` as the remaining local count of unread messages (excluding
  the user's own and system messages); `MarkAsReadUtils` and mark-all-read
  write 0.
- In the legacy mode (unread-sync disabled), requests include
  `include=unread_count` and the server value is ingested as
  `Math.max(unread_count, 0)`; a missing field deserializes to 0 and the
  badge is hidden.
- Client implication: showing **1** for "unread chat with no count" matches
  the official app's observable behavior, but that 1 is the count of locally
  stored unread messages — not a server value and not a forced constant. The
  only forced-1 constant in the APK is the DM-request case below.

*DM requests — forced 1 (`DmExistsTask`)*

- For DM requests — conversations whose server `requires_approval` chat
  field is true (stored locally as `is_dm_request = 1`) — the app forces the
  displayed unread count to **1** regardless of the real `unread_count`
  (`is_dm_request == 1 ? 1 : unread_count`). This drives the "unread DM"
  indicator on the contact sheet / mini profile.
- The `unread_count` on the DM-request object (`DmRequest`) is a nullable
  integer — the server may omit it entirely, and the app does not rely on
  it for DM-request badges.
- General clamping: a server `unread_count` is stored as
  `Math.max(unread_count, 0)`, and conversation-list badges are hidden
  whenever the count is <= 0.

