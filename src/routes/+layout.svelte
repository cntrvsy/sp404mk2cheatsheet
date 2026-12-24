<script lang="ts">
	import '../app.css';
	import {
		Star,
		Printer,
		Download,
		WifiOff,
		Laptop,
		Smartphone,
		Radio,
		X,
		Menu,
		ExternalLink
	} from '@lucide/svelte';
	import { asset, resolve } from '$app/paths';
	import { browser, dev } from '$app/env';
	import rawTips from '#lib/data/tips.json';
	import { pinnedStore } from '#lib/stores/pinned.svelte.js';
	import { uiStore } from '#lib/stores/ui.svelte.js';
	import { pwaStore } from '#lib/stores/pwa.svelte.js';
	import type { LayoutProps } from './$types';

	let { children }: LayoutProps = $props();

	const totalTips = rawTips.length;
	let showAboutModal = $state(false);

	function handleKeydown(event: KeyboardEvent) {
		if (event.key === 'Escape') {
			if (showAboutModal) showAboutModal = false;
			if (pwaStore.showInstallModal) pwaStore.closeInstallModal();
		}
	}

	$effect(() => {
		if (browser) {
			pwaStore.init();
			if ('serviceWorker' in navigator) {
				if (dev) {
					// In local development, automatically unregister any service worker so
					// localhost:5173 is never hijacked or poisoned for other projects.
					navigator.serviceWorker.getRegistrations().then((registrations) => {
						for (const registration of registrations) {
							registration.unregister();
						}
					});
				} else {
					navigator.serviceWorker.register(`${resolve('/')}service-worker.js`).catch(() => {
						// Service worker registration error handled silently
					});
				}
			}
		}
	});

	const jsonLd = JSON.stringify({
		'@context': 'https://schema.org',
		'@type': 'WebApplication',
		name: 'Roland SP-404MKII Interactive Cheat Sheet',
		alternateName: 'SP-404MKII Shortcuts & Button Reference',
		applicationCategory: 'MusicApplication',
		operatingSystem: 'All',
		browserRequirements: 'Requires JavaScript',
		description:
			'Fast interactive lookup table, 1:1 hardware faceplate filter, and desk cheat sheet builder for Roland SP-404MKII shortcuts (v5.50).',
		author: {
			'@type': 'Organization',
			name: 'frstudios',
			url: 'https://frstudios.co.ke'
		},
		license: 'https://github.com/cntrvsy/sp404mk2cheatsheet/blob/main/LICENSE'
	});
</script>

<svelte:head>
	<link rel="icon" href={asset('icon.svg')} type="image/svg+xml" />
	<link rel="manifest" href={asset('manifest.webmanifest')} />
	<meta name="mobile-web-app-capable" content="yes" />
	<meta name="apple-mobile-web-app-capable" content="yes" />
	<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
	<link rel="apple-touch-icon" href={asset('icon-192.png')} />
	<title>Roland SP-404MKII Interactive Cheat Sheet & Button Lookup</title>
	<meta
		name="description"
		content="Fast interactive shortcut finder and hardware button filter for Roland SP-404MKII shortcuts, hidden combos, and workflow tips. 100% verified against Roland v5.50 Reference Manual."
	/>
	<meta
		name="keywords"
		content="Roland SP-404MKII, SP-404, SP-404MK2, cheat sheet, shortcuts, sampler, beatmaking, lo-fi, Roland manual, frstudios"
	/>
	<meta name="author" content="frstudios" />
	<meta name="theme-color" content="#0d0f13" />

	<meta property="og:type" content="website" />
	<meta property="og:title" content="Roland SP-404MKII Interactive Cheat Sheet & Button Lookup" />
	<meta
		property="og:description"
		content={`Fast interactive shortcut finder and 1:1 hardware faceplate filter for Roland SP-404MKII. ${totalTips} shortcuts verified against Roland v5.50 Reference Manual.`}
	/>
	<meta property="og:site_name" content="SP-404MKII Cheat Sheet" />

	<meta name="twitter:card" content="summary" />
	<meta name="twitter:title" content="Roland SP-404MKII Interactive Cheat Sheet" />
	<meta
		name="twitter:description"
		content={`Fast interactive shortcut finder and 1:1 hardware faceplate filter for Roland SP-404MKII. ${totalTips} shortcuts verified against Roland v5.50 Reference Manual.`}
	/>

	<!-- eslint-disable-next-line svelte/no-at-html-tags -->
	{@html '<' + 'script type="application/ld+json">' + jsonLd + '<' + '/script>'}
</svelte:head>

<svelte:window onkeydown={handleKeydown} />

<a href="#main-content" class="skip-link visually-hidden">Skip to shortcuts</a>

<header class="site-header">
	<div class="container header-inner">
		<a href={resolve('/')} class="brand-group" aria-label="Roland SP-404MKII Cheat Sheet home">
			<img src={asset('icon.svg')} alt="" width="22" height="22" class="brand-icon" />
			<span class="brand-model">SP-404MKII</span>
			<span class="brand-version">v5.50</span>
		</a>

		<div class="view-tablist" role="tablist" aria-label="Cheat Sheet View Selection">
			<button
				type="button"
				role="tab"
				id="tab-all-shortcuts"
				class="view-tab"
				class:view-tab--active={uiStore.viewMode === 'all'}
				aria-selected={uiStore.viewMode === 'all'}
				aria-controls="main-content"
				onclick={() => uiStore.setViewMode('all')}
			>
				<span>All</span>
				<span class="view-tab__count">{totalTips}</span>
			</button>

			<button
				type="button"
				role="tab"
				id="tab-my-sheet"
				class="view-tab"
				class:view-tab--active={uiStore.viewMode === 'pinned'}
				aria-selected={uiStore.viewMode === 'pinned'}
				aria-controls="main-content"
				onclick={() => uiStore.setViewMode('pinned')}
			>
				<Star
					size={12}
					class={uiStore.viewMode === 'pinned' || pinnedStore.ids.length > 0
						? 'star-icon star-icon--filled'
						: 'star-icon'}
				/>
				<span>My Sheet</span>
				{#if pinnedStore.ids.length > 0}
					<span class="view-tab__count view-tab__count--active">{pinnedStore.ids.length}</span>
				{/if}
			</button>
		</div>

		<div class="header-utilities">
			{#if !pwaStore.isOnline}
				<div class="status-offline" role="status" aria-label="Offline Mode">
					<WifiOff size={13} />
					<span>Offline</span>
				</div>
			{/if}

			<button
				type="button"
				class="ui-btn ui-btn--ghost menu-trigger"
				onclick={() => (showAboutModal = true)}
				aria-label="Open menu: Print PDF, Install App, About and AI Disclosure"
				title="Menu"
			>
				<Menu size={16} />
				<span class="menu-trigger__label">Menu</span>
			</button>
		</div>
	</div>
</header>

{@render children()}

<footer class="site-footer">
	<div class="container footer-inner">
		<div class="footer-links">
			<span>
				By
				<a href="https://frstudios.co.ke" target="_blank" rel="noopener noreferrer">frstudios</a>
			</span>
			<span class="footer-dot" aria-hidden="true">·</span>
			<button type="button" class="footer-btn" onclick={() => (showAboutModal = true)}>
				About & AI Disclosure
			</button>
			<span class="footer-dot" aria-hidden="true">·</span>
			<a
				href="https://github.com/cntrvsy/sp404mk2cheatsheet"
				target="_blank"
				rel="noopener noreferrer"
			>
				GitHub
			</a>
			<span class="footer-dot" aria-hidden="true">·</span>
			<a
				href="https://github.com/cntrvsy/sp404mk2cheatsheet/blob/main/LICENSE"
				target="_blank"
				rel="noopener noreferrer"
			>
				MIT License
			</a>
		</div>
		<p class="footer-disclaimer">
			Roland and SP-404MKII are registered trademarks of Roland Corporation. Independent educational
			reference verified against the official Roland v5.50 Reference Manual.
		</p>
	</div>
</footer>

{#if pwaStore.showInstallModal}
	<div
		class="ui-modal-backdrop"
		onclick={(e) => {
			if (e.target === e.currentTarget) pwaStore.closeInstallModal();
		}}
		role="presentation"
	>
		<div
			class="ui-modal-box"
			role="dialog"
			tabindex="-1"
			aria-modal="true"
			aria-labelledby="pwa-modal-title"
		>
			<div class="ui-modal-header">
				<div>
					<h2 id="pwa-modal-title" class="ui-modal-title">Install Offline Companion</h2>
					<p class="ui-modal-subtitle">
						Standalone window · works offline · keeps pinned sheets locally
					</p>
				</div>
				<button
					type="button"
					class="ui-modal-close"
					onclick={() => pwaStore.closeInstallModal()}
					aria-label="Close install instructions"
				>
					<X size={18} />
				</button>
			</div>

			<div class="platform-list">
				<div class="platform-row">
					<div class="platform-row__title">
						<Laptop size={15} />
						<span>Desktop (Chrome, Edge, Brave)</span>
					</div>
					<p>
						Click the <strong>Install</strong> icon in the address bar, or use
						<strong>Install to Device</strong> below.
					</p>
				</div>

				<div class="platform-row">
					<div class="platform-row__title">
						<Smartphone size={15} />
						<span>iPhone & iPad (Safari)</span>
					</div>
					<p>
						Tap <strong>Share</strong>, then choose <strong>Add to Home Screen</strong>.
					</p>
				</div>

				<div class="platform-row">
					<div class="platform-row__title">
						<Radio size={15} />
						<span>Android (Chrome)</span>
					</div>
					<p>
						Tap the menu (⋮) and choose <strong>Install App</strong> or
						<strong>Add to Home screen</strong>.
					</p>
				</div>
			</div>

			<div class="ui-modal-actions">
				{#if pwaStore.canInstall}
					<button
						type="button"
						class="ui-btn ui-btn--primary"
						onclick={() => pwaStore.promptInstall()}
					>
						<Download size={14} />
						<span>Install to Device</span>
					</button>
				{/if}
				<button type="button" class="ui-btn" onclick={() => pwaStore.closeInstallModal()}>
					Done
				</button>
			</div>
		</div>
	</div>
{/if}

{#if showAboutModal}
	<div
		class="ui-modal-backdrop"
		onclick={(e) => {
			if (e.target === e.currentTarget) showAboutModal = false;
		}}
		role="presentation"
	>
		<div
			class="ui-modal-box"
			role="dialog"
			tabindex="-1"
			aria-modal="true"
			aria-labelledby="about-modal-title"
		>
			<div class="ui-modal-header">
				<div>
					<h2 id="about-modal-title" class="ui-modal-title">SP-404MKII Companion</h2>
					<p class="ui-modal-subtitle">
						{totalTips} verified shortcuts · Roland Reference Manual v5.50
					</p>
				</div>
				<button
					type="button"
					class="ui-modal-close"
					onclick={() => (showAboutModal = false)}
					aria-label="Close menu"
				>
					<X size={18} />
				</button>
			</div>

			<div class="about-body">
				<div class="about-actions">
					<button
						type="button"
						class="ui-btn"
						onclick={() => {
							showAboutModal = false;
							uiStore.openPrintModal();
						}}
					>
						<Printer size={15} />
						<span>Print / Save PDF</span>
					</button>

					{#if !pwaStore.isInstalled}
						<button
							type="button"
							class="ui-btn"
							onclick={() => {
								showAboutModal = false;
								pwaStore.promptInstall();
							}}
						>
							<Download size={15} />
							<span>Install Offline App</span>
						</button>
					{/if}
				</div>

				<p class="about-copy">
					1:1 hardware faceplate reference built for beatmakers and live sets, verified with
					verbatim citations against the official manual. Created by
					<a href="https://frstudios.co.ke" target="_blank" rel="noopener noreferrer">frstudios</a>.
				</p>

				<div class="disclosure-row">
					<a
						href="https://0rwx.com/"
						target="_blank"
						rel="noopener noreferrer"
						class="disclosure-badge"
						aria-label="0rwx Open AI Disclosure standard"
					>
						<img
							src={asset('AI-W-light.svg')}
							alt="0rwx AI Disclosure Badge"
							width="28"
							height="28"
						/>
					</a>
					<div class="disclosure-copy">
						<div class="disclosure-title-row">
							<span>AI Usage Disclosure</span>
							<a href="https://0rwx.com/" target="_blank" rel="noopener noreferrer">
								<span>0rwx.com</span>
								<ExternalLink size={11} />
							</a>
						</div>
						<p>
							Follows the <strong>0rwx</strong> open disclosure specification. AI assistants helped with
							architecture, PDF ingestion, and CI validation, paired with manual verification.
						</p>
					</div>
				</div>

				<div class="about-legal">
					<div class="about-legal__links">
						<a
							href="https://github.com/cntrvsy/sp404mk2cheatsheet"
							target="_blank"
							rel="noopener noreferrer"
						>
							GitHub
						</a>
						<span class="footer-dot" aria-hidden="true">·</span>
						<a
							href="https://github.com/cntrvsy/sp404mk2cheatsheet/blob/main/LICENSE"
							target="_blank"
							rel="noopener noreferrer"
						>
							MIT License
						</a>
					</div>
					<p>
						Roland and SP-404MKII are registered trademarks of Roland Corporation. Not affiliated
						with or endorsed by Roland.
					</p>
				</div>
			</div>
		</div>
	</div>
{/if}

<style>
	.skip-link:focus-visible {
		position: fixed;
		top: 0.75rem;
		left: 0.75rem;
		z-index: 9999;
		padding: 0.5rem 1rem;
		background: var(--accent-hover);
		color: #0f172a;
		font-weight: 700;
		border-radius: var(--radius-sm);
		text-decoration: none;
	}

	.site-header {
		position: sticky;
		top: 0;
		z-index: 40;
		background: rgba(13, 15, 19, 0.94);
		backdrop-filter: blur(10px);
		border-bottom: 1px solid var(--border-subtle);
		padding-block: 0.55rem;
	}

	.header-inner {
		display: flex;
		align-items: center;
		justify-content: space-between;
		gap: 0.75rem;
		min-height: 2.15rem;
	}

	.brand-group {
		display: inline-flex;
		align-items: center;
		gap: 0.45rem;
		text-decoration: none;
		color: var(--text-primary);
		flex-shrink: 0;
	}

	.brand-icon {
		display: block;
		border-radius: var(--radius-xs);
	}

	.brand-model {
		font-size: var(--text-md);
		font-weight: 800;
		letter-spacing: 0.02em;
	}

	.brand-version {
		font-size: var(--text-xs);
		font-weight: 600;
		color: var(--text-subtle);
		font-variant-numeric: tabular-nums;
	}

	/* Single-layer recessed tab switcher */
	.view-tablist {
		display: inline-flex;
		align-items: center;
		background: var(--bg-surface);
		border: 1px solid var(--border-subtle);
		border-radius: var(--radius-sm);
		padding: 0.16rem;
		gap: 0.16rem;
	}

	.view-tab {
		display: inline-flex;
		align-items: center;
		gap: 0.35rem;
		padding: 0.3rem 0.65rem;
		font-size: var(--text-sm);
		font-weight: 600;
		color: var(--text-muted);
		background: transparent;
		border: 0;
		border-radius: var(--radius-xs);
		cursor: pointer;
		line-height: 1;
		white-space: nowrap;
		transition:
			background-color 0.14s ease,
			color 0.14s ease;
	}

	.view-tab:hover {
		color: var(--text-primary);
	}

	.view-tab--active {
		background: var(--bg-elevated);
		color: var(--text-primary);
	}

	.view-tab__count {
		font-size: var(--text-xs);
		color: var(--text-subtle);
		font-variant-numeric: tabular-nums;
	}

	.view-tab__count--active {
		color: var(--accent-soft);
		font-weight: 700;
	}

	.header-utilities {
		display: flex;
		align-items: center;
		gap: 0.45rem;
		flex-shrink: 0;
	}

	.status-offline {
		display: inline-flex;
		align-items: center;
		gap: 0.3rem;
		font-size: var(--text-xs);
		font-weight: 600;
		color: var(--danger-text);
	}

	.menu-trigger {
		padding: 0.36rem 0.58rem;
	}

	/* Footer */
	.site-footer {
		margin-top: 2.5rem;
		border-top: 1px solid var(--border-subtle);
		padding-block: 1.25rem 1.5rem;
		font-size: var(--text-xs);
		color: var(--text-subtle);
	}

	.footer-inner {
		display: flex;
		flex-direction: column;
		align-items: center;
		text-align: center;
		gap: 0.45rem;
	}

	.footer-links {
		display: flex;
		flex-wrap: wrap;
		align-items: center;
		justify-content: center;
		gap: 0.4rem 0.6rem;
		color: var(--text-muted);
	}

	.footer-links a,
	.footer-btn {
		background: none;
		border: 0;
		padding: 0;
		font: inherit;
		color: var(--text-secondary);
		text-decoration: none;
		cursor: pointer;
		transition: color 0.14s ease;
	}

	.footer-links a:hover,
	.footer-btn:hover {
		color: var(--accent-hover);
		text-decoration: underline;
	}

	.footer-dot {
		color: var(--border-strong);
	}

	.footer-disclaimer {
		margin: 0;
		max-width: 65ch;
		line-height: 1.45;
	}

	/* Install Modal list rows (no nested boxes) */
	.platform-list {
		display: flex;
		flex-direction: column;
	}

	.platform-row {
		padding-block: 0.85rem;
		border-bottom: 1px solid var(--border-subtle);
	}

	.platform-row:last-child {
		border-bottom: 0;
		padding-bottom: 0;
	}

	.platform-row__title {
		display: inline-flex;
		align-items: center;
		gap: 0.45rem;
		font-size: var(--text-sm);
		font-weight: 700;
		color: var(--text-primary);
		margin-bottom: 0.2rem;
	}

	.platform-row p {
		margin: 0;
		font-size: var(--text-sm);
		color: var(--text-muted);
		line-height: 1.45;
	}

	/* About Modal */
	.about-body {
		display: flex;
		flex-direction: column;
		gap: 1.15rem;
		padding-top: 1.05rem;
	}

	.about-actions {
		display: grid;
		grid-template-columns: repeat(auto-fit, minmax(170px, 1fr));
		gap: 0.55rem;
	}

	.about-copy {
		margin: 0;
		font-size: var(--text-sm);
		line-height: 1.5;
		color: var(--text-muted);
	}

	.about-copy a {
		color: var(--text-primary);
		text-decoration: underline;
		text-underline-offset: 2px;
	}

	.about-copy a:hover {
		color: var(--accent-hover);
	}

	.disclosure-row {
		display: flex;
		align-items: flex-start;
		gap: 0.8rem;
		padding-top: 0.95rem;
		border-top: 1px solid var(--border-subtle);
	}

	.disclosure-badge {
		flex-shrink: 0;
		display: block;
		opacity: 0.9;
		transition: opacity 0.14s ease;
	}

	.disclosure-badge:hover {
		opacity: 1;
	}

	.disclosure-copy {
		display: flex;
		flex-direction: column;
		gap: 0.25rem;
	}

	.disclosure-title-row {
		display: flex;
		align-items: center;
		gap: 0.6rem;
		font-size: var(--text-sm);
		font-weight: 700;
		color: var(--text-primary);
	}

	.disclosure-title-row a {
		display: inline-flex;
		align-items: center;
		gap: 0.2rem;
		font-size: var(--text-xs);
		font-weight: 600;
		color: var(--accent-soft);
		text-decoration: none;
	}

	.disclosure-title-row a:hover {
		text-decoration: underline;
	}

	.disclosure-copy p {
		margin: 0;
		font-size: var(--text-xs);
		color: var(--text-muted);
		line-height: 1.45;
	}

	.about-legal {
		display: flex;
		flex-direction: column;
		gap: 0.35rem;
		padding-top: 0.85rem;
		border-top: 1px solid var(--border-subtle);
		font-size: var(--text-xs);
		color: var(--text-subtle);
	}

	.about-legal__links {
		display: flex;
		align-items: center;
		gap: 0.5rem;
	}

	.about-legal__links a {
		color: var(--text-secondary);
		text-decoration: none;
		font-weight: 600;
	}

	.about-legal__links a:hover {
		color: var(--accent-hover);
		text-decoration: underline;
	}

	.about-legal p {
		margin: 0;
		line-height: 1.4;
	}

	@media (max-width: 640px) {
		.brand-model,
		.menu-trigger__label {
			display: none;
		}

		.menu-trigger {
			padding: 0.38rem;
		}

		.view-tab {
			padding: 0.36rem 0.6rem;
			min-block-size: 2rem;
		}
	}

	@media (pointer: coarse) {
		.view-tab,
		.menu-trigger {
			min-block-size: 2.15rem;
		}
	}

	@media print {
		.site-header {
			display: none !important;
		}

		.site-footer {
			margin-top: 1.5rem;
			padding-block: 0.85rem;
			border-top: 1px solid #ccc;
			color: #333 !important;
		}

		.footer-links a,
		.footer-btn {
			color: #000 !important;
		}

		.footer-disclaimer {
			color: #666 !important;
		}
	}
</style>
