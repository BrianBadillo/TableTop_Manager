---

# Tabletop Campaign Manager – API Routes

This document defines the backend API endpoints for a campaign-based tabletop manager.
Auth is handled primarily via Supabase; the API focuses on campaign membership, character data, story/session content, inventory, trades, and party gold.

---

## 1) Auth

### GET `/api/auth/me`

Return the currently authenticated user.
If you track campaign-specific roles, you can optionally include the user’s role in the current/active campaign.

**Example Request**

```http
GET /api/auth/me HTTP/1.1
Accept: application/json
```

**Example Response**
```json
{
  "user": {
    "id": "f7b9d6e8-421a-49df-a611-9608b4701e77",
    "email": "alice@example.com"
  }
}
```

---

### POST `/api/auth/logout`

Optional.
Clears server-managed cookies (ex: HttpOnly session cookie). If you use Supabase client-only auth, you may not need this.

**Example Request**

```http
POST /api/auth/logout HTTP/1.1
Accept: application/json
```

**Example Response**
```json
{
  "ok": true
}
```

---

## 2) Campaigns

### POST `/api/campaigns`

Create a campaign.
Creator becomes **DM** and the server initializes related rows (ex: `party_resources`, `campaign_story`).

**Example Request**

```http
POST /api/campaigns HTTP/1.1
Content-Type: application/json

{
  "name": "Curse of the Ashen King",
  "gameSystem": "DND5E",
  "inventoryMode": "STASH"
}
```

**Example Response**
```json
{
  "campaign": {
    "id": "c1a9c8d2-91c2-4f7c-9f3d-3a3c42f0b811",
    "name": "Curse of the Ashen King",
    "gameSystem": "DND5E",
    "inventoryMode": "STASH",
    "yourRole": "DM",
    "createdAt": "2026-01-03T19:10:00.000Z"
  }
}
```

---

### GET `/api/campaigns`

List campaigns the current user is in.

**Example Request**

```http
GET /api/campaigns HTTP/1.1
Accept: application/json
```

**Example Response**
```json
{
  "campaigns": [
    {
      "id": "c1a9c8d2-91c2-4f7c-9f3d-3a3c42f0b811",
      "name": "Curse of the Ashen King",
      "yourRole": "PLAYER"
    }
  ]
}
```

---

### GET `/api/campaigns/{campaignId}`

Get campaign detail (name, inventory mode, game system, your role).

**Example Request**

```http
GET /api/campaigns/c1a9c8d2-91c2-4f7c-9f3d-3a3c42f0b811 HTTP/1.1
Accept: application/json
```

**Example Response**
```json
{
  "campaign": {
    "id": "c1a9c8d2-91c2-4f7c-9f3d-3a3c42f0b811",
    "name": "Curse of the Ashen King",
    "gameSystem": "DND5E",
    "inventoryMode": "STASH",
    "yourRole": "PLAYER"
  }
}
```

---

### POST `/api/campaigns/{campaignId}/join`

Join a campaign (invite code or direct join, depending on your design).

**Example Request**

```http
POST /api/campaigns/c1a9c8d2-91c2-4f7c-9f3d-3a3c42f0b811/join HTTP/1.1
Content-Type: application/json

{
  "inviteCode": "ASHEN-9341"
}
```

**Example Response**
```json
{
  "ok": true,
  "yourRole": "PLAYER"
}
```

---

### POST `/api/campaigns/{campaignId}/leave`

Optional.
Leave a campaign.

**Example Request**

```http
POST /api/campaigns/c1a9c8d2-91c2-4f7c-9f3d-3a3c42f0b811/leave HTTP/1.1
Accept: application/json
```

**Example Response**
```json
{
  "ok": true
}
```

---

### GET `/api/campaigns/{campaignId}/members`

List members and roles.

**Example Request**

```http
GET /api/campaigns/c1a9c8d2-91c2-4f7c-9f3d-3a3c42f0b811/members HTTP/1.1
Accept: application/json
```

**Example Response**
```json
{
  "members": [
    {
      "userId": "f7b9d6e8-421a-49df-a611-9608b4701e77",
      "displayName": "Alice Liddell",
      "role": "DM"
    },
    {
      "userId": "b2a1c0d9-1a2b-4c3d-8e9f-0a1b2c3d4e5f",
      "displayName": "Bob",
      "role": "PLAYER"
    }
  ]
}
```

---

### PATCH `/api/campaigns/{campaignId}/members/{userId}`

(DM only)
Change a member’s role (player ↔ dm) and/or implement kick logic.

**Example Request**

```http
PATCH /api/campaigns/c1a9c8d2-91c2-4f7c-9f3d-3a3c42f0b811/members/b2a1c0d9-1a2b-4c3d-8e9f-0a1b2c3d4e5f HTTP/1.1
Content-Type: application/json

{
  "role": "DM"
}
```

**Example Response**
```json
{
  "ok": true,
  "member": {
    "userId": "b2a1c0d9-1a2b-4c3d-8e9f-0a1b2c3d4e5f",
    "role": "DM"
  }
}
```

---

### DELETE `/api/campaigns/{campaignId}/members/{userId}`

(DM only)
Remove a member from the campaign.

**Example Request**

```http
DELETE /api/campaigns/c1a9c8d2-91c2-4f7c-9f3d-3a3c42f0b811/members/b2a1c0d9-1a2b-4c3d-8e9f-0a1b2c3d4e5f HTTP/1.1
Accept: application/json
```

**Example Response**
```json
{
  "ok": true
}
```

---

## 3) Characters (1 per user per campaign)

### POST `/api/campaigns/{campaignId}/character`

Create or upsert your character for the campaign.

**Example Request**

```http
POST /api/campaigns/c1a9c8d2-91c2-4f7c-9f3d-3a3c42f0b811/character HTTP/1.1
Content-Type: application/json

{
  "name": "Heba",
  "class": "Fighter",
  "level": 5
}
```

**Example Response**
```json
{
  "character": {
    "id": "9c6b2c2e-3c43-4fda-b60d-3c1e2e1a8123",
    "campaignId": "c1a9c8d2-91c2-4f7c-9f3d-3a3c42f0b811",
    "name": "Heba",
    "class": "Fighter",
    "level": 5
  }
}
```

---

### GET `/api/campaigns/{campaignId}/character/me`

Get your character in the campaign.

**Example Request**

```http
GET /api/campaigns/c1a9c8d2-91c2-4f7c-9f3d-3a3c42f0b811/character/me HTTP/1.1
Accept: application/json
```

**Example Response**
```json
{
  "character": {
    "id": "9c6b2c2e-3c43-4fda-b60d-3c1e2e1a8123",
    "name": "Heba",
    "class": "Fighter",
    "level": 5
  }
}
```

---

### PATCH `/api/characters/{characterId}`

Update your character fields (name/class/level).

**Example Request**

```http
PATCH /api/characters/9c6b2c2e-3c43-4fda-b60d-3c1e2e1a8123 HTTP/1.1
Content-Type: application/json

{
  "level": 6
}
```

**Example Response**
```json
{
  "character": {
    "id": "9c6b2c2e-3c43-4fda-b60d-3c1e2e1a8123",
    "name": "Heba",
    "class": "Fighter",
    "level": 6
  }
}
```

---

## 4) Story

### GET `/api/campaigns/{campaignId}/story`

Returns `publicSummary` + `currentObjectives`.
If the requester is DM, also returns `dmNotes`.

**Example Request**

```http
GET /api/campaigns/c1a9c8d2-91c2-4f7c-9f3d-3a3c42f0b811/story HTTP/1.1
Accept: application/json
```

**Example Response**
```json
{
  "story": {
    "publicSummary": "The party arrives in Emberfall seeking the Ashen Crown.",
    "currentObjectives": [
      "Find the lighthouse keeper",
      "Recover the missing map fragment"
    ]
  }
}
```

---

### PATCH `/api/campaigns/{campaignId}/story`

(DM only)
Update story fields.

**Example Request**

```http
PATCH /api/campaigns/c1a9c8d2-91c2-4f7c-9f3d-3a3c42f0b811/story HTTP/1.1
Content-Type: application/json

{
  "publicSummary": "The party learns the crown is cursed.",
  "dmNotes": "Reveal the betrayer during Session 4."
}
```

**Example Response**
```json
{
  "ok": true
}
```

---

## 5) Sessions & Recaps

### GET `/api/campaigns/{campaignId}/sessions`

List sessions for the campaign.

**Example Request**

```http
GET /api/campaigns/c1a9c8d2-91c2-4f7c-9f3d-3a3c42f0b811/sessions HTTP/1.1
Accept: application/json
```

**Example Response**
```json
{
  "sessions": [
    {
      "id": "sess_001",
      "title": "Arrival in Emberfall",
      "sessionNumber": 1,
      "scheduledFor": "2026-01-10T19:00:00.000Z"
    }
  ]
}
```

---

### POST `/api/campaigns/{campaignId}/sessions`

(DM only)
Create a session (title, scheduled_for, session_number).

**Example Request**

```http
POST /api/campaigns/c1a9c8d2-91c2-4f7c-9f3d-3a3c42f0b811/sessions HTTP/1.1
Content-Type: application/json

{
  "title": "Arrival in Emberfall",
  "scheduledFor": "2026-01-10T19:00:00.000Z",
  "sessionNumber": 1
}
```

**Example Response**
```json
{
  "session": {
    "id": "sess_001",
    "title": "Arrival in Emberfall",
    "sessionNumber": 1,
    "scheduledFor": "2026-01-10T19:00:00.000Z"
  }
}
```

---

### GET `/api/sessions/{sessionId}`

Session detail.

**Example Request**

```http
GET /api/sessions/sess_001 HTTP/1.1
Accept: application/json
```

**Example Response**
```json
{
  "session": {
    "id": "sess_001",
    "campaignId": "c1a9c8d2-91c2-4f7c-9f3d-3a3c42f0b811",
    "title": "Arrival in Emberfall",
    "sessionNumber": 1,
    "scheduledFor": "2026-01-10T19:00:00.000Z"
  }
}
```

---

### PUT `/api/sessions/{sessionId}/recap`

(DM only)
Create or replace recap (public + dm).

**Example Request**

```http
PUT /api/sessions/sess_001/recap HTTP/1.1
Content-Type: application/json

{
  "publicRecap": "The party reached Emberfall and met the keeper.",
  "dmRecap": "Keeper is secretly working for the cult."
}
```

**Example Response**
```json
{
  "ok": true
}
```

---

### GET `/api/sessions/{sessionId}/recap`

Get recap. DM section is only returned if the requester is DM.

**Example Request**

```http
GET /api/sessions/sess_001/recap HTTP/1.1
Accept: application/json
```

**Example Response**
```json
{
  "recap": {
    "publicRecap": "The party reached Emberfall and met the keeper."
  }
}
```

---

## 6) Quests

### GET `/api/campaigns/{campaignId}/quests?status=active`

List quests. Players only see quests they are allowed to view.

**Example Request**

```http
GET /api/campaigns/c1a9c8d2-91c2-4f7c-9f3d-3a3c42f0b811/quests?status=active HTTP/1.1
Accept: application/json
```

**Example Response**
```json
{
  "quests": [
    {
      "id": "q_001",
      "title": "Find the lighthouse keeper",
      "status": "ACTIVE",
      "visibility": "PLAYERS"
    }
  ]
}
```

---

### POST `/api/campaigns/{campaignId}/quests`

(DM only)
Create a quest.

**Example Request**

```http
POST /api/campaigns/c1a9c8d2-91c2-4f7c-9f3d-3a3c42f0b811/quests HTTP/1.1
Content-Type: application/json

{
  "title": "Find the lighthouse keeper",
  "description": "He disappeared after the last storm.",
  "reward": "50g",
  "visibility": "PLAYERS"
}
```

**Example Response**
```json
{
  "quest": {
    "id": "q_001",
    "title": "Find the lighthouse keeper",
    "status": "ACTIVE"
  }
}
```

---

### PATCH `/api/quests/{questId}`

(DM only)
Update quest (status, reward, visibility, etc.).

**Example Request**

```http
PATCH /api/quests/q_001 HTTP/1.1
Content-Type: application/json

{
  "status": "COMPLETED",
  "reward": "75g"
}
```

**Example Response**
```json
{
  "ok": true
}
```

---

### DELETE `/api/quests/{questId}`

(DM only)
Delete a quest.

**Example Request**

```http
DELETE /api/quests/q_001 HTTP/1.1
Accept: application/json
```

**Example Response**
```json
{
  "ok": true
}
```

---

## 7) NPCs

### GET `/api/campaigns/{campaignId}/npcs?query=...`

List/search NPCs.

**Example Request**

```http
GET /api/campaigns/c1a9c8d2-91c2-4f7c-9f3d-3a3c42f0b811/npcs?query=keeper HTTP/1.1
Accept: application/json
```

**Example Response**
```json
{
  "npcs": [
    {
      "id": "npc_001",
      "name": "Darian the Keeper",
      "tags": ["town", "lighthouse"]
    }
  ]
}
```

---

### POST `/api/campaigns/{campaignId}/npcs`

(DM only)
Create an NPC.

**Example Request**

```http
POST /api/campaigns/c1a9c8d2-91c2-4f7c-9f3d-3a3c42f0b811/npcs HTTP/1.1
Content-Type: application/json

{
  "name": "Darian the Keeper",
  "publicNotes": "A tired man with salt-stained clothes.",
  "dmNotes": "Working for the cult.",
  "tags": ["town", "lighthouse"]
}
```

**Example Response**
```json
{
  "npc": {
    "id": "npc_001",
    "name": "Darian the Keeper"
  }
}
```

---

### GET `/api/npcs/{npcId}`

NPC detail. DM notes are only returned if requester is DM.

**Example Request**

```http
GET /api/npcs/npc_001 HTTP/1.1
Accept: application/json
```

**Example Response**
```json
{
  "npc": {
    "id": "npc_001",
    "name": "Darian the Keeper",
    "publicNotes": "A tired man with salt-stained clothes.",
    "tags": ["town", "lighthouse"]
  }
}
```

---

### PATCH `/api/npcs/{npcId}`

(DM only)
Update NPC.

**Example Request**

```http
PATCH /api/npcs/npc_001 HTTP/1.1
Content-Type: application/json

{
  "publicNotes": "He seems nervous whenever the crown is mentioned."
}
```

**Example Response**
```json
{
  "ok": true
}
```

---

### DELETE `/api/npcs/{npcId}`

(DM only)
Delete NPC.

**Example Request**

```http
DELETE /api/npcs/npc_001 HTTP/1.1
Accept: application/json
```

**Example Response**
```json
{
  "ok": true
}
```

---

## 8) Locations

### GET `/api/campaigns/{campaignId}/locations?query=...`

List/search locations.

**Example Request**

```http
GET /api/campaigns/c1a9c8d2-91c2-4f7c-9f3d-3a3c42f0b811/locations?query=ember HTTP/1.1
Accept: application/json
```

**Example Response**
```json
{
  "locations": [
    {
      "id": "loc_001",
      "name": "Emberfall",
      "region": "Coast"
    }
  ]
}
```

---

### POST `/api/campaigns/{campaignId}/locations`

(DM only)
Create a location.

**Example Request**

```http
POST /api/campaigns/c1a9c8d2-91c2-4f7c-9f3d-3a3c42f0b811/locations HTTP/1.1
Content-Type: application/json

{
  "name": "Emberfall",
  "publicNotes": "A foggy port town with a failing lighthouse.",
  "dmNotes": "Secret tunnel under the chapel.",
  "region": "Coast"
}
```

**Example Response**
```json
{
  "location": {
    "id": "loc_001",
    "name": "Emberfall"
  }
}
```

---

### GET `/api/locations/{locationId}`

Location detail. DM notes are only returned if requester is DM.

**Example Request**

```http
GET /api/locations/loc_001 HTTP/1.1
Accept: application/json
```

**Example Response**
```json
{
  "location": {
    "id": "loc_001",
    "name": "Emberfall",
    "publicNotes": "A foggy port town with a failing lighthouse.",
    "region": "Coast"
  }
}
```

---

### PATCH `/api/locations/{locationId}`

(DM only)
Update location.

**Example Request**

```http
PATCH /api/locations/loc_001 HTTP/1.1
Content-Type: application/json

{
  "region": "Northern Coast"
}
```

**Example Response**
```json
{
  "ok": true
}
```

---

### DELETE `/api/locations/{locationId}`

(DM only)
Delete location.

**Example Request**

```http
DELETE /api/locations/loc_001 HTTP/1.1
Accept: application/json
```

**Example Response**
```json
{
  "ok": true
}
```

---

## 9) Item Definitions (Global Catalog)

### GET `/api/item-definitions?query=...&gameSystem=DND5E&homebrewOnly=false`

Search the global item catalog.

**Example Request**

```http
GET /api/item-definitions?query=sword&gameSystem=DND5E&homebrewOnly=false HTTP/1.1
Accept: application/json
```

**Example Response**
```json
{
  "definitions": [
    {
      "id": "def_longsword",
      "name": "Longsword",
      "gameSystem": "DND5E",
      "homebrew": false
    }
  ]
}
```

---

### POST `/api/item-definitions`

Create an item definition (homebrew true/false).
You can restrict creation of non-homebrew definitions to DM/admin later.

**Example Request**

```http
POST /api/item-definitions HTTP/1.1
Content-Type: application/json

{
  "name": "Frostbite Dagger",
  "gameSystem": "DND5E",
  "homebrew": true,
  "description": "A dagger that chills the air around it."
}
```

**Example Response**
```json
{
  "definition": {
    "id": "def_frostbite_dagger",
    "name": "Frostbite Dagger",
    "homebrew": true
  }
}
```

---

### GET `/api/item-definitions/{definitionId}`

Item definition detail.

**Example Request**

```http
GET /api/item-definitions/def_longsword HTTP/1.1
Accept: application/json
```

**Example Response**
```json
{
  "definition": {
    "id": "def_longsword",
    "name": "Longsword",
    "gameSystem": "DND5E",
    "homebrew": false,
    "description": "A versatile martial melee weapon."
  }
}
```

---

### PATCH `/api/item-definitions/{definitionId}`

Update a definition (likely only creator or DM/admin).

**Example Request**

```http
PATCH /api/item-definitions/def_frostbite_dagger HTTP/1.1
Content-Type: application/json

{
  "description": "A dagger that radiates cold; deals extra ice damage on crits."
}
```

**Example Response**
```json
{
  "ok": true
}
```

---

## 10) Inventory (Campaign-local Instances + Stash)

### GET `/api/campaigns/{campaignId}/inventory/stash`

Get party stash items.

**Example Request**

```http
GET /api/campaigns/c1a9c8d2-91c2-4f7c-9f3d-3a3c42f0b811/inventory/stash HTTP/1.1
Accept: application/json
```

**Example Response**
```json
{
  "items": [
    {
      "instanceId": "inst_100",
      "definitionId": "def_longsword",
      "name": "Longsword",
      "quantity": 2
    }
  ]
}
```

---

### GET `/api/campaigns/{campaignId}/inventory/me`

Get my character’s inventory.

**Example Request**

```http
GET /api/campaigns/c1a9c8d2-91c2-4f7c-9f3d-3a3c42f0b811/inventory/me HTTP/1.1
Accept: application/json
```

**Example Response**
```json
{
  "items": [
    {
      "instanceId": "inst_200",
      "definitionId": "def_frostbite_dagger",
      "name": "Frostbite Dagger",
      "quantity": 1
    }
  ]
}
```

---

### POST `/api/campaigns/{campaignId}/inventory/add`

Add an item instance to stash or character.
Uses `campaign.inventoryMode` as the default destination if omitted.

**Example Request**

```http
POST /api/campaigns/c1a9c8d2-91c2-4f7c-9f3d-3a3c42f0b811/inventory/add HTTP/1.1
Content-Type: application/json

{
  "definitionId": "def_longsword",
  "quantity": 1,
  "destination": "STASH"
}
```

**Example Response**
```json
{
  "ok": true,
  "instanceId": "inst_101"
}
```

---

### POST `/api/item-instances/{itemInstanceId}/split`

Split a stack into a new stack.

**Example Request**

```http
POST /api/item-instances/inst_100/split HTTP/1.1
Content-Type: application/json

{
  "quantityToSplit": 1,
  "destination": "ME"
}
```

**Example Response**
```json
{
  "ok": true,
  "newInstanceId": "inst_102"
}
```

---

### POST `/api/item-instances/{itemInstanceId}/move`

Move an item instance between stash ↔ character.
Use `destinationCharacterId = null` to move to stash.

**Example Request**

```http
POST /api/item-instances/inst_102/move HTTP/1.1
Content-Type: application/json

{
  "destinationCharacterId": null
}
```

**Example Response**
```json
{
  "ok": true
}
```

---

### DELETE `/api/item-instances/{itemInstanceId}`

Optional.
Delete an instance (often DM only).

**Example Request**

```http
DELETE /api/item-instances/inst_999 HTTP/1.1
Accept: application/json
```

**Example Response**
```json
{
  "ok": true
}
```

---

## 11) Trades (Player ↔ Player)

### GET `/api/campaigns/{campaignId}/trades?box=incoming|outgoing|all&status=...`

List trades relevant to my character.

**Example Request**

```http
GET /api/campaigns/c1a9c8d2-91c2-4f7c-9f3d-3a3c42f0b811/trades?box=incoming&status=PENDING HTTP/1.1
Accept: application/json
```

**Example Response**
```json
{
  "trades": [
    {
      "id": "trade_001",
      "status": "PENDING",
      "fromCharacterId": "char_001",
      "toCharacterId": "char_002"
    }
  ]
}
```

---

### POST `/api/campaigns/{campaignId}/trades`

Create a trade proposal.
Offered item instances are locked until accepted/rejected/canceled.

**Example Request**

```http
POST /api/campaigns/c1a9c8d2-91c2-4f7c-9f3d-3a3c42f0b811/trades HTTP/1.1
Content-Type: application/json

{
  "toCharacterId": "char_002",
  "offeredItems": [
    { "instanceId": "inst_200", "quantity": 1 }
  ],
  "requestedItems": [],
  "offeredGold": 0,
  "requestedGold": 50,
  "message": "Frostbite Dagger for 50g?"
}
```

**Example Response**
```json
{
  "trade": {
    "id": "trade_002",
    "status": "PENDING"
  }
}
```

---

### GET `/api/trades/{tradeId}`

Trade detail.

**Example Request**

```http
GET /api/trades/trade_002 HTTP/1.1
Accept: application/json
```

**Example Response**
```json
{
  "trade": {
    "id": "trade_002",
    "status": "PENDING",
    "fromCharacterId": "char_001",
    "toCharacterId": "char_002",
    "offeredGold": 0,
    "requestedGold": 50,
    "message": "Frostbite Dagger for 50g?"
  }
}
```

---

### POST `/api/trades/{tradeId}/accept`

Accept a trade.
Single transaction: move items, update gold, unlock items, and optionally write a ledger entry.

**Example Request**

```http
POST /api/trades/trade_002/accept HTTP/1.1
Accept: application/json
```

**Example Response**
```json
{
  "ok": true,
  "status": "COMPLETED"
}
```

---

### POST `/api/trades/{tradeId}/reject`

Reject a trade and unlock offered items.

**Example Request**

```http
POST /api/trades/trade_002/reject HTTP/1.1
Accept: application/json
```

**Example Response**
```json
{
  "ok": true,
  "status": "REJECTED"
}
```

---

### POST `/api/trades/{tradeId}/cancel`

Cancel a trade (creator only) and unlock offered items.

**Example Request**

```http
POST /api/trades/trade_002/cancel HTTP/1.1
Accept: application/json
```

**Example Response**
```json
{
  "ok": true,
  "status": "CANCELED"
}
```

---

## 12) Party Bank (Party gold is not freely editable)

### GET `/api/campaigns/{campaignId}/party-bank`

Get party balances.

**Example Request**

```http
GET /api/campaigns/c1a9c8d2-91c2-4f7c-9f3d-3a3c42f0b811/party-bank HTTP/1.1
Accept: application/json
```

**Example Response**
```json
{
  "partyGold": 320,
  "updatedAt": "2026-01-03T20:05:00.000Z"
}
```

---

### GET `/api/campaigns/{campaignId}/party-bank/ledger?limit=50&offset=0`

Get ledger entries.

**Example Request**

```http
GET /api/campaigns/c1a9c8d2-91c2-4f7c-9f3d-3a3c42f0b811/party-bank/ledger?limit=50&offset=0 HTTP/1.1
Accept: application/json
```

**Example Response**
```json
{
  "entries": [
    {
      "id": "led_001",
      "type": "ADJUST",
      "amount": 100,
      "note": "Quest reward",
      "createdAt": "2026-01-03T20:05:00.000Z"
    }
  ]
}
```

---

### POST `/api/campaigns/{campaignId}/party-bank/adjust`

(DM only)
Adjust party gold with a note.
Creates a ledger entry and updates totals.

**Example Request**

```http
POST /api/campaigns/c1a9c8d2-91c2-4f7c-9f3d-3a3c42f0b811/party-bank/adjust HTTP/1.1
Content-Type: application/json

{
  "amount": 100,
  "note": "Quest reward"
}
```

**Example Response**
```json
{
  "ok": true,
  "partyGold": 420
}
```

---

### POST `/api/campaigns/{campaignId}/party-bank/transfer`

Optional.
Transfer between party and a character (deposit/withdraw).
Creates a ledger entry and updates both sides.

**Example Request**

```http
POST /api/campaigns/c1a9c8d2-91c2-4f7c-9f3d-3a3c42f0b811/party-bank/transfer HTTP/1.1
Content-Type: application/json

{
  "direction": "PARTY_TO_CHARACTER",
  "characterId": "char_001",
  "amount": 25,
  "note": "Reimbursement for supplies"
}
```

**Example Response**
```json
{
  "ok": true,
  "partyGold": 395,
  "characterGold": 145
}
```

---

## What to build first (fastest path)

1) Auth (`GET /api/auth/me`)
2) Campaigns (create + list + join)
3) Characters (1 per user per campaign)
4) Inventory (stash + my inventory + move/split)
5) Trades
6) Party Bank
7) Story / Sessions / Quests / NPCs / Locations

