# io.casehub.chat.app.ChatAppChannelBackend

**Package:** `io.casehub.chat.app`

**Kind:** `class`

## Fields

### `broadcaster` (`QhorusWebSocketBroadcasterCore`)

### `registry` (`BackendRegistry`)

## Constructors

### `public ChatAppChannelBackend()`

## Methods

### `public ActorType actorType()`

### `public java.lang.String backendId()`

### `public void close(ChannelRef channel)`

#### Parameters

- `channel` (`ChannelRef`)

### `void onChannelInitialised(ChannelInitialisedEvent event)`

#### Parameters

- `event` (`ChannelInitialisedEvent`)

### `void onCommitmentChanged(CommitmentStateChangedEvent event)`

#### Parameters

- `event` (`CommitmentStateChangedEvent`)

### `public void open(ChannelRef channel, java.util.Map<java.lang.String,java.lang.String> metadata)`

#### Parameters

- `channel` (`ChannelRef`)
- `metadata` (`java.util.Map<java.lang.String,java.lang.String>`)

### `public void post(ChannelRef channel, OutboundMessage message)`

#### Parameters

- `channel` (`ChannelRef`)
- `message` (`OutboundMessage`)
