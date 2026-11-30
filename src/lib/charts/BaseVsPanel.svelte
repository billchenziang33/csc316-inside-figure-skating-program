<script>
	import { scaleLinear } from 'd3';
	// highlight: a skater whose jumps stand out while the rest fade.
	let { elements = [], selectedId = null, onSelect = () => {}, highlight = '', fluid = false } = $props();
	let ordered = $derived(highlight ? [...elements].sort((a, b) => (a.skater === highlight) - (b.skater === highlight)) : elements);
	let selected = $derived(elements.find((element) => element.id === selectedId));
	// Below 540px of room (a phone) the chart is laid out at its real width, with a slimmer right margin, so
	// its text stays readable; `fluid` does the same up to 770px (the one-column home page on a tablet).
	// Otherwise it keeps its 770-unit layout and scales to fit.
	let room = $state(0);
	let phone = $derived(room > 0 && (room < 540 || (fluid && room < 770)));
	let W = $derived(phone ? Math.max(280, Math.round(room)) : 770);
	let right = $derived(phone ? W - 16 : 720);
	let mid = $derived(phone ? (62 + right) / 2 : 394);
	let x = $derived(scaleLinear().domain([0, 22]).range([62, right]));
	const y = scaleLinear().domain([0, 24]).range([242, 32]);
	const xTicks = [0,5,10,15,20];
	const yTicks = [0,5,10,15,20];
</script>

<div class="viz" bind:clientWidth={room} role="group" aria-label="Clickable scatterplot of base value versus final panel element score for jump elements across the top-ten cohort.">
	<div class="legend"><span><i class="sp"></i>Short program</span><span><i class="fs"></i>Free skate</span>{#if highlight}<span><i class="mine-key"></i>{highlight}</span>{/if}{#if selected}<span><i class="selection-ring"></i>Selected jump</span>{/if}</div>
	<svg viewBox={`0 0 ${W} 300`}>
		{#each yTicks as t}<line x1="62" x2={right} y1={y(t)} y2={y(t)} style="stroke:var(--line)"/><text x="51" y={y(t)+4} text-anchor="end">{t}</text>{/each}
		{#each xTicks as t}<line x1={x(t)} x2={x(t)} y1="32" y2="242" style="stroke:var(--line)"/><text x={x(t)} y="260" text-anchor="middle">{t}</text>{/each}
		<line x1="62" x2={right} y1="242" y2="242" style="stroke:var(--faint)"/><line x1="62" x2="62" y1="32" y2="242" style="stroke:var(--faint)"/>
		<line class="parity" x1={x(0)} y1={y(0)} x2={x(22)} y2={y(22)} aria-hidden="true"/><text class="parity-label" x={x(21.6)} y={y(22)-6} text-anchor="end">score = base value</text>
		{#each ordered as element (element.id)}
			<g class="point" class:dim={highlight && element.skater !== highlight} class:mine={highlight && element.skater === highlight} role="button" tabindex="0" aria-pressed={selectedId === element.id} aria-label={`${element.skater}, ${element.segment}, ${element.element_code_raw}, base ${element.base_value.toFixed(2)}, panel score ${element.panel_element_score.toFixed(2)}`} onclick={() => onSelect(element.id)} onkeydown={(event) => { if (event.key === 'Enter' || event.key === ' ') { event.preventDefault(); onSelect(element.id); } }}>
				<circle cx={x(element.base_value)} cy={y(element.panel_element_score)} r="4.5" class:sp-dot={element.segment==='SP'} class:fs-dot={element.segment==='FS'}><title>{element.skater} · {element.segment} · {element.element_code_raw} · base {element.base_value.toFixed(2)} · panel score {element.panel_element_score.toFixed(2)}</title></circle>
			</g>
		{/each}
		{#if selected}
			<circle class="selection-ring" cx={x(selected.base_value)} cy={y(selected.panel_element_score)} r="8" aria-hidden="true" />
		{/if}
		<text x={mid} y="290" text-anchor="middle">Base value (points)</text><text transform="translate(15 140) rotate(-90)" text-anchor="middle">Final panel element score (points)</text>
	</svg>
	<p class="foot">Final panel scores include GOE. The base value can also reflect technical calls and bonuses.</p>
</div>

<style>
	.parity{stroke:var(--faint);stroke-width:1;stroke-dasharray:4 4}svg text.parity-label{fill:var(--muted);font-style:italic}
	.viz{display:grid;gap:.1rem}.legend{display:flex;justify-content:flex-end;gap:.35rem 1rem;flex-wrap:wrap;font-size:.7rem;color:var(--muted)}.legend i{display:inline-block;width:.65rem;height:.65rem;border-radius:50%;margin-right:.25rem}.sp{background:var(--sp)}.fs{background:var(--fs)}svg{width:100%;height:auto}svg text{font:10px 'DM Sans',Arial,sans-serif;fill:var(--muted)}.point{all:unset;cursor:pointer}.point circle{stroke-width:1;fill-opacity:.7}.point:hover circle,.point:focus-visible circle{r:7;stroke-width:2}.point:focus-visible{outline:none}.sp-dot{fill:var(--sp);stroke:var(--bg)}.fs-dot{fill:var(--fs);stroke:var(--bg)}.foot{margin:.1rem 0 0;color:var(--muted);font-size:.69rem;line-height:1.5}
	.legend .selection-ring{border:2px solid var(--navy)}
	svg .selection-ring{fill:none;stroke:var(--navy);stroke-width:2;pointer-events:none}
	.point circle{transition:opacity var(--dur) var(--ease)}.point.dim circle{opacity:.18}.point.mine circle{r:6;fill-opacity:1;stroke:var(--ink);stroke-width:1.5}
	.legend .mine-key{background:var(--muted);border:1.5px solid var(--ink)}
</style>
