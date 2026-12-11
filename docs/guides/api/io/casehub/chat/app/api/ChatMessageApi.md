# io.casehub.chat.app.api.ChatMessageApi

**Package:** `io.casehub.chat.app.api`

**Kind:** `class`

## Fields

### `resource` (`io.casehub.chat.app.ChatResource`)

## Constructors

### `public ChatMessageApi()`

## Methods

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

### `public java.util.List<Message> newMessages(java.lang.String channelId)`

#### Parameters

- `channelId` (`java.lang.String`)

### `public DispatchResult postMessage(java.lang.String channelId, io.casehub.chat.app.ChatResource.PostMessageRequest request)`

#### Parameters

- `channelId` (`java.lang.String`)
- `request` (`io.casehub.chat.app.ChatResource.PostMessageRequest`)

### `public DispatchResult postReply(java.lang.String channelId, java.lang.String messageId, io.casehub.chat.app.ChatResource.PostMessageRequest request)`

#### Parameters

- `channelId` (`java.lang.String`)
- `messageId` (`java.lang.String`)
- `request` (`io.casehub.chat.app.ChatResource.PostMessageRequest`)
