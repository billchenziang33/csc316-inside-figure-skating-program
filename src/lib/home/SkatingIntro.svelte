<script>
	import { onMount } from 'svelte';
	import { JUMP_TYPES } from '../data/element-glossary.mjs';

	// The opening for newcomers: how figure skating is scored, told in scroll-driven scenes before any 3D.
	// Every competition number is read from the official rows; rule values are from the ISU rules for 2021–22.
	let { elements = [], segments = [] } = $props();

	const fmt = (n) => (n ?? 0).toFixed(2);
	const signed = (n) => `${n < 0 ? '−' : '+'}${fmt(Math.abs(n ?? 0))}`;

	// ── Facts for the scenes ──────────────────────────────────────────────
	let byId = $derived(new Map(elements.map((e) => [e.id, e])));
	let totals = $derived.by(() => {
		const sum = new Map();
		for (const s of segments) sum.set(s.skater, (sum.get(s.skater) ?? 0) + s.segment_score_TSS);
		return [...sum].sort((a, b) => b[1] - a[1]);
	});
	let gold = $derived(totals[0]?.[0] ?? 'Nathan Chen');
	let margin = $derived(totals.length > 1 ? totals[0][1] - totals[1][1] : 0);
	let goldSP = $derived(segments.find((s) => s.skater === gold && s.segment === 'SP'));
	let goldFS = $derived(segments.find((s) => s.skater === gold && s.segment === 'FS'));
	const programDots = (segment) => elements.filter((e) => e.skater === gold && e.segment === segment).sort((a, b) => a.element_order - b.element_order);
	let spDots = $derived(programDots('SP'));
	let fsDots = $derived(programDots('FS'));
	const GROUP_LABEL = { jump: 'Jump', spin: 'Spin', step_sequence: 'Step sequence', choreographic_sequence: 'Choreographic sequence' };

	// One element, two panels: Chen's free-skate quad Salchow, chosen because the nine grades vary.
	let example = $derived(byId.get('FS:1:3'));
	let grades = $derived([1, 2, 3, 4, 5, 6, 7, 8, 9].map((i) => example?.[`J${i}`] ?? 0));
	// The highest and lowest grades are dropped (one of each, even when tied).
	let dropped = $derived.by(() => {
		const order = grades.map((g, i) => [g, i]).sort((a, b) => a[0] - b[0] || a[1] - b[1]);
		return new Set([order[0]?.[1], order.at(-1)?.[1]]);
	});
	let trimmed = $derived(grades.filter((_, i) => !dropped.has(i)).reduce((s, g) => s + g, 0) / 7);

	let hanyu = $derived(byId.get('FS:4:1'));
	const AXEL_QUAD_BASE = JUMP_TYPES.find((t) => t.code === 'A').quadBase;
	let jumps = $derived(JUMP_TYPES.filter((t) => t.quadBase));
	const MAX_QUAD = 12.5;
	// ISU Scale of Values 2021–22: the toe loop at one to four turns.
	const TOE_LOOP = [{ code: '1T', name: 'Single', value: 0.4 }, { code: '2T', name: 'Double', value: 1.3 }, { code: '3T', name: 'Triple', value: 4.2 }, { code: '4T', name: 'Quad', value: 9.5 }];
	const CODE = [
		{ part: '4', label: 'turns', detail: 'quad' },
		{ part: 'Lz', label: 'jump', detail: 'Lutz' },
		{ part: '+', label: 'linked', detail: 'no step between' },
		{ part: '3', label: 'turns', detail: 'triple' },
		{ part: 'T', label: 'jump', detail: 'toe loop' }
	];
	const MARK_ROW = [
		{ mark: 'q', text: 'a quarter turn short' },
		{ mark: 'e', text: 'wrong take-off edge' },
		{ mark: '!', text: 'unclear edge' },
		{ mark: 'x', text: 'second half of the program: base value × 1.1', bonus: true }
	];

	// ── Scroll ────────────────────────────────────────────────────────────
	const SCENES = 9;
	let section = $state();
	let progress = $state(0);
	onMount(() => {
		const reduce = matchMedia('(prefers-reduced-motion: reduce)').matches;
		let target = 0, raf = 0, last = 0;
		const step = (now) => {
			const dt = last ? Math.min(64, now - last) : 16;
			last = now;
			const next = reduce ? target : progress + (target - progress) * (1 - Math.exp(-dt / 90));
			progress = Math.abs(target - next) < 0.0004 ? target : next;
			if (progress === target) { raf = 0; last = 0; } else raf = requestAnimationFrame(step);
		};
		const measure = () => {
			const box = section.getBoundingClientRect();
			target = Math.min(1, Math.max(0, -box.top / Math.max(1, box.height - innerHeight)));
			if (!raf) raf = requestAnimationFrame(step);
		};
		measure();
		addEventListener('scroll', measure, { passive: true });
		addEventListener('resize', measure);
		return () => { cancelAnimationFrame(raf); removeEventListener('scroll', measure); removeEventListener('resize', measure); };
	});

	// Scene i owns the slice [i/N, (i+1)/N] of the scroll. `local(i)` runs 0→1 across that slice.
	const clamp = (v) => Math.min(1, Math.max(0, v));
	const local = (i) => clamp(progress * SCENES - i);
	// Visibility of scene i: it fades in at the start of its slice and out at the end (the first never fades in).
	function seen(i) {
		const t = progress * SCENES - i;
		const fadeIn = i === 0 ? 1 : clamp(t / 0.14);
		const fadeOut = i === SCENES - 1 ? 1 : clamp((1 - t) / 0.14);
		return Math.min(fadeIn, fadeOut);
	}
	const veil = (o) => `opacity:${o};transform:translateY(${((1 - o) * 24).toFixed(1)}px);visibility:${o > 0.001 ? 'visible' : 'hidden'}`;
	// A part of a scene that appears once the scene's own progress passes `at`.
	const after = (i, at, span = 0.12) => clamp((local(i) - at) / span);

	// Choosing a skater here hands over to the jump story below.
	function scrollOn() {
		const next = section.nextElementSibling;
		next?.scrollIntoView({ behavior: matchMedia('(prefers-reduced-motion: reduce)').matches ? 'auto' : 'smooth' });
	}
</script>

<section id="intro" class="intro" bind:this={section} aria-labelledby="stage-heading" style:--scenes={SCENES}>
	<div class="pin">
		<div class="glow" aria-hidden="true" style:opacity={0.35 + 0.4 * progress}></div>

		<!-- 0 · Hook -->
		<header class="scene hero" style={veil(seen(0))}>
			<p class="eyebrow">New to figure skating? Start here.</p>
			<h1 id="stage-heading" tabindex="-1">What turns a skating move into points?</h1>
			<p class="sub">Every jump, spin and step on Olympic ice becomes a number. Scroll for two minutes and you will know how. Then watch it happen in 3D.</p>
			<p class="cue" aria-hidden="true"><span></span>Scroll</p>
		</header>

		<!-- 1 · Format -->
		<div class="scene split" style={veil(seen(1))}>
			<div class="copy">
				<p class="kicker">1 · The format</p>
				<h2>Two programs.<br />One medal.</h2>
				<p>Every skater performs twice. First a <b>short program</b>: about 2 minutes 40 seconds, {spDots.length} required elements. Two days later, the <b>free skate</b>: 4 minutes, {fsDots.length} elements. The two scores are added together.</p>
			</div>
			<div class="visual programs">
				{#each [['Short program', '2:40', spDots, goldSP], ['Free skate', '4:00', fsDots, goldFS]] as [label, time, dots, seg], row (label)}
					<div class="program">
						<p class="program-head"><b>{label}</b><span>{time}</span><span class="pts" style:opacity={after(1, 0.55 + row * 0.1)}>{fmt(seg?.segment_score_TSS)}</span></p>
						<ol class="dots">
							{#each dots as dot, i (dot.id)}
								<li class="dot {dot.element_group}" title={`${dot.element_code_raw} · ${GROUP_LABEL[dot.element_group]}`} style:opacity={after(1, 0.08 + row * 0.18 + i * 0.025, 0.06)} style:transform={`scale(${0.4 + 0.6 * after(1, 0.08 + row * 0.18 + i * 0.025, 0.06)})`}><span class="sr-only">{dot.element_code_raw}</span></li>
							{/each}
						</ol>
					</div>
				{/each}
				<ul class="legend"><li class="jump">Jumps</li><li class="spin">Spins</li><li class="step_sequence">Step sequence</li><li class="choreographic_sequence">Choreo sequence</li></ul>
				<p class="result" style={veil(after(1, 0.72))}>{gold}: {fmt(goldSP?.segment_score_TSS)} + {fmt(goldFS?.segment_score_TSS)} = <b>{fmt((goldSP?.segment_score_TSS ?? 0) + (goldFS?.segment_score_TSS ?? 0))}</b><span>Gold, by {fmt(margin)} points.</span></p>
			</div>
		</div>

		<!-- 2 · Technical + components -->
		<div class="scene split" style={veil(seen(2))}>
			<div class="copy">
				<p class="kicker">2 · The score</p>
				<h2>Athletics and art, added together.</h2>
				<p><b class="c-tes">Technical elements</b>: every jump, spin and step, scored one by one. <b class="c-pcs">Program components</b>: five marks for skating skills, transitions, performance, composition and interpretation of the music. A fall costs a deduction.</p>
			</div>
			<div class="visual">
				<p class="bar-title">{gold}’s free skate</p>
				<div class="stack" role="img" aria-label={`Technical ${fmt(goldFS?.TES)} plus components ${fmt(goldFS?.PCS_factored)} equals ${fmt(goldFS?.segment_score_TSS)}`}>
					<span class="tes" style:flex-grow={(goldFS?.TES ?? 1) * after(2, 0.1, 0.3)}></span>
					<span class="pcs" style:flex-grow={(goldFS?.PCS_factored ?? 1) * after(2, 0.4, 0.3)}></span>
					<span class="rest" style:flex-grow={Math.max(0.001, (goldFS?.segment_score_TSS ?? 1) * (2 - after(2, 0.1, 0.3) - after(2, 0.4, 0.3)))}></span>
				</div>
				<dl class="sum">
					<div style:opacity={after(2, 0.15)}><dt>Technical</dt><dd class="c-tes">{fmt(goldFS?.TES)}</dd></div>
					<div style:opacity={after(2, 0.45)}><dt>Components</dt><dd class="c-pcs">+ {fmt(goldFS?.PCS_factored)}</dd></div>
					<div style:opacity={after(2, 0.6)}><dt>Deductions</dt><dd>− {fmt(goldFS?.deductions)}</dd></div>
					<div class="total" style:opacity={after(2, 0.7)}><dt>Program score</dt><dd>{fmt(goldFS?.segment_score_TSS)}</dd></div>
				</dl>
			</div>
		</div>

		<!-- 3 · Base value + GOE -->
		<div class="scene split" style={veil(seen(3))}>
			<div class="copy">
				<p class="kicker">3 · One element</p>
				<h2>Two panels score every move.</h2>
				<p>A <b>technical panel</b> names the move. That fixes its <b>base value</b>: what it is worth by the rules. Then <b>nine judges</b> grade how well it was done, from −5 to +5. Their verdict is the <b>GOE</b>, the grade of execution.</p>
			</div>
			<div class="visual panels">
				<p class="bar-title">{gold}’s quad Salchow, free skate</p>
				<div class="row-line" style:opacity={after(3, 0.05)}><span>Base value</span><b>{fmt(example?.base_value)}</b></div>
				<ol class="judges" aria-label="The nine judges’ grades">
					{#each grades as g, i (i)}
						<li class:out={dropped.has(i) && after(3, 0.45) > 0.5} style:opacity={after(3, 0.15 + i * 0.03, 0.08)}>{g > 0 ? `+${g}` : g}</li>
					{/each}
				</ol>
				<p class="note" style:opacity={after(3, 0.45)}>Drop the highest and lowest. The other seven average <b>{signed(trimmed)}</b>, and each point is worth 10% of the base value.</p>
				<div class="row-line" style:opacity={after(3, 0.6)}><span>GOE</span><b class="gain">{signed(example?.goe)}</b></div>
				<div class="row-line total" style:opacity={after(3, 0.72)}><span>Element score</span><b>{fmt(example?.panel_element_score)}</b></div>
			</div>
		</div>

		<!-- 4 · Six jumps -->
		<div class="scene split" style={veil(seen(4))}>
			<div class="copy">
				<p class="kicker">4 · The jumps</p>
				<h2>Six jumps. Tell them apart by the take-off.</h2>
				<p><b class="toe">Toe jumps</b> vault off the toe pick of the other skate. <b class="edge">Edge jumps</b> spring from the blade alone. The Axel is the only one that takes off forwards, so it needs an extra half turn.</p>
			</div>
			<ol class="visual jumps">
				{#each jumps as j, i (j.code)}
					<li style:opacity={after(4, 0.05 + i * 0.08)} style:transform={`translateX(${(1 - after(4, 0.05 + i * 0.08)) * 24}px)`}>
						<span class="code">{j.code}</span>
						<span class="jname">{j.name}<small class={j.takeoff}>{j.takeoff === 'toe' ? 'Toe pick' : 'Edge'}</small></span>
						<span class="vbar"><i class={j.takeoff} style:width={`${(j.quadBase / MAX_QUAD) * 100 * after(4, 0.1 + i * 0.08, 0.2)}%`}></i></span>
						<span class="val">{fmt(j.quadBase)}</span>
					</li>
				{/each}
				<li class="caption-row">Base value of the quad version, lowest to highest</li>
			</ol>
		</div>

		<!-- 5 · Turns -->
		<div class="scene split" style={veil(seen(5))}>
			<div class="copy">
				<p class="kicker">5 · The turns</p>
				<h2>Every turn counts. The fourth counts most.</h2>
				<p>A jump can have one to four turns in the air. Points climb much faster than the turns: a quad toe loop is worth more than twice a triple. That is why the best skaters risk quads.</p>
			</div>
			<div class="visual turns">
				{#each TOE_LOOP as t, i (t.code)}
					<div class="col">
						<span class="num" style:opacity={after(5, 0.15 + i * 0.12)}>{fmt(t.value)}</span>
						<span class="tower" style:height={`${(t.value / 9.5) * 100 * after(5, 0.1 + i * 0.12, 0.2)}%`}></span>
						<b>{t.code}</b><small>{t.name}</small>
					</div>
				{/each}
			</div>
		</div>

		<!-- 6 · Code -->
		<div class="scene stacked" style={veil(seen(6))}>
			<div class="copy center">
				<p class="kicker">6 · The code</p>
				<h2>Now you can read a score sheet.</h2>
				<p>Officials write each move as a short code. Rotations, then the jump. A plus sign links jumps done back to back.</p>
			</div>
			<div class="visual code-anatomy" role="img" aria-label="4Lz+3T: a quad Lutz followed by a triple toe loop">
				{#each CODE as c, i (i)}
					<div class="piece" class:plus={c.part === '+'} style:opacity={after(6, 0.1 + i * 0.1)} style:transform={`translateY(${(1 - after(6, 0.1 + i * 0.1)) * 30}px)`}>
						<b>{c.part}</b><span>{c.label}</span><small>{c.detail}</small>
					</div>
				{/each}
			</div>
			<p class="decoded" style={veil(after(6, 0.65))}>= a quad Lutz, then a triple toe loop. <span>Spins and step sequences get a level from 1 to 4 instead, like <b>CCoSp4</b>.</span></p>
		</div>

		<!-- 7 · Marks -->
		<div class="scene split" style={veil(seen(7))}>
			<div class="copy">
				<p class="kicker">7 · The marks</p>
				<h2>One small symbol can cost a lot.</h2>
				<p>In Beijing, Yuzuru Hanyu tried a quad Axel: four and a half turns, a jump no one had landed in competition. The panel added <b class="loss">&lt;</b>, under-rotated: he landed it short.</p>
			</div>
			<div class="visual marks">
				<p class="big-code">4A<span class="loss" style:opacity={after(7, 0.15)}>&lt;</span></p>
				<div class="row-line" style:opacity={after(7, 0.25)}><span>Quad Axel base value</span><b><s style:text-decoration-color={after(7, 0.4) > 0.5 ? 'var(--loss)' : 'transparent'}>{fmt(AXEL_QUAD_BASE)}</s> → {fmt(hanyu?.base_value)}</b></div>
				<div class="row-line" style:opacity={after(7, 0.45)}><span>GOE</span><b class="loss">{signed(hanyu?.goe)}</b></div>
				<div class="row-line total" style:opacity={after(7, 0.55)}><span>Element score</span><b>{fmt(hanyu?.panel_element_score)}</b></div>
				<ul class="mark-row" style:opacity={after(7, 0.7)}>
					{#each MARK_ROW as m (m.mark)}<li class:bonus={m.bonus}><b>{m.mark}</b>{m.text}</li>{/each}
				</ul>
			</div>
		</div>

		<!-- 8 · Hand-off -->
		<div class="scene stacked handoff" style={veil(seen(8))}>
			<div class="copy center">
				<p class="kicker">You know the rules</p>
				<h2>Now watch them work.</h2>
				<p>Pick one of the ten best skaters in Beijing and follow their best clean jump, turn by turn, in 3D.</p>
			</div>
			<button class="primary press" onclick={scrollOn}>Choose a skater <span aria-hidden="true">↓</span></button>
			<p class="aside">Want every code and symbol? The full score-sheet guide is <a href="#codes">further down the page</a>.</p>
		</div>
	</div>
</section>

<style>
	.intro { position:relative; height:calc(var(--scenes) * 115vh + 100vh); }
	.pin { position:sticky; top:0; height:100vh; height:100svh; overflow:hidden; }

	.glow { position:absolute; inset:auto -20% -40% -20%; height:80%; pointer-events:none; background:radial-gradient(ellipse at 50% 100%, #64d2ff26, transparent 65%); }

	.scene { position:absolute; inset:0; display:grid; align-content:center; padding:72px clamp(1.25rem, 5vw, 4rem) 2rem; will-change:opacity, transform; }
	.split { grid-template-columns:minmax(0, 1fr) minmax(0, 1.1fr); gap:clamp(1.5rem, 5vw, 5rem); align-items:center; max-width:1240px; margin:0 auto; }
	.stacked { justify-items:center; text-align:center; gap:1.5rem; }

	.hero { text-align:center; justify-items:center; }
	.hero > * { animation:hero-in 900ms var(--ease-out) both; }
	.hero > :nth-child(2) { animation-delay:90ms; } .hero > :nth-child(3) { animation-delay:180ms; } .hero > :nth-child(4) { animation-delay:600ms; }
	@keyframes hero-in { from { opacity:0; transform:translateY(14px); } }
	.eyebrow { margin:0 0 1rem; color:var(--ice); font-size:clamp(1rem, 1.6vw, 1.3rem); font-weight:600; }
	h1 { text-wrap:balance; margin:0 auto; max-width:13ch; font:700 clamp(3rem, 8.4vw, 7.25rem)/1.02 var(--display); letter-spacing:-.045em; }
	h1:focus { outline:none; }
	.sub { margin:1.4rem auto 0; max-width:36rem; color:var(--muted); font-size:clamp(1.05rem, 1.7vw, 1.35rem); line-height:1.45; font-weight:500; }
	.cue { margin:3rem 0 0; display:grid; justify-items:center; gap:.6rem; color:var(--faint); font-size:.75rem; letter-spacing:.08em; text-transform:uppercase; }
	.cue span { width:1px; height:42px; background:linear-gradient(var(--ice), transparent); animation:cue 1.8s var(--ease) infinite; transform-origin:top; }
	@keyframes cue { 0% { transform:scaleY(0); opacity:1; } 70% { transform:scaleY(1); opacity:1; } 100% { transform:scaleY(1); opacity:0; } }

	.kicker { margin:0 0 .8rem; color:var(--ice); font-size:.9rem; font-weight:600; letter-spacing:.01em; }
	.copy h2 { text-wrap:balance; margin:0 0 1rem; font:700 clamp(2.2rem, 4.6vw, 4rem)/1.04 var(--display); letter-spacing:-.04em; }
	.copy p:not(.kicker) { margin:0; color:var(--muted); font-size:clamp(1.02rem, 1.45vw, 1.25rem); line-height:1.5; font-weight:500; max-width:34rem; }
	.copy b { color:var(--ink); font-weight:600; }
	.center { text-align:center; } .center p { margin-inline:auto !important; }
	.c-tes { color:var(--ice) !important; } .c-pcs { color:var(--gold) !important; }
	.toe { color:var(--gold) !important; } .edge { color:var(--ice) !important; }
	.gain { color:var(--gain) !important; } .loss { color:var(--loss) !important; }

	.visual { background:#161617d9; border:1px solid #ffffff14; border-radius:28px; padding:clamp(1.25rem, 3vw, 2.25rem); backdrop-filter:blur(16px); -webkit-backdrop-filter:blur(16px); }
	.bar-title { margin:0 0 1rem; color:var(--muted); font-size:.85rem; font-weight:600; }

	/* 1 · programs */
	.programs { display:grid; gap:1.4rem; }
	.program-head { display:flex; align-items:baseline; gap:.6rem; margin:0 0 .6rem; font-size:.95rem; }
	.program-head span { color:var(--muted); font-size:.8rem; }
	.program-head .pts { margin-left:auto; color:var(--ink); font:700 1.4rem var(--display); letter-spacing:-.02em; }
	.dots { display:flex; flex-wrap:wrap; gap:.45rem; list-style:none; margin:0; padding:0; }
	.dot { width:clamp(22px, 2.6vw, 30px); aspect-ratio:1; border-radius:50%; }
	.dot.jump, .legend .jump::before { background:var(--c-jump); }
	.dot.spin, .legend .spin::before { background:var(--c-spin); }
	.dot.step_sequence, .legend .step_sequence::before { background:var(--c-step); }
	.dot.choreographic_sequence, .legend .choreographic_sequence::before { background:var(--c-choreo); }
	.legend { display:flex; flex-wrap:wrap; gap:.4rem 1rem; list-style:none; margin:0; padding:0; color:var(--muted); font-size:.75rem; }
	.legend li { display:flex; align-items:center; gap:.35rem; }
	.legend li::before { content:''; width:9px; height:9px; border-radius:50%; }
	.result { margin:0; padding-top:1rem; border-top:1px solid var(--line); font-size:1rem; color:var(--muted); }
	.result b { color:var(--ink); font:700 1.6rem var(--display); }
	.result span { display:block; margin-top:.2rem; color:var(--gold); font-weight:600; }

	/* 2 · stacked score */
	.stack { display:flex; height:54px; border-radius:14px; overflow:hidden; background:#ffffff0d; }
	.stack span { flex-basis:0; transition:flex-grow 120ms linear; }
	.stack .tes { background:var(--ice); } .stack .pcs { background:var(--gold); }
	.sum { display:grid; gap:.1rem; margin:1.2rem 0 0; }
	.sum div, .row-line { display:flex; justify-content:space-between; align-items:baseline; padding:.55rem 0; border-bottom:1px solid var(--line); }
	.sum dt, .row-line span { color:var(--muted); font-size:.92rem; }
	.sum dd { margin:0; font:600 1.3rem var(--display); }
	.sum .total, .row-line.total { border-bottom:0; }
	.sum .total dd, .row-line.total b { font:700 2.1rem var(--display); letter-spacing:-.02em; }
	.row-line b { font:600 1.3rem var(--display); }

	/* 3 · judges */
	.judges { display:grid; grid-template-columns:repeat(9, 1fr); gap:.35rem; list-style:none; margin:1rem 0 .8rem; padding:0; }
	.judges li { display:grid; place-items:center; aspect-ratio:1; border-radius:10px; background:var(--gain-bg); color:var(--gain); font:600 clamp(.8rem, 1.2vw, 1rem) var(--display); transition:opacity var(--dur) var(--ease), transform var(--dur) var(--ease), background-color var(--dur) var(--ease); }
	.judges li.out { background:#ffffff0a; color:var(--faint); text-decoration:line-through; transform:scale(.86); }
	.note { margin:0 0 .4rem; color:var(--muted); font-size:.9rem; line-height:1.45; }
	.note b { color:var(--ink); }

	/* 4 · jumps */
	.jumps { list-style:none; margin:0; display:grid; gap:.55rem; }
	.jumps li { display:grid; grid-template-columns:2.6rem 8.5rem 1fr 3rem; align-items:center; gap:.8rem; }
	.code { font:700 1.2rem var(--display); }
	.jname { font-weight:600; font-size:.95rem; display:grid; }
	.jname small { font-size:.7rem; font-weight:600; }
	.jname small.toe { color:var(--gold); } .jname small.edge { color:var(--ice); }
	.vbar { height:10px; border-radius:5px; background:#ffffff0d; overflow:hidden; }
	.vbar i { display:block; height:100%; border-radius:5px; }
	.vbar i.toe { background:var(--gold); } .vbar i.edge { background:var(--ice); }
	.val { text-align:right; font-variant-numeric:tabular-nums; font-weight:600; }
	.jumps .caption-row { display:block; margin-top:.4rem; color:var(--faint); font-size:.75rem; }

	/* 5 · turns */
	.turns { display:grid; grid-template-columns:repeat(4, 1fr); gap:clamp(.6rem, 2vw, 1.4rem); align-items:end; height:min(46vh, 380px); }
	.col { display:grid; grid-template-rows:auto 1fr auto auto; justify-items:center; height:100%; text-align:center; }
	.col .num { font:700 clamp(1.1rem, 1.8vw, 1.5rem) var(--display); margin-bottom:.4rem; align-self:end; }
	.tower { align-self:end; width:100%; max-width:84px; border-radius:12px 12px 4px 4px; background:linear-gradient(to top, #64d2ff55, var(--ice)); min-height:2px; }
	.col b { margin-top:.6rem; font:700 1.2rem var(--display); }
	.col small { color:var(--muted); font-size:.8rem; }

	/* 6 · code */
	.code-anatomy { display:flex; flex-wrap:wrap; justify-content:center; gap:clamp(.4rem, 1.2vw, .9rem); background:none; border:0; backdrop-filter:none; -webkit-backdrop-filter:none; padding:0; }
	.piece { display:grid; justify-items:center; gap:.2rem; min-width:clamp(70px, 9vw, 120px); padding:1rem .6rem .9rem; border-radius:20px; background:var(--card); border:1px solid var(--line); border-top:4px solid var(--ice); }
	.piece.plus { border-top-color:var(--gold); }
	.piece b { font:700 clamp(2.6rem, 6vw, 4.6rem)/1 var(--display); letter-spacing:-.04em; }
	.piece span { font-weight:600; font-size:.85rem; }
	.piece small { color:var(--muted); font-size:.72rem; max-width:7rem; }
	.decoded { margin:0; font:600 clamp(1.2rem, 2.2vw, 1.7rem)/1.3 var(--display); }
	.decoded span { display:block; margin-top:.6rem; color:var(--muted); font:500 1rem/1.4 var(--sans); }
	.decoded span b { color:var(--gold); }

	/* 7 · marks */
	.big-code { margin:0 0 .6rem; font:700 clamp(3.5rem, 8vw, 6rem)/1 var(--display); letter-spacing:-.04em; }
	.big-code span { margin-left:.05em; text-shadow:0 0 24px #ff453a88; }
	.row-line s { color:var(--faint); text-decoration-thickness:2px; margin-right:.2rem; }
	.mark-row { display:grid; gap:.4rem; list-style:none; margin:1rem 0 0; padding:1rem 0 0; border-top:1px solid var(--line); font-size:.85rem; color:var(--muted); }
	.mark-row b { display:inline-block; min-width:1.8rem; margin-right:.5rem; padding:.05rem .35rem; border-radius:7px; background:var(--loss-bg); color:var(--loss-ink); text-align:center; }
	.mark-row .bonus b { background:var(--gain-bg); color:var(--gain); }

	/* 8 · hand-off */
	.handoff .primary { padding:.9rem 1.6rem; border:0; border-radius:980px; background:var(--button); color:#fff; font:600 1.05rem var(--sans); cursor:pointer; transition:background-color var(--dur-fast) var(--ease), transform var(--dur-fast) var(--ease); }
	.handoff .primary:hover { background:#0077ed; }
	.handoff .primary:active { transform:scale(.97); }
	.aside { margin:0; color:var(--faint); font-size:.85rem; }
	.aside a { color:var(--blue); }

	@media (max-width: 900px) {
		.split { grid-template-columns:1fr; align-content:center; gap:1.2rem; }
		.copy h2 { font-size:clamp(1.9rem, 7vw, 2.6rem); }
		.copy p:not(.kicker) { font-size:.98rem; }
		.visual { padding:1rem 1.1rem; border-radius:20px; }
		.jumps li { grid-template-columns:2.2rem 6.5rem 1fr 2.6rem; gap:.5rem; }
		.turns { height:30vh; }
		.sum .total dd, .row-line.total b { font-size:1.6rem; }
		.mark-row { font-size:.78rem; }
	}
	@media (max-width: 734px) {
		.scene { padding-top:64px; }
		.legend { display:none; }
	}
</style>
