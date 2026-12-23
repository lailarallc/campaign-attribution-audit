<script>
	// Copy is verbatim from docs/verdict-branches.md (pre-registered 2026-10-22); every {slot}
	// comes from src/lib/site.json, built from data/results.json by scripts/build_site_data.py.
	import { onMount } from 'svelte';

	import site from '$lib/site.json';

	const RULES = ['last_click', 'first_click', 'linear', 'position_based'];
	// 2027 chart colors: navy, green, sky blue, berry. Each rule also has its own marker shape, so
	// no reading depends on color alone. Sky is a light fill and carries a dark outline.
	const RULE_COLOR = { last_click: '#1f2e7a', first_click: '#3a8fd0', linear: '#00775a', position_based: '#b04468' };
	const RULE_STROKE = { last_click: '#f5f3ee', first_click: '#012139', linear: '#f5f3ee', position_based: '#f5f3ee' };
	const RULE_SHORT = { last_click: 'Last', first_click: 'First', linear: 'Linear', position_based: 'Position' };
	// Marker outline for a rule, centered on (x, y): circle, square, diamond, triangle.
	const markerPath = (rule, x, y, r = 6) => {
		if (rule === 'last_click') return `M${x - r},${y}a${r},${r} 0 1,0 ${2 * r},0a${r},${r} 0 1,0 ${-2 * r},0Z`;
		if (rule === 'first_click') { const h = r * 0.9; return `M${x - h},${y - h}h${2 * h}v${2 * h}h${-2 * h}Z`; }
		if (rule === 'linear') { const h = r * 1.2; return `M${x},${y - h}L${x + h},${y}L${x},${y + h}L${x - h},${y}Z`; }
		const h = r * 1.15;
		return `M${x},${y - h}L${x + h},${y + h * 0.85}L${x - h},${y + h * 0.85}Z`;
	};

	const usd = (v) => '$' + Math.round(v).toLocaleString('en-US');
	const usdK = (v) => (v >= 1000 ? '$' + (v / 1000).toFixed(1) + 'K' : usd(v));
	const pct = (v, d = 0) => (v * 100).toFixed(d) + '%';
	const x2 = (v) => v.toFixed(2) + '×';

	const paid = site.campaigns;

	// Column names, used for the header row and, on phones, as each stacked cell's label.
	const campaignCols = ['Campaign', 'Platform', 'Spend', ...RULES.map((r) => site.rule_labels[r]), 'Rank range', 'Reading'];
	const hygieneCols = ['Class', 'Defect', 'Seeded at', 'Instances', 'Revenue touched', 'Spend on it', 'Documented case'];
	const clickCols = ['Campaign', 'Platform clicks', 'GA4 sessions matched', 'Gap', 'Untraced spend'];
	const X = site.X;
	const lastTop = site.tops.last_click[0];
	const dissent = RULES.filter((r) => r !== 'last_click' && site.tops[r][0] !== lastTop);
	const agree = RULES.filter((r) => r !== 'last_click' && site.tops[r][0] === lastTop);

	// ---- bump chart geometry (rank by rule) ----
	const B = { w: 860, rowH: 30, top: 44, left: 230, right: 230 };
	const bumpH = B.top + paid.length * B.rowH + 10;
	const colX = (i) => B.left + (i * (B.w - B.left - B.right)) / (RULES.length - 1);
	const rowY = (rank) => B.top + (rank - 0.5) * B.rowH;
	const isMover = (c) => c.rank_hi - c.rank_lo >= 2;

	// ---- ROAS range chart geometry ----
	const maxRoas = Math.ceil(Math.max(...paid.map((c) => c.roas_hi)));
	// Two layouts of the same chart: wide puts the name beside the bar, phone puts it above.
	const RG_WIDE = { w: 860, rowH: 34, top: 36, left: 250, right: 64, stacked: false };
	const RG_PHONE = { w: 340, rowH: 50, top: 8, left: 44, right: 44, stacked: true };
	const roasHeight = (g) => g.top + paid.length * g.rowH + 30;
	const roasX = (g, v) => g.left + (v / maxRoas) * (g.w - g.left - g.right);
	// A zero low end ranks widest, as in attribute.py's ratio().
	const spread = (c) => (c.roas_lo ? c.roas_hi / c.roas_lo : Infinity);
	const byRoas = [...paid].sort((a, b) => spread(b) - spread(a));
	const byLastClick = [...paid].sort((a, b) => a.ranks.last_click - b.ranks.last_click);
	const ticks = Array.from({ length: maxRoas + 1 }, (_, i) => i);

	const totalUntraced = paid.reduce((a, c) => a + c.untraced, 0);

	// The two long tables start open and fold shut on phones, where each row stacks into a block of
	// labeled lines and the pair would add several screens of scrolling.
	let tablesOpen = $state(true);
	onMount(() => {
		if (window.matchMedia('(max-width: 640px)').matches) tablesOpen = false;
	});

	// ---- budget: pick a rule, see where the money would move ----
	// site.budget holds each campaign's change at a full move, built and tested in
	// scripts/build_site_data.py. The slider only scales those figures.
	const budget = site.budget;
	let rule = $state('last_click');
	let movePct = $state(50);
	const share = $derived(movePct / 100);
	const otherRules = $derived(RULES.filter((r) => r !== rule));
	// Bars share one scale across all four rules, so switching the rule compares like with like.
	const maxDelta = Math.max(...RULES.flatMap((r) => Object.values(budget.rules[r].delta).map(Math.abs)));
	const budgetRows = $derived(
		paid
			.map((c) => {
				const full = budget.rules[rule].delta[c.id];
				const opposite = RULES.filter((r) => r !== rule && budget.rules[r].delta[c.id] * full < 0);
				return { id: c.id, name: c.name, spend: c.spend, change: full * share, opposite };
			})
			.sort((a, b) => b.change - a.change || a.name.localeCompare(b.name))
	);
	const flipNames = paid.filter((c) => budget.flips.includes(c.id)).map((c) => c.name);
	// Signed dollars. Math.round can return negative zero, which must still print as $0.
	const signed = (v) => {
		const n = Math.round(v);
		return n > 0 ? '+' + usd(n) : n < 0 ? '−' + usd(-n) : '$0';
	};

</script>

<svelte:head>
	<title>Campaign Math | Lailara LLC</title>
</svelte:head>

<div class="lailara-container">
	<!-- ============ VERDICT ============ -->
	<section class="verdict ll-column" aria-labelledby="verdict-h">
		<p class="eyebrow">Campaign Math · Quellwood Provisions · {site.quarter_label}</p>
		<h1 id="verdict-h" class="lead">
			<span class="ll-headline-number">{usd(site.lead.U)}</span>
			<span class="lead-rest">of this quarter's {usd(site.lead.S)} in paid spend bought clicks that Quellwood's analytics can't tie back to the campaign that paid for them.</span>
		</h1>
		<p class="counted">
			<span class="tag">Counted</span> from each campaign's spend, its platform clicks and the GA4 sessions that carry
			its name. <a href="#untraced">See the working</a>.
		</p>
		<p class="mine">
			I worked out each campaign's credit under four attribution rules, on the same quarter of spend and sales, then
			counted nine kinds of tracking defect in the data. <a href="#budget">Pick a rule</a> and see where it would send
			the budget.
		</p>
		<p class="invented">Quellwood Provisions is an invented company, and its quarter of data is a synthetic dataset.</p>

		{#if site.branch !== 'BANK'}
			<p class="second">And which campaign worked best depends on the attribution rule.</p>
		{/if}

		{#if site.branch === 'B1'}
			<p class="body">
				Last-click names <code>{lastTop}</code>.{#each dissent as r} {site.rule_labels[r]} names <code>{site.tops[r][0]}</code>.{/each}
				Each answer is arithmetic on the same quarter of data, and each can be checked by hand. None of them is wrong.
				The report you get depends on which one somebody picked.
				{#if agree.length}{agree.map((r) => site.rule_labels[r]).join(' and ')} {agree.length > 1 ? 'agree' : 'agrees'} with last-click.{/if}
			</p>
		{:else if site.branch === 'B2'}
			<p class="body">
				Every rule names <code>{X}</code> the top campaign. That result is real. Below it, the order is a choice:
				{site.n} of {site.m} paid campaigns move two or more places depending on the rule, and
				<code>{site.Z.name}</code>'s return on spend runs from {x2(site.Z.lo)} to {x2(site.Z.hi)}.
			</p>
			<p class="body">
				Why the top holds: {pct(site.p1)} of revenue comes from customers with one recorded visit, where every rule gives
				the same answer by arithmetic, and among paid campaigns, <code>{X}</code> takes the largest share of those one-visit
				sales ({pct(site.share)}).
			</p>
		{:else}
			<p class="body">
				On this data the four rules mostly agree. Here is why: {pct(site.p1)} of revenue comes from customers with one
				recorded visit, where every rule must give the same answer. Another {pct(site.p2)} comes from two-visit journeys,
				where position-based and linear are identical by construction. Only {pct(site.p3)} of revenue comes from longer
				journeys, the only place the rules can disagree, and tracking breaks shorten some of those: {pct(site.u)} of
				multi-visit journeys were split by a seeded cookie or session break. The rule barely matters this quarter.
				Tracking decides the numbers instead.
			</p>
		{/if}

		<div class="always">
			<p>
				<strong>Every-rule winners:</strong>
				{#if site.every_rule.length}
					{#each site.every_rule as w, i}<code>{w}</code>{i < site.every_rule.length - 2 ? ', ' : i === site.every_rule.length - 2 ? ' and ' : ''}{/each}
					rank in the top {site.k} under all four rules. Fund them without argument.
				{:else}
					No campaign ranks in the top {site.k} under all four rules.
				{/if}
			</p>
			<p>
				<strong>Unattributable:</strong> {pct(site.s, 1)} of conversions, {usd(site.d)} in revenue, reach no campaign and
				no traceable source: Direct, Unassigned, (not set) or an unmatched campaign name. {pct(site.t)} of those got there through a tracking defect, seeded at the published or stated rate
				listed below.
			</p>
			<p>
				<strong>GA4:</strong> Since November 2023, GA4 offers no first-click, linear or position-based model. Its default
				is data-driven attribution, which cannot be reproduced outside Google. These four rules can be, and they bracket it.
				<a href="https://support.google.com/analytics/answer/10596866" target="_blank" rel="noopener">Google's note</a>
			</p>
			<p>
				<strong>Measurable floor:</strong> For a brand that sells mostly through retailers, this is the slice of marketing
				where the math can be checked. Most ad money also moves shelf sales that web analytics never sees.
			</p>
		</div>

		<nav class="subnav" aria-label="Sections">
			<a href="#budget">Where the Budget Would Move</a>
			<a href="#campaigns">The Campaigns</a>
			<a href="#hygiene">The Hygiene Audit</a>
			<a href="#method">Method and Data</a>
			<a href="#check">How to Check These Figures</a>
		</nav>
	</section>

	<!-- ============ BUDGET ============ -->
	<section id="budget" class="chart-section" aria-labelledby="budget-h">
		<h2 id="budget-h" class="ll-section-title">Pick a Rule and See Where the Budget Would Move</h2>
		<p class="sub ll-measure">
			Suppose next quarter's budget followed the report, with each paid campaign funded in proportion to the revenue the
			rule credits to it and the total held at {usd(budget.total)}. Pick the rule behind the report, then set how far
			you would let the budget move toward that split. The decision this changes is which campaigns get cut.
		</p>

		<div class="controls">
			<fieldset class="rules">
				<legend>Attribution rule</legend>
				{#each RULES as r}
					<label class:on={rule === r}>
						<input type="radio" name="rule" value={r} bind:group={rule} />
						{site.rule_labels[r]}
					</label>
				{/each}
			</fieldset>
			<div class="slider">
				<label for="move">How far to follow the rule: <strong>{movePct}%</strong></label>
				<input id="move" type="range" min="0" max="100" step="5" bind:value={movePct} />
				<div class="ends" aria-hidden="true"><span>0%: leave the budget alone</span><span>100%: fund by the rule</span></div>
			</div>
		</div>

		<dl class="figures" aria-live="polite">
			<div>
				<dt>Moves between campaigns under {site.rule_labels[rule]}</dt>
				<dd class="ll-benchmark-value" data-testid="moved">{usd(budget.rules[rule].moved * share)}</dd>
				<dd class="fig-sub"><span class="tag">Counted</span> of the {usd(budget.total)} paid budget</dd>
			</div>
			<div>
				<dt>Same setting, the other three rules</dt>
				<dd class="others">
					{#each otherRules as r}<span>{site.rule_labels[r]} <strong>{usd(budget.rules[r].moved * share)}</strong></span>{/each}
				</dd>
			</div>
			<div>
				<dt>Opposite instructions</dt>
				<dd class="fig-text">
					{flipNames.length} of {site.m} campaigns get more money under one rule and less under another:
					{#each flipNames as n, i}<code>{n}</code>{i < flipNames.length - 2 ? ', ' : i === flipNames.length - 2 ? ' and ' : '.'}{/each}
				</dd>
			</div>
		</dl>

		<ul class="moves" aria-label="Change in each campaign's budget under {site.rule_labels[rule]}">
			{#each budgetRows as b (b.id)}
				<li>
					<span class="mv-name"><code>{b.name}</code>{#if b.opposite.length}<em>Opposite under {b.opposite.map((r) => site.rule_labels[r]).join(', ')}</em>{/if}</span>
					<span class="mv-bar" aria-hidden="true">
						<i class={b.change >= 0 ? 'up' : 'down'} style="width:{(Math.abs(b.change) / maxDelta) * 50}%"></i>
					</span>
					<span class="mv-val">
						<strong>{signed(b.change)}</strong>
						<small>{Math.round(b.change) > 0 ? 'More' : Math.round(b.change) < 0 ? 'Less' : 'No change'}: {usd(b.spend)} to {usd(b.spend + b.change)}</small>
					</span>
				</li>
			{/each}
		</ul>
		<p class="footnote">
			New budget at 100% = {usd(budget.total)} × the campaign's attributed revenue ÷ the attributed revenue of all
			{site.m} paid campaigns under the rule. Increases equal cuts. Bars to the right are increases and bars to the left
			are cuts, on one scale for all four rules. This is arithmetic on the report, not a forecast: it shows what each rule
			would tell a budget owner to do, not what the next dollar would earn. Email carries no media spend and is left out.
		</p>
	</section>

	<!-- Rank by rule (bump chart) -->
	<section class="chart-section" aria-labelledby="bump-h">
		<h2 id="bump-h" class="ll-section-title">Rank of Each Paid Campaign Under Each Rule</h2>
		<p class="sub">Ranked by attributed revenue. Highlighted lines move two or more places between rules.</p>
		<div class="wide-only">
			<svg viewBox="0 0 {B.w} {bumpH}" role="img" aria-label="Rank of {site.m} paid campaigns under four attribution rules.{site.branch === 'B1' ? '' : ` ${X} ranks first under all four;`} {site.n} campaigns move two or more places.">
				{#each RULES as r, i}
					<text x={colX(i)} y="20" class="axis" text-anchor="middle">{site.rule_labels[r]}</text>
				{/each}
				{#each paid as c}
					{@const pts = RULES.map((r, i) => [colX(i), rowY(c.ranks[r])])}
					<polyline points={pts.map((p) => p.join(',')).join(' ')} fill="none"
						stroke={isMover(c) ? '#1f2e7a' : '#b3b3b3'} stroke-width={isMover(c) ? 2.5 : 1.5} />
					{#each pts as p, i}
						<circle cx={p[0]} cy={p[1]} r="11" fill={isMover(c) ? '#1f2e7a' : '#f2f2f2'} stroke={isMover(c) ? '#1f2e7a' : '#b3b3b3'} />
						<text x={p[0]} y={p[1] + 4} text-anchor="middle" class="pt" fill={isMover(c) ? '#ffffff' : '#333333'}>{c.ranks[RULES[i]]}</text>
					{/each}
					<text x={B.left - 18} y={rowY(c.ranks.last_click) + 4} text-anchor="end" class="lbl" class:mover={isMover(c)}>{c.name}</text>
					<text x={B.w - B.right + 18} y={rowY(c.ranks.position_based) + 4} class="lbl" class:mover={isMover(c)}>{c.name}</text>
				{/each}
			</svg>
		</div>
		<!-- Phones: the same ranks as a list, one campaign per block, so nothing scrolls sideways. -->
		<ul class="ranks phone-only">
			{#each byLastClick as c}
				<li class:mover={isMover(c)}>
					<code>{c.name}</code>
					<span class="chips">
						{#each RULES as r}<span><small>{RULE_SHORT[r]}</small><b>{c.ranks[r]}</b></span>{/each}
					</span>
				</li>
			{/each}
		</ul>
		<p class="footnote">
			Source: synthetic GA4 export, {site.quarter_label}; {site.conversions.toLocaleString('en-US')} purchases after
			deduplication on transaction ID. Paths use last-non-direct-click conventions, 90-day lookback inside the export window.
		</p>
	</section>

	<!-- ============ CAMPAIGNS ============ -->
	<section id="campaigns" class="chart-section" aria-labelledby="camp-h">
		<h2 id="camp-h" class="ll-section-title">The Campaigns: Return on Spend Is a Range, Not a Number</h2>
		<p class="sub ll-measure">
			Each row is one paid campaign's return on ad spend under the four rules. Each rule has its own marker shape and color; the labels
			mark the low and high ends.
		</p>
		<div class="legend">
			{#each RULES as r}<span><svg viewBox="0 0 16 16" width="16" height="16" aria-hidden="true"><path d={markerPath(r, 8, 8, 5.5)} fill={RULE_COLOR[r]} stroke={r === 'first_click' ? RULE_STROKE[r] : 'none'} stroke-width="1" /></svg>{site.rule_labels[r]}</span>{/each}
		</div>
		{#snippet roasChart(g)}
			{@const h = roasHeight(g)}
			<svg viewBox="0 0 {g.w} {h}" role="img" aria-label="Return on ad spend range across four rules for each paid campaign.">
				{#each ticks as t}
					<line x1={roasX(g, t)} x2={roasX(g, t)} y1={g.top} y2={h - 26} class="grid" />
					<text x={roasX(g, t)} y={h - 8} text-anchor="middle" class="axis">{t}×</text>
				{/each}
				{#each byRoas as c, i}
					{@const y = g.top + i * g.rowH + (g.stacked ? 32 : g.rowH / 2)}
					{#if g.stacked}
						<text x="0" y={y - 16} class="lbl solid">{c.name}</text>
					{:else}
						<text x={g.left - 14} y={y + 4} text-anchor="end" class="lbl">{c.name}</text>
					{/if}
					<line x1={roasX(g, c.roas_lo)} x2={roasX(g, c.roas_hi)} y1={y} y2={y} stroke="#b3b3b3" stroke-width="4" />
					{#each RULES as r}
						<path d={markerPath(r, roasX(g, c.roas[r]), y)} fill={RULE_COLOR[r]} stroke={RULE_STROKE[r]} stroke-width="1" />
					{/each}
					<text x={roasX(g, c.roas_lo) - 10} y={y + 4} text-anchor="end" class="val">{x2(c.roas_lo)}</text>
					<text x={roasX(g, c.roas_hi) + 10} y={y + 4} class="val">{x2(c.roas_hi)}</text>
				{/each}
			</svg>
		{/snippet}
		<div class="wide-only">{@render roasChart(RG_WIDE)}</div>
		<div class="phone-only">{@render roasChart(RG_PHONE)}</div>
		<p class="footnote">Return on ad spend = revenue attributed under the rule ÷ the campaign's spend in the spend table. Sorted by the width of the range.</p>

		<details class="fold" bind:open={tablesOpen}>
		<summary>Attributed Revenue by Rule, Campaign by Campaign</summary>
		<div class="scroll table-wrap">
			<!-- svelte-ignore a11y_no_redundant_roles (phones set display:block, which strips table semantics) -->
			<table role="table">
				<thead role="rowgroup">
					<tr role="row">
						{#each campaignCols as h, i}<th role="columnheader" class:num={i >= 2 && i < campaignCols.length - 1}>{h}</th>{/each}
					</tr>
				</thead>
				<tbody role="rowgroup">
					{#each paid as c}
						<tr role="row">
							<td role="cell"><code>{c.name}</code></td><td role="cell" data-label={campaignCols[1]}>{c.platform}</td><td role="cell" data-label={campaignCols[2]} class="num">{usd(c.spend)}</td>
							{#each RULES as r, i}<td role="cell" data-label={campaignCols[3 + i]} class="num">{usd(c.revenue[r])}</td>{/each}
							<td role="cell" data-label={campaignCols[3 + RULES.length]} class="num">{c.rank_lo === c.rank_hi ? c.rank_lo : `${c.rank_lo}-${c.rank_hi}`}</td>
							<td role="cell" data-label={campaignCols[4 + RULES.length]}>{c.every_rule_top3 ? 'Top 3 under every rule' : c.rule_dependent ? 'Depends on the rule' : 'Stable'}</td>
						</tr>
					{/each}
				</tbody>
			</table>
		</div>
		</details>
		<p class="footnote">
			Attributed revenue by rule. "Depends on the rule": rank moves two or more places, or return on spend varies by 1.5× or
			more. Email campaigns carry no media spend and are not ranked:
			{#each site.email as e, i}<code>{e.name}</code> {usdK(e.revenue.last_click)} (last-click){i < site.email.length - 1 ? '; ' : '.'}{/each}
			Revenue credited to no campaign, last-click:
			{#each site.buckets as b, i}{b.label} {usdK(b.revenue.last_click)}{i < site.buckets.length - 1 ? '; ' : '.'}{/each}
			These last-click buckets and the unattributable line at the top measure different things. The top line
			({usd(site.d)}) counts purchases that no rule can credit to any campaign: {usd(site.d_direct_only)} with only
			Direct visits, and {usd(site.d_unattr_touch)} whose every tracked visit is Unassigned, (not set) or unmatched.
			The last-click "Unassigned, (not set), unmatched" bucket ({usd(site.lc_unattr)}) also holds
			{usd(site.lc_unattr - site.d_unattr_touch)} of purchases whose last visit was untraceable but an earlier visit
			had a traceable source (a campaign, or an organic or referral channel), which the other three rules credit.
		</p>
	</section>

	<!-- ============ HYGIENE ============ -->
	<section id="hygiene" class="chart-section" aria-labelledby="hyg-h">
		<h2 id="hyg-h" class="ll-section-title">The Hygiene Audit: Can the Data Answer the Question?</h2>
		<p class="sub ll-measure">
			Nine classes of tracking defect, each planted in this quarter at a published or stated rate. The four that touch the
			most revenue are below. "Documented case" says whether a published account exists of this defect changing a budget
			decision.
		</p>
		<div class="cards">
			{#each site.hygiene_top as h}
				<article class="card">
					<p class="card-eyebrow">Class {h.taxonomy}</p>
					<h3>{h.label}</h3>
					<p class="ll-benchmark-value">{usd(h.revenue_affected)}</p>
					<p class="card-sub">{h.class === 'A9' ? 'more revenue in platform reports than in GA4' : h.class === 'A4a' ? 'of revenue double-counted in the raw export' : 'of revenue on journeys it touched'}</p>
					<dl>
						<dt>Seeded at</dt><dd>{h.seeded_at}</dd>
						<dt>Results in</dt><dd>{h.instances.toLocaleString('en-US')} instance{h.instances === 1 ? '' : 's'}{#if h.instances_path_neutral}; {h.instances_path_neutral.toLocaleString('en-US')} of them fall before the quarter and change no recorded path{/if}</dd>
						<dt>Documented case</dt><dd>{h.documented_case}</dd>
					</dl>
				</article>
			{/each}
		</div>

		<details class="rest">
			<summary>Other Defects Found ({site.hygiene_rest.length})</summary>
			<div class="scroll table-wrap">
				<!-- svelte-ignore a11y_no_redundant_roles (phones set display:block, which strips table semantics) -->
				<table role="table">
					<thead role="rowgroup"><tr role="row">{#each hygieneCols as h, i}<th role="columnheader" class:num={i >= 3 && i <= 5}>{h}</th>{/each}</tr></thead>
					<tbody role="rowgroup">
						{#each site.hygiene_rest as h}
							<tr role="row">
								<td role="cell" data-label={hygieneCols[0]}>{h.taxonomy}</td><td role="cell" data-label={hygieneCols[1]}>{h.label}</td><td role="cell" data-label={hygieneCols[2]}>{h.seeded_at}</td>
								<td role="cell" data-label={hygieneCols[3]} class="num">{h.instances.toLocaleString('en-US')}</td>
								<td role="cell" data-label={hygieneCols[4]} class="num">{usd(h.revenue_affected)}</td>
								<td role="cell" data-label={hygieneCols[5]} class="num">{h.spend_affected != null ? usd(h.spend_affected) : 'n/a'}</td>
								<td role="cell" data-label={hygieneCols[6]}>{h.documented_case}</td>
							</tr>
						{/each}
					</tbody>
				</table>
			</div>
			<p class="footnote">
				Bot traffic touches no revenue: bots don't buy. Its cost is the spend on non-human paid clicks. It is the only class
				with a published decision case: Uber cut about two-thirds of a ~$150M rider-ad budget and installs did not move
				(<a href="https://www.dailymaverick.co.za/article/2021-01-18-the-digital-advertising-rip-off/" target="_blank" rel="noopener">Daily Maverick, 2021</a>).
			</p>
		</details>

		<h3 id="untraced" class="table-title">Where the Untraced Spend Sits</h3>
		<details class="fold" bind:open={tablesOpen}>
		<summary>Untraced Spend, Campaign by Campaign</summary>
		<div class="scroll table-wrap">
			<!-- svelte-ignore a11y_no_redundant_roles (phones set display:block, which strips table semantics) -->
			<table role="table">
				<thead role="rowgroup"><tr role="row">{#each clickCols as h, i}<th role="columnheader" class:num={i > 0}>{h}</th>{/each}</tr></thead>
				<tbody role="rowgroup">
					{#each [...paid].sort((a, b) => b.untraced - a.untraced) as c}
						<tr role="row">
							<td role="cell"><code>{c.name}</code></td><td role="cell" data-label={clickCols[1]} class="num">{c.clicks.toLocaleString('en-US')}</td>
							<td role="cell" data-label={clickCols[2]} class="num">{c.matched.toLocaleString('en-US')}</td>
							<td role="cell" data-label={clickCols[3]} class="num">{Math.max(0, c.clicks - c.matched).toLocaleString('en-US')}</td>
							<td role="cell" data-label={clickCols[4]} class="num">{usd(c.untraced)}</td>
						</tr>
					{/each}
					<tr role="row" class="total"><td role="cell">Total</td><td role="cell" data-label={clickCols[1]}></td><td role="cell" data-label={clickCols[2]}></td><td role="cell" data-label={clickCols[3]}></td><td role="cell" data-label={clickCols[4]} class="num">{usd(totalUntraced)}</td></tr>
				</tbody>
			</table>
		</div>
		</details>
		<p class="footnote">
			Untraced spend = spend × (platform clicks − GA4 sessions carrying the campaign's name) ÷ platform clicks. Bot clicks
			are counted on both sides, so they don't shrink the gap. Untraced spend here counts only the seeded tracking
			defects: this synthetic quarter has no other click loss (consent refusals, ad blockers, visitors who leave before
			the tag fires), so a real account's gap would be larger.
			{#each site.hygiene_footnote as h}Class {h.taxonomy}, {h.label.toLowerCase()} ({h.seeded_at}): case differences are matched back to their campaign; spelling variants are not, and land in the unattributable count. No published decision case.{/each}
		</p>
	</section>

	<!-- ============ METHOD ============ -->
	<section id="method" class="method ll-column" aria-labelledby="method-h">
		<h2 id="method-h" class="ll-section-title">Method and Data</h2>
		<p>
			<strong>Synthetic data:</strong> Quellwood Provisions is an invented brand. Its quarter of data is generated from a
			fixed seed, with tracking defects planted at the rates listed above. The method is real.
		</p>
		<p>
			<strong>The four rules.</strong> Each purchase's path is the buyer's recorded sessions in the 90 days before it,
			Direct visits removed (GA4's last-non-direct-click convention, applied to all four rules alike). Last-click gives
			the last touch 100%. First-click gives the first touch 100%. Linear splits evenly. Position-based gives 40% to the
			first and last touches and splits 20% across the middle; with two touches it is 50/50. A path with only Direct visits
			goes to Direct. Purchases are deduplicated on transaction ID, as GA4 does.
		</p>
		<p>
			<strong>Rates.</strong> Each defect rate is either published (cited) or a stated assumption bounded by published
			figures. None was chosen to make the result dramatic, and none was adjusted after the result was seen. The verdict
			copy and the rule for choosing it were committed before the data was generated. After generation, review found
			copy clauses that were false against the data and one measure defined differently from its wording; each was
			corrected, and each correction is dated and logged in <code>docs/verdict-branches.md</code>.
		</p>
		<p>
			<strong>Check it by hand.</strong>
			GA4 event export, one gzip CSV per month: <a href="/data/events_2026-07.csv.gz" download>July</a>,
			<a href="/data/events_2026-08.csv.gz" download>August</a>, <a href="/data/events_2026-09.csv.gz" download>September</a>
			({site.events.toLocaleString('en-US')} events; joined, their rows hash to SHA-256
			<code class="hash">{site.manifest_sha_events.slice(0, 16)}…</code>), and the daily
			<a href="/data/spend.csv" download>spend table</a>. Every attribution number on this page comes from those files. The hygiene audit counts the
			defects the generator planted; it reads the <a href="/data/truth_seed_log.csv.gz" download>seed log</a>,
			<a href="/data/truth_sessions.csv.gz" download>true sessions</a> and
			<a href="/data/truth_orders.csv.gz" download>true orders</a>, published here too.
		</p>
	</section>

	<!-- ============ CHECK ============ -->
	<section id="check" class="check ll-column" aria-labelledby="check-h">
		<h2 id="check-h" class="ll-section-title">How to Check These Figures</h2>
		<ol>
			<li>
				<strong>Start with the headline.</strong> In <a href="#untraced">Where the Untraced Spend Sits</a>, take one
				campaign's spend, multiply it by the gap and divide by its platform clicks. The twelve results add up to
				{usd(site.lead.U)}.
			</li>
			<li>
				<strong>Work one campaign by hand.</strong> In <a href="#campaigns">The Campaigns</a> table, divide a
				campaign's attributed revenue under a rule by its spend. Your answer should match its marker on the chart.
			</li>
			<li>
				<strong>Add up a move.</strong> In <a href="#budget">the budget section</a>, set the slider to 100%. Each
				campaign's new budget is {usd(budget.total)} times its share of the attributed revenue in the table. The
				increases should equal the cuts, and both should equal the figure shown.
			</li>
			<li>
				<strong>Take the files.</strong> The event export, the spend table and the generator's own answer files are
				under <a href="#method">Method and Data</a>, and the code and tests are in the
				<a href="https://github.com/lailarallc/campaign-attribution-audit" target="_blank" rel="noopener">public repository</a>.
				Every figure on this page is counted from those files, not estimated.
			</li>
		</ol>
		<p><a href="https://lailarallc.com/work/campaign-math" target="_blank" rel="noopener">Read the write-up</a></p>
	</section>
</div>

<style>
	.verdict { padding-top: 8px; }
	.eyebrow {
		font-family: var(--ll-sans); font-size: 13px; letter-spacing: 0.06em; text-transform: uppercase;
		color: var(--ll-hk-25); margin: 0 0 12px; border-bottom: 1px solid #1f6b57; padding-bottom: 8px;
	}
	.lead { margin: 0 0 16px; font-weight: 400; }
	.lead .ll-headline-number { display: block; color: var(--ll-london-5); }
	.lead-rest {
		display: block; font-family: var(--ll-serif); font-size: 26px; line-height: 1.3; font-weight: 600;
		color: var(--ll-london-5); margin-top: 8px;
	}
	.counted, .invented { font-size: 14px; color: var(--ll-london-35); margin: 0 0 14px; }
	.mine { font-size: 17px; line-height: 1.6; color: var(--ll-london-20); margin: 0 0 8px; }
	.counted a, .mine a, .check a { color: var(--ll-chicago-20); text-underline-offset: 2px; }
	.invented { margin-bottom: 24px; }
	.tag {
		font-size: 12px; font-weight: 600; letter-spacing: 0.04em; text-transform: uppercase; color: var(--ll-hk-25);
		border: 1px solid var(--ll-hk-25); border-radius: var(--ll-radius); padding: 0 6px; margin-right: 6px;
	}
	.second { font-family: var(--ll-serif); font-size: 22px; line-height: 1.3; font-weight: 600; color: var(--ll-london-20); margin: 0 0 20px; }
	.body { font-size: 17px; line-height: 1.6; color: var(--ll-london-20); margin: 0 0 14px; }
	.always { border-top: 1px solid var(--ll-london-85); margin-top: 24px; padding-top: 16px; }
	.always p { font-size: 15px; line-height: 1.6; color: var(--ll-london-20); margin: 0 0 10px; padding-left: 12px; border-left: 3px solid var(--ll-london-85); }
	code { font-family: ui-monospace, SFMono-Regular, Menlo, Consolas, monospace; font-size: 0.88em; color: var(--ll-london-5); overflow-wrap: anywhere; }
	.subnav { display: flex; gap: 20px; flex-wrap: wrap; margin-top: 24px; font-size: 15px; }
	.subnav a, .footnote a, .always a, .method a:not(.cta) { color: var(--ll-london-20); }
	.subnav a:hover { color: var(--ll-chicago-20); }

	.chart-section { border-top: 1px solid var(--ll-london-85); margin-top: var(--ll-section-gap); padding-top: 32px; }
	.sub { font-size: 14px; color: var(--ll-london-35); margin: 4px 0 16px; }
	.scroll { overflow-x: auto; -webkit-overflow-scrolling: touch; }
	.wide-only svg, .phone-only svg { width: 100%; height: auto; display: block; }
	.phone-only { display: none; }
	svg .lbl.solid { fill: var(--ll-london-5); }

	.controls { display: grid; grid-template-columns: minmax(0, 1fr) minmax(0, 1fr); gap: 24px; align-items: start; margin-top: 8px; }
	.rules { border: 0; padding: 0; margin: 0; display: flex; flex-wrap: wrap; gap: 8px; min-width: 0; }
	.rules legend, .slider label { font-size: 14px; font-weight: 600; color: var(--ll-london-20); padding: 0; margin-bottom: 8px; display: block; }
	.rules label {
		display: inline-flex; align-items: center; gap: 6px; min-height: var(--ll-touch-target, 44px); padding: 0 14px;
		border: 1px solid var(--ll-london-40); border-radius: var(--ll-radius); background: var(--ll-canvas);
		font-size: 15px; color: var(--ll-london-20); cursor: pointer;
	}
	.rules label.on { background: var(--ll-hk-25); border-color: var(--ll-hk-25); color: #ffffff; font-weight: 600; }
	.rules label:focus-within { outline: 2px solid var(--ll-london-5); outline-offset: 2px; }
	.rules input { accent-color: var(--ll-hk-25); margin: 0; }
	.slider input { width: 100%; accent-color: var(--ll-hk-25); min-height: var(--ll-touch-target, 44px); margin: 0; }
	.slider .ends { display: flex; justify-content: space-between; gap: 12px; font-size: 12px; color: var(--ll-london-35); }

	.figures { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 16px; margin: 24px 0 8px; }
	.figures > div { border: 1px solid var(--ll-london-85); border-left: 4px solid var(--ll-hk-25); border-radius: var(--ll-radius); padding: 14px 16px; background: #ffffff; min-width: 0; }
	.figures dt { font-size: 13px; font-weight: 600; color: var(--ll-london-35); margin-bottom: 6px; }
	.figures dd { margin: 0; color: var(--ll-london-20); font-size: 15px; line-height: 1.5; }
	.figures dd.ll-benchmark-value { font-family: var(--ll-serif); font-size: 32px; font-weight: 600; line-height: 1.15; color: var(--ll-chicago-10); font-variant-numeric: tabular-nums; }
	.figures .fig-sub { font-size: 13px; color: var(--ll-london-35); margin-top: 4px; }
	.others span { display: flex; justify-content: space-between; gap: 12px; font-variant-numeric: tabular-nums; }

	.moves { list-style: none; padding: 0; margin: 20px 0 0; border-top: 1px solid var(--ll-london-85); }
	.moves li {
		display: grid; grid-template-columns: minmax(0, 300px) minmax(0, 1fr) minmax(0, 220px); gap: 4px 16px;
		align-items: center; padding: 8px 0; border-bottom: 1px solid var(--ll-london-85);
	}
	.mv-name { min-width: 0; }
	.mv-name em { display: block; font-size: 12px; font-style: normal; color: var(--ll-tokyo-30); }
	.mv-bar { position: relative; height: 16px; background: linear-gradient(var(--ll-london-40), var(--ll-london-40)) center / 1px 100% no-repeat; }
	.mv-bar i { position: absolute; top: 2px; bottom: 2px; box-sizing: border-box; }
	.mv-bar i.up { left: 50%; background: var(--ll-hk-35); }
	.mv-bar i.down { right: 50%; background: var(--ll-tokyo-40); }
	.mv-val { text-align: right; font-variant-numeric: tabular-nums; font-size: 15px; color: var(--ll-london-20); }
	.mv-val small { display: block; font-size: 12px; color: var(--ll-london-35); }

	.ranks { list-style: none; padding: 0; margin: 0; }
	.ranks li { padding: 8px 0; border-bottom: 1px solid var(--ll-london-85); }
	.ranks .chips { display: grid; grid-template-columns: repeat(4, 1fr); gap: 6px; margin-top: 6px; }
	.ranks .chips span { border: 1px solid var(--ll-london-70); border-radius: var(--ll-radius); padding: 2px 6px; display: flex; justify-content: space-between; align-items: baseline; font-size: 14px; }
	.ranks .chips small { font-size: 11px; color: var(--ll-london-35); }
	.ranks li.mover .chips span { background: var(--ll-chicago-20); border-color: var(--ll-chicago-20); color: #ffffff; }
	.ranks li.mover .chips small { color: #ffffff; }

	.check { margin-top: var(--ll-section-gap); border-top: 1px solid var(--ll-london-85); padding-top: 32px; font-size: 17px; line-height: 1.6; color: var(--ll-london-20); }
	.check ol { padding-left: 22px; }
	.check li { margin-bottom: var(--ll-space-md); }
	svg .axis { font-family: var(--ll-sans); font-size: 12px; fill: var(--ll-london-35); }
	svg .lbl { font-family: ui-monospace, Menlo, Consolas, monospace; font-size: 12px; fill: var(--ll-london-35); }
	svg .lbl.mover { fill: var(--ll-london-5); font-weight: 600; }
	svg .pt { font-family: var(--ll-sans); font-size: 12px; font-weight: 600; }
	svg .val { font-family: var(--ll-sans); font-size: 12px; fill: var(--ll-london-20); }
	svg .grid { stroke: var(--ll-london-85); stroke-width: 1; }
	.footnote { font-size: 12px; font-style: italic; color: var(--ll-london-35); line-height: 1.5; max-width: var(--ll-body-max-width-wide); margin: 10px 0 0; }
	.legend { display: flex; gap: 16px; flex-wrap: wrap; font-size: 13px; color: var(--ll-london-35); margin-bottom: 8px; }
	.legend svg { margin-right: 6px; vertical-align: -3px; }

	.table-wrap { margin-top: 24px; }
	table { border-collapse: collapse; width: 100%; font-size: 14px; min-width: 640px; }
	th, td { text-align: left; padding: 7px 10px; border-bottom: 1px solid var(--ll-london-85); white-space: nowrap; }
	th { font-weight: 600; color: var(--ll-london-20); border-bottom: 1px solid var(--ll-london-40); }
	td { color: var(--ll-london-20); }
	.num { text-align: right; font-variant-numeric: tabular-nums; }
	tr.total td { font-weight: 600; border-top: 1px solid var(--ll-london-40); }
	.table-title { font-family: var(--ll-serif); font-size: 18px; font-weight: 600; margin: 36px 0 0; color: var(--ll-london-5); }

	.cards { display: grid; grid-template-columns: repeat(auto-fit, minmax(240px, 1fr)); gap: 16px; }
	.card { border: 1px solid var(--ll-london-85); border-radius: var(--ll-radius); padding: 16px; background: var(--ll-canvas); }
	.card-eyebrow { font-size: 12px; text-transform: uppercase; letter-spacing: 0.05em; color: var(--ll-hk-25); margin: 0 0 4px; }
	.card h3 { font-family: var(--ll-serif); font-size: 18px; font-weight: 600; margin: 0 0 8px; color: var(--ll-london-5); }
	.card .ll-benchmark-value { margin: 0; }
	.card-sub { font-size: 14px; color: var(--ll-london-35); margin: 2px 0 12px; }
	.card dl { display: grid; grid-template-columns: auto 1fr; gap: 4px 12px; font-size: 13px; margin: 0; }
	.card dt { color: var(--ll-london-35); }
	.card dd { margin: 0; color: var(--ll-london-20); }
	.rest { margin-top: 20px; }
	.fold { margin-top: 16px; }
	.rest summary, .fold summary { list-style: none; gap: 8px; }
	.rest summary::-webkit-details-marker, .fold summary::-webkit-details-marker { display: none; }
	.rest summary::before, .fold summary::before { content: '+'; display: inline-block; width: 1em; text-align: center; font-weight: 600; color: var(--ll-hk-25); }
	.rest[open] summary::before, .fold[open] summary::before { content: '−'; }
	.fold .table-wrap { margin-top: 8px; }
	.rest summary, .fold summary { cursor: pointer; font-weight: 600; color: var(--ll-london-20); padding: 8px 0; min-height: var(--ll-touch-target); display: flex; align-items: center; }
	.rest summary:focus-visible, .fold summary:focus-visible, .cta:focus-visible, a:focus-visible { outline: 2px solid var(--ll-london-5); outline-offset: 2px; }

	.method { border-top: 1px solid var(--ll-london-85); margin-top: var(--ll-section-gap); padding-top: 32px; }
	.method p { font-size: 16px; line-height: 1.6; color: var(--ll-london-20); }
	.hash { font-size: 0.8em; }
	.cta {
		display: inline-flex; align-items: center; min-height: var(--ll-touch-target); padding: 0 18px;
		background: var(--ll-chicago-20); color: #ffffff; border-radius: var(--ll-radius); font-weight: 600;
		font-size: 15px; text-decoration: none;
	}
	.cta:hover { background: var(--ll-chicago-10); }

	@media (max-width: 640px) {
		.lead-rest { font-size: 20px; }
		.second { font-size: 18px; }
		.body, .mine { font-size: 15px; }
		.wide-only { display: none; }
		.phone-only { display: block; }
		.controls, .figures { grid-template-columns: minmax(0, 1fr); }
		.moves li { grid-template-columns: minmax(0, 1fr) auto; grid-template-areas: 'name val' 'bar bar' 'sub sub'; align-items: start; }
		.mv-name { grid-area: name; }
		.mv-bar { grid-area: bar; }
		.mv-val { display: contents; }
		.mv-val strong { grid-area: val; text-align: right; }
		.mv-val small { grid-area: sub; }
		.check { font-size: 15px; }

		/* Every table stacks each row as a block of labeled lines on phones: nothing scrolls
		   sideways, in a box or otherwise (owner rule, 2026-12-09). The charts switch to phone layouts. */
		.table-wrap { overflow-x: visible; }
		table, tbody, tr, td { display: block; width: 100%; }
		table { min-width: 0; }
		thead {
			position: absolute; width: 1px; height: 1px; overflow: hidden;
			clip: rect(0 0 0 0); white-space: nowrap;
		}
		tr { padding: 8px 0; border-bottom: 1px solid var(--ll-london-90); }
		td { box-sizing: border-box; border: none; padding: 4px 12px; white-space: normal; }
		td[data-label] {
			display: flex; justify-content: space-between; align-items: baseline; gap: 12px;
			text-align: right; overflow-wrap: anywhere;
		}
		td[data-label]::before {
			content: attr(data-label); flex: 0 0 auto; text-align: left; font-family: var(--ll-sans);
			font-size: 13px; font-weight: 600; color: var(--ll-london-35);
		}
		/* A blank cell would leave a bare label with nothing beside it. */
		td[data-label]:empty { display: none; }
		tr.total { background: var(--ll-london-95); border-top: 2px solid var(--ll-london-85); }
		tr.total td { border-top: none; }
	}
</style>
