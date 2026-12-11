# io.casehub.chat.app.ChatResource

**Package:** `io.casehub.chat.app`

**Kind:** `class`

## Fields

### `broadcaster` (`QhorusWebSocketBroadcasterCore`)

### `currentPrincipal` (`CurrentPrincipal`)

### `memberReader` (`MembershipReader`)

### `members` (`MembershipManager`)

### `messaging` (`ConsumerMessaging`)

### `presence` (`PresenceTracker`)

### `spaceService` (`io.casehub.qhorus.runtime.channel.SpaceService`)

### `topicReader` (`TopicReader`)

## Constructors

### `public ChatResource()`

## Methods

### `public DispatchResult dispatchMessage(java.lang.String channelId, io.casehub.chat.app.ChatResource.PostMessageRequest request)`

#### Parameters

- `channelId` (`java.lang.String`)
- `request` (`io.casehub.chat.app.ChatResource.PostMessageRequest`)

### `public DispatchResult dispatchReply(java.lang.String channelId, java.lang.String messageId, io.casehub.chat.app.ChatResource.PostMessageRequest request)`

#### Parameters

- `channelId` (`java.lang.String`)
- `messageId` (`java.lang.String`)
- `request` (`io.casehub.chat.app.ChatResource.PostMessageRequest`)

### `private void ensureMembership(java.util.UUID channelId, java.lang.String memberId)`

#### Parameters

- `channelId` (`java.util.UUID`)
- `memberId` (`java.lang.String`)

### `private void ensurePresence(java.lang.String memberId)`

#### Parameters

- `memberId` (`java.lang.String`)

### `public java.util.List<Message> getNewMessages(java.lang.String channelId)`

#### Parameters

- `channelId` (`java.lang.String`)

### `public java.util.List<Message> listMessages(java.lang.String channelId, java.lang.String since)`

#### Parameters

- `channelId` (`java.lang.String`)
- `since` (`java.lang.String`)

### `public io.casehub.chat.app.ChatResource.ReadMarkerView markRead(java.lang.String channelId, io.casehub.chat.app.ChatResource.MarkReadRequest request)`

#### Parameters

- `channelId` (`java.lang.String`)
- `request` (`io.casehub.chat.app.ChatResource.MarkReadRequest`)

### `public io.casehub.chat.app.ChatResource.ChannelMoveView moveChannelToSpace(java.lang.String channelId, io.casehub.chat.app.ChatResource.MoveToSpaceRequest request)`

#### Parameters

- `channelId` (`java.lang.String`)
- `request` (`io.casehub.chat.app.ChatResource.MoveToSpaceRequest`)

### `public Response postMessage(java.lang.String channelId, io.casehub.chat.app.ChatResource.PostMessageRequest request)`

#### Parameters

- `channelId` (`java.lang.String`)
- `request` (`io.casehub.chat.app.ChatResource.PostMessageRequest`)

### `public Response postReply(java.lang.String channelId, java.lang.String messageId, io.casehub.chat.app.ChatResource.PostMessageRequest request)`

#### Parameters

- `channelId` (`java.lang.String`)
- `messageId` (`java.lang.String`)
- `request` (`io.casehub.chat.app.ChatResource.PostMessageRequest`)

### `private java.lang.String resolveTopicName(java.util.UUID channelId, java.lang.String topicId, java.lang.String topicName)`

#### Parameters

- `channelId` (`java.util.UUID`)
- `topicId` (`java.lang.String`)
- `topicName` (`java.lang.String`)
