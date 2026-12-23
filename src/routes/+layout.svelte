<script>
	// Lailara brand frame (vendored lailara-frame.css v1.6.0): header, main, dark footer.
	let { children } = $props();
</script>

<div class="lailara-page">
	<header class="lailara-header">
		<nav class="lailara-nav-inner" aria-label="Site">
			<a href="https://lailarallc.com" class="lailara-wordmark" target="_blank" rel="noopener">Lailara LLC</a>
			<span class="lailara-tool-name">
				<a href="/">Campaign Math</a> ·
				<a href="https://lailarallc.com/work/campaign-math" target="_blank" rel="noopener">Read the write-up</a>
			</span>
		</nav>
	</header>

	<main class="lailara-main">
		{@render children()}
	</main>

	<footer class="lailara-footer">
		<div class="lailara-footer-inner">
			<p>Built by <a href="https://lailarallc.com" target="_blank" rel="noopener">Lailara LLC</a>: data operations, data and process hygiene, and business intelligence.</p>
			<p class="lailara-footer-note">
				Quellwood Provisions is an invented company, and its quarter of web orders is a synthetic dataset,
				with tracking defects planted at published or stated rates. The attribution arithmetic is real.
				Figures are Q3 2026 web orders.
			</p>
		</div>
	</footer>
</div>

<style>
	.lailara-tool-name a {
		color: inherit;
		text-decoration: none;
	}
	.lailara-tool-name a + a {
		text-decoration: underline;
		text-underline-offset: 2px;
	}
	.lailara-tool-name a:hover {
		color: var(--ll-hk-25);
	}
</style>
