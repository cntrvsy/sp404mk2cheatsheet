<script lang="ts">
	import { tick } from 'svelte';
	import MiniSearch from 'minisearch';
	import rawTips from '#lib/data/tips.json';
	import rawAliases from '#lib/data/aliases.json';
	import {
		CATEGORIES,
		matchesTipButton,
		type Category,
		type Tip,
		type TipAliasesMap,
		type TipTier
	} from '#lib/types.js';
	import Faceplate from '#lib/components/Faceplate.svelte';
	import TipCard from '#lib/components/TipCard.svelte';
	import Keycap from '#lib/components/Keycap.svelte';
	import { pinnedStore } from '#lib/stores/pinned.svelte.js';
	import { uiStore } from '#lib/stores/ui.svelte.js';
	import { Star, Printer, SlidersHorizontal, Plus, X } from '@lucide/svelte';

	const tips = rawTips as Tip[];
	const aliasesMap = rawAliases as TipAliasesMap;

	interface IndexedTip extends Tip {
		aliasesText: string;
		comboText: string;
	}

	const miniSearch = new MiniSearch<IndexedTip>({
		fields: ['action', 'aliasesText', 'comboText', 'goal'],
		storeFields: ['id'],
		searchOptions: {
			combineWith: 'AND',
			boost: {
				action: 4,
				aliasesText: 3.5,
				comboText: 3,
				goal: 1
			},
			prefix: (term) => term.length >= 2,
			fuzzy: (term) => (term.length >= 4 ? 0.2 : false)
		}
	});

	miniSearch.addAll(
		tips.map((t) => ({
			...t,
			aliasesText: (aliasesMap[t.id] ?? []).join(' '),
			comboText: t.combo.join(' ')
		}))
	);

	let searchQuery = $state('');
	let selectedCategory = $state<Category | 'ALL'>('ALL');
	let selectedTier = $state<TipTier | 'ALL'>('ALL');
	let activeButtons = $state<string[]>([]);
	let selectedTipId = $state<string | null>(null);

	const isPinnedView = $derived(uiStore.viewMode === 'pinned');

	const selectedTip = $derived(
		selectedTipId ? (tips.find((t) => t.id === selectedTipId) ?? null) : null
	);

	const filteredTips = $derived.by(() => {
		let list = tips;

		// 1. Search query via MiniSearch (with relative score cutoff to suppress weak prose noise)
		const q = searchQuery.trim();
		if (q.length > 0) {
			const rawResults = miniSearch.search(q);
			const topScore = rawResults[0]?.score ?? 0;
			const results = rawResults.filter((r) => r.score >= topScore * 0.3);
			const matchedIds = new Map(results.map((r, index) => [r.id as string, index]));
			list = list
				.filter((t) => matchedIds.has(t.id))
				.sort((a, b) => (matchedIds.get(a.id) ?? 0) - (matchedIds.get(b.id) ?? 0));
		}

		// 2. Category filter
		if (selectedCategory !== 'ALL') {
			list = list.filter((t) => t.category === selectedCategory);
		}

		// 3. Tier filter (Essentials vs Deep Dive)
		if (selectedTier !== 'ALL') {
			list = list.filter((t) => t.tier === selectedTier);
		}

		// 4. Hardware Faceplate button filter (AND logic across selected buttons, sorted by fewest buttons first)
		if (activeButtons.length > 0) {
			list = list.filter((tip) =>
				activeButtons.every((selectedBtn) => matchesTipButton(tip.buttons, selectedBtn))
			);
			if (q.length === 0) {
				list = [...list].sort((a, b) => a.buttons.length - b.buttons.length);
			}
		}

		// 5. Pinned ("My Sheet") filter
		if (isPinnedView) {
			list = list.filter((t) => pinnedStore.has(t.id));
		}

		return list;
	});

	// In "My Sheet" view: when searching or filtering, also find matching unpinned tips from master library
	const availableUnpinnedTips = $derived.by(() => {
		if (!isPinnedView) return [];
		const q = searchQuery.trim();
		const isFiltering =
			q.length > 0 ||
			selectedCategory !== 'ALL' ||
			selectedTier !== 'ALL' ||
			activeButtons.length > 0;

		if (!isFiltering) return [];

		let list = tips.filter((t) => !pinnedStore.has(t.id));

		if (q.length > 0) {
			const rawResults = miniSearch.search(q);
			const topScore = rawResults[0]?.score ?? 0;
			const results = rawResults.filter((r) => r.score >= topScore * 0.3);
			const matchedIds = new Map(results.map((r, index) => [r.id as string, index]));
			list = list
				.filter((t) => matchedIds.has(t.id))
				.sort((a, b) => (matchedIds.get(a.id) ?? 0) - (matchedIds.get(b.id) ?? 0));
		}

		if (selectedCategory !== 'ALL') {
			list = list.filter((t) => t.category === selectedCategory);
		}

		if (selectedTier !== 'ALL') {
			list = list.filter((t) => t.tier === selectedTier);
		}

		if (activeButtons.length > 0) {
			list = list.filter((tip) =>
				activeButtons.every((selectedBtn) => matchesTipButton(tip.buttons, selectedBtn))
			);
			if (q.length === 0) {
				list = [...list].sort((a, b) => a.buttons.length - b.buttons.length);
			}
		}

		return list;
	});

	const starterEssentialsIds = tips
		.filter((t) => t.tier === 'essential')
		.slice(0, 12)
		.map((t) => t.id);
	const starterChopIds = tips.filter((t) => t.category === 'Sample Edit & Chop').map((t) => t.id);
	const starterFxIds = tips
		.filter((t) => t.category === 'FX & Routing')
		.slice(0, 8)
		.map((t) => t.id);

	function addStarterPack(type: 'essentials' | 'chop' | 'fx') {
		const map = {
			essentials: starterEssentialsIds,
			chop: starterChopIds,
			fx: starterFxIds
		};
		pinnedStore.addMany(map[type]);
	}

	function handleWindowKeydown(event: KeyboardEvent) {
		if (event.key === 'Escape' && uiStore.showPrintModal) {
			uiStore.closePrintModal();
		}
	}

	const isGroupedByCategory = $derived(
		selectedCategory === 'ALL' &&
			searchQuery.trim().length === 0 &&
			activeButtons.length === 0 &&
			!isPinnedView
	);

	const groupedSections = $derived.by(() => {
		return CATEGORIES.map((category) => ({
			category,
			items: filteredTips.filter((t) => t.category === category)
		})).filter((group) => group.items.length > 0);
	});

	function toggleHardwareButton(btnId: string) {
		selectedTipId = null;
		if (activeButtons.includes(btnId)) {
			activeButtons = activeButtons.filter((b) => b !== btnId);
		} else {
			activeButtons = [...activeButtons, btnId];
		}
	}

	function toggleSelectTip(tipId: string) {
		if (selectedTipId === tipId) {
			selectedTipId = null;
		} else {
			selectedTipId = tipId;
			uiStore.showFaceplate = true;
		}
	}

	function clearAllFilters() {
		searchQuery = '';
		selectedCategory = 'ALL';
		selectedTier = 'ALL';
		activeButtons = [];
		selectedTipId = null;
		uiStore.setViewMode('all');
	}

	async function printMySheet() {
		uiStore.closePrintModal();
		uiStore.setViewMode('pinned');
		searchQuery = '';
		activeButtons = [];
		selectedCategory = 'ALL';
		selectedTier = 'ALL';
		await tick();
		executePrint();
	}

	async function printCurrentView() {
		uiStore.closePrintModal();
		await tick();
		executePrint();
	}

	function executePrint() {
		if (typeof window !== 'undefined') {
			window.print();
		}
	}

	function handleClearPinned() {
		if (typeof window !== 'undefined' && pinnedStore.ids.length > 0) {
			const ok = window.confirm(
				`Remove all ${pinnedStore.ids.length} shortcuts from your custom sheet?`
			);
			if (ok) {
				pinnedStore.clear();
			}
		}
	}

	const hasActiveFilters = $derived(
		searchQuery.trim().length > 0 ||
			selectedCategory !== 'ALL' ||
			selectedTier !== 'ALL' ||
			activeButtons.length > 0 ||
			isPinnedView
	);
</script>

<svelte:window onkeydown={handleWindowKeydown} />

<main id="main-content" class="container main-layout" tabindex="-1">
	<!-- Search & Filter Bar -->
	<search class="search-panel" aria-label="Filter shortcuts by intent, category, or button">
		<div class="search-input-row">
			<label for="shortcut-search" class="visually-hidden">
				Search shortcuts by goal, button, or community slang
			</label>
			<input
				id="shortcut-search"
				type="search"
				placeholder={isPinnedView
					? "Search to filter or add to your sheet (e.g. 'stems', 'resample')..."
					: "Search shortcuts (e.g. 'stems', 'choke', 'one shot', 'tr-rec')..."}
				bind:value={searchQuery}
				autocomplete="off"
			/>

			<div class="tier-segmented" role="group" aria-label="Filter by shortcut depth">
				<button
					type="button"
					class="tier-seg-btn"
					class:tier-seg-btn--active={selectedTier === 'ALL'}
					aria-pressed={selectedTier === 'ALL'}
					onclick={() => (selectedTier = 'ALL')}
				>
					All
				</button>
				<button
					type="button"
					class="tier-seg-btn"
					class:tier-seg-btn--active={selectedTier === 'essential'}
					aria-pressed={selectedTier === 'essential'}
					onclick={() => (selectedTier = 'essential')}
				>
					Essentials
				</button>
				<button
					type="button"
					class="tier-seg-btn"
					class:tier-seg-btn--active={selectedTier === 'deep-dive'}
					aria-pressed={selectedTier === 'deep-dive'}
					onclick={() => (selectedTier = 'deep-dive')}
				>
					Deep Dive
				</button>
			</div>

			{#if hasActiveFilters && !isPinnedView}
				<button type="button" class="ui-btn ui-btn--ghost reset-btn" onclick={clearAllFilters}>
					Reset
				</button>
			{/if}

			<button
				type="button"
				class="ui-btn faceplate-toggle-btn"
				class:faceplate-toggle-btn--active={uiStore.showFaceplate}
				onclick={() => uiStore.toggleFaceplate()}
				aria-pressed={uiStore.showFaceplate}
				aria-label={uiStore.showFaceplate ? 'Hide hardware faceplate' : 'Show hardware faceplate'}
			>
				<SlidersHorizontal size={14} />
				<span class="faceplate-toggle-label">
					{uiStore.showFaceplate ? 'Hide Panel' : 'Panel'}
				</span>
			</button>
		</div>

		<div class="category-bar-wrap">
			<div class="category-bar" role="group" aria-label="Filter by workflow category">
				<button
					type="button"
					class="cat-pill"
					class:cat-pill--active={selectedCategory === 'ALL'}
					aria-pressed={selectedCategory === 'ALL'}
					onclick={() => (selectedCategory = 'ALL')}
				>
					All
				</button>
				{#each CATEGORIES as cat (cat)}
					<button
						type="button"
						class="cat-pill"
						class:cat-pill--active={selectedCategory === cat}
						aria-pressed={selectedCategory === cat}
						onclick={() => (selectedCategory = selectedCategory === cat ? 'ALL' : cat)}
					>
						{cat}
					</button>
				{/each}
			</div>
		</div>

		{#if activeButtons.length > 0}
			<div class="active-hw-bar">
				<span class="active-hw-bar__label">Buttons:</span>
				<div class="active-hw-bar__chips">
					{#each activeButtons as btn (btn)}
						<Keycap label="{btn} ✕" active={true} onclick={() => toggleHardwareButton(btn)} />
					{/each}
				</div>
				<button type="button" class="clear-hw-link" onclick={() => (activeButtons = [])}>
					Clear
				</button>
			</div>
		{/if}
	</search>

	<!-- Dedicated Print-Only Sheet Header -->
	<div class="print-sheet-header" aria-hidden="true">
		<h1 class="print-sheet-header__title">
			{#if isPinnedView}
				ROLAND SP-404MKII — CUSTOM STUDIO CHEAT SHEET
			{:else if selectedCategory !== 'ALL'}
				ROLAND SP-404MKII — {selectedCategory} CHEAT SHEET
			{:else}
				ROLAND SP-404MKII — MASTER WORKFLOW CHEAT SHEET
			{/if}
		</h1>
		<div class="print-sheet-header__meta">
			<span>Firmware v5.50</span>
			<span>•</span>
			<span>{filteredTips.length} Shortcuts</span>
			<span>•</span>
			<span>Verified Roland Hardware Spec</span>
			<span>•</span>
			<span>frstudios.co.ke</span>
		</div>
	</div>

	<!-- Dedicated Studio Paper Quick Reference Table (Print Only) -->
	<div class="print-sheet-table" aria-hidden="true">
		<table class="studio-paper-table">
			<thead>
				<tr>
					<th scope="col" class="paper-col-combo">Hardware Keys</th>
					<th scope="col" class="paper-col-action">Action & Purpose</th>
					<th scope="col" class="paper-col-note">Hardware Note / Caveat</th>
				</tr>
			</thead>
			<tbody>
				{#each filteredTips as tip (tip.id)}
					<tr>
						<td class="paper-cell-combo">
							<span class="paper-combo-text">{tip.combo.join(' + ')}</span>
						</td>
						<td class="paper-cell-action">
							<div class="paper-action-title">{tip.action}</div>
							<div class="paper-action-goal">{tip.goal}</div>
						</td>
						<td class="paper-cell-note">
							{#if tip.caveat}
								<div class="paper-note-text">
									<strong>NOTE:</strong>
									{tip.caveat}
								</div>
							{:else}
								<span class="paper-note-empty">—</span>
							{/if}
						</td>
					</tr>
				{/each}
			</tbody>
		</table>
	</div>

	<!-- Workspace Split: Interactive Faceplate + Shortcut Cards (Web View) -->
	<div class="workspace" class:workspace--with-panel={uiStore.showFaceplate}>
		{#if uiStore.showFaceplate}
			<aside class="workspace__panel" aria-label="SP-404MKII Hardware Controller Filter">
				<Faceplate
					{activeButtons}
					{selectedTip}
					matchCount={filteredTips.length}
					onToggleButton={toggleHardwareButton}
					onClearButtons={() => (activeButtons = [])}
					onClearSelectedTip={() => (selectedTipId = null)}
				/>
				<div class="mobile-panel-bar">
					<a href="#results-heading" class="mobile-jump-link">
						View {filteredTips.length}
						{filteredTips.length === 1 ? 'Shortcut' : 'Shortcuts'} ↓
					</a>
					<button
						type="button"
						class="mobile-hide-btn"
						onclick={() => (uiStore.showFaceplate = false)}
					>
						Hide Faceplate
					</button>
				</div>
			</aside>
		{/if}

		<section class="workspace__results" aria-labelledby="results-heading">
			<div class="results-header">
				<h2 id="results-heading" class="results-title">
					{#if isPinnedView}
						My Sheet · {pinnedStore.ids.length} pinned
					{:else if selectedCategory !== 'ALL'}
						{selectedCategory} · {filteredTips.length}
					{:else if hasActiveFilters}
						{filteredTips.length} matching
					{:else}
						All Workflows
					{/if}
				</h2>

				{#if isPinnedView}
					<div class="results-header__controls">
						<button
							type="button"
							class="ui-btn ui-btn--primary"
							disabled={pinnedStore.ids.length === 0}
							onclick={executePrint}
						>
							<Printer size={14} />
							<span>Print PDF</span>
						</button>

						{#if pinnedStore.ids.length > 0}
							<button type="button" class="ui-btn ui-btn--danger" onclick={handleClearPinned}>
								Clear
							</button>
						{/if}
					</div>
				{/if}
			</div>

			{#if filteredTips.length === 0}
				{#if isPinnedView && availableUnpinnedTips.length > 0}
					<p class="empty-pinned-notice">
						No pinned shortcuts match — showing {availableUnpinnedTips.length} matches from the master
						library below. Click the star on any card to pin it.
					</p>
				{:else if isPinnedView && pinnedStore.ids.length === 0}
					<div class="empty-state">
						<h3>Your sheet is empty</h3>
						<p>Search above to add shortcuts, or load a starter kit:</p>
						<div class="starter-kits-row">
							<button type="button" class="ui-btn" onclick={() => addStarterPack('essentials')}>
								<Plus size={14} />
								<span>Essentials ({starterEssentialsIds.length})</span>
							</button>
							<button type="button" class="ui-btn" onclick={() => addStarterPack('chop')}>
								<Plus size={14} />
								<span>Sample Edit & Chop ({starterChopIds.length})</span>
							</button>
							<button type="button" class="ui-btn" onclick={() => addStarterPack('fx')}>
								<Plus size={14} />
								<span>FX & Routing ({starterFxIds.length})</span>
							</button>
						</div>
					</div>
				{:else}
					<div class="empty-state">
						<h3>No matching shortcuts</h3>
						<p>Remove a selected button or broaden your search term.</p>
						<button type="button" class="ui-btn" onclick={clearAllFilters}>Reset Filters</button>
					</div>
				{/if}
			{:else if isGroupedByCategory}
				<div class="category-sections">
					{#each groupedSections as section (section.category)}
						<section class="category-group" aria-labelledby="cat-{section.category}">
							<div class="category-group__header">
								<h3 id="cat-{section.category}" class="category-group__title">
									{section.category}
								</h3>
								<span class="category-group__count">{section.items.length}</span>
							</div>
							<ul class="tips-grid" role="list">
								{#each section.items as tip (tip.id)}
									<li>
										<TipCard
											{tip}
											isPinned={pinnedStore.has(tip.id)}
											isSelected={selectedTipId === tip.id}
											{activeButtons}
											hideCategoryBadge={true}
											onTogglePin={(id) => pinnedStore.toggle(id)}
											onSelectTip={toggleSelectTip}
											onSelectCategory={(cat) => {
												selectedCategory = selectedCategory === cat ? 'ALL' : cat;
											}}
										/>
									</li>
								{/each}
							</ul>
						</section>
					{/each}
				</div>
			{:else}
				<ul class="tips-grid" role="list">
					{#each filteredTips as tip (tip.id)}
						<li>
							<TipCard
								{tip}
								isPinned={pinnedStore.has(tip.id)}
								isSelected={selectedTipId === tip.id}
								{activeButtons}
								hideCategoryBadge={selectedCategory !== 'ALL'}
								onTogglePin={(id) => pinnedStore.toggle(id)}
								onSelectTip={toggleSelectTip}
								onSelectCategory={(cat) => {
									selectedCategory = selectedCategory === cat ? 'ALL' : cat;
								}}
							/>
						</li>
					{/each}
				</ul>
			{/if}

			{#if isPinnedView && availableUnpinnedTips.length > 0}
				<section class="unpinned-section" aria-label="Available shortcuts from master library">
					<h3 class="unpinned-title">
						Available in Master Library ({availableUnpinnedTips.length})
					</h3>

					<ul class="tips-grid" role="list">
						{#each availableUnpinnedTips as tip (tip.id)}
							<li>
								<TipCard
									{tip}
									isPinned={pinnedStore.has(tip.id)}
									isSelected={selectedTipId === tip.id}
									{activeButtons}
									hideCategoryBadge={false}
									onTogglePin={(id) => pinnedStore.toggle(id)}
									onSelectTip={toggleSelectTip}
									onSelectCategory={(cat) => {
										selectedCategory = selectedCategory === cat ? 'ALL' : cat;
									}}
								/>
							</li>
						{/each}
					</ul>
				</section>
			{/if}
		</section>
	</div>
</main>

{#if uiStore.showPrintModal}
	<div
		class="ui-modal-backdrop"
		onclick={(e) => {
			if (e.target === e.currentTarget) uiStore.closePrintModal();
		}}
		role="presentation"
	>
		<div
			class="ui-modal-box print-modal-box"
			role="dialog"
			tabindex="-1"
			aria-modal="true"
			aria-labelledby="print-modal-title"
		>
			<div class="ui-modal-header">
				<div>
					<h2 id="print-modal-title" class="ui-modal-title">Print / Export PDF</h2>
					<p class="ui-modal-subtitle">
						{pinnedStore.ids.length} shortcuts pinned in My Sheet
					</p>
				</div>
				<button
					type="button"
					class="ui-modal-close"
					onclick={() => uiStore.closePrintModal()}
					aria-label="Close print dialog"
				>
					<X size={18} />
				</button>
			</div>

			<div class="print-modal-options">
				<button
					type="button"
					class="ui-btn ui-btn--primary print-choice-btn"
					onclick={printMySheet}
				>
					<Star size={15} class="star-icon--filled" />
					<span>Print My Sheet ({pinnedStore.ids.length})</span>
				</button>

				<button type="button" class="ui-btn print-choice-btn" onclick={printCurrentView}>
					<Printer size={15} />
					<span>Print Current View ({filteredTips.length})</span>
				</button>
			</div>

			<div class="ui-modal-actions">
				<button
					type="button"
					class="ui-btn ui-btn--ghost"
					onclick={() => uiStore.closePrintModal()}
				>
					Cancel
				</button>
			</div>
		</div>
	</div>
{/if}

<style>
	.main-layout {
		padding-block: 0.9rem 2rem;
	}

	/* Borderless, compact search & filter strip */
	.search-panel {
		display: flex;
		flex-direction: column;
		gap: 0.55rem;
		margin-bottom: 1rem;
		padding-bottom: 0.85rem;
		border-bottom: 1px solid var(--border-subtle);
	}

	.search-input-row {
		display: flex;
		flex-wrap: wrap;
		align-items: center;
		gap: 0.5rem;
	}

	#shortcut-search {
		flex: 1 1 240px;
		min-inline-size: 0;
		height: 2.25rem;
		padding: 0 0.8rem;
		font-size: var(--text-base);
		background: var(--bg-surface);
		color: var(--text-primary);
		border: 1px solid var(--border-default);
		border-radius: var(--radius-sm);
	}

	#shortcut-search::placeholder {
		color: var(--text-subtle);
	}

	#shortcut-search:focus {
		border-color: var(--accent-hover);
		outline: none;
	}

	.tier-segmented {
		display: inline-flex;
		align-items: center;
		background: var(--bg-surface);
		border: 1px solid var(--border-subtle);
		border-radius: var(--radius-sm);
		padding: 0.14rem;
		gap: 0.14rem;
		flex-shrink: 0;
	}

	.tier-seg-btn {
		padding: 0.34rem 0.62rem;
		font-size: var(--text-xs);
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

	.tier-seg-btn:hover {
		color: var(--text-primary);
	}

	.tier-seg-btn--active {
		background: var(--bg-elevated);
		color: var(--text-primary);
	}

	.reset-btn {
		height: 2.25rem;
		padding-inline: 0.65rem;
	}

	.faceplate-toggle-btn {
		height: 2.25rem;
		flex-shrink: 0;
	}

	.faceplate-toggle-btn--active {
		background: var(--accent-tint);
		border-color: var(--accent-border);
		color: var(--accent-soft);
	}

	.category-bar-wrap {
		position: relative;
	}

	.category-bar {
		display: flex;
		flex-wrap: wrap;
		align-items: center;
		gap: 0.35rem;
	}

	.cat-pill {
		padding: 0.28rem 0.6rem;
		font-size: var(--text-xs);
		font-weight: 600;
		color: var(--text-muted);
		background: transparent;
		border: 1px solid transparent;
		border-radius: var(--radius-xs);
		cursor: pointer;
		white-space: nowrap;
		transition:
			background-color 0.14s ease,
			border-color 0.14s ease,
			color 0.14s ease;
	}

	.cat-pill:hover {
		color: var(--text-primary);
		background: var(--bg-elevated);
	}

	.cat-pill--active {
		color: var(--text-primary);
		background: var(--bg-elevated);
		border-color: var(--border-default);
	}

	.active-hw-bar {
		display: flex;
		flex-wrap: wrap;
		align-items: center;
		gap: 0.45rem;
		padding-top: 0.2rem;
	}

	.active-hw-bar__label {
		font-size: var(--text-xs);
		font-weight: 600;
		color: var(--text-subtle);
	}

	.active-hw-bar__chips {
		display: flex;
		flex-wrap: wrap;
		gap: 0.35rem;
	}

	.clear-hw-link {
		background: none;
		border: 0;
		padding: 0.2rem 0.4rem;
		font-size: var(--text-xs);
		font-weight: 600;
		color: var(--text-muted);
		cursor: pointer;
		text-decoration: underline;
		text-underline-offset: 2px;
	}

	.clear-hw-link:hover {
		color: var(--accent-hover);
	}

	/* Split Workspace */
	.workspace {
		display: grid;
		grid-template-columns: 1fr;
		gap: 1.25rem;
		align-items: start;
	}

	.workspace__panel {
		min-inline-size: 0;
	}

	.workspace__results {
		min-inline-size: 0;
	}

	.mobile-panel-bar {
		display: flex;
		align-items: center;
		justify-content: space-between;
		gap: 0.5rem;
		margin-top: 0.6rem;
		padding-inline: 0.15rem;
	}

	.mobile-jump-link {
		font-size: var(--text-sm);
		font-weight: 600;
		color: var(--accent-soft);
		text-decoration: none;
	}

	.mobile-hide-btn {
		background: none;
		border: 0;
		padding: 0.2rem 0.4rem;
		font-size: var(--text-xs);
		font-weight: 600;
		color: var(--text-muted);
		cursor: pointer;
	}

	@media (min-width: 860px) {
		.workspace--with-panel {
			grid-template-columns: minmax(320px, 410px) 1fr;
			gap: 1.5rem;
		}

		.workspace__panel {
			position: sticky;
			top: 3.9rem;
			max-height: calc(100dvh - 4.75rem);
			overflow-y: auto;
			scrollbar-width: thin;
		}

		.mobile-panel-bar {
			display: none;
		}
	}

	/* Results Header */
	.results-header {
		display: flex;
		flex-wrap: wrap;
		align-items: center;
		justify-content: space-between;
		gap: 0.6rem;
		margin-bottom: 0.85rem;
	}

	.results-title {
		margin: 0;
		font-size: var(--text-sm);
		font-weight: 700;
		letter-spacing: 0.04em;
		text-transform: uppercase;
		color: var(--text-subtle);
	}

	.results-header__controls {
		display: flex;
		align-items: center;
		gap: 0.45rem;
	}

	/* Grouped Category Sections */
	.category-sections {
		display: flex;
		flex-direction: column;
		gap: 1.5rem;
	}

	.category-group__header {
		display: flex;
		align-items: baseline;
		justify-content: space-between;
		gap: 0.5rem;
		padding-bottom: 0.35rem;
		margin-bottom: 0.65rem;
		border-bottom: 1px solid var(--border-subtle);
	}

	.category-group__title {
		margin: 0;
		font-size: var(--text-sm);
		font-weight: 700;
		color: var(--text-secondary);
	}

	.category-group__count {
		font-size: var(--text-xs);
		color: var(--text-subtle);
		font-variant-numeric: tabular-nums;
	}

	.tips-grid {
		list-style: none;
		margin: 0;
		padding: 0;
		display: grid;
		grid-template-columns: repeat(auto-fill, minmax(min(100%, 290px), 1fr));
		gap: 0.7rem;
	}

	/* Empty & Unpinned States */
	.empty-state {
		text-align: center;
		padding: 2rem 1.25rem;
		background: var(--bg-surface);
		border: 1px dashed var(--border-default);
		border-radius: var(--radius-md);
	}

	.empty-state h3 {
		margin: 0 0 0.35rem;
		font-size: var(--text-md);
		color: var(--text-primary);
	}

	.empty-state p {
		margin: 0 auto 1rem;
		max-width: 42ch;
		font-size: var(--text-sm);
		color: var(--text-muted);
	}

	.starter-kits-row {
		display: flex;
		flex-wrap: wrap;
		align-items: center;
		justify-content: center;
		gap: 0.5rem;
	}

	.empty-pinned-notice {
		margin: 0 0 1rem;
		padding: 0.65rem 0.85rem;
		font-size: var(--text-sm);
		color: var(--text-muted);
		background: var(--bg-surface);
		border-inline-start: 2px solid var(--border-strong);
		border-radius: var(--radius-xs);
	}

	.unpinned-section {
		margin-top: 1.75rem;
		padding-top: 1.15rem;
		border-top: 1px dashed var(--border-default);
	}

	.unpinned-title {
		margin: 0 0 0.75rem;
		font-size: var(--text-sm);
		font-weight: 700;
		color: var(--text-secondary);
	}

	/* Print Choice Modal */
	.print-modal-box {
		max-width: 430px;
	}

	.print-modal-options {
		display: flex;
		flex-direction: column;
		gap: 0.55rem;
		margin-top: 1rem;
	}

	.print-choice-btn {
		justify-content: flex-start;
		padding: 0.65rem 0.9rem;
	}

	/* Mobile refinements */
	@media (max-width: 640px) {
		.category-bar-wrap::after {
			content: '';
			position: absolute;
			top: 0;
			right: 0;
			bottom: 0;
			width: 1.75rem;
			background: linear-gradient(to left, var(--bg-canvas), transparent);
			pointer-events: none;
		}

		.category-bar {
			flex-wrap: nowrap;
			overflow-x: auto;
			padding-right: 1.5rem;
			scrollbar-width: none;
		}

		.category-bar::-webkit-scrollbar {
			display: none;
		}

		.faceplate-toggle-label {
			display: none;
		}

		.faceplate-toggle-btn {
			width: 2.25rem;
			padding: 0;
		}
	}

	@media (pointer: coarse) {
		.cat-pill,
		.tier-seg-btn {
			min-block-size: 2rem;
		}

		.reset-btn,
		.clear-hw-link,
		.mobile-hide-btn {
			min-block-size: 2.15rem;
		}
	}

	/* Print & Paper Studio Sheet Styles */
	.print-sheet-header,
	.print-sheet-table {
		display: none;
	}

	@media print {
		.search-panel,
		.workspace,
		.results-header,
		.empty-state,
		.empty-pinned-notice,
		.unpinned-section {
			display: none !important;
		}

		.print-sheet-header {
			display: block !important;
			padding-bottom: 0.6rem;
			margin-bottom: 0.8rem;
			border-bottom: 2px solid #000;
		}

		.print-sheet-header__title {
			font-size: 1.2rem;
			font-weight: 900;
			color: #000;
			text-transform: uppercase;
			letter-spacing: -0.01em;
			margin-bottom: 0.2rem;
		}

		.print-sheet-header__meta {
			display: flex;
			gap: 0.5rem;
			font-size: 0.76rem;
			color: #333;
		}

		.print-sheet-table {
			display: block !important;
			width: 100% !important;
		}

		.studio-paper-table {
			width: 100% !important;
			border-collapse: collapse !important;
			font-size: 0.74rem !important;
			color: #000 !important;
			line-height: 1.35 !important;
		}

		.studio-paper-table th {
			background: #e2e8f0 !important;
			color: #0f172a !important;
			font-weight: 800 !important;
			text-transform: uppercase !important;
			font-size: 0.68rem !important;
			letter-spacing: 0.04em !important;
			padding: 0.35rem 0.5rem !important;
			border: 1px solid #94a3b8 !important;
			text-align: left !important;
		}

		.studio-paper-table td {
			padding: 0.38rem 0.5rem !important;
			border: 1px solid #cbd5e1 !important;
			vertical-align: top !important;
		}

		.studio-paper-table tr {
			break-inside: avoid !important;
			page-break-inside: avoid !important;
		}

		.studio-paper-table tr:nth-child(even) {
			background: #f8fafc !important;
		}

		.paper-col-combo {
			width: 25% !important;
		}

		.paper-col-action {
			width: 45% !important;
		}

		.paper-col-note {
			width: 30% !important;
		}

		.paper-combo-text {
			font-family: var(--font-mono) !important;
			font-weight: 800 !important;
			font-size: 0.76rem !important;
			color: #000 !important;
			display: inline-block !important;
		}

		.paper-action-title {
			font-weight: 700 !important;
			color: #000 !important;
			margin-bottom: 0.1rem !important;
		}

		.paper-action-goal {
			color: #334155 !important;
			font-size: 0.72rem !important;
		}

		.paper-note-text {
			font-size: 0.7rem !important;
			color: #451a03 !important;
			background: #fffbeb !important;
			padding: 0.15rem 0.35rem !important;
			border-radius: 0.2rem !important;
			border-left: 2px solid #b45309 !important;
		}

		.paper-note-empty {
			color: #94a3b8 !important;
		}
	}
</style>
