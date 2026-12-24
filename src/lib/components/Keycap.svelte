<script lang="ts">
	interface Props {
		label: string;
		active?: boolean;
		onclick?: () => void;
	}

	let { label, active = false, onclick }: Props = $props();

	const isEncoder = $derived.by(() => {
		const upper = label.toUpperCase();
		return upper.includes('VALUE') || upper.includes('CTRL') || upper.includes('VOLUME');
	});
</script>

{#if onclick}
	<button
		type="button"
		class="keycap keycap--interactive"
		class:keycap--encoder={isEncoder}
		class:keycap--active={active}
		{onclick}
		aria-pressed={active}
	>
		{label}
	</button>
{:else}
	<kbd class="keycap" class:keycap--encoder={isEncoder} class:keycap--active={active}>
		{label}
	</kbd>
{/if}

<style>
	.keycap {
		display: inline-flex;
		align-items: center;
		justify-content: center;
		padding: 0.2rem 0.48rem;
		font-family: var(--font-mono);
		font-size: var(--text-xs);
		font-weight: 700;
		letter-spacing: 0.015em;
		line-height: 1.25;
		border-radius: var(--radius-xs);
		background: var(--bg-elevated);
		color: var(--text-primary);
		border: 1px solid var(--border-default);
		box-shadow: 0 1px 0 var(--bg-canvas);
		max-inline-size: 100%;
		text-align: center;
		margin: 0;
	}

	.keycap--encoder {
		border-radius: var(--radius-pill);
		padding-inline: 0.56rem;
		border-color: var(--border-strong);
	}

	.keycap--interactive {
		cursor: pointer;
		transition:
			border-color 0.14s ease,
			background-color 0.14s ease;
	}

	.keycap--interactive:hover:not(:disabled) {
		border-color: var(--text-muted);
	}

	/* Active state meets WCAG AA (5.18:1 #fff on #c2410c) */
	.keycap--active {
		background: var(--accent-active);
		color: #ffffff;
		border-color: var(--accent-soft);
		box-shadow: none;
	}

	@media (pointer: coarse) {
		.keycap--interactive {
			min-block-size: 2rem;
			padding-inline: 0.65rem;
		}
	}

	@media print {
		.keycap {
			background: #f1f5f9 !important;
			color: #0f172a !important;
			border: 1px solid #475569 !important;
			box-shadow: none !important;
		}
	}
</style>
