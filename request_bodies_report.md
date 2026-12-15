# GroupMe 16.42.3 - Comprehensive API Reference

Extracted from `GroupMe_16.42.3.apk` (decompiled with jadx + baksmali).

- **299 HTTP request classes** cataloged (Volley `BaseRequest` hierarchy + call-site recovery), **11 additional non-request classes** (notification models / helpers) in the appendix.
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
| group | 95 |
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
| profile | 15 |
| push | 1 |
| recap | 2 |
| registration | 5 |
| relationship | 2 |
| rewards | 1 |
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
- Method: `POST`
- URL: `https://v2.groupme.com/users/{var}`
- Endpoint builders: `Endpoints.Users.getUpdateUrl(`
- JSON fields:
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
  - `duration`: `ALWAYS`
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
- Body source:
```java
public final byte[] getBody() {
        byte[] bytes = this.payload.toString().getBytes(Charsets.UTF_8);
        bytes.getClass();
        return bytes;
    }
```
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/p004groupinvite/p005settings/DirectAddSettingsRepository.java`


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
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/album/repository/AlbumRepository$deleteMedia$2.java`

#### DetachMediaFromAlbumRequest

- File: `com/groupme/android/album/request/DetachMediaFromAlbumRequest.java`
- Extends: `BaseCorrelatedAuthenticationRequest`
- Method: `POST`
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
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/album/repository/AlbumRepository$detachMediaFromAlbum$2.java`

#### GetAlbumDetailsRequest

- File: `com/groupme/android/album/request/GetAlbumDetailsRequest.java`
- Extends: `BaseCorrelatedAuthenticationRequest`
- Method: `GET`
- URL: `https://api.groupme.com/v3/conversations/{var}/albums/{var}`

#### GetAlbumMediaRequest

- File: `com/groupme/android/album/request/GetAlbumMediaRequest.java`
- Extends: `BaseCorrelatedAuthenticationRequest`
- Method: `GET`
- URL: `https://api.groupme.com/v3/conversations/{var}/albums/{var}/media`
- Query params: `page`, `per_page`

#### GetAlbumUnfurlRequest

- File: `com/groupme/android/album/request/GetAlbumUnfurlRequest.java`
- Extends: `BaseCorrelatedAuthenticationRequest`
- Method: `GET`
- URL: `https://api.groupme.com/v3/conversations/{var}/album/unfurl`
- Query params: `album_id`

#### GetAlbumsListRequest

- File: `com/groupme/android/album/request/GetAlbumsListRequest.java`
- Extends: `BaseCorrelatedAuthenticationRequest`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/album/repository/AlbumRepository.java`; method=`GET`; url=https://api.groupme.com/v3/conversations/{var}/albums; nearby path fragments: `https://`, `/conversations/`, `/albums`

#### PostAddMediaToAlbumRequest

- File: `com/groupme/android/album/request/PostAddMediaToAlbumRequest.java`
- Extends: `BaseCorrelatedAuthenticationRequest`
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
- Method: `POST`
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
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/album/repository/AlbumRepository.java`

#### PostAlbumMediaViewCountRequest

- File: `com/groupme/android/album/request/PostAlbumMediaViewCountRequest.java`
- Extends: `BaseCorrelatedAuthenticationRequest`
- Method: `PUT`
- URL: `https://api.groupme.com/v3/conversations/{var}/albums/media/update?album_id={var}`
- JSON fields:
  - `media_url`: `this.mediaURL`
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
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/calling/repository/CallingRepository.java`

#### CallHeartbeatRequest

- File: `com/groupme/android/calling/request/CallHeartbeatRequest.java`
- Extends: `BaseAuthenticationRequestWithRetry`
- Method: `PUT`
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
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/calling/sdk/HeartbeatProcessor.java`

#### CallRefreshTokenRequest

- File: `com/groupme/android/calling/request/CallRefreshTokenRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `POST`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/calling/repository/CallingRepository.java`

#### DMCallDisconnectRequest

- File: `com/groupme/android/calling/request/DMCallDisconnectRequest.java`
- Extends: `BaseAuthenticationRequestWithRetry`
- Method: `POST`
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
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/calling/ui/presentationlogic/CallingSDKEventListener.java`

#### GetACSIdentitiesRequest

- File: `com/groupme/android/calling/request/GetACSIdentitiesRequest.java`
- Extends: `BaseAuthenticationRequestWithRetry`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/calling/ui/presentationlogic/CallingViewModel.java`; method=`GET`; url=https://api.groupme.com/v1/conversations/{var}/identities

#### GetCallDetailsRequest

- File: `com/groupme/android/calling/request/GetCallDetailsRequest.java`
- Extends: `BaseAuthenticationRequestWithRetry`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/calling/repository/CallingRepository.java`; method=`GET`; url=https://api.groupme.com/v3/conversations/{var}/call

#### GetDMCallDetailsRequest

- File: `com/groupme/android/calling/request/GetDMCallDetailsRequest.java`
- Extends: `BaseAuthenticationRequestWithRetry`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/calling/repository/CallingRepository.java`; method=`GET`; url=https://api.groupme.com/v1/identity/lookup?user_id={var}

#### GetEventCallDetailsRequest

- File: `com/groupme/android/calling/request/GetEventCallDetailsRequest.java`
- Extends: `BaseAuthenticationRequestWithRetry`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/calling/repository/CallingRepository.java`; method=`GET`; url=https://api.groupme.com/v2/conversations/{var}/call/{var}/event


### Area: change_password (1)

#### ChangePasswordRequest

- File: `com/groupme/android/change_password/ChangePasswordRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `POST`
- JSON fields:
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
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/change_password/ChangePasswordComposeFragment.java`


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
- Method: `GET`
- URL: `https://api.groupme.com/v3/messages/{var}/draft`
- Endpoint builders: `Endpoints.Chats.getCocoSummarizationUrl(`


### Area: contactranking (7)

#### BatchWaveContactsRequest

- File: `com/groupme/android/contactranking/requests/BatchWaveContactsRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `POST`
- Gson-serialized: `MapsKt.mapOf(new Pair[]{new Pair("candidate_ids", this.candidateIds), new Pair("intent", this.intent.getValue()), new Pair("weight_version", this.weightVersion)})`
- Body source:
```java
public final byte[] getBody() {
        byte[] bytes = GsonHelper.getInstance().getGson().toJson(MapsKt.mapOf(new Pair[]{new Pair("candidate_ids", this.candidateIds), new Pair("intent", this.intent.getValue()), new Pair("weight_version", this.weightVersion)})).getBytes(Charsets.UTF_8);
        bytes.getClass();
        return bytes;
    }
```
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/contactranking/ContactRankingRepository.java`

#### DeleteSyncedContactsRequest

- File: `com/groupme/android/contactranking/requests/DeleteSyncedContactsRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `DELETE`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/contactranking/ContactRankingRepository.java`

#### DismissSuggestionRequest

- File: `com/groupme/android/contactranking/requests/DismissSuggestionRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `POST`
- Gson-serialized: `MapsKt.mapOf(new Pair[]{new Pair("intent", this.intent.getValue()), new Pair("weight_version", this.weightVersion)})`
- Body source:
```java
public final byte[] getBody() {
        byte[] bytes = GsonHelper.getInstance().getGson().toJson(MapsKt.mapOf(new Pair[]{new Pair("intent", this.intent.getValue()), new Pair("weight_version", this.weightVersion)})).getBytes(Charsets.UTF_8);
        bytes.getClass();
        return bytes;
    }
```
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/contactranking/ContactRankingRepository.java`; nearby path fragments: `https://`, `/contacts/suggestions`

#### GetContactSuggestionsRequest

- File: `com/groupme/android/contactranking/requests/GetContactSuggestionsRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/contactranking/ContactRankingRepository.java`; method=`GET`; url=https://api.groupme.com/v4/contacts/suggestions; nearby path fragments: `https://`, `/contacts/suggestions`

#### RecordImpressionRequest

- File: `com/groupme/android/contactranking/requests/RecordImpressionRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `POST`
- Gson-serialized: `MapsKt.mapOf(new Pair[]{new Pair("intent", this.intent.getValue()), new Pair("weight_version", this.weightVersion), new Pair(OnboardFragment.ARG_POSITION, Integer.valueOf(this.position))})`
- Body source:
```java
public final byte[] getBody() {
        byte[] bytes = GsonHelper.getInstance().getGson().toJson(MapsKt.mapOf(new Pair[]{new Pair("intent", this.intent.getValue()), new Pair("weight_version", this.weightVersion), new Pair(OnboardFragment.ARG_POSITION, Integer.valueOf(this.position))})).getBytes(Charsets.UTF_8);
        bytes.getClass();
        return bytes;
    }
```
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/contactranking/ContactRankingRepository.java`

#### SyncContactsRequest

- File: `com/groupme/android/contactranking/requests/SyncContactsRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `POST`
- Gson-serialized: `this.payload`
- Body source:
```java
public final byte[] getBody() {
        byte[] bytes = GsonHelper.getInstance().getGson().toJson(this.payload).getBytes(Charsets.UTF_8);
        bytes.getClass();
        return bytes;
    }
```
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/contactranking/ContactRankingRepository.java`

#### WaveContactRequest

- File: `com/groupme/android/contactranking/requests/WaveContactRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `POST`
- Gson-serialized: `MapsKt.mapOf(new Pair[]{new Pair("intent", this.intent.getValue()), new Pair("weight_version", this.weightVersion)})`
- Body source:
```java
public final byte[] getBody() {
        byte[] bytes = GsonHelper.getInstance().getGson().toJson(MapsKt.mapOf(new Pair[]{new Pair("intent", this.intent.getValue()), new Pair("weight_version", this.weightVersion)})).getBytes(Charsets.UTF_8);
        bytes.getClass();
        return bytes;
    }
```
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/contactranking/ContactRankingRepository.java`


### Area: copilot (11)

#### AnswerCardImpressionRequest

- File: `com/groupme/android/copilot/cards/AnswerCardImpressionRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `POST`
- JSON fields:
  - `cardId`: `this.cardId`
  - `cardType`: `this.cardType`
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
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/copilot/cards/AnswerCardImpressionRequest.java`; nearby path fragments: `Lcom/groupme/android/copilot/cards/AnswerCardImpressionRequest$Companion;`

#### CreateCopilotSessionRequest

- File: `com/groupme/android/copilot/askcopilot/request/CreateCopilotSessionRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `POST`
- JSON fields:
  - `sourceMessageId`: `this.sourceMessageId`
  - `timeZone`: `TimeZone.getDefault().getID()`
  - `locale`: `Locale.getDefault().toLanguageTag()`
  - `sourceMessageText`: `this.sourceMessageText`
  - `type`: `image`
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
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/copilot/askcopilot/AskCopilotRepository.java`

#### DeleteCopilotSessionRequest

- File: `com/groupme/android/copilot/askcopilot/request/DeleteCopilotSessionRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `DELETE`
- URL: `https://api.groupme.com/v1/copilot/sessions`

#### GetPromptSuggestionsRequest

- File: `com/groupme/android/copilot/GetPromptSuggestionsRequest.java`
- Extends: `AssetRequest`
- Method: `GET`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/p007util/GroupMeAssetManager.java`; url=https://cdn.groupme.com/assets/copilot-hints/copilot-hints.{var}.json?version={var}; nearby path fragments: `https://`, `/assets/copilot-hints/copilot-hints.`

#### GetStyleSuggestionsRequest

- File: `com/groupme/android/copilot/GetStyleSuggestionsRequest.java`
- Extends: `AssetRequest`
- Method: `GET`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/p007util/GroupMeAssetManager.java`; url=https://cdn.groupme.com/assets/image-remix/image-remix.{var}.json?version={var}; nearby path fragments: `https://`, `/assets/image-remix/image-remix.`

#### LeaderboardFetchRequest

- File: `com/groupme/android/copilot/cards/leaderboard/LeaderboardFetchRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/copilot/cards/leaderboard/LeaderboardRepository.java`; method=`GET`; url=https://api.groupme.com/v1/copilot/study-sets/{var}/leaderboard

#### ScoreReportRequest

- File: `com/groupme/android/copilot/cards/leaderboard/ScoreReportRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `POST`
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
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/copilot/cards/leaderboard/LeaderboardRepository.java`

#### SendCopilotMessageRequest

- File: `com/groupme/android/copilot/askcopilot/request/SendCopilotMessageRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `POST`
- URL: `https://api.groupme.com/v1/copilot/sessions`
- JSON fields:
  - `text`: `this.text`
  - `type`: `image`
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
- JSON fields:
  - `document`: `GsonHelper.getInstance().getGson().toJson(singleResponse2.file_data)`
- Gson-serialized: `singleResponse2.file_data`


### Area: event (15)

#### DeleteRSVPRequest

- File: `com/groupme/android/event/request/DeleteRSVPRequest.java`
- Extends: `BaseAuthenticatedRequest`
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
- Method: `POST`
- JSON fields:
  - `StackTrace`: `str`
  - `NetworkFailed`: `LoginHelper.getVolleyErrorNetworkFailed(volleyError)`
  - `StatusCode`: `Integer.valueOf(i).toString()`
  - `NetworkFailed`: `String.valueOf(false)`
  - `event`: `gson.toJson(event)`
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
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/message/PostMessageQueue.java`

#### EventDeleteRequest

- File: `com/groupme/android/event/request/EventDeleteRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `DELETE`
- URL: `{var}`
- Endpoint builders: `Endpoints.Events.deleteUrl(`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/event/repository/EventRepository.java`

#### EventUpdateRequest

- File: `com/groupme/android/event/request/EventUpdateRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `POST`
- URL: `https://api.groupme.com/v3/conversations/{var}/events/update?event_id={var}`
- Endpoint builders: `Endpoints.Events.updateUrl(`
- JSON fields:
  - `image_url`: `this.mUpdatedEvent.image_url`
  - `image_url`: ``
  - `name`: `this.mUpdatedEvent.name`
  - `description`: `this.mUpdatedEvent.description`
  - `end_at_set`: `this.mUpdatedEvent.end_at_set`
  - ``: `GroupMeContract.EventColumns.RSVP_DEADLINE`
  - `lat`: `this.mUpdatedEvent.location.lat`
  - `lng`: `this.mUpdatedEvent.location.lng`
  - `name`: `this.mUpdatedEvent.location.name`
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
- Method: `GET`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/sharing/repository/ShareInterstitialRepository.java`; nearby path fragments: `Lcom/groupme/android/sharing/repository/ShareInterstitialRepository;`

#### GetEventBannerListRequest

- File: `com/groupme/android/event/request/GetEventBannerListRequest.java`
- Extends: `AssetRequest`
- Method: `GET`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/p007util/GroupMeAssetManager.java`; url=https://cdn.groupme.com/assets/event-banners.json; nearby path fragments: `https://`, `/assets/event-banners.json`

#### GetEventCreateTemplateListRequest

- File: `com/groupme/android/event/request/GetEventCreateTemplateListRequest.java`
- Extends: `AssetRequest`
- Method: `GET`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/p007util/GroupMeAssetManager.java`; url=https://cdn.groupme.com/assets/event-templates/event-templates.{var}.json?version={var}; nearby path fragments: `https://`, `/assets/event-templates/event-templates.`

#### GetEventDetailsNonMembersRequest

- File: `com/groupme/android/event/request/GetEventDetailsNonMembersRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/event/viewModel/EventViewModel.java`; method=`GET`; url=https://api.groupme.com/v3/conversations/{var}/events/show?event_id={var}&membership_state=true

#### GetEventDetailsRequest

- File: `com/groupme/android/event/request/GetEventDetailsRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `GET`
- URL: `https://api.groupme.com/v3/conversations/{var}/events/show?event_id={var}`
- Endpoint builders: `Endpoints.Events.showUrl(`

#### GetEventListRequest

- File: `com/groupme/android/event/request/GetEventListRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/event/repository/EventRepository.java`; method=`GET`

#### GetSeriesInfoRequest

- File: `com/groupme/android/event/request/GetSeriesInfoRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/event/viewModel/EventViewModel.java`; method=`GET`; url=https://api.groupme.com/v3/conversations/{var}/events/series?series_id={var}; nearby path fragments: `https://`, `/conversations/`, `/events/series?series_id=`

#### JoinEventPreviewRequest

- File: `com/groupme/android/event/request/JoinEventPreviewRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `GET`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/p002chat/inline/JoinEventInlineContent.java`

#### PostEventAndGroupJoinRequest

- File: `com/groupme/android/event/request/PostEventAndGroupJoinRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `POST`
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
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/findfriends/friends/BlockedUsersRepository.java`; method=`GET`; url=https://api.groupme.com/v3/blocks?user={var}

#### GetFindFriendsRequestsRequest

- File: `com/groupme/android/findfriends/requests/GetFindFriendsRequestsRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/findfriends/FindFriendsRequestsRepository.java`; method=`GET`; url=https://api.groupme.com/v4/requests

#### GetRequestsCountRequest

- File: `com/groupme/android/findfriends/requests/GetRequestsCountRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/findfriends/FindFriendsRequestsRepository.java`; method=`GET`; url=https://api.groupme.com/v4/requests/count


### Area: group (95)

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
- Method: `POST`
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
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/shape/AddToGroupRequestViewModel.java`

#### AddMemberResultsRequest

- File: `com/groupme/android/group/member/AddMemberResultsRequest.java`
- Extends: `BaseAuthenticatedRequest`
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
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/shape/MiniProfileFragment.java`

#### ChangeBotSettingsRequest

- File: `com/groupme/android/group/ChangeBotSettingsRequest.java`
- Extends: `ModifyGroupRequest`
- Method: `POST`
- URL: `https://api.groupme.com/v3/groups/{group_id}/update`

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
  - `type`: `VALUE_QUESTION_TYPE`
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
- Method: `POST`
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
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/shape/ContactSheet.java`

#### ChangeRequiresApprovalRequest

- File: `com/groupme/android/group/ChangeRequiresApprovalRequest.java`
- Extends: `ModifyGroupRequest`
- Method: `POST`
- URL: `https://api.groupme.com/v3/groups/{group_id}/update`

#### ChangeShowJoinQuestionRequest

- File: `com/groupme/android/group/ChangeShowJoinQuestionRequest.java`
- Extends: `ModifyGroupRequest`
- Method: `POST`
- URL: `https://api.groupme.com/v3/groups/{group_id}/update`

#### ChangeVisibilityRequest

- File: `com/groupme/android/group/ChangeVisibilityRequest.java`
- Extends: `ModifyGroupRequest`
- Method: `POST`
- URL: `https://api.groupme.com/v3/groups/{group_id}/update`
- JSON fields:
  - `visibility`: `this.mVisibility`
  - `directory_id`: `AccountUtils.getDirectoryId(context)`
  - `directory_name`: `AccountUtils.getDirectoryName(context)`

#### ClaimInviteRequest

- File: `com/groupme/android/group/ClaimInviteRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `POST`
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
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/group/JoinGroupViewModel.java`

#### CreateTopicRequest

- File: `com/groupme/android/group/CreateTopicRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `POST`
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
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/group/StartGroupFragment.java`

#### CreateVerificationRequest

- File: `com/groupme/android/group/directory/requests/CreateVerificationRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `POST`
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
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/group/directory/validation/EnterEmailFragment.java`

#### DeletePinnedMatchRequest

- File: `com/groupme/android/group/directory/sports/pin/DeletePinnedMatchRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `DELETE`
- Endpoint builders: `Endpoints.Matchups.getPinnedMatchUrl(`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/group/directory/sports/pin/PinnedMatchRepository.java`

#### DeleteTopicRequest

- File: `com/groupme/android/group/DeleteTopicRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `DELETE`
- URL: `https://api.groupme.com/v3/groups/{var}/subgroups/{var}?include={var}`
- Endpoint builders: `Endpoints.Groups.getTopicUrl(`

#### DirectoryMemberProfileUpdateRequest

- File: `com/groupme/android/group/directory/requests/DirectoryMemberProfileUpdateRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `PUT`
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
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/profile/CampusProfileVisibilityFragment.java`

#### DirectoryPreviewRequest

- File: `com/groupme/android/group/directory/requests/DirectoryPreviewRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `GET`
- URL: `https://api.groupme.com/v3/directories/{var}/preview/{var}`

#### DiscoverSportsRequest

- File: `com/groupme/android/group/directory/sports/discover/DiscoverSportsRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/group/directory/sports/discover/FifaDiscoverNetworkDataSource.java`; method=`GET`

#### EmailToDirectoryRequest

- File: `com/groupme/android/group/directory/requests/EmailToDirectoryRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `POST`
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
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/group/directory/validation/EnterEmailFragment.java`

#### EndGroupRequest

- File: `com/groupme/android/group/EndGroupRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `POST`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/group/GroupPreferences.java`

#### FormerGroupRequest

- File: `com/groupme/android/group/FormerGroupRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `GET`
- URL: `https://api.groupme.com/v3/groups/former`
- Query params: `include_all`

#### GetCategoryGroupsRequest

- File: `com/groupme/android/group/directory/search/GetCategoryGroupsRequest.java`
- Extends: `BaseCorrelatedAuthenticationRequest`
- Method: `GET`
- URL: `https://api.groupme.com/v3/categories/{var}/groups?page={var}&per_page={var}`

#### GetDirectoryGroupsRequest

- File: `com/groupme/android/group/directory/requests/GetDirectoryGroupsRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/group/directory/DirectoryController.java`; method=`GET`

#### GetDiscoverableGroupPreviewRequest

- File: `com/groupme/android/group/directory/search/GetDiscoverableGroupPreviewRequest.java`
- Extends: `BaseCorrelatedAuthenticationRequest`
- Method: `GET`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/group/directory/search/DiscoverBaseRecyclerViewAdapter.java`

#### GetDiscoverableGroupsRequest

- File: `com/groupme/android/group/directory/search/GetDiscoverableGroupsRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Gson-serialized: `searchGroupsResponse`; `searchGroupsResponse`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/group/directory/DiscoverViewModel.java`; method=`GET`; url=https://api.groupme.com/v1/search?per_page=16; nearby path fragments: `https://`, `/search?latitude=`, `https://`, `/search?per_page=16`

#### GetFootballMatchupsRequest

- File: `com/groupme/android/group/directory/sports/americanfootball/campus/GetFootballMatchupsRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/group/directory/sports/americanfootball/campus/FootballMatchupsNetworkDataSource.java`; method=`GET`; url=https://api.groupme.com/v2/matchups

#### GetFormerMembersRequest

- File: `com/groupme/android/group/member/GetFormerMembersRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `GET`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/shape/MiniProfileFragment.java`

#### GetGroupAvatarListRequest

- File: `com/groupme/android/group/request/GetGroupAvatarListRequest.java`
- Extends: `AssetRequest`
- Method: `GET`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/p007util/GroupMeAssetManager.java`; url=https://cdn.groupme.com/assets/avatar/group/avatar.json; nearby path fragments: `https://`, `/assets/avatar/group/avatar.json`

#### GetGroupLocationsRequest

- File: `com/groupme/android/group/GetGroupLocationsRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `GET`
- URL: `https://api.groupme.com/v3/groups/{var}/locations`
- Endpoint builders: `Endpoints.Groups.getGroupLocationsUrl(`

#### GetGroupRequest

- File: `com/groupme/android/group/GetGroupRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `GET`
- URL: `https://api.groupme.com/v3/groups/{var}?include={var}`
- Endpoint builders: `Endpoints.Groups.getUrl(`

#### GetGroupSportsEventRequest

- File: `com/groupme/android/group/directory/sports/soccer/GetGroupSportsEventRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/group/directory/sports/soccer/SoccerSportsEventProvider.java`; method=`GET`; url=https://api.groupme.com/v3/groups/{var}/sports_events

#### GetGroupTopicsRequest

- File: `com/groupme/android/group/GetGroupTopicsRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `GET`
- Endpoint builders: `Endpoints.Groups.isUnreadSyncEnabled(`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/p003conversation/ConversationSyncUtils.java`; method=`GET`; url=https://api.groupme.com/v3/groups/{var}/subgroups; nearby path fragments: `https://`, `/groups/`, `/subgroups`

#### GetMajorListRequest

- File: `com/groupme/android/group/directory/requests/GetMajorListRequest.java`
- Extends: `AssetRequest`
- Method: `GET`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/p007util/GroupMeAssetManager.java`; url=https://cdn.groupme.com/assets/majors/majors.{var}.json?version={var}; nearby path fragments: `https://`, `/assets/majors/majors.`

#### GetMatchupsRequest

- File: `com/groupme/android/group/directory/requests/GetMatchupsRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `GET`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/group/directory/CampusViewModel.java`

#### GetMembershipStatesRequest

- File: `com/groupme/android/group/member/GetMembershipStatesRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `GET`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/p003conversation/ConversationSyncExecutor.java`

#### GetPendingMembersRequest

- File: `com/groupme/android/group/join_requests/GetPendingMembersRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `GET`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/group/GroupPreferences.java`

#### GetPendingMembershipStatusRequest

- File: `com/groupme/android/group/join_requests/GetPendingMembershipStatusRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `GET`
- URL: `https://api.groupme.com/v3/groups/{var}/members/approvals/{var}`

#### GetPendingRequestSummaryRequest

- File: `com/groupme/android/group/join_requests/GetPendingRequestSummaryRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `GET`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/group/join_requests/PendingRequestsActivity.java`

#### GetPinnedMatchRequest

- File: `com/groupme/android/group/directory/sports/pin/GetPinnedMatchRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/group/directory/sports/pin/PinnedMatchRepository.java`; method=`GET`; url=https://api.groupme.com/v3/groups/{var}/pinned_match

#### GetTopicRequest

- File: `com/groupme/android/group/GetTopicRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `GET`
- URL: `https://api.groupme.com/v3/groups/{var}/subgroups/{var}?include={var}`
- Endpoint builders: `Endpoints.Groups.getTopicUrl(`

#### GroupAvatarRequest

- File: `com/groupme/android/group/GroupAvatarRequest.java`
- Extends: `ModifyGroupRequest`
- Method: `POST`
- URL: `https://api.groupme.com/v3/groups/{group_id}/update`
- JSON fields:
  - `image_url`: `this.mNewAvatarUrl`
  - `image_url`: `this.mOldAvatarUrl`

#### GroupLikeIconRequest

- File: `com/groupme/android/group/GroupLikeIconRequest.java`
- Extends: `ModifyGroupRequest`
- Method: `POST`
- URL: `https://api.groupme.com/v3/groups/{group_id}/update`
- JSON fields:
  - `type`: `emoji`
  - `reaction_type`: `"emoji"`
  - `reaction_emoji_pack`: `Integer.valueOf(this.mEmoji.getPackId())`
  - `reaction_emoji_id`: `Integer.valueOf(this.mEmoji.getPackOffset())`

#### HighlightsRequest

- File: `com/groupme/android/group/popular/HighlightsRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `GET`
- URL: `https://api.groupme.com/v4//likes/direct_messages/for_me?other_user_id={var}`
- Endpoint builders: `Endpoints.PinnedMessages.appendProfileCurrentIfEnabled(`
- JSON fields:
  - `send_status`: `(Integer) 2`

#### InviteRequest

- File: `com/groupme/android/group/InviteRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/group/ClaimInviteRequest.java`; method=`GET`; url=https://v2.groupme.com/invites/{var}; nearby path fragments: `https://`, `/invites/`, `/claim`

#### JoinDirectoryRequest

- File: `com/groupme/android/group/directory/requests/JoinDirectoryRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/campusverification/repo/CampusVerificationRepository.java`; method=`PUT`; url=https://api.groupme.com/v3/directories/verifications/{var}

#### JoinGroupPreviewRequest

- File: `com/groupme/android/group/JoinGroupPreviewRequest.java`
- Extends: `BaseCorrelatedAuthenticationRequest`
- Method: `GET`
- URL: `https://api.groupme.com/v3/groups/{var}/preview/{var}`

#### JoinGroupRequest

- File: `com/groupme/android/group/JoinGroupRequest.java`
- Extends: `BaseCorrelatedAuthenticationRequest`
- Method: `POST`
- JSON fields:
  - `response`: `this.mJoinQuestionResponse`
  - `directory_id`: `this.mDirectoryId`
  - `answer`: `jsonObject2`
  - `status`: `str2`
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
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/group/JoinGroupViewModel.java`

#### LeaveDirectoryRequest

- File: `com/groupme/android/group/directory/requests/LeaveDirectoryRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `DELETE`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/profile/ProfileFragment.java`

#### LeaveGroupRequest

- File: `com/groupme/android/group/LeaveGroupRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `POST`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/group/GroupPreferences.java`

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
- Method: `POST`
- URL: `https://api.groupme.com/v3/groups/{var}/update`
- Endpoint builders: `Endpoints.Groups.getUpdateGroupUrl(`
- JSON fields:
  - `group_id`: `group.id`
  - `name`: `group.name`
  - `group_type`: `group.type`
  - `description`: `group.description`
  - `office_mode`: `Integer.valueOf(group.office_mode ? 1 : 0)`
  - `image_url`: `group.image_url`
  - `share_url`: `group.share_url`
  - `share_code`: `group.share_qr_code_url`
  - `message_count`: `Integer.valueOf(group.messages.count)`
  - `created_at`: `Long.valueOf(group.created_at)`
  - `updated_at`: `Long.valueOf(group.updated_at)`
  - `require_approval`: `Boolean.valueOf(group.requires_approval)`
  - `require_join_question`: `Boolean.valueOf(group.show_join_question)`
  - `message_deletion_mode`: `GsonHelper.getInstance().getGson().toJson(group.message_deletion_mode)`
  - `join_question`: `joinQuestion.text`
  - `visibility`: `str2`
  - `visibility`: `"hidden"`
  - `copilot_message_permission`: `Group.CopilotBotSettings.MESSAGE_PERMISSION_EVERYBODY`
  - `copilot_message_permission`: `str`
  - `reaction_type`: `reaction.type`
  - `reaction_emoji_id`: `Integer.valueOf(group.like_icon.pack_id)`
  - `reaction_emoji_pack`: `group.like_icon.type`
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

#### MuteGroupRequest

- File: `com/groupme/android/group/MuteGroupRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `POST`
- URL: `https://api.groupme.com/v3/groups/{var}/subgroups/{var}/{var}`
- JSON fields:
  - `recap_enabled`: `Boolean.TRUE`
  - `duration`: `Integer.valueOf(i)`
  - `recap_enabled`: `Integer.valueOf(member.recap_enabled ? 1 : 0)`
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

#### NearbyDirectoriesRequest

- File: `com/groupme/android/group/directory/requests/NearbyDirectoriesRequest.java`
- Extends: `BaseAuthenticatedRequest`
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
- Body source:
```java
public final byte[] getBody() {
        JsonObject jsonObject = new JsonObject();
        jsonObject.addProperty(KEY_APPROVAL, Boolean.valueOf(this.mApprove));
        return jsonObject.toString().getBytes();
    }
```
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/shape/ContactSheet.java`

#### PostCreateUpdateRequest

- File: `com/groupme/android/group/PostCreateUpdateRequest.java`
- Extends: `ModifyGroupRequest`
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
- Method: `POST`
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
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/group/join_requests/PendingMembershipViewModel.java`

#### PutPinnedMatchRequest

- File: `com/groupme/android/group/directory/sports/pin/PutPinnedMatchRequest.java`
- Extends: `BaseAuthenticatedRequest`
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
- Method: `GET`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/group/member/campus/AddMemberCampusRepository.java`

#### RejoinGroupRequest

- File: `com/groupme/android/group/RejoinGroupRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `POST`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/group/LeaveGroupHelper$$ExternalSyntheticLambda0.java`

#### RemoveGroupLocationRequest

- File: `com/groupme/android/group/RemoveGroupLocationRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `DELETE`
- URL: `https://api.groupme.com/v3/groups/{var}/locations/{var}`

#### RemoveMemberRequest

- File: `com/groupme/android/group/member/RemoveMemberRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `POST`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/shape/ContactSheet.java`

#### ResetGroupLinkRequest

- File: `com/groupme/android/group/ResetGroupLinkRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `POST`
- Endpoint builders: `Endpoints.Groups.getUrl(`
- Body source:
```java
public final byte[] getBody() {
        return null;
    }
```
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/group/GroupPreferences.java`

#### SaveUserMajorsRequest

- File: `com/groupme/android/group/directory/requests/SaveUserMajorsRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `PUT`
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
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/group/directory/MajorSelectionFragment.java`

#### SearchCampusDirectoryUsersRequest

- File: `com/groupme/android/group/directory/search/SearchCampusDirectoryUsersRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `GET`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/group/directory/CampusDirectoryFragment.java`

#### SearchCampusEventRequest

- File: `com/groupme/android/group/directory/events/SearchCampusEventRequest.java`
- Extends: `BaseCorrelatedAuthenticationRequest`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/group/directory/viewmodels/CampusEventsViewModel.java`; method=`GET`; url=https://api.groupme.com/v1/search/directories_events?; nearby path fragments: `https://`, `/search/directories_events?`

#### SearchCampusRequest

- File: `com/groupme/android/group/directory/search/SearchCampusRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Gson-serialized: `searchCampusResponseEnvelope.getResponse()`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/group/directory/CampusViewModel.java`; method=`GET`; url=https://api.groupme.com/v1/search/directory

#### SearchDirectoryGroupsRequest

- File: `com/groupme/android/group/directory/search/SearchDirectoryGroupsRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `GET`
- URL: `https://api.groupme.com/v1/search/directories?query={var}&from={var}&per_page={var}`

#### SearchDiscoverableGroupsRequest

- File: `com/groupme/android/group/directory/search/SearchDiscoverableGroupsRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/group/directory/search/DiscoverSearchFragment.java`; method=`GET`; url=https://api.groupme.com/v1/search?query={var}&from={var}&latitude={var}&longitude={var}&per_page=11; nearby path fragments: `https://`, `/search?query=`, `https://`, `/search?query=`

#### SearchDiscoverableLocationsRequest

- File: `com/groupme/android/group/SearchDiscoverableLocationsRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/group/settings/AddGroupLocationSearchFragment.java`; method=`GET`; url=https://api.groupme.com/v1/location/locations?query={var}

#### SearchNearbyGroupsRequest

- File: `com/groupme/android/group/directory/search/SearchNearbyGroupsRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/group/directory/search/DiscoverSearchFragment.java`; method=`GET`; url=https://api.groupme.com/v1/search/nearby?query={var}&from={var}&latitude={var}&longitude={var}&per_page=12; nearby path fragments: `https://`, `/search/nearby?from=`, `https://`, `/search/nearby?query=`

#### SearchNearbyLocationsRequest

- File: `com/groupme/android/group/SearchNearbyLocationsRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `GET`
- URL: `https://api.groupme.com/v1/location/nearby?latitude={var}&longitude={var}`
- Endpoint builders: `Endpoints.Location.getNearbyLocationsUrl(`

#### SearchPopularGroupsRequest

- File: `com/groupme/android/group/directory/search/SearchPopularGroupsRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/group/directory/search/DiscoverSearchFragment.java`; method=`GET`; nearby path fragments: `https://`, `/search/popular?from=`, `https://`, `/search/popular?query=`

#### SearchTrendingGroupsRequest

- File: `com/groupme/android/group/directory/search/SearchTrendingGroupsRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/group/directory/search/DiscoverSearchFragment.java`; method=`GET`; url=https://api.groupme.com/v1/search?query={var}&from={var}&latitude={var}&longitude={var}&per_page=11; nearby path fragments: `https://`, `/search/trending?from=`, `https://`, `/search/trending?query=`

#### SetSportsChatTeamRequest

- File: `com/groupme/android/group/directory/sports/soccer/SetSportsChatTeamRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `PUT`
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
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/group/directory/sports/soccer/SportsChatJoinPopupDialogFragment.java`

#### ShareableGroupRequest

- File: `com/groupme/android/group/ShareableGroupRequest.java`
- Extends: `ModifyGroupRequest`
- Method: `POST`
- URL: `https://api.groupme.com/v3/groups/{group_id}/update`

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
- Method: `POST`
- JSON fields:
  - `name`: `this.mGroupName`
  - `image_url`: `this.mImageServiceUrl`
  - `description`: `this.mGroupTopic.trim()`
  - `type`: `this.mGroupType`
  - `directory_id`: `this.mDirectoryId`
  - `visibility`: `this.mVisibility`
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
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/group/StartGroupFragment.java`

#### TopicLikeIconRequest

- File: `com/groupme/android/group/TopicLikeIconRequest.java`
- Extends: `ModifyTopicRequest`
- Method: `PUT`
- URL: `https://api.groupme.com/v3/groups/{group_id}/subgroups/{topic_id}`
- JSON fields:
  - `type`: `emoji`
  - `reaction_type`: `"emoji"`
  - `reaction_emoji_pack`: `Integer.valueOf(this.mEmoji.getPackId())`
  - `reaction_emoji_id`: `Integer.valueOf(this.mEmoji.getPackOffset())`

#### UnSendJoinGroupRequest

- File: `com/groupme/android/group/join_requests/UnSendJoinGroupRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `DELETE`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/group/join_requests/PendingRequestsViewModel.java`

#### UnbanMemberRequest

- File: `com/groupme/android/group/member/UnbanMemberRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `POST`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/shape/MiniProfileFragment.java`

#### UpdateGroupRequest

- File: `com/groupme/android/group/UpdateGroupRequest.java`
- Extends: `ModifyGroupRequest`
- Method: `POST`
- URL: `https://api.groupme.com/v3/groups/{group_id}/update`
- JSON fields:
  - `name`: `this.mGroup.getName()`
  - `description`: `this.mGroup.getDesc()`
  - `image_url`: `this.mGroup.getAvatarUrl()`
  - `image_url`: `this.mOldGroup.avatarUrl`
  - `description`: `this.mOldGroup.desc`
  - `name`: `this.mOldGroup.name`
  - `name`: `this.mGroup.name`
  - `image_url`: `this.mGroup.avatarUrl`
  - `description`: `this.mGroup.desc`

#### UpdateMemberInfoRequest

- File: `com/groupme/android/group/UpdateMemberInfoRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `POST`
- JSON fields:
  - `nickname`: `str`
  - `avatar_url`: `(String) null`
  - `avatar_url`: `this.mAvatarUrl`
  - `image_url`: `str2`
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
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/group/EditGroupProfileFragment.java`

#### UpdateRollRequest

- File: `com/groupme/android/group/UpdateRollRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `POST`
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
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/shape/ContactSheet.java`

#### UpdateSystemMessageSettingsRequest

- File: `com/groupme/android/group/UpdateSystemMessageSettingsRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `PUT`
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
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/group/GroupPreferences.java`

#### UpdateThemeRequest

- File: `com/groupme/android/group/UpdateThemeRequest.java`
- Extends: `BaseAuthenticatedRequest`
- JSON fields:
  - `theme_id`: `str2`
  - `theme_custom_url`: `str3 != null ? str3 : ""`
  - `theme_id`: ``
  - `theme_custom_url`: ``
  - `theme_id`: `this.themeId`
  - `theme_custom_url`: `this.themeUrl`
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
  - `com/groupme/android/p002chat/theme/ChatThemePreviewViewModel.java`; nearby path fragments: `https://`, `/groups/`, `/subgroups/`, `https://`, `/conversations/`, `/theme`

#### UpdateTopicRequest

- File: `com/groupme/android/group/UpdateTopicRequest.java`
- Extends: `ModifyTopicRequest`
- Method: `PUT`
- URL: `https://api.groupme.com/v3/groups/{group_id}/subgroups/{topic_id}`
- JSON fields:
  - `topic`: `this.mGroup.getName()`
  - `description`: `this.mGroup.getDesc()`
  - `avatar_url`: `this.mGroup.getAvatarUrl()`
  - `group_type`: `this.mGroup.getType()`
  - `name`: `topicResponse.topic.name`
  - `image_url`: `topicResponse.topic.avatarUrl`
  - `description`: `topicResponse.topic.description`
  - `group_type`: `topicResponse.topic.type`
  - `image_url`: `this.mOldGroup.getAvatarUrl()`
  - `description`: `this.mOldGroup.getDesc()`
  - `name`: `this.mOldGroup.getName()`
  - `group_type`: `this.mOldGroup.getType()`
  - `name`: `this.mGroup.getName()`
  - `image_url`: `this.mGroup.getAvatarUrl()`

#### UserDirectoriesRequest

- File: `com/groupme/android/group/directory/requests/UserDirectoriesRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Gson-serialized: `userDirectoriesEnvelope`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/group/directory/DirectoryController.java`; method=`GET`; url=https://api.groupme.com/v3/directories


### Area: image (8)

#### BingImageRequest

- File: `com/groupme/android/image/picker/media_search/bing/BingImageRequest.java`
- Extends: `BaseRequest`
- Method: `GET`
- URL: `https://media-proxy.groupme.com/json.aspx?Sources={var}image&Query={var}&Image.Offset={var}`

#### BingVideoRequest

- File: `com/groupme/android/image/picker/media_search/bing/BingVideoRequest.java`
- Extends: `BaseRequest`
- Method: `GET`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/image/picker/media_search/bing/BingVideosFragment.java`

#### CuratedMediaRequest

- File: `com/groupme/android/image/picker/media_search/CuratedMediaRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `GET`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/image/picker/media_search/MediaSearchPopularFragment.java`

#### ErrorResponseCache

- File: `com/groupme/android/image/ErrorResponseCache.java`
- JSON fields:
  - `cache_version`: `Integer.valueOf(i)`
  - `keys`: `gson.toJsonTree(snapshot())`
- Gson-serialized: `jsonObject, fileWriter`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/image/UILImageLoader.java`

#### GifFetchRequest

- File: `com/groupme/android/image/GifFetchRequest.java`
- Extends: `BaseRequest`
- Method: `GET`
- JSON fields:
  - `User-Agent`: `Configuration.getInstance().getNinjaUserAgent()`
  - `Accept`: `StorageUtils.MIME_TYPE_GIF`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/image/ImageServiceUploader.java`

#### GifLoadRequest

- File: `com/groupme/android/image/GifLoadRequest.java`
- Extends: `BaseRequest`
- Method: `GET`
- JSON fields:
  - `User-Agent`: `Configuration.getInstance().getNinjaUserAgent()`
  - `Accept`: `StorageUtils.MIME_TYPE_GIF`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/image/GifLoader.java`

#### GifvRequest

- File: `com/groupme/android/image/GifvRequest.java`
- Extends: `BaseRequest`
- Method: `GET`
- JSON fields:
  - `User-Agent`: `Configuration.getInstance().getNinjaUserAgent()`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/widget/GifvView.java`

#### GiphySearchRequest

- File: `com/groupme/android/image/picker/media_search/giphy/GiphySearchRequest.java`
- Extends: `BaseRequest`
- Method: `GET`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/image/picker/media_search/giphy/GiphySearchFragment.java`


### Area: location (1)

#### CurrentLocationRequest

- File: `com/groupme/android/location/CurrentLocationRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/location/LocationManagerKt.java`; method=`GET`


### Area: login (4)

#### CancelAccountDeletionRequest

- File: `com/groupme/android/login/CancelAccountDeletionRequest.java`
- Extends: `BaseAuthenticatedRequest`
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
- Method: `POST`
- Endpoint builders: `Endpoints.Users.getDeleteSmsModeUrl(`
- JSON fields:
  - `X-Access-Token`: `AccountUtils.getHashedLoginToken(this.mContext, this.mParams.get(KEY_USERNAME))`
  - `StatusCode`: `LoginHelper.getVolleyErrorStatusCode(volleyError)`
  - `StackTrace`: `LoginHelper.getVolleyErrorMessage(volleyError)`
  - `NetworkFailed`: `LoginHelper.getVolleyErrorNetworkFailed(volleyError)`
  - `StatusCode`: `Integer.valueOf(i).toString()`
  - `StackTrace`: `strCreateAccount`
  - `LoginStep`: `"Add Account"`
  - `NetworkFailed`: `String.valueOf(false)`
  - `LoginStep`: `"GroupMe Authorization"`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/login/LoginActivity.java`

#### MfaLoginRequest

- File: `com/groupme/android/login/MfaLoginRequest.java`
- Extends: `BaseRequest`
- Method: `POST`
- Endpoint builders: `Endpoints.Users.getDeleteSmsModeUrl(`
- JSON fields:
  - `username`: `this.mEmail.trim()`
  - `grant_type`: `UpdateProfileRequest.KEY_PASSWORD`
  - `app_id`: `Installation.getPlatformId()`
  - `app_version`: `Integer.toString(Configuration.getInstance().getVersionCode())`
  - `device_id`: `Installation.getOrCreateDeviceId(this.mContext)`
  - `Content-Type`: `JSON_MIME_TYPE`
  - `StatusCode`: `LoginHelper.getVolleyErrorStatusCode(volleyError)`
  - `StackTrace`: `LoginHelper.getVolleyErrorMessage(volleyError)`
  - `NetworkFailed`: `LoginHelper.getVolleyErrorNetworkFailed(volleyError)`
  - `StatusCode`: `Integer.valueOf(i).toString()`
  - `StackTrace`: `strCreateAccount`
  - `LoginStep`: `"Add Account"`
  - `NetworkFailed`: `String.valueOf(false)`
  - `LoginStep`: `"GroupMe Authorization"`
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
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/login/LoginHelper.java`


### Area: media (1)

#### MediaUploadUrlRequest

- File: `com/groupme/android/media/MediaUploadUrlRequest.java`
- Extends: `BaseAuthenticationRequestWithRetry`
- Method: `POST`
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
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/media/BaseMediaUploader.java`


### Area: message (10)

#### ApproveMessageRequest

- File: `com/groupme/android/message/ApproveMessageRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `POST`
- JSON fields:
  - `is_dm_request`: `(Integer) 0`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/shape/MiniProfileFragment.java`

#### DeleteMessageRequest

- File: `com/groupme/android/message/DeleteMessageRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `DELETE`
- URL: `https://api.groupme.com/v3/conversations/{var}/messages/{var}`
- JSON fields:
  - `conversation_id`: `this.mConversationId`
  - `message_id`: `this.mMessageId`
  - `deleted_at`: `Long.valueOf(System.currentTimeMillis())`
  - `message_text`: `getContext().getString(R.string.message_deleted_sender)`

#### EditMessageRequest

- File: `com/groupme/android/message/EditMessageRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `PUT`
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
- JSON fields:
  - `favorited_by`: `sb.toString()`
  - `conversation_id`: `this.mConversationId`
  - `message_id`: `this.mMessageId`

#### GetMessagesRequest

- File: `com/groupme/android/message/GetMessagesRequest.java`
- Extends: `BaseCorrelatedAuthenticationRequest`
- Method: `GET`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/message/MessageService.java`

#### GetReactionsListRequest

- File: `com/groupme/android/message/GetReactionsListRequest.java`
- Extends: `AssetRequest`
- Method: `GET`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/p007util/GroupMeAssetManager.java`; url=https://cdn.groupme.com/assets/reactions.json?version={var}; nearby path fragments: `https://`, `/assets/reactions.json?version=`

#### PinMessageRequest

- File: `com/groupme/android/message/PinMessageRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `POST`
- JSON fields:
  - `conversation_id`: `this.mMessage.getConversationId()`
  - `message_id`: `this.mMessage.getId()`
  - `send_status`: `(Integer) 2`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/p007util/PinMessageUtils.java`

#### PostMessageRequest

- File: `com/groupme/android/message/PostMessageRequest.java`
- Extends: `BaseCorrelatedAuthenticationRequest`
- Method: `POST`
- URL: `https://api.groupme.com/v3/groups/{var}/messages`
- Endpoint builders: `Endpoints.Messages.postUrl(`
- JSON fields:
  - `type`: `Message.Attachment.TYPE_AUDIO`
  - `type`: `Message.Attachment.TYPE_FILE`
  - `file_id`: `str`
  - `type`: `emoji`
  - `placeholder`: `str`
  - `type`: `image`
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
  - `ConversationType`: `String.valueOf(inflightMessage.getConversationType())`
  - `isReply`: `inflightMessage.getReply() != null ? "true" : "false"`
  - `attachmentType`: `inflightMessage.getAttachmentType().mValue`
  - `ArchitectureType`: `mediaUploadArchitectureType.getLabel()`
  - `CombinedCarousal`: `RecordTag.m() ? "true" : "false"`
  - `BackgroundUpload`: `ECSManager.getEcsConfigs().getMediaVNext().getWorkManagerEnabled() ? "true" : "false"`
  - `Sent Message`: `z`
  - `fileSize`: `String.valueOf(this.mMessage.getDocument().file_size)`
  - `mimeType`: `this.mMessage.getDocument().mime_type`
  - `send_status`: `(Integer) 2`
  - `ErrorMessage`: `str2`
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
- Method: `GET`
- Query params: `profile`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/likes/LikesLoader.java`


### Area: multi_factor_auth (4)

#### CheckVerificationStatusRequest

- File: `com/groupme/android/multi_factor_auth/CheckVerificationStatusRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/multi_factor_auth/MfaPollingService.java`; method=`GET`; url=https://api.groupme.com/v3/verifications/{var}

#### ConfirmPinRequest

- File: `com/groupme/android/multi_factor_auth/ConfirmPinRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `POST`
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
- Method: `POST`
- JSON fields:
  - `phone_number`: `KEY_METHOD`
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
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/multi_factor_auth/EnableMfaViewModel.java`

#### InitiateVerificationRequest

- File: `com/groupme/android/multi_factor_auth/InitiateVerificationRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `POST`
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
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/login/MfaPollingLoginFragment.java`


### Area: net (4)

#### BaseAuthenticatedRequest

- File: `com/groupme/android/net/BaseAuthenticatedRequest.java`
- Extends: `BaseRequest`
- JSON fields:
  - `Request`: `getDiagnosticRequestName()`
  - `Content-Type`: `JSON_MIME_TYPE`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/login/LoginRequest.java`; method=`POST`; url=https://api.groupme.com/v3/users/sms_mode/delete

#### GetGroupMembersPresenceRequest

- File: `com/groupme/android/net/presence/GetGroupMembersPresenceRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/group/member/MembersFragment.java`; method=`GET`; url=https://api.groupme.com/v1/presence/groups/{var}/members

#### GetUserPresenceRequest

- File: `com/groupme/android/net/presence/GetUserPresenceRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `GET`
- URL: `https://api.groupme.com/v1/presence/users/{var}`
- Query params: `directory_id`, `group_id`

#### UpdateUserPresenceRequest

- File: `com/groupme/android/net/presence/UpdateUserPresenceRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `PUT`
- Gson-serialized: `new UpdatePresenceRequestBody(this.status, this.manual ? Boolean.TRUE : null)`
- Body source:
```java
public final byte[] getBody() {
        byte[] bytes = GsonHelper.getInstance().getGson().toJson(new UpdatePresenceRequestBody(this.status, this.manual ? Boolean.TRUE : null)).getBytes(Charsets.UTF_8);
        bytes.getClass();
        return bytes;
    }
```
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/p007util/PresenceUtils.java`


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
- JSON fields:
  - `poll`: `GsonHelper.getInstance().getGson().toJson(pollEnvelope)`
- Gson-serialized: `pollEnvelope`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/p002chat/poll/PollOptionsAdapter.java`; method=`POST`; url=https://api.groupme.com/v3/poll/{var}/{var}/{var}

#### ClearHistoryRequest

- File: `com/groupme/android/p002chat/settings/ClearHistoryRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `POST`
- URL: `https://v2.groupme.com/direct_messages/clear_history?other_user_id={var}`
- JSON fields:
  - `message_count`: `(Integer) 0`
  - `last_message_created_at`: `(Integer) 0`
  - `last_read_message`: `(Integer) 0`
  - `last_message_id`: `(Integer) 0`
  - `last_message_photo`: `(Integer) 0`
  - `last_message_collect`: `(Integer) 0`
  - `last_message_location`: `(Integer) 0`
  - `last_message_video`: `(Integer) 0`
  - `last_message_mentioned`: `(Integer) 0`
  - `last_message_event`: `(Integer) 0`
  - `last_message_poll`: `(Integer) 0`
  - `last_message_vanishing_post`: `(Integer) 0`
  - `last_message_document`: `(Integer) 0`
  - `last_message_reply`: `(Integer) 0`
  - `last_message_deleted_at`: `(Integer) 0`
  - `last_viewed_at`: `Long.valueOf(System.currentTimeMillis() / 1000)`
  - `updated_at`: `Long.valueOf(System.currentTimeMillis() / 1000)`

#### CreatePollRequest

- File: `com/groupme/android/p002chat/poll/CreatePollRequest.java`
- Extends: `BaseCorrelatedAuthenticationRequest`
- Method: `POST`
- JSON fields:
  - `NetworkFailed`: `LoginHelper.getVolleyErrorNetworkFailed(networkError)`
  - `StackTrace`: `LoginHelper.getVolleyErrorMessage(networkError)`
  - `TooManyPolls`: `String.valueOf(true)`
  - `StatusCode`: `Integer.valueOf(i).toString()`
  - `NetworkFailed`: `String.valueOf(false)`
  - `poll`: `sGson.toJson(pollEnvelope)`
  - `poll_id`: `pollEnvelope.data.id`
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
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/message/PostMessageQueue.java`

#### DeleteChatRequest

- File: `com/groupme/android/p002chat/DeleteChatRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `DELETE`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/shape/MiniProfileFragment$$ExternalSyntheticLambda2.java`

#### EndPollRequest

- File: `com/groupme/android/p002chat/poll/EndPollRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `POST`
- JSON fields:
  - `poll`: `GsonHelper.getInstance().getGson().toJson(pollEnvelope)`
- Gson-serialized: `pollEnvelope`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/p002chat/poll/PollDetailFragment.java`

#### EventRefreshRequest

- File: `com/groupme/android/p002chat/calendar/EventRefreshRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `GET`
- URL: `https://api.groupme.com/v3/conversations/{var}/events/show?event_id={var}`
- Endpoint builders: `Endpoints.Events.showUrl(`

#### GalleryRequest

- File: `com/groupme/android/p002chat/gallery/GalleryRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `GET`
- Query params: `before`, `since`
- Endpoint builders: `Endpoints.Gallery.getUrlBuilder(`
- JSON fields:
  - `conversation_id`: `this.mConversationId`
  - `message_id`: `gallery.id`
  - `source_guid`: `gallery.source_guid`
  - `sender_id`: `gallery.sender_id`
  - `sender_name`: `gallery.name`
  - `sender_avatar_url`: `gallery.avatar_url`
  - `created_at`: `Long.valueOf(gallery.created_at)`
  - `message_text`: `gallery.text`
  - `spam_hidden`: `Integer.valueOf(gallery.hidden ? 1 : 0)`
  - `favorited_by`: `TextUtils.join(RRuleConstants.DAY_LIST_DELIMITER, strArr)`
  - `emoji_placeholder`: `attachment.placeholder`
  - `emoji_charmap`: `GsonHelper.getInstance().getGson().toJson(attachment.charmap)`
  - `blur_hash`: `str`
  - `media_url`: `attachment2.url`
  - `media_type`: `(Integer) 0`
  - `media_type`: `(Integer) 1`
  - `media_type`: `(Integer) 2`
  - `emoji_placeholder`: `attachment2.placeholder`
  - `emoji_charmap`: `GsonHelper.getInstance().getGson().toJson(attachment2.charmap)`
  - `media_type`: `(Integer) 3`
  - `media_url`: `"file-url"`
  - `document_id`: `attachment2.file_id`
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
- Method: `GET`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/p002chat/inline/InlineContentLoader.java`

#### NearbyVenuesRequest

- File: `com/groupme/android/p002chat/attachment/location/NearbyVenuesRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `GET`
- URL: `https://api.groupme.com/v1/location/nearby?latitude={var}&longitude={var}`
- Endpoint builders: `Endpoints.Location.getNearbyLocationsUrl(`

#### PollRefreshRequest

- File: `com/groupme/android/p002chat/poll/PollRefreshRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `GET`
- URL: `https://api.groupme.com/v3/poll/{var}/{var}`

#### ReadReceiptRequest

- File: `com/groupme/android/p002chat/ReadReceiptRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `POST`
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
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/p002chat/ChatFragment.java`

#### TranscriptFetchRequest

- File: `com/groupme/android/p002chat/voice/TranscriptFetchRequest.java`
- Extends: `BaseRequest`
- Method: `GET`

#### VenuesRequest

- File: `com/groupme/android/p002chat/attachment/location/VenuesRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `GET`
- URL: `https://api.groupme.com/v1/location/places?`
- Query params: `limit`, `ll`, `near`, `query`


### Area: p003conversation (6)

#### GetChatsRequest

- File: `com/groupme/android/p003conversation/GetChatsRequest.java`
- Extends: `BaseAuthenticationRequestWithRetry`
- Method: `GET`
- JSON fields:
  - `ErrorCode`: `String.valueOf(i)`
  - `Page`: `String.valueOf(this.currentPage)`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/p003conversation/ConversationUtils.java`

#### GetGroupsRequest

- File: `com/groupme/android/p003conversation/GetGroupsRequest.java`
- Extends: `BaseAuthenticationRequestWithRetry`
- Method: `GET`
- JSON fields:
  - `ErrorCode`: `String.valueOf(i)`
  - `Page`: `String.valueOf(this.currentPage)`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/p003conversation/ConversationUtils.java`; nearby path fragments: `v3/groups`

#### GetPinnedConversationsRequest

- File: `com/groupme/android/p003conversation/GetPinnedConversationsRequest.java`
- Extends: `BaseAuthenticatedRequest`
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
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/p003conversation/PinnedConversationsHelper.java`


### Area: p004groupinvite (7)

#### DeclineGroupInviteRequest

- File: `com/groupme/android/p004groupinvite/DeclineGroupInviteRequest.java`
- Extends: `GroupInviteRequest`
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
- Method: `GET`
- URL: `https://api.groupme.com/v3/group_invites/{var}?invite_version={var}`
- Query params: `invite_version`
- Endpoint builders: `Endpoints.GroupInvites.appendCardHint(`

#### GetGroupInvitesRequest

- File: `com/groupme/android/p004groupinvite/GetGroupInvitesRequest.java`
- Extends: `GroupInviteRequest`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/p004groupinvite/GroupInviteRepository.java`; method=`GET`; url=https://api.groupme.com/v3/group_invites?page={var}&limit={var}; nearby path fragments: `https://`

#### GetInvitedMembersRequest

- File: `com/groupme/android/p004groupinvite/roster/GetInvitedMembersRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `GET`
- URL: `https://api.groupme.com/v3`
- Query params: `page`

#### JoinGroupInviteRequest

- File: `com/groupme/android/p004groupinvite/JoinGroupInviteRequest.java`
- Extends: `GroupInviteRequest`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/p004groupinvite/GroupInviteRepository.java`; method=`POST`; url=https://api.groupme.com/v3/group_invites/{var}/join?invite_version={var}; nearby path fragments: `https://`

#### UndoInvitedMemberRequest

- File: `com/groupme/android/p004groupinvite/roster/UndoInvitedMemberRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `DELETE`
- URL: `https://api.groupme.com/v3`
- Query params: `invite_version`


### Area: p007util (1)

#### AssetRequest

- File: `com/groupme/android/p007util/GroupMeAssetManager.java`
- Extends: `BaseRequest`
- Method: `GET`


### Area: postregistration (4)

#### ContactsBatchResultRequest

- File: `com/groupme/android/postregistration/repository/ContactsBatchResultRequest.java`
- Extends: `BaseAuthenticationRequestWithRetry`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/postregistration/repository/PostRegistrationRepository.java`; method=`GET`

#### GroupSuggestionsRequest

- File: `com/groupme/android/postregistration/repository/GroupSuggestionsRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `POST`
- Body source:
```java
public final byte[] getBody() {
        byte[] bytes = this.payload.getBytes(Charsets.UTF_8);
        bytes.getClass();
        return bytes;
    }
```
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/postregistration/repository/PostRegistrationRepository.java`

#### PostRegistrationRepository

- File: `com/groupme/android/postregistration/repository/PostRegistrationRepository.java`
- Method: `PUT`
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


### Area: profile (15)

#### ChangePhoneNumberRequest

- File: `com/groupme/android/profile/change_phone_number/ChangePhoneNumberRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `POST`
- JSON fields:
  - `phone_number`: `this.mPhoneNumber`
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
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/profile/ProfileFragment.java`

#### ConfirmEmailVerificationRequest

- File: `com/groupme/android/profile/verify_email/ConfirmEmailVerificationRequest.java`
- Extends: `EmailVerificationRequest`
- Method: `POST`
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
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/profile/verify_email/VerifyEmailViewModel.java`

#### ConfirmNpsSurveyShownRequest

- File: `com/groupme/android/profile/ConfirmNpsSurveyShownRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/p003conversation/ConversationListFragment.java`; method=`POST`; url=https://api.groupme.com/v3/users/me/survey

#### DeleteAccountRequest

- File: `com/groupme/android/profile/DeleteAccountRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `POST`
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
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/profile/ConfirmDeleteAccountFragment.java`

#### DisableMultiFactorAuthRequest

- File: `com/groupme/android/profile/DisableMultiFactorAuthRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `POST`
- JSON fields:
  - `status`: `VALUE_DISABLE`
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
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/profile/ProfileFragment$$ExternalSyntheticLambda45.java`

#### EmailVerificationProfileRequest

- File: `com/groupme/android/profile/verify_email/EmailVerificationProfileRequest.java`
- Extends: `EmailVerificationRequest`
- Method: `GET`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/profile/verify_email/VerifyEmailViewModel.java`

#### EnableMultiFactorAuthRequest

- File: `com/groupme/android/profile/EnableMultiFactorAuthRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `POST`
- JSON fields:
  - `status`: `VALUE_ENABLE`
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
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/multi_factor_auth/EnableMfaViewModel.java`

#### GenerateBackupCodeRequest

- File: `com/groupme/android/profile/GenerateBackupCodeRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/profile/ProfileFragment.java`; method=`POST`; url=https://api.groupme.com/v3/user/mfa/backup

#### GetInterestsListRequest

- File: `com/groupme/android/profile/GetInterestsListRequest.java`
- Extends: `AssetRequest`
- Method: `GET`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/p007util/GroupMeAssetManager.java`; url=https://cdn.groupme.com/assets/interestCharms/interestCharms.{var}.json?version={var}; nearby path fragments: `https://`, `/assets/interestCharms/interestCharms.`

#### GetUserProfileRequest

- File: `com/groupme/android/profile/GetUserProfileRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `GET`
- URL: `https://v2.groupme.com/users/{var}`
- Endpoint builders: `Endpoints.Users.getUpdateUrl(`

#### InitiateEmailVerificationRequest

- File: `com/groupme/android/profile/verify_email/InitiateEmailVerificationRequest.java`
- Extends: `EmailVerificationRequest`
- Method: `POST`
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
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/profile/verify_email/VerifyEmailViewModel.java`

#### InitiatePhoneVerificationRequest

- File: `com/groupme/android/profile/verify_phone/InitiatePhoneVerificationRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `POST`
- Body source:
```java
public final byte[] getBody() {
        byte[] bytes = EMPTY_JSON_BODY.getBytes(Charsets.UTF_8);
        bytes.getClass();
        return bytes;
    }
```
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/profile/change_phone_number/ChangePhoneNumberComposeFragment.java`

#### UpdateProfileRequest

- File: `com/groupme/android/profile/UpdateProfileRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `POST`
- URL: `https://v2.groupme.com/users/{var}`
- Endpoint builders: `Endpoints.Users.getUpdateUrl(`
- JSON fields:
  - `user`: `gson.toJsonTree(this.mProperties)`
  - `StatusCode`: `LoginHelper.getVolleyErrorStatusCode(networkError)`
  - `SourceCall`: `"UpdateProfileRequest"`
  - `ErrorMessage`: `volleyErrorMessage`
  - `StatusCode`: `volleyErrorStatusCode`
  - `ExceptionType`: `e.getClass().getName()`
  - `ErrorMessage`: `strConcat`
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
- Method: `POST`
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
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/profile/ProfileFragment.java`

#### VerifyPhoneNumberRequest

- File: `com/groupme/android/profile/change_phone_number/VerifyPhoneNumberRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `POST`
- Body source:
```java
public final byte[] getBody() {
        JsonObject jsonObject = new JsonObject();
        jsonObject.addProperty(KEY_PIN, this.mPin.trim());
        return jsonObject.toString().getBytes();
    }
```
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/profile/change_phone_number/VerifyPhoneFragment.java`


### Area: push (1)

#### UnregisterGroupmePushRequest

- File: `com/groupme/android/push/UnregisterGroupmePushRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `POST`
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
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/account/ClearDataTask.java`


### Area: recap (2)

#### GetLatestRecapRequest

- File: `com/groupme/android/recap/request/GetLatestRecapRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `GET`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/recap/repository/RecapsRepository.java`; nearby path fragments: `Lcom/groupme/android/recap/repository/RecapsRepository;`

#### TriggerRecapRequest

- File: `com/groupme/android/recap/request/TriggerRecapRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `POST`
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
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/recap/repository/RecapsRepository.java`


### Area: registration (5)

#### AgeVerifyRequest

- File: `com/groupme/android/registration/api/AgeVerifyRequest.java`
- Extends: `BaseRequest`
- Method: `POST`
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
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/registration/viewmodel/RegistrationViewModel.java`

#### EmailValidateRequest

- File: `com/groupme/android/registration/api/EmailValidateRequest.java`
- Extends: `BaseRequest`
- Method: `POST`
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
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/registration/viewmodel/RegistrationViewModel.java`

#### OtpConfirmRequest

- File: `com/groupme/android/registration/api/OtpConfirmRequest.java`
- Extends: `BaseRequest`
- Method: `POST`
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
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/registration/viewmodel/RegistrationViewModel.java`

#### PhoneVerifyRequest

- File: `com/groupme/android/registration/api/PhoneVerifyRequest.java`
- Extends: `BaseRequest`
- Method: `POST`
- JSON fields:
  - `phone_number`: `this.phoneNumber`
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
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/registration/viewmodel/RegistrationViewModel.java`

#### UserCreateRequest

- File: `com/groupme/android/registration/api/UserCreateRequest.java`
- Extends: `BaseRequest`
- Method: `POST`
- JSON fields:
  - `phone_number`: `this.phoneNumber`
  - `name`: `this.name`
  - `password`: `this.password`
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
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/registration/viewmodel/RegistrationViewModel.java`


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
- Method: `GET`
- URL: `https://v2.groupme.com/users/{var}?include_shared_groups={var}`


### Area: rewards (1)

#### RewardsCouponRequest

- File: `com/groupme/android/rewards/network/RewardsCouponRequest.java`
- Extends: `BaseAuthenticatedRequest`
- JSON fields:
  - `Cache-Control`: `"no-store, no-cache"`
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
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/account/AccountUtils$$ExternalSyntheticLambda2.java`

#### RevokeAccessTokenRequest

- File: `com/groupme/android/settings/sessions/RevokeAccessTokenRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/settings/sessions/ActiveSessionsRepository.java`; method=`POST`; url=https://v2.groupme.com/access_tokens/{var}/destroy


### Area: shape (5)

#### AddContactRequest

- File: `com/groupme/android/shape/AddContactRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `POST`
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
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/shape/AddContactFragment.java`

#### CheckIfBlockedRequest

- File: `com/groupme/android/shape/CheckIfBlockedRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `GET`
- URL: `https://api.groupme.com/v3/blocks?user={var}`
- Endpoint builders: `Endpoints.Blocks.getUrl(`

#### GetContactRequest

- File: `com/groupme/android/shape/GetContactRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `GET`
- URL: `https://api.groupme.com/v4/users/{var}/share_token/{var}`

#### ImportContactsRequest

- File: `com/groupme/android/shape/ImportContactsRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `POST`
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
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/shape/RemoveContactUtils.java`


### Area: unreadsync (4)

#### BatchReadReceiptPostRequest

- File: `com/groupme/android/unreadsync/BatchReadReceiptPostRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Method: `POST`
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
- Method: `GET`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/p003conversation/ConversationSyncExecutor.java`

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
- Method: `POST`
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
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/unreadsync/ReadCursorManager$postReadCursor$1.java`


### Area: usercalendar (1)

#### GetUserCalendarEventsRequest

- File: `com/groupme/android/usercalendar/request/GetUserCalendarEventsRequest.java`
- Extends: `BaseAuthenticatedRequest`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/usercalendar/repository/UserCalendarRepository.java`; method=`GET`; url=https://api.groupme.com/v4/user/events?start_date={var}&end_date={var}&limit=50; nearby path fragments: `https://`, `/user/events?start_date=`


### Area: verification (1)

#### GetVerificationNonceRequest

- File: `com/groupme/android/verification/GetVerificationNonceRequest.java`
- Extends: `BaseRequest`
- Method: `GET`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/net/ProtectedRequestQueueKt.java`; nearby path fragments: `Ljava/lang/String;`


### Area: welcome (16)

#### BaseSocialLoginCreateRequest

- File: `com/groupme/android/welcome/BaseSocialLoginCreateRequest.java`
- Extends: `BaseRequest`
- Method: `POST`
- JSON fields:
  - `StatusCode`: `Integer.valueOf(networkResponse.statusCode).toString()`
  - `LoginStep`: `"Add Account"`
  - `NetworkFailed`: `String.valueOf(false)`
  - `StackTrace`: `strCreateAccount`

#### CompleteRegistrationRequest

- File: `com/groupme/android/welcome/CompleteRegistrationRequest.java`
- Extends: `BaseRequest`
- Method: `GET`
- URL: `https://v2.groupme.com/registrations/{var}/{var}`

#### ConfirmAgeRequest

- File: `com/groupme/android/welcome/ConfirmAgeRequest.java`
- Extends: `BaseRequest`
- Method: `POST`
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
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/profile/change_phone_number/ChangeNumberAgeGateFragment.java`

#### ConfirmNewRegistrationRequest

- File: `com/groupme/android/welcome/ConfirmNewRegistrationRequest.java`
- Extends: `BaseRequest`
- Method: `POST`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/welcome/WelcomeController.java`

#### ConfirmPinRequest

- File: `com/groupme/android/welcome/ConfirmPinRequest.java`
- Extends: `BaseRequest`
- Method: `POST`
- JSON fields:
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
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/login/VerifyMfaFragment.java`

#### CreateEmailRegistrationRequest

- File: `com/groupme/android/welcome/CreateEmailRegistrationRequest.java`
- Extends: `BaseRequest`
- Method: `POST`
- JSON fields:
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
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/welcome/SignupFragment.java`

#### FacebookCreateRequest

- File: `com/groupme/android/welcome/facebook/FacebookCreateRequest.java`
- Extends: `BaseSocialLoginCreateRequest`
- JSON fields:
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
- JSON fields:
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
- JSON fields:
  - `registration`: `jsonObject`
  - `StatusCode`: `Integer.valueOf(networkResponse.statusCode).toString()`
  - `StackTrace`: `strCreateAccount`
  - `LoginStep`: `"Add Account"`
  - `NetworkFailed`: `String.valueOf(false)`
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
- Method: `POST`
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/support/EnterBirthdayActivity.java`

#### MicrosoftCreateRequest

- File: `com/groupme/android/welcome/microsoft/MicrosoftCreateRequest.java`
- Extends: `BaseSocialLoginCreateRequest`
- JSON fields:
  - `microsoft_access_token`: `this.mAuthToken`
  - `microsoft_refresh_token`: `skip`
  - `StatusCode`: `Integer.valueOf(networkResponse.statusCode).toString()`
  - `StackTrace`: `strCreateAccount`
  - `LoginStep`: `"Add Account"`
  - `NetworkFailed`: `String.valueOf(false)`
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
- Method: `POST`
- JSON fields:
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
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/login/WelcomeBackFragment.java`

#### RecoverAccountRequest

- File: `com/groupme/android/welcome/create_account/RecoverAccountRequest.java`
- Extends: `BaseRequest`
- Method: `POST`
- Endpoint builders: `Endpoints.Users.getDeleteSmsModeUrl(`
- JSON fields:
  - `phone_number`: `this.mNewPhoneNumber`
  - `StatusCode`: `Integer.valueOf(i).toString()`
  - `StackTrace`: `strCreateAccount`
  - `LoginStep`: `"Add Account"`
  - `NetworkFailed`: `String.valueOf(false)`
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
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/login/VerifyMfaFragment.java`

#### RegistrationUpdateRequest

- File: `com/groupme/android/welcome/RegistrationUpdateRequest.java`
- Extends: `BaseRequest`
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
- Method: `POST`
- JSON fields:
  - `phone_number`: `this.mRegistration.phone_number`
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
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/welcome/AgeGateFragment$$ExternalSyntheticLambda2.java`

#### VerifyAgeRequest

- File: `com/groupme/android/welcome/VerifyAgeRequest.java`
- Extends: `BaseRequest`
- Method: `POST`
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
- Call sites (URL/method supplied by caller):
  - `com/groupme/android/profile/change_phone_number/ChangeNumberAgeGateFragment.java`


## Appendix: classes with no directly-recoverable HTTP evidence (11)

These matched the request-name scan but contain no method/URL/body/call-site evidence in the decompiled output. Three groups appear here:

1. **Push/notification payload models and response data classes** — not outbound API requests.
2. **Intermediate abstract bases** (e.g. `BaseAuthenticatedRequest`, `GroupInviteRequest`, `EmailVerificationRequest`) — their subclasses carry the method/URL and are cataloged above.
3. **Request classes whose constructors jadx stripped** (Kotlin classes with no `super()` in the decompiled body and no visible instantiation) — these ARE outbound API requests; their URL can be inferred from sibling classes in the same package (noted per-class below when applicable).

- `PreferenceStorage`; `com/groupme/android/account/PreferenceStorage.java`
- `GetCopilotSessionRequest`; `com/groupme/android/copilot/askcopilot/request/GetCopilotSessionRequest.java`; extends `BaseAuthenticatedRequest`
- `GetPinnedMessagesPreviewRequest`; `com/groupme/android/group/GetPinnedMessagesPreviewRequest.java`; extends `BaseAuthenticatedRequest`
- `EditMessagePayloadBuilder`; `com/groupme/android/message/EditMessagePayloadBuilder.java`
- `BaseAuthenticationRequestWithRetry`; `com/groupme/android/net/BaseAuthenticationRequestWithRetry.java`; extends `BaseCorrelatedAuthenticationRequest`
- `BaseCorrelatedAuthenticationRequest`; `com/groupme/android/net/BaseCorrelatedAuthenticationRequest.java`; extends `BaseAuthenticatedRequest`
- `GetUsersPresenceRequest`; `com/groupme/android/net/presence/GetUsersPresenceRequest.java`; extends `BaseAuthenticatedRequest`
- `GroupInviteRequest`; `com/groupme/android/p004groupinvite/GroupInviteRequest.java`; extends `BaseAuthenticatedRequest`
- `EmailVerificationRequest`; `com/groupme/android/profile/verify_email/EmailVerificationRequest.java`; extends `BaseAuthenticatedRequest`
- `PushRegistrationHelper`; `com/groupme/android/push/PushRegistrationHelper.java`; gson: `pushRegistration2`, `pushRegistration2`, `pushRegistration2`, `pushRegistration2`
- `GroupInviteAttachmentProjection`; `com/groupme/api/GroupInviteAttachmentProjection.java`; gson: ``, `(JsonElement) toJsonObject()`

