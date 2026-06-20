# Threads Visual Design

This package defines the desktop, mobile, and instance-level safety design for Fluxer threads. It is scoped to issue #5 and treats a thread as a sub-channel that inherits the parent channel's permissions, notification defaults, visual rhythm, and moderation model.

Open [index.html](index.html) in a browser to review the static visual prototype.

## Design Goals

- Make thread entry points feel native to message actions, channel navigation, and slash commands.
- Keep thread previews connected to the parent message with a clear connector and primary accent outline.
- Preserve the channel mental model while making joined, previewed, closed, and archived thread states easy to scan.
- Keep mobile thread actions reachable without hiding safety-critical state behind gestures.
- Give admins and moderators explicit thread identity, author, channel, and community links in instance tools.

## Core Layout

### Desktop Chat

- The left sidebar keeps parent channels as the primary navigation level.
- Joined threads render directly below their parent channel with a compact indent and connector line.
- Previewed threads appear in the same position while the user is viewing them, then disappear after navigation away unless the user joins.
- The channel top bar replaces the channel hash with the thread icon inside thread views.
- The thread list button sits between pinned messages and favorites. The notification settings button is removed from this area.
- Message hover actions order: reply, thread, forward. The thread action uses the tooltip text "Start new thread" or "Join thread" depending on message state.

### Mobile Chat

- Parent channel and thread identity share the top bar, with the thread icon leading the active thread title.
- The thread list opens as a bottom sheet instead of a wide dropdown.
- Message actions are exposed through the message overflow sheet to avoid cramped hover-only controls.
- Thread preview cards stay inline below parent messages and preserve the connector treatment.
- The composer supports `/thread` autocomplete only when the user has permission.

### Admin Safety

- Message Tools accepts either a ChannelID or ThreadID.
- The primary result action changes between "Browse Channel" and "Browse Thread" based on the resolved object.
- Thread results expose linked context in one line: channel, thread, creator, and community.
- Community channel lists show parent channels with an expand caret and half-height thread rows below the parent.
- Categories are shown as compact section labels, not full channel boxes.

## User Flows

### Start From Message

1. User hovers over or opens the context menu for a message in a text channel.
2. If the message has no existing thread, the thread action says "Start new thread".
3. The creation modal opens with Thread Name, open duration, first-message preview, Cancel, and Create Thread.
4. On create, an inline thread preview card appears below the parent message with the thread name, latest timestamp, latest excerpt, author avatar, and author name.

### Join Existing Thread

1. If a message already started a thread, the same action says "Join thread".
2. Joining adds the thread below its parent channel in the sidebar.
3. Joined open and closed threads expose "Leave thread" in the sidebar context menu.
4. Archived threads do not expose leave or reopen actions to regular users.

### Manage Threads

1. User opens the top-bar thread list.
2. The list shows open, closed, and archived threads ordered by latest message at open time.
3. Right-click actions are filtered by role and thread state: join, close, open, archive, unarchive, delete.
4. Closing is reversible by sending a message. Archiving requires manage-channel permission to reopen.

## Component States

| Component | Default | Hover / Focus | Disabled / Hidden | Error |
| --- | --- | --- | --- | --- |
| Thread action | Icon button between reply and forward | Tooltip names Start new thread or Join thread | Hidden when user lacks permission | Console error if permission changes after modal opens |
| Thread preview card | Primary outline, connector from parent message | Emphasized border and pointer cursor | Not shown until thread exists | N/A |
| Thread creation modal | Name, duration, preview, actions | Focus ring on fields and buttons | Create disabled until valid name or allowed empty slash flow | Inline message under footer |
| Thread sidebar item | Indented under parent channel | Row highlight and context menu | Preview item removed after navigation away | N/A |
| Thread list | Scrollable dropdown or bottom sheet | Row action affordance visible | Management actions filtered by role | Empty state when no threads exist |
| Admin browse result | Linked channel, thread, creator, community | Link underline on focus/hover | Browse label falls back to channel when ID is not a thread | Inline invalid ID message |

## Visual Tokens

The prototype uses semantic tokens so the final app can remap them to existing Fluxer variables:

| Token | Value | Use |
| --- | --- | --- |
| `--color-background` | `#f8f9fa` | App workspace background |
| `--color-surface` | `#ffffff` | Panels, menus, modal surfaces |
| `--color-text` | `#171923` | Primary text |
| `--color-muted` | `#687083` | Secondary text |
| `--color-border` | `#d6dae0` | Dividers and inactive outlines |
| `--color-primary` | `#2563eb` | Thread outline, selected state, primary actions |
| `--color-secondary` | `#0f766e` | Open thread and success states |
| `--color-accent` | `#d97706` | Closed and attention states |
| `--color-danger` | `#dc2626` | Delete and destructive states |
| `--color-ring` | `#7aa2ff` | Focus-visible ring |

## Responsive Rules

- Desktop mockup targets 1280px and wider with a three-column app shell.
- Tablet width keeps the sidebar visible but collapses secondary admin details into stacked rows.
- Mobile targets 375px to 430px with a single active conversation column and bottom-sheet thread management.
- Thread names wrap at two lines in sidebars and one line in dense list rows.
- Fixed action buttons keep a 32px desktop and 40px mobile hit target to avoid layout shifts.

## Acceptance Mapping

- Desktop initiation: covered by message action toolbar, context menu state notes, slash command state, and modal.
- Thread preview: covered by inline preview card with connector, primary outline, last message, timestamp, author, and avatar.
- Joined sidebar state: covered by parent channel plus indented child thread rows.
- Thread top bar: covered by thread icon replacing the channel hash.
- Managing threads: covered by top-bar thread list and context-sensitive action matrix.
- Mobile behavior: covered by mobile chat view, action sheet pattern, bottom-sheet thread list, and mobile composer.
- Instance safety: covered by Message Tools thread result and communities channel/thread hierarchy.
