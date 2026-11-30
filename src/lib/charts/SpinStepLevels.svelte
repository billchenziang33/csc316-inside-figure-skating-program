<script>
	import { scaleBand, scaleLinear } from 'd3';
	// highlight: a skater whose spins and steps stand out while the rest fade.
	let { elements = [], highlight = '', fluid = false } = $props();
	let points = $derived(elements.map((d, i) => ({
		...d, jitter: ((d.final_rank * 17 + d.element_order * 13 + i) % 11 - 5) * 2.1, mine: d.skater === highlight
	})).sort((a, b) => a.mine - b.mine));
	// Below 540px of room (a phone) the chart is laid out at its real width, with a slimmer right margin, so
	// its text stays readable; `fluid` does the same up to 770px (the one-column home page on a tablet).
	// Otherwise it keeps its 770-unit layout and scales to fit.
	let room = $state(0);
	let phone = $derived(room > 0 && (room < 540 || (fluid && room < 770)));
	let W = $derived(phone ? Math.max(280, Math.round(room)) : 770);
	let right = $derived(phone ? W - 16 : 725);
	let mid = $derived(phone ? (78 + right) / 2 : 400);
	let x = $derived(scaleBand().domain([1,2,3,4]).range([78, right]).padding(.3));
	const y = scaleLinear().domain([0, 12]).range([252, 32]);
	const yTicks = [0,3,6,9,12];
</script>

<div class="viz" bind:clientWidth={room} role="img" aria-label="Spin and step sequence panel scores by protocol level across the top-ten cohort, with separate marks for spins and step sequences.">
	<div class="legend"><span><i class="spin"></i>Spin</span><span><i class="step"></i>Step sequence</span>{#if highlight}<span><i class="mine-key"></i>{highlight}</span>{/if}</div>
	<svg viewBox={`0 0 ${W} 300`} role="presentation">
		{#each yTicks as t}<line x1="78" x2={right} y1={y(t)} y2={y(t)} style="stroke:var(--line)"/><text x="67" y={y(t)+4} text-anchor="end">{t}</text>{/each}
		{#each [1,2,3,4] as level}<line x1={x(level)+x.bandwidth()/2} x2={x(level)+x.bandwidth()/2} y1="32" y2="252" style="stroke:var(--line)"/><text x={x(level)+x.bandwidth()/2} y="271" text-anchor="middle">Level {level}</text>{/each}
		<line x1="78" x2={right} y1="252" y2="252" style="stroke:var(--faint)"/><line x1="78" x2="78" y1="32" y2="252" style="stroke:var(--faint)"/>
		{#each points as point (point.id)}
			{#if point.element_group === 'spin'}<circle class:dim={highlight && !point.mine} class:mine={point.mine} cx={x(point.level)+x.bandwidth()/2+point.jitter} cy={y(point.panel_element_score)} r="4" class="spin-dot"><title>{point.skater} · {point.segment} · {point.element_code_raw} · {point.panel_element_score.toFixed(2)} points</title></circle>
			{:else}<rect class:dim={highlight && !point.mine} class:mine={point.mine} x={x(point.level)+x.bandwidth()/2+point.jitter-3.5} y={y(point.panel_element_score)-3.5} width="7" height="7" class="step-dot"><title>{point.skater} · {point.segment} · {point.element_code_raw} · {point.panel_element_score.toFixed(2)} points</title></rect>{/if}
		{/each}
		<text x={mid} y="296" text-anchor="middle">Protocol level</text><text transform="translate(18 140) rotate(-90)" text-anchor="middle">Element panel score (points)</text>
	</svg>
	<p class="foot">Top ten skaters. Each mark is one element from the official score sheets. The level is read from the element code. {points.length} elements.</p>
</div>

<style>
	.viz{display:grid;gap:.15rem}.legend{display:flex;gap:.35rem 1rem;justify-content:flex-end;flex-wrap:wrap;font-size:.7rem;color:var(--muted)}.legend i{display:inline-block;width:.62rem;height:.62rem;margin-right:.25rem}.spin{border-radius:50%;background:var(--sp)}.step{background:var(--fs)}.spin-dot{fill:var(--sp);fill-opacity:.75;stroke:var(--bg)}.step-dot{fill:var(--fs);fill-opacity:.75;stroke:var(--bg)}svg{width:100%;height:auto}svg text{font:10px 'DM Sans',Arial,sans-serif;fill:var(--muted)}.foot{margin:.1rem 0 0;color:var(--muted);font-size:.69rem;line-height:1.5}
	.dim{opacity:.18}.mine{fill-opacity:1;stroke:var(--ink);stroke-width:1.5}.legend .mine-key{background:var(--muted);border:1.5px solid var(--ink);border-radius:50%}
</style>
