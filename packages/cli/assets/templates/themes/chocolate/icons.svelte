<!--
	Chocolate's icon registry — ported from Astryx's
	`packages/themes/chocolate/src/icons.tsx`.

	Maps the 28 semantic icon names to Lucide glyphs. These icons are bundled with
	the theme, not with `@astryx-svelte/core`, which is upstream's arrangement and
	the reason core ships its own dependency-free placeholders instead.

	Upstream's seven registries are content-identical — same imports, same
	`iconProps`, same 28 mappings, differing only in the exported binding's name.
	So this file is neutral's with that one identifier changed, and the sameness
	is a fact about the source rather than a shortcut taken here.

	Upstream's own docblock for this theme says `for the neutral theme` — a
	copy-paste slip in the source, not a statement about what the file does. Ours
	names its own theme; the icon mapping is what was transcribed.

	## Why this is a `.svelte` file

	Upstream's registry holds React *elements* — `<X size="1em" aria-hidden />` —
	so the theme can preset props on the glyphs it registers. Core's
	`IconRegistry` is `Record<IconName, Snippet>` for exactly that reason (see
	`icon-registry.ts`: a bare component reference cannot carry preset props). A
	`Snippet` is a compiler construct, so it cannot be built in a `.ts` module —
	hence markup, and hence a theme package that ships one `.svelte` file. Core's
	`components/icon/default-icons.svelte` is the same shape.

	Top-level snippets compile to module-scope functions, so `<script module>`
	collects them into the registry record directly. This file is a snippet
	library, not a component: its default export renders nothing.

	## The six deprecated Lucide names

	`CheckCircle`, `XCircle`, `AlertTriangle`, `MoreHorizontal`, `Filter` and
	`Columns` carry an `@deprecated` JSDoc tag in Lucide, which renamed them to
	`CircleCheckBig`, `CircleX`, `TriangleAlert`, `Ellipsis`, `Funnel` and
	`Columns2`. They are still real exports and still resolve to the same glyphs,
	and `lucide-react` carries the identical alias table — so upstream's file and
	this one draw the same icons. **They are kept under upstream's names on
	purpose.** Renaming them to the canonical ones would change nothing visible
	and would make this file stop matching the source it is transcribed from.
-->
<script module lang="ts">
	import type { IconRegistry } from '@astryx-svelte/core';
	import X from '@lucide/svelte/icons/x';
	import ChevronDown from '@lucide/svelte/icons/chevron-down';
	import ChevronLeft from '@lucide/svelte/icons/chevron-left';
	import ChevronRight from '@lucide/svelte/icons/chevron-right';
	import ChevronsLeft from '@lucide/svelte/icons/chevrons-left';
	import ChevronsRight from '@lucide/svelte/icons/chevrons-right';
	import Check from '@lucide/svelte/icons/check';
	import CheckCircle from '@lucide/svelte/icons/circle-check-big';
	import XCircle from '@lucide/svelte/icons/circle-x';
	import AlertTriangle from '@lucide/svelte/icons/triangle-alert';
	import Info from '@lucide/svelte/icons/info';
	import Calendar from '@lucide/svelte/icons/calendar';
	import Clock from '@lucide/svelte/icons/clock';
	import ExternalLink from '@lucide/svelte/icons/external-link';
	import Menu from '@lucide/svelte/icons/menu';
	import MoreHorizontal from '@lucide/svelte/icons/ellipsis';
	import Search from '@lucide/svelte/icons/search';
	import ArrowUp from '@lucide/svelte/icons/arrow-up';
	import ArrowDown from '@lucide/svelte/icons/arrow-down';
	import ArrowUpDown from '@lucide/svelte/icons/arrow-up-down';
	import Filter from '@lucide/svelte/icons/funnel';
	import EyeOff from '@lucide/svelte/icons/eye-off';
	import Columns from '@lucide/svelte/icons/columns-2';
	import Copy from '@lucide/svelte/icons/copy';
	import CheckCheck from '@lucide/svelte/icons/check-check';
	import Wrench from '@lucide/svelte/icons/wrench';
	import Square from '@lucide/svelte/icons/square';
	import Mic from '@lucide/svelte/icons/mic';

	// Upstream's `iconProps`, verbatim. `size` accepts a string, and Lucide
	// applies it as `width`/`height`, so `1em` makes every glyph track the
	// font-size the `Icon` wrapper sets. `aria-hidden` is redundant with Lucide's
	// own default but is passed anyway, as upstream passes it.
	const iconProps = { size: '1em', 'aria-hidden': true } as const;

	export const chocolateIconRegistry: IconRegistry = {
		close,
		chevronDown,
		chevronLeft,
		chevronRight,
		chevronsLeft,
		chevronsRight,
		check,
		success,
		error,
		warning,
		info,
		calendar,
		clock,
		externalLink,
		menu,
		moreHorizontal,
		search,
		arrowUp,
		arrowDown,
		arrowsUpDown,
		funnel,
		eyeSlash,
		viewColumns,
		copy,
		checkDouble,
		wrench,
		stop,
		microphone
	};
</script>

{#snippet close()}<X {...iconProps} />{/snippet}
{#snippet chevronDown()}<ChevronDown {...iconProps} />{/snippet}
{#snippet chevronLeft()}<ChevronLeft {...iconProps} />{/snippet}
{#snippet chevronRight()}<ChevronRight {...iconProps} />{/snippet}
{#snippet chevronsLeft()}<ChevronsLeft {...iconProps} />{/snippet}
{#snippet chevronsRight()}<ChevronsRight {...iconProps} />{/snippet}
{#snippet check()}<Check {...iconProps} />{/snippet}
{#snippet success()}<CheckCircle {...iconProps} />{/snippet}
{#snippet error()}<XCircle {...iconProps} />{/snippet}
{#snippet warning()}<AlertTriangle {...iconProps} />{/snippet}
{#snippet info()}<Info {...iconProps} />{/snippet}
{#snippet calendar()}<Calendar {...iconProps} />{/snippet}
{#snippet clock()}<Clock {...iconProps} />{/snippet}
{#snippet externalLink()}<ExternalLink {...iconProps} />{/snippet}
{#snippet menu()}<Menu {...iconProps} />{/snippet}
{#snippet moreHorizontal()}<MoreHorizontal {...iconProps} />{/snippet}
{#snippet search()}<Search {...iconProps} />{/snippet}
{#snippet arrowUp()}<ArrowUp {...iconProps} />{/snippet}
{#snippet arrowDown()}<ArrowDown {...iconProps} />{/snippet}
{#snippet arrowsUpDown()}<ArrowUpDown {...iconProps} />{/snippet}
{#snippet funnel()}<Filter {...iconProps} />{/snippet}
{#snippet eyeSlash()}<EyeOff {...iconProps} />{/snippet}
{#snippet viewColumns()}<Columns {...iconProps} />{/snippet}
{#snippet copy()}<Copy {...iconProps} />{/snippet}
{#snippet checkDouble()}<CheckCheck {...iconProps} />{/snippet}
{#snippet wrench()}<Wrench {...iconProps} />{/snippet}
{#snippet stop()}<Square {...iconProps} />{/snippet}
{#snippet microphone()}<Mic {...iconProps} />{/snippet}
