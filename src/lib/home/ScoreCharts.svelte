<script>
	import { arrive, leave } from '../motion.mjs';
	import { scrolly } from '../scrolly.mjs';
	import { levelledElements } from '../data/derived.mjs';
	import { opensWithQuad } from '../data/story-facts.mjs';
	import BaseVsPanel from '../charts/BaseVsPanel.svelte';
	import RotationGoe from '../charts/RotationGoe.svelte';
	import JumpCounts from '../charts/JumpCounts.svelte';
	import SpinStepLevels from '../charts/SpinStepLevels.svelte';
	import ScoreComparison from '../charts/ScoreComparison.svelte';

	// "What decides a score?" Five charts told as scroll steps, each answering one newcomer's question,
	// and each following the skater the reader picked at the top of the page.
	let { elements = [], segments = [], skater = '', selectedId = null, onSelect = () => {} } = $props();

	const fmt = (n) => (n ?? 0).toFixed(2);
	const count = (rows, test) => rows.filter(test).length;

	let jumps = $derived(elements.filter((e) => e.element_group === 'jump'));
	let levelled = $derived(levelledElements(elements));
	let programs = $derived(segments.filter((s) => s.skater === skater));

	// The picked skater's own numbers, for the text beside each chart.
	let mine = $derived.by(() => {
		const own = elements.filter((e) => e.skater === skater);
		const ownJumps = own.filter((e) => e.element_group === 'jump').sort((a, b) => (a.segment === b.segment ? a.element_order - b.element_order : a.segment === 'SP' ? -1 : 1));
		const quads = ownJumps.filter(opensWithQuad);
		const sp = programs.find((p) => p.segment === 'SP');
		const fs = programs.find((p) => p.segment === 'FS');
		const levels = levelledElements(own);
		return {
			jumpCodes: ownJumps.map((e) => e.element_code_raw),
			toeLoops: ownJumps.reduce((n, e) => n + (e.element_code_raw.match(/\dT/g)?.length ?? 0), 0),
			jumps: ownJumps.length,
			jumpsGained: count(ownJumps, (e) => e.goe > 0),
			quads: quads.length,
			quadsLost: count(quads, (e) => e.goe < 0),
			levels: levels.length,
			level4: count(levels, (e) => e.level === 4),
			sp, fs,
			total: (sp?.segment_score_TSS ?? 0) + (fs?.segment_score_TSS ?? 0)
		};
	});
	let quadsLost = $derived(count(jumps.filter(opensWithQuad), (e) => e.goe < 0));
	let quads = $derived(count(jumps, opensWithQuad));
	let othersLost = $derived(count(jumps.filter((e) => !opensWithQuad(e)), (e) => e.goe < 0));

	let steps = $derived([
		{
			chart: 'S01', kicker: '1 · The choices',
			title: 'Which jumps do skaters choose?',
			body: `Every program allows the same number of jumps, so skaters compete on which ones they pick. The toe loop is the favourite: it is the easiest jump to add to the end of a combination.`,
			you: `${skater} jumped ${mine.jumpCodes.join(', ')}. That includes ${mine.toeLoops} toe loop${mine.toeLoops === 1 ? '' : 's'}.`
		},
		{
			chart: 'S02', kicker: '2 · The risk',
			title: 'Are more turns always better?',
			body: `More turns mean a higher base value, but also more ways to go wrong. Points below the zero line lost points with the judges. ${quadsLost} of ${quads} jumps that started with a quad did, against ${othersLost} of ${jumps.length - quads} other jumps.`,
			you: mine.quads ? `${skater} tried ${mine.quads} quad${mine.quads === 1 ? '' : 's'}${mine.quadsLost ? `, and lost points on ${mine.quadsLost}.` : ' and lost points on none.'}` : `${skater} did not try a quad.`
		},
		{
			chart: 'S15', kicker: '3 · The payoff',
			title: 'Did the jumps pay off?',
			body: 'Each dot is one jump: its base value across, its final score up. Above the dashed line, the judges added points (GOE). Below it, they took points away.',
			you: `${mine.jumpsGained} of ${skater}’s ${mine.jumps} jumps gained points. The ringed dot is the jump you watched. Select any dot to read it in its program.`
		},
		{
			chart: 'S06', kicker: '4 · Beyond the jumps',
			title: 'What about spins and steps?',
			body: 'Spins and step sequences are not counted in turns. Instead the technical panel gives them a level from 1 to 4, and a higher level is worth more. Judges still add or take away points for how well they were done.',
			you: `${mine.level4} of ${skater}’s ${mine.levels} spins and step sequences reached level 4.`
		},
		{
			chart: 'S12', kicker: '5 · The total',
			title: `How does it all add up for ${skater}?`,
			body: 'Technical element points are the first bar. Program components, the artistry marks, add the rest, and any deductions come off.',
			you: mine.sp && mine.fs ? `Short program ${fmt(mine.sp.segment_score_TSS)} plus free skate ${fmt(mine.fs.segment_score_TSS)}: ${fmt(mine.total)} points in all.` : ''
		}
	]);

	let chart = $state('S01');
	let step = $derived(steps.find((s) => s.chart === chart) ?? steps[0]);
</script>

<section class="charts" id="scores" aria-labelledby="scores-heading">
	<div class="intro">
		<h2 id="scores-heading">So what decides a score?</h2>
		<p>Five questions, five charts. Every chart follows {skater || 'your skater'}.</p>
	</div>

	<div class="board">
		<ol class="steps" use:scrolly={{ onStep: (key) => (chart = key), initial: 'S01' }}>
			{#each steps as s (s.chart)}
				<li data-step={s.chart} class:current={s.chart === chart}>
					<div class="card">
						<p class="kicker">{s.kicker}</p>
						<h3 tabindex="-1">{s.title}</h3>
						<p>{s.body}</p>
						{#if skater && s.you}<p class="you">{s.you}</p>{/if}
					</div>
				</li>
			{/each}
		</ol>
		<div class="graphic">
			<div class="canvas stack">
				{#key step.chart}
					<div in:arrive={{ delay: 80, duration: 320 }} out:leave>
						{#if step.chart === 'S15'}<BaseVsPanel elements={jumps} {selectedId} {onSelect} highlight={skater} />
						{:else if step.chart === 'S02'}<RotationGoe {elements} highlight={skater} />
						{:else if step.chart === 'S01'}<JumpCounts {elements} />
						{:else if step.chart === 'S06'}<SpinStepLevels elements={levelled} highlight={skater} />
						{:else}<ScoreComparison segments={programs} />{/if}
					</div>
				{/key}
			</div>
		</div>
	</div>
</section>

<style>
	.charts { padding:clamp(6rem, 16vh, 10rem) clamp(1rem, 4vw, 2rem) clamp(2rem, 6vh, 4rem); max-width:1240px; margin:0 auto; scroll-margin-top:52px; }
	.intro { text-align:center; max-width:46rem; margin:0 auto 2rem; }
	h2 { margin:0 0 1rem; font:700 clamp(2.5rem, 5.6vw, 4.5rem)/1.04 var(--display); letter-spacing:-.04em; }
	.intro p { margin:0; color:var(--muted); font-size:clamp(1.1rem, 1.6vw, 1.32rem); line-height:1.42; font-weight:500; }

	/* Text steps scroll on the left; the chart stays pinned on the right and changes as each step reaches the middle. */
	.board { display:grid; grid-template-columns:minmax(260px, .8fr) minmax(0, 2fr); gap:clamp(1.25rem, 3vw, 2.5rem); }
	.steps { list-style:none; margin:0; padding:0 0 20vh; }
	.steps li { min-height:80vh; display:flex; align-items:center; }
	.steps li:first-child { min-height:60vh; }
	.card { opacity:.3; transition:opacity var(--dur-slow) var(--ease); }
	li.current .card { opacity:1; }
	.kicker { margin:0 0 .5rem; color:var(--blue); font-size:.85rem; font-weight:600; }
	h3 { margin:0 0 .8rem; font:700 clamp(1.45rem, 2.2vw, 1.9rem)/1.12 var(--display); letter-spacing:-.03em; }
	h3:focus { outline:none; }
	.card p:not(.kicker) { margin:0 0 1rem; color:var(--muted); line-height:1.55; }
	.card .you { color:var(--ink); font-weight:500; padding-left:.8rem; border-left:2px solid var(--ice); }

	.graphic { position:sticky; top:52px; height:calc(100vh - 52px); height:calc(100svh - 52px); display:flex; align-items:center; }
	/* The charts' footnotes are left out here; the step text explains each chart. They still show on the step-by-step pages. */
	.canvas :global(.foot), .canvas :global(.note) { display:none; }
	.canvas { width:100%; min-width:0; padding:clamp(1.25rem, 2.5vw, 2.25rem); background:var(--card); border-radius:28px; overflow-x:auto; overflow-y:hidden; }

	@media (max-width: 1040px) {
		.board { grid-template-columns:1fr; }
		.graphic { order:-1; z-index:1; height:auto; top:52px; padding:.5rem 0; background:var(--bg); }
		.steps { margin-top:-2rem; }
		.steps li, .steps li:first-child { min-height:70vh; align-items:flex-end; padding-bottom:4vh; }
		.card { padding:1.2rem 1.3rem; background:#1d1d1fe6; border-radius:22px; position:relative; z-index:2; }
		.canvas > :global(* > *) { min-width:520px; }
	}
</style>
