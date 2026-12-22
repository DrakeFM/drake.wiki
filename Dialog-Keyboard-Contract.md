# Dialog keyboard contract

Every Drake dialog, form, menu and picker follows one key contract, enforced by
the popup shell rather than by each dialog (see
[[Popup Substrate|Popup-Substrate]]). **A dialog that needs the mouse to confirm
is broken.**

## The contract

| Key | Behaviour |
| --- | --- |
| Enter | A focused button owns Enter. Otherwise the dialog's default action runs. With no default, Enter is consumed and does nothing; it never reaches the file view |
| Escape | Closes with no side effects, whether or not a Cancel button exists. A declared Cancel handler runs first |
| Up / Down | Move the list cursor |
| Right / Left | Open / close a submenu page. A filtered list never takes these from its filter |
| Tab / Shift+Tab | Cycle the fields, then the action row. **Contained** in centred dialogs, free in anchored menus |
| Typing | In a filtered list, the filter receives the text. In an unfiltered menu, jumps to a row with a matching initial |

Enter means Return and KP_Enter alike.

These keys are actions in the `popup` and `menu` scopes (`confirm`,
`confirm.control`, `cancel`, `focus.next`, `focus.previous`, `move.*`,
`menu.drill`, `menu.back`, `menu.close`) and can be rebound like any other (see
[[Binding Protocol|Binding-Protocol]]). Default keys:

| Action | Scope | Default |
| --- | --- | --- |
| `confirm` | window-wide | Return, KP_Enter |
| `confirm.control` | `popup` | Space, Return, KP_Enter (the focused button, before the default) |
| `cancel` | window-wide | Escape |
| `focus.next` / `focus.previous` | `popup` | Tab / Shift+Tab |
| `move.up` / `move.down` | window-wide | Up / Down |
| `menu.drill` / `menu.back` | `menu` | Right / Left |
| `menu.close` | `menu` | Menu |

## Roles decide the default

A dialog declares which roles its actions have, never which keys they use. The
role decides paint, position, hint and default:

| Role | Paint | Position |
| --- | --- | --- |
| `Back` | neutral | left, alone |
| `Neutral` (e.g. Keep both, Skip) | neutral | right cluster, first |
| `Cancel` | flat | right cluster, before the committing action |
| `Destructive` | danger fill | right cluster |
| `Primary` | accent fill | right cluster, last |

Order is fixed by role, not by declaration order. A three-way Skip / Keep both /
Replace is Neutral + Neutral + Primary.

The **default action** is the Enter target and gets initial focus:

1. an action marked explicitly with `.default()`;
2. otherwise the first Primary;
3. otherwise the first Destructive.

Mark Cancel as the default explicitly when Enter must choose the safe answer.
Clearing the staging shelf does this: Enter keeps the shelf, the destructive
Clear needs a deliberate choice.

## Containment

- **Tab containment in centred dialogs is a safety boundary.** It holds even
  when `focus.next` is unbound or moved, and modified Tab and arrows stay inside
  the panel. Focus can never wander from a dialog to the window behind it.
- A window binding pressed behind a dialog is consumed, not handed to GTK, whose
  own meaning (Ctrl+Tab moves focus) would leave the dialog.
- Behind a menu, picker or dialog, background actions are not offered. Only
  shortcuts the popup explicitly permits (a menu row's hotkey) remain, and they
  act on the operands captured when the popup opened.
- Mode transitions are refused while a dialog or menu is open.
- Escape is handled before GTK's own dismissal behaviour.

## Focus

- A form initially focuses its first field; otherwise focus starts on the
  default action or the first available control.
- Closing a dialog restores the previously focused widget. A text field gets
  focus back **without selecting all**, so the next key does not replace its
  text.
- In a dialog's text field, Tab (with any modifiers) is GTK's; Enter and Escape
  are `confirm` and `cancel`.
- In the link form's Target, Tab accepts a completion; without a completion it
  moves on to the Name field.

## Gated actions

An action can be held off by its dialog (an `ActionGate`): the button is then
insensitive, and choosing it by click or by Enter as the default does nothing
and leaves the dialog open. A danger note says why. Cancel is never gated.
Forms must not rely on button sensitivity alone.

## The mouse

A click beside a centred dialog does nothing: the window content is dimmed and a
transparent scrim claims every click, so no form input is lost to a stray click.
The window's own close button stays usable; closing the window with a dialog up
drops the dialog with no action chosen.

## Hint chips

The shell renders key hints from the role, never typed by a dialog: `Esc` beside
Cancel and `Enter` beside the default, in the dim text colour. The Enter chip
moves to whichever button has focus.

> **Not yet.** A hint must show the key that actually fires. The chips are fixed
> strings per role and do not read the keymap: rebinding `confirm` or `cancel`
> makes them wrong, and an explicitly defaulted Cancel shows `Esc` but no
> `Enter` chip although Enter chooses it.

## Testing

Before a dialog goes to a hand test, walk every state: empty, valid, each invalid
input, edited back, a pending and a failed asynchronous result. What the dialog
shows must be what its action then does. Errors use the danger tone and switch
the action off; information uses the info tone. The Wayland suites cover centred
dialogs and joint field and popup keys (`centred_dialogs`,
`joint_fields_popups`); see [[Validation]].
