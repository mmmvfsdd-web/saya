# Modern Telegram migration audit

This document tracks the compatibility work on `modern-telegram-migration`.
The legacy `TG` executable and the existing Lua command handlers are intentionally
kept in place until a replacement adapter passes compatibility tests.

## Runtime inventory

The current source is not a Bot API-only application. It uses the legacy TDCLI
object model: callback-based `tdcli_function` requests, `Update*` events,
zero-based Lua arrays, suffixed field names, and tagged objects with an `ID`
field. Replacing the executable without translating those contracts would break
commands even if the process starts.

### Requests found in the Lua source

- `ChangeChatMemberStatus`
- `ChangeChannelAbout`
- `ChangeChatPhoto`
- `ChangeChatTitle`
- `DeleteMessages`
- `DownloadFile`
- `ForwardMessages`
- `GetChannelFull`
- `GetChannelMembers`
- `GetChat`
- `GetChatHistory`
- `GetChatMember`
- `GetMessage`
- `GetUser`
- `GetUserProfilePhotos`
- `PinChannelMessage`
- `SearchPublicChat`
- `SendChatAction`
- `SendMessage`
- `UnpinChannelMessage`

The request inventory was extracted from `inc/Run.lua`, `inc/functions.lua`,
and `inc/Script.lua`. It must be re-run if plugins or additional Lua files are
added.

### Update contracts found in the dispatcher

The legacy dispatcher handles at least:

- `UpdateMessageSendFailed`
- `UpdateNewCallbackQuery`
- `UpdateMessageSendSucceeded`
- `UpdateNewMessage`
- `UpdateNewChat`
- `UpdateChannel`
- `UpdateFile`
- `UpdateUser`
- `UpdateMessageEdited`
- `UpdateOption`

A compatibility layer must also translate nested message content types, member
statuses, file identifiers, chat identifiers, callback-query payloads, and
message entities. The old code expects many collections to be indexed from
zero; TDLib JSON arrays are ordinary one-based Lua arrays after JSON decoding.

## Hosting and security findings

- Redis now accepts environment-based connection settings in `inc/Run.lua`.
  The current LuaSocket Redis client does not support TLS URLs (`rediss://`).
- The token is no longer included in the removed external registration payload.
  It is still stored in `inc/Token.txt`; hosted deployments should ultimately
  inject it as a secret and avoid printing it.
- The old setup path calls a third-party source-registration endpoint and asks
  for interactive terminal input. This is not a suitable hosted first-run flow.
- `run` and `ins` are legacy shell installers that use apt, sudo, screen,
  system Redis, and the old `TG` binary. They are not a hosted container entry
  point.
- `inc/Run.lua` still invokes shell commands for identity, directory listing,
  and cleanup. These must be replaced with Lua file APIs or removed only after
  their behavior is understood.
- `inc/Script.lua` and `inc/functions.lua` include legacy update/download and
  backup flows that depend on Telegram CLI file paths. These need explicit
  migration before they can be considered supported.

## Candidate engine

TDLua is being evaluated as a Lua binding to modern TDLib, not as a drop-in
replacement for TDCLI. Its public interface exposes TDLib requests and updates
through Lua methods/callbacks. The upstream source was pinned for reproducible
build evaluation at commit `2f0011470268c36c4f7f69fb46a04686a748f90f`
(TDLua 0.6.4 source line). The project uses Lua 5.2, so the initial hosted
build check targets the Lua 5.2 ABI and TDLua's JSON backend. The new
`.github/workflows/tdlua-build.yml` builds the pinned source with its TDLib
submodule on Ubuntu 24.04, installs the module in the runner's temporary
workspace, and verifies `require("tdlua")` succeeds. This workflow is a build
and module-load check only; it does not connect a bot or prove TDCLI parity.

TDLua's documented API uses TDLib method names and modern update objects. The
existing SAYA handlers expect legacy suffixed fields (`chat_id_`, `content_`,
`sender_user_id_`, etc.), tagged `ID` objects, zero-based collections, and
`tdcli_function` callback semantics. A separate adapter and contract tests are
still required. Do not switch the production entry point to TDLua until those
mappings and file/media limitations are tested.

Upstream: https://github.com/giuseppeM99/tdlua

## Migration gates

Do not remove `TG`, rewrite user-facing messages, rename commands, or change
the Redis key schema until all of the following are true:

1. A complete TDCLI-to-TDLib request and update mapping exists.
2. The adapter preserves callback argument/context behavior and legacy result
   shapes used by the command handlers.
3. File upload/download, group-member listing, chat history, permissions,
   pinning, and message-content handling have documented parity or explicitly
   tested limitations.
4. Lua syntax checks and automated adapter contract tests pass in the same
   Linux image used by the host.
5. A staging bot passes smoke tests without touching the production bot or its
   Redis data.

No production deployment is implied by this audit.
