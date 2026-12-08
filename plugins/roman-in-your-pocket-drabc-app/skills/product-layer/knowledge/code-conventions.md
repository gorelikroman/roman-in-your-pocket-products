<!-- COPY of docs/CONVENTIONS.md in gorelikroman/drabc-app-ds. Edit the source, then run Roman in your Pocket scripts/sync_pack.py. -->

# Conventions for components in dr-abc-ui

Read an existing component first (e.g. `src/components/Button/Button.tsx`, `ListItem/ListItem.tsx`, `TextField/TextField.tsx`) and copy its style.

## Code
- One folder per component: `src/components/<Name>/{<Name>.tsx, <Name>.stories.tsx, index.ts}`; add `export * from './<Name>';` to `src/components/index.ts`.
- ALL colors via `const { color } = useTheme()` + token keys (`color['interactive/primary']`); text via `<Text variant="Body/Body S" color="text/secondary">` (`src/components/Text`); icons via `<Icon name=… size=… color="icon/…"/>`; spacing/radius/border via `padding`, `gap`, `radius`, `radiusComponent`, `borderWidth`, `space`, `layout` from `../../tokens`. No hex, no magic numbers except intentional geometry (control heights, icon sizes) taken from Figma.
- Elevation: `shadow(color, level)` from `../../utils/shadow` — `card` (every card, with a hairline `border/default`), `bottomBar`, `floating`, `popover`, `modal`, `sheet`, `toast`.
- Reuse library components (Button, IconButton, Badge, IconTile, ProductImage, Avatar, LogoTile, ListItem, SelectionRow, Callout, Progress …) — never copy their markup.
- German default copy (du-form, de-DE formats: `5,07 €`, `15.10.2026`, `−10,00 €`). Real strings, no lorem.
- RN-web ignores `hitSlop`: get 44px targets with padding + negative margin (see Checkbox) or real min sizes.
- Interactive things: `accessibilityRole`, `accessibilityState`, `accessibilityLabel` (icon-only controls MUST have a label). Decorative icons are already hidden by `Icon`. Status messages: `accessibilityLiveRegion="polite"`. Errors: text + icon, never colour alone.
- Motion (Roman in your Pocket lens 09): curves, durations and springs come ONLY from `src/utils/motion.ts` (`ease.out` entrances, `ease.inOut` for something that moves on screen, `ease.accelerate` exits; `duration.press / quick / standard / slow`; `spring.settle` after a drag) — never a raw `Easing.*` or a literal duration. Only transform/opacity; exits shorter than entrances; nothing animates on first paint; a change from the keyboard is a cut (`useKeyboardCut()`); `useReducedMotion()` → instant change, state still visible; anything a finger drags follows 1:1 and settles with a spring that takes the release velocity. RN `Animated` with `useNativeDriver: NATIVE_DRIVER`. Overlays (sheet/dialog/snackbar) must be dismissible by Escape on web (`onKeyDown` via spread `{...({ onKeyDown } as object)}`), return focus to the trigger where feasible, and have a real accessible close control.
- Truncation: long strings must not break layout (`numberOfLines`, `flexShrink: 1`, `minWidth: 0`).
- Include brand/tone-agnostic behaviour: colours must recolour with the Vertical toolbar.

## Stories (Storybook 9, `@storybook/react-native-web-vite`)
- `title: 'Components/<Name>'` (Tier 3: still `Components/…`; templates: `Templates/<Name>`), `tags: ['autodocs']`, `argTypes` with controls for every meaningful prop (`select`/`inline-radio`/`boolean`/`text`/`object`; `onX: { action: '…' }`).
- `Playground` (full Controls; wrap stateful components with `useSyncedState` from `../../stories/helpers`) + `AllVariants` (matrix like the Figma variant grid, using `Section`, `Row`, `Cell` helpers; `parameters: { layout: 'padded' }`) + a `Stress` block for text-bearing components (longest string, unbreakable word, 320 px).
- Make stories interactive (open/close, counts, selection) when the component has behaviour.
- Placeholder images: `src/stories/assets.ts` (`productImage`, `avatarImage`, `logoImage`).

## Verify
- `npm run typecheck` must pass.
- The dev Storybook runs on http://localhost:6106 (HMR). Check stories in the browser (`iframe.html?id=components-<name>--all-variants&viewMode=story`) and compare with the Figma node (`get_screenshot`, fileKey `cu7GVLBrTiJUVxo4F9AhSL`, node ids in `COMPONENT-MAP.md`).
- Never kill or restart the bundler (`pkill`, `--clear`), never start it with `CI=1`.
- Rules for agents, decisions and precedence: `AGENTS.md`.
