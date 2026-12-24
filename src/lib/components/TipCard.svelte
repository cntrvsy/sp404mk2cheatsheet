<script lang="ts">
	import { isComboTokenActive, type Tip } from '#lib/types.js';
	import { Star, TriangleAlert } from '@lucide/svelte';
	import Keycap from './Keycap.svelte';

	interface Props {
		tip: Tip;
		isPinned: boolean;
		isSelected?: boolean;
		activeButtons: string[];
		hideCategoryBadge?: boolean;
		onTogglePin: (id: string) => void;
		onSelectCategory: (category: Tip['category']) => void;
		onSelectTip?: (id: string) => void;
	}

	let {
		tip,
		isPinned,
		isSelected = false,
		activeButtons,
		hideCategoryBadge = false,
		onTogglePin,
		onSelectCategory,
		onSelectTip
	}: Props = $props();

	function isComboPartActive(part: string): boolean {
		return isSelected || isComboTokenActive(part, activeButtons);
	}

	function handleCardClick(e: MouseEvent) {
		const target = e.target as HTMLElement | null;
		if (target?.closest('button, details, summary, a')) return;
		onSelectTip?.(tip.id);
	}

	function handleCardKeydown(e: KeyboardEvent) {
		if (e.target !== e.currentTarget) return;
		if (e.key === 'Enter' || e.key === ' ') {
			e.preventDefault();
			onSelectTip?.(tip.id);
		}
	}
</script>

<div class="tip-card-container">
	<!-- svelte-ignore a11y_no_noninteractive_tabindex -->
	<!-- svelte-ignore a11y_no_noninteractive_element_interactions -->
	<article
		class="tip-card"
		class:tip-card--pinned={isPinned}
		class:tip-card--selected={isSelected}
		tabindex="0"
		aria-label="{tip.action} — click to highlight buttons on faceplate"
		onclick={handleCardClick}
		onkeydown={handleCardKeydown}
	>
		<header class="tip-card__header">
			<div class="tip-card__combo" aria-label="Button combination">
				{#each tip.combo as part, idx (idx)}
					{#if idx > 0}
						<span class="combo-plus" aria-hidden="true">+</span>
					{/if}
					<Keycap label={part} active={isComboPartActive(part)} />
				{/each}
			</div>

			<button
				type="button"
				class="pin-btn"
				class:pin-btn--active={isPinned}
				aria-pressed={isPinned}
				aria-label={isPinned
					? `Unpin ${tip.action} from My Sheet`
					: `Pin ${tip.action} to My Sheet`}
				title={isPinned ? 'Pinned to My Sheet' : 'Pin to My Sheet'}
				onclick={() => onTogglePin(tip.id)}
			>
				<Star size={15} class={isPinned ? 'star-icon star-icon--filled' : 'star-icon'} />
			</button>
		</header>

		<h3 class="tip-card__action">{tip.action}</h3>

		<p class="tip-card__goal">{tip.goal}</p>

		<div class="tip-card__meta">
			{#if !hideCategoryBadge}
				<button type="button" class="meta-link" onclick={() => onSelectCategory(tip.category)}>
					{tip.category}
				</button>
				<span class="meta-sep" aria-hidden="true">·</span>
			{/if}
			<span class="meta-text" title="Roland v5.50 — {tip.citation.quote}">
				p. {tip.citation.page}
			</span>
			{#if tip.caveat}
				<span class="meta-sep" aria-hidden="true">·</span>
				<span class="meta-warn" title={tip.caveat}>
					<TriangleAlert size={11} />
					<span>Note</span>
				</span>
			{/if}
		</div>

		{#if isSelected && (tip.context || tip.caveat)}
			<div class="tip-card__detail">
				{#if tip.context}
					<p class="tip-card__context">{tip.context}</p>
				{/if}
				{#if tip.caveat}
					<p class="tip-card__caveat">
						<TriangleAlert size={13} class="tip-card__caveat-icon" />
						<span>{tip.caveat}</span>
					</p>
				{/if}
			</div>
		{/if}

		{#if tip.steps && tip.steps.length > 0}
			<details class="tip-card__steps">
				<summary>Steps ({tip.steps.length})</summary>
				<ol>
					{#each tip.steps as step, sIdx (sIdx)}
						<li>{step}</li>
					{/each}
				</ol>
			</details>
		{/if}
	</article>
</div>

<style>
	.tip-card-container {
		container-type: inline-size;
		container-name: tip-card;
		block-size: 100%;
	}

	.tip-card {
		display: flex;
		flex-direction: column;
		block-size: 100%;
		gap: 0.42rem;
		padding: 0.85rem 0.95rem;
		margin: 0;
		background: var(--bg-surface);
		border: 1px solid var(--border-subtle);
		border-inline-start: 2px solid transparent;
		border-radius: var(--radius-md);
		content-visibility: auto;
		contain-intrinsic-block-size: auto 9rem;
		cursor: pointer;
		transition:
			border-color 0.14s ease,
			background-color 0.14s ease;
	}

	@supports (container-type: inline-size) {
		@container tip-card (min-width: 320px) {
			.tip-card {
				padding: 0.9rem 1.05rem;
			}
		}
	}

	.tip-card:hover {
		background: var(--bg-elevated);
		border-color: var(--border-default);
	}

	.tip-card--pinned {
		border-inline-start-color: var(--accent-border);
	}

	.tip-card--selected {
		background: var(--bg-elevated);
		border-color: var(--border-default);
		border-inline-start-color: var(--accent-hover);
	}

	.tip-card__header {
		display: flex;
		align-items: flex-start;
		justify-content: space-between;
		gap: 0.5rem;
	}

	.tip-card__combo {
		display: flex;
		flex-wrap: wrap;
		align-items: center;
		gap: 0.3rem;
		min-inline-size: 0;
	}

	.combo-plus {
		color: var(--text-subtle);
		font-weight: 700;
		font-size: var(--text-xs);
	}

	.pin-btn {
		display: inline-flex;
		align-items: center;
		justify-content: center;
		flex-shrink: 0;
		width: 1.75rem;
		height: 1.75rem;
		padding: 0;
		color: var(--text-subtle);
		background: transparent;
		border: 0;
		border-radius: var(--radius-xs);
		cursor: pointer;
		transition:
			color 0.14s ease,
			background-color 0.14s ease;
	}

	:global(.star-icon--filled) {
		fill: currentColor;
	}

	.pin-btn:hover {
		color: var(--text-primary);
		background: var(--bg-hover);
	}

	.pin-btn--active {
		color: var(--accent-hover);
	}

	.tip-card__action {
		margin: 0.1rem 0 0;
		font-size: var(--text-md);
		font-weight: 700;
		line-height: 1.3;
		color: var(--text-primary);
	}

	.tip-card__goal {
		margin: 0;
		font-size: var(--text-base);
		line-height: 1.42;
		color: var(--text-muted);
	}

	.tip-card__meta {
		display: flex;
		flex-wrap: wrap;
		align-items: center;
		gap: 0.32rem;
		margin-top: auto;
		padding-top: 0.25rem;
		font-size: var(--text-xs);
		color: var(--text-subtle);
	}

	.meta-link {
		background: none;
		border: 0;
		padding: 0;
		font: inherit;
		font-weight: 600;
		color: var(--text-muted);
		cursor: pointer;
		text-decoration: none;
	}

	.meta-link:hover {
		color: var(--text-primary);
		text-decoration: underline;
	}

	.meta-text {
		font-variant-numeric: tabular-nums;
	}

	.meta-sep {
		color: var(--border-strong);
	}

	.meta-warn {
		display: inline-flex;
		align-items: center;
		gap: 0.22rem;
		color: var(--warn-text);
		font-weight: 600;
	}

	.tip-card__detail {
		display: flex;
		flex-direction: column;
		gap: 0.4rem;
		padding-top: 0.45rem;
		border-top: 1px solid var(--border-subtle);
	}

	.tip-card__context {
		margin: 0;
		font-size: var(--text-xs);
		line-height: 1.4;
		color: var(--text-secondary);
	}

	.tip-card__caveat {
		display: flex;
		align-items: flex-start;
		gap: 0.4rem;
		margin: 0;
		padding-inline-start: 0.55rem;
		border-inline-start: 2px solid var(--warn-text);
		font-size: var(--text-xs);
		line-height: 1.4;
		color: var(--warn-soft);
	}

	:global(.tip-card__caveat-icon) {
		flex-shrink: 0;
		color: var(--warn-text);
		margin-top: 0.12rem;
	}

	.tip-card__steps {
		padding-top: 0.4rem;
		border-top: 1px solid var(--border-subtle);
		font-size: var(--text-sm);
	}

	.tip-card__steps summary {
		font-weight: 600;
		color: var(--text-muted);
		cursor: pointer;
	}

	.tip-card__steps summary:hover {
		color: var(--text-primary);
	}

	.tip-card__steps ol {
		margin: 0.35rem 0 0;
		padding-inline-start: 1.25rem;
		color: var(--text-secondary);
	}

	.tip-card__steps li {
		margin-bottom: 0.18rem;
	}

	@media (pointer: coarse) {
		.pin-btn {
			width: 2.2rem;
			height: 2.2rem;
		}

		.meta-link {
			min-block-size: 1.75rem;
			display: inline-flex;
			align-items: center;
		}
	}

	@media print {
		.tip-card {
			background: #ffffff !important;
			color: #000000 !important;
			border: 1px solid #cbd5e1 !important;
			border-inline-start: 1px solid #cbd5e1 !important;
			box-shadow: none !important;
			break-inside: avoid;
			page-break-inside: avoid;
			padding: 0.65rem 0.75rem !important;
			gap: 0.3rem !important;
		}

		.tip-card__action {
			color: #0f172a !important;
			font-size: 0.88rem !important;
		}

		.tip-card__goal,
		.tip-card__context {
			color: #334155 !important;
			font-size: 0.78rem !important;
		}

		.tip-card__steps ol {
			color: #000000 !important;
		}

		.tip-card__meta,
		.pin-btn,
		.tip-card__steps summary {
			display: none !important;
		}

		.tip-card__caveat {
			border-inline-start-color: #ca8a04 !important;
			color: #713f12 !important;
			font-size: 0.74rem !important;
		}
	}
</style>
