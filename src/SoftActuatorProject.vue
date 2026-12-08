<template>
  <main class="case-study">
    <header class="topbar">
      <a class="brand" :href="homeUrl">Bihan Zhang</a>
      <a class="back-link" :href="`${homeUrl}#prototypes`"><span aria-hidden="true">&larr;</span> Back to prototypes</a>
    </header>

    <article>
      <section class="hero shell">
        <div class="hero__copy">
          <p class="eyebrow">Independent Technical Prototyping · Soft Robotics · 2025</p>
          <h1>Pneumatic Soft Actuator Prototyping</h1>
          <p class="lede">Five silicone pneumatic actuator structures explore how cavity shape and material constraints change the way each one moves.</p>
          <div class="chips"><span>Soft Robotics</span><span>Pneumatic Control</span><span>Tangible User Interface</span></div>
        </div>

      </section>

      <figure class="structure-map">
        <div class="structure-map__viewport">
          <img :src="asset('three-actuator-structures.jpg')" alt="Comparative technical drawing of three pneumatic soft actuator structures from resting state through inflation to full bending" />
        </div>
        <figcaption>The drawing compares the first three structures by cavity geometry, strain-limiting layer, dimensions, and bending state. Scroll sideways to view it on a smaller screen.</figcaption>
      </figure>

      <section class="principle">
        <div class="shell principle__inner">
          <div><p class="kicker">Shared actuation principle</p><h2>Asymmetric strain converts inflation into motion</h2></div>
          <div class="principle-copy">
            <p>Air entering the cavities stretches the silicone. Because the two sides do not stretch equally, the actuator bends. The shape and placement of the cavities determine where that bend develops.</p>
          </div>
        </div>
      </section>

      <section class="actuator shell">
        <header class="actuator__header"><div><p class="kicker">Architecture 01</p><h2>Segmented Bellows</h2></div><p>Separate chambers create a pronounced bend along the actuator.</p></header>
        <div class="actuator__body">
          <figure class="demo"><video autoplay muted loop playsinline controls preload="metadata" :poster="asset('segmented-bellows-poster.jpg')"><source :src="media('segmented-bellows.m4v')" type="video/mp4" /></video><figcaption>Fabricated prototype during inflation</figcaption></figure>
          <div class="analysis-list">
            <article><span>Cavity layout</span><p>A row of separate bellows divides the upper surface into repeated air chambers.</p></article>
            <article><span>Constraint</span><p>The continuous lower layer stretches less than the chamber side.</p></article>
            <article><span>Movement</span><p>Each chamber adds to the bend, bringing the actuator into a C shape.</p></article>
            <article><span>Engineering implication</span><p>The repeated chambers make the bending pattern easy to see.</p></article>
          </div>
        </div>
      </section>

      <section class="actuator actuator--light">
        <div class="shell">
          <header class="actuator__header"><div><p class="kicker">Architecture 02</p><h2>Continuous Tentacle</h2></div><p>The tapered body curls as it inflates.</p></header>
          <div class="actuator__body actuator__body--reverse">
            <figure class="demo"><video autoplay muted loop playsinline controls preload="metadata" :poster="asset('continuous-tentacle-poster.jpg')"><source :src="media('continuous-tentacle.m4v')" type="video/mp4" /></video><figcaption>Fabricated prototype during inflation</figcaption></figure>
            <div class="analysis-list">
              <article><span>Cavity layout</span><p>The tapered cavity carries air from the inlet toward the narrower tip.</p></article>
              <article><span>Constraint</span><p>The lower surface stretches less, directing the movement into a curl.</p></article>
              <article><span>Movement</span><p>The curl develops along the body until the tip rolls inward.</p></article>
              <article><span>Engineering implication</span><p>Its smooth outer surface has fewer exposed transitions than the segmented bellows design.</p></article>
            </div>
          </div>
        </div>
      </section>

      <section class="actuator shell">
        <header class="actuator__header"><div><p class="kicker">Architecture 03</p><h2>Central Expansion / Blooming</h2></div><p>Round air cavities are formed between two cast silicone layers using Vaseline as a release mask.</p></header>
        <div class="actuator__body">
          <figure class="demo"><video autoplay muted loop playsinline controls preload="metadata" :poster="asset('central-expansion-poster.jpg')"><source :src="media('central-expansion.m4v')" type="video/mp4" /></video><figcaption>Fabricated prototype during inflation</figcaption></figure>
          <div class="analysis-list">
            <article><span>Cavity layout</span><p>Circular unbonded areas between the two silicone layers form the air cavities.</p></article>
            <article><span>Fabrication</span><p>I cast a silicone base, applied Vaseline in circular areas, and poured a second silicone layer over it. The layers bonded around those areas, leaving cavities without an adhesive joint.</p></article>
            <article><span>Movement</span><p>When inflated, the circular pockets rise into rounded bulges as the actuator bends.</p></article>
            <article><span>Engineering implication</span><p>The Vaseline mask defines where the layers bond and where the air cavities remain open.</p></article>
          </div>
        </div>
      </section>

      <section class="actuator actuator--light">
        <div class="shell">
          <header class="actuator__header"><div><p class="kicker">Architecture 04</p><h2>Radial Three-Arm Actuator</h2></div><p>Three soft arms meet at a central hub and curl when inflated.</p></header>
          <div class="radial-demos">
            <video aria-label="Top-down actuation, full sequence" autoplay muted loop playsinline controls preload="metadata" :poster="asset('radial-three-arm-1-poster.jpg')"><source :src="media('radial-three-arm-1.mp4')" type="video/mp4" /></video>
            <video aria-label="Top-down actuation, detail" autoplay muted loop playsinline controls preload="metadata" :poster="asset('radial-three-arm-2-poster.jpg')"><source :src="media('radial-three-arm-2.mp4')" type="video/mp4" /></video>
            <video aria-label="Handheld actuation, side view" autoplay muted loop playsinline controls preload="metadata" :poster="asset('radial-three-arm-3-poster.jpg')"><source :src="media('radial-three-arm-3.mp4')" type="video/mp4" /></video>
          </div>
        </div>
      </section>

      <section class="actuator shell">
        <header class="actuator__header"><div><p class="kicker">Structure 05</p><h2>Angle Variations</h2></div><p>These videos show the 30°, 15°, and 0° variants in motion.</p></header>
        <div class="radial-demos angle-demos">
          <figure><video autoplay muted loop playsinline controls preload="metadata" :poster="asset('angle-30deg-poster.jpg')"><source :src="media('angle-30deg.mp4')" type="video/mp4" /></video><figcaption>30°</figcaption></figure>
          <figure><video autoplay muted loop playsinline controls preload="metadata" :poster="asset('angle-15deg-poster.jpg')"><source :src="media('angle-15deg.mp4')" type="video/mp4" /></video><figcaption>15°</figcaption></figure>
          <figure><video autoplay muted loop playsinline controls preload="metadata" :poster="asset('angle-0deg-poster.jpg')"><source :src="media('angle-0deg.mp4')" type="video/mp4" /></video><figcaption>0°</figcaption></figure>
        </div>
      </section>

      <section class="simulation shell">
        <p class="kicker">Simulation exploration</p>
        <h2>From standalone tests to parametric iteration</h2>
        <p class="prose">I first explored actuator geometry and displacement in a standalone simulator without Rhino. I then used Rhino and Grasshopper plugins to adjust the design and explore its motion in SOFA. The screenshot and video document this later Rhino-assisted version.</p>
        <div class="simulation-gallery">
          <figure><a :href="asset('simulation-parameters.jpg')" target="_blank" rel="noopener"><img :src="asset('simulation-parameters.jpg')" alt="Standalone Soft Pneumatic Designer interface showing design parameters and displacement, without Rhino" loading="lazy" decoding="async" /></a><figcaption>First version · standalone simulator without Rhino</figcaption></figure>
          <div class="simulation-parameters"><h3>Adjustable parameters</h3><ol><li>Air-chamber size</li><li>Wall thickness</li><li>Length</li><li>Width</li><li>Chamber shape</li><li>Pressure</li></ol></div>
          <figure><a :href="asset('simulation-rhino-sofa.jpg')" target="_blank" rel="noopener"><img :src="asset('simulation-rhino-sofa.jpg')" alt="Grasshopper parameter graph in Rhino alongside a SOFA soft gripper simulation" loading="lazy" decoding="async" /></a><figcaption>Second version · Rhino/Grasshopper-assisted geometry</figcaption></figure>
          <figure><video controls muted playsinline preload="none" :poster="asset('rhino-sofa-simulation-poster.jpg')"><source :src="media('rhino-sofa-simulation.mp4')" type="video/mp4" /></video><figcaption>Second version · SOFA motion test from the Rhino-assisted workflow</figcaption></figure>
        </div>
      </section>

      <section class="control">
        <div class="shell control__inner">
          <div><p class="kicker">Technical integration</p><h2>One control setup for different actuators</h2><p class="prose">In the electronically controlled setup, a touch sensor sent input to the Arduino UNO, which switched the electronic valve and air pumps. The schematic, components, and physical wiring are shown below.</p></div>
          <div class="integration-gallery">
            <figure class="integration-gallery__diagram"><a :href="asset('arduino-pneumatic-circuit.png')" target="_blank" rel="noopener"><img :src="asset('arduino-pneumatic-circuit.png')" alt="Arduino UNO pneumatic control diagram showing touch input, valve, air pumps, and actuator" decoding="async" /></a><figcaption>Arduino-controlled pneumatic circuit</figcaption></figure>
            <figure><a :href="asset('pneumatic-hardware-components.jpg')" target="_blank" rel="noopener"><img :src="asset('pneumatic-hardware-components.jpg')" alt="Electronic valve, air pumps, balloon, PWM switch line, cable ties, and tubing" decoding="async" /></a><figcaption>Hardware components</figcaption></figure>
            <figure><a :href="asset('pneumatic-hardware-wiring.jpg')" target="_blank" rel="noopener"><img :src="asset('pneumatic-hardware-wiring.jpg')" alt="Physical wiring of the Arduino board, touch sensor, air pumps, valve, and tubing" decoding="async" /></a><figcaption>Hardware wiring</figcaption></figure>
          </div>
        </div>
      </section>

      <section class="casting shell">
        <p class="kicker">Silicone casting</p>
        <h2>From mould design to actuator testing</h2>
        <div class="casting__scroll">
          <ol class="casting-process">
            <li><span>01</span>Design the mould</li>
            <li><span>02</span>3D print the mould</li>
            <li><span>03</span>Pour the silicone</li>
            <li><span>04</span>Cure and set</li>
            <li><span>05</span>Create air ports</li>
            <li><span>06</span>Test with a syringe</li>
            <li><span>07</span>Test with Arduino</li>
            <li><span>08</span>Record video and photos</li>
          </ol>
        </div>
        <div class="casting__scroll">
          <div class="casting-gallery">
            <figure><img :src="asset('casting-mould-design.png')" alt="Three-arm actuator mould design prepared for 3D printing" decoding="async" /><figcaption>Mould design and 3D printing</figcaption></figure>
            <figure><img :src="asset('casting-silicone-pour.jpg')" alt="Mixed silicone poured into the three-arm mould" decoding="async" /><figcaption>Silicone poured into the mould</figcaption></figure>
            <figure><img :src="asset('casting-demould.jpg')" alt="Cured silicone actuator being removed from its mould" decoding="async" /><figcaption>Demoulded after at least 24 hours</figcaption></figure>
            <figure><img :src="asset('casting-finished-actuator.jpg')" alt="Finished three-arm silicone actuator" decoding="async" /><figcaption>Finished silicone actuator</figcaption></figure>
          </div>
        </div>
      </section>

      <section class="concept shell">
        <p class="kicker">Design development</p>
        <h2>From sketch to physical prototype</h2>
        <div class="concept-gallery">
          <figure><img :src="asset('robot-form-sketch.jpg')" alt="Front-view sketch of the soft robotic form with two horns and three curved arms" loading="lazy" decoding="async" /><figcaption>Initial form sketch</figcaption></figure>
          <figure><img :src="asset('robot-concept-render.jpg')" alt="Concept rendering of the soft robotic form in white and silver with lime-green accents" loading="lazy" decoding="async" /><figcaption>Concept rendering</figcaption></figure>
          <figure><img :src="asset('robot-physical-prototype.jpg')" alt="Handheld 3D-printed robot housing with translucent silicone actuators" loading="lazy" decoding="async" /><figcaption>Fabricated prototype</figcaption></figure>
        </div>
      </section>

    </article>

    <footer class="footer shell"><p>Interested in this work?</p><a href="mailto:Zhangbihan621@outlook.com">Zhangbihan621@outlook.com</a><a class="back-link" :href="homeUrl">Return to Bihan Zhang’s academic website</a></footer>
  </main>
</template>

<script setup>
const homeUrl = import.meta.env.BASE_URL
const asset = (filename) => `${import.meta.env.BASE_URL}images/research/soft-actuator/${filename}`
const media = (filename) => `${import.meta.env.BASE_URL}media/research/soft-actuator/${filename}`
</script>

<style lang="scss" scoped>
.case-study{--lime:#b8ef70;--violet:#c8b7ff;--orange:#ffb020;--ink:#121016;min-height:100vh;color:#f8f7fb;background:radial-gradient(circle at 80% 2%,rgba(103,142,59,.17),transparent 34rem),#0b0a0e}.shell,.topbar{width:min(1120px,calc(100% - 3rem));margin:0 auto}.topbar{min-height:80px;display:flex;align-items:center;justify-content:space-between;border-bottom:1px solid rgba(255,255,255,.1)}.brand{font-weight:700}.back-link{color:#aaa5b0;font-size:.9rem}.back-link:hover{color:white}.eyebrow,.kicker{color:var(--lime);font-size:.72rem;font-weight:700;letter-spacing:.13em;text-transform:uppercase}h1{margin:1.15rem 0 1.4rem;font-size:clamp(2.7rem,6vw,5.5rem);line-height:.99;letter-spacing:-.055em}h2{margin-top:.7rem;font-size:clamp(1.8rem,3.6vw,3.1rem);line-height:1.1;letter-spacing:-.04em}.lede{max-width:720px;color:#c3bec8;font-size:clamp(1.05rem,2vw,1.3rem);line-height:1.7}.prose{color:#aaa4af;line-height:1.8}.hero{padding:7rem 0 6rem;display:grid;grid-template-columns:.95fr 1.05fr;gap:clamp(2.5rem,7vw,6rem);align-items:center}.chips{display:flex;flex-wrap:wrap;gap:.55rem;margin-top:2rem}.chips span{padding:.5rem .75rem;border:1px solid rgba(184,239,112,.28);border-radius:999px;color:#dcffad;font-size:.72rem}.hero-diagrams{display:grid;gap:.75rem}.hero-diagram{height:155px;padding:.25rem 1rem;border:1px solid rgba(255,255,255,.1);border-radius:1rem;background:rgba(255,255,255,.035)}.hero-diagram svg{width:100%;height:100%}.hero-diagram .skin{fill:rgba(221,242,230,.12);stroke:#d8f2e2;stroke-width:2}.hero-diagram .constraint{fill:none;stroke:var(--orange);stroke-width:4}.hero-diagram .separator{fill:none;stroke:#9dd0ae;stroke-width:2}.hero-diagram .cavity{fill:rgba(184,239,112,.16);stroke:var(--lime);stroke-width:1.5;stroke-dasharray:5 5}.hero-diagram .airline{fill:none;stroke:#9aa0aa;stroke-width:4}.hero-diagram .flow{fill:none;stroke:var(--lime);stroke-width:2}.principle{padding:5.5rem 0;background:#ece9f0;color:var(--ink)}.principle__inner{display:grid;grid-template-columns:.8fr 1.2fr;gap:clamp(3rem,8vw,7rem)}.principle .kicker,.actuator--light .kicker{color:#547427}.principle-copy>p{color:#5e5963;line-height:1.85}.principle-key{display:flex;flex-wrap:wrap;gap:1.2rem;margin-top:2rem;color:#5e5963;font-size:.78rem}.principle-key span{display:flex;align-items:center;gap:.45rem}.key{width:1.5rem;height:.35rem;display:inline-block;border-radius:1rem}.key--air{background:var(--lime)}.key--body{background:#9fb8a7}.key--constraint{background:var(--orange)}.actuator{padding:6rem 0;border-top:1px solid rgba(255,255,255,.1)}.actuator--light{width:auto;background:#ece9f0;color:var(--ink)}.actuator--light>.shell{width:min(1120px,calc(100% - 3rem))}.actuator__header{display:grid;grid-template-columns:1fr .65fr;gap:3rem;align-items:end}.actuator__header>p{color:#aaa4af;line-height:1.7}.actuator--light .actuator__header>p{color:#615c66}.actuator__body{margin-top:3rem;display:grid;grid-template-columns:1fr 1fr;gap:clamp(2rem,5vw,4rem);align-items:start}.actuator__body--reverse .demo{order:2}.demo{margin:0;padding:.6rem;border-radius:1rem;background:#151319}.demo video{width:100%;max-height:560px;display:block;border-radius:.65rem;background:#050505;object-fit:contain}.demo figcaption{padding:.7rem .3rem .25rem;color:#9d96a1;font-size:.74rem}.actuator--light .demo{background:#d8d4dd}.actuator--light .demo figcaption{color:#5e5963}.analysis-list article{padding:1rem 0;display:grid;grid-template-columns:9rem 1fr;gap:1rem;border-top:1px solid rgba(255,255,255,.12)}.analysis-list span{color:#d9d0ee;font-size:.7rem;font-weight:700;letter-spacing:.08em;text-transform:uppercase}.analysis-list p{color:#a6a0aa;line-height:1.65}.actuator--light .analysis-list article{border-color:rgba(18,16,22,.13)}.actuator--light .analysis-list span{color:#4d3f70}.actuator--light .analysis-list p{color:#615c66}.mechanism{margin-top:2.5rem;padding:1.4rem;display:grid;grid-template-columns:1fr auto 1fr;gap:2rem;align-items:center;border:1px solid rgba(255,255,255,.1);border-radius:1rem;background:#111015}.actuator--light .mechanism{border-color:rgba(18,16,22,.12);background:#dfdbe4}.state{display:grid;grid-template-columns:5rem 1fr;gap:1rem;align-items:center}.state strong{color:#8f8994;font-size:.7rem;text-transform:uppercase;letter-spacing:.08em}.pressure-arrow{display:flex;flex-direction:column;align-items:center;color:var(--lime);font-size:1.5rem}.pressure-arrow span{color:#8f8994;font-size:.63rem;letter-spacing:.08em;text-transform:uppercase}.segment-row{height:70px;display:flex;align-items:flex-end;gap:5px;border-bottom:4px solid var(--orange);transform-origin:left bottom}.segment-row i{width:12%;height:48px;border:2px solid #ccebd5;border-bottom:0;border-radius:7px 7px 0 0;background:rgba(184,239,112,.1)}.state--inflated .segment-row{transform:rotate(-13deg) skewY(-5deg)}.state--inflated .segment-row i{height:58px}.tentacle-shape{height:45px;border:2px solid #ccebd5;border-bottom:4px solid var(--orange);border-radius:24px 80% 80% 24px;background:linear-gradient(90deg,rgba(184,239,112,.08),rgba(184,239,112,.25));transform-origin:left}.state--inflated .tentacle-shape{height:75px;border-radius:80% 30% 70% 40%;transform:rotate(-15deg) skewX(-18deg)}.bloom-shape{height:60px;display:flex;align-items:flex-end;border-bottom:4px solid var(--orange)}.bloom-shape i{width:30%;height:22px;border:2px solid #ccebd5;border-bottom:0;border-radius:50% 50% 0 0;background:rgba(184,239,112,.1)}.state--inflated .bloom-shape i:nth-child(1){height:38px}.state--inflated .bloom-shape i:nth-child(2){height:58px}.state--inflated .bloom-shape i:nth-child(3){height:47px}.control{padding:6rem 0;background:#17151b}.control__inner{display:grid;grid-template-columns:.65fr 1.35fr;gap:clamp(3rem,7vw,6rem)}.control .prose{margin-top:1.4rem}.system-flow{display:grid;grid-template-columns:1fr auto 1fr auto 1fr auto 1fr;gap:.5rem;align-items:center}.system-flow article{min-height:155px;padding:1rem;display:flex;flex-direction:column;justify-content:space-between;border-top:2px solid var(--lime);background:#0f0d13}.system-flow span{color:var(--lime);font:600 .72rem var(--font-mono)}.system-flow strong{font-size:.85rem}.system-flow i{color:#706a74;font-style:normal}.disclosure{padding:2.6rem 0;background:#111015}.disclosure__inner{display:grid;grid-template-columns:.4fr 1.6fr;gap:2rem}.disclosure strong{color:#d8d0ea}.disclosure p{color:#9d96a2;line-height:1.65}.footer{padding:4rem 0;display:grid;grid-template-columns:1fr 1fr;gap:1rem;border-top:1px solid rgba(255,255,255,.1)}.footer>p{color:#85808a}.footer>a:not(.back-link){font-size:clamp(1.3rem,3vw,2.3rem);font-weight:700;letter-spacing:-.04em}.footer .back-link{grid-column:2}
@media(max-width:900px){.shell,.topbar,.actuator--light>.shell{width:min(100% - 2rem,1120px)}.topbar{min-height:68px}.hero,.principle__inner,.control__inner{grid-template-columns:1fr}.hero{padding:5rem 0 4rem}.hero-diagram{height:125px}.principle,.actuator,.control{padding:4rem 0}.actuator__header,.actuator__body{grid-template-columns:1fr}.actuator__body--reverse .demo{order:0}.mechanism{grid-template-columns:1fr}.pressure-arrow{transform:rotate(90deg)}.state{grid-template-columns:4.5rem 1fr}.system-flow{grid-template-columns:1fr}.system-flow article{min-height:auto}.system-flow i{transform:rotate(90deg);text-align:center}.disclosure__inner,.footer{grid-template-columns:1fr}.footer .back-link{grid-column:auto}}
.hero{padding-bottom:3.5rem;display:block}.hero__copy{max-width:850px}.structure-map{width:min(1600px,calc(100% - 3rem));margin:0 auto 5rem}.structure-map__viewport{overflow-x:auto;border:1px solid rgba(255,255,255,.1);border-radius:1rem;background:#050505}.structure-map img{width:100%;min-width:960px;display:block}.structure-map figcaption{padding:.85rem .25rem 0;color:#8f8994;font-size:.75rem;line-height:1.6}
@media(max-width:900px){.structure-map{width:calc(100% - 2rem);margin-bottom:3.5rem}.structure-map img{min-width:860px}}
.radial-demos{margin-top:3rem;display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:1rem}.radial-demos video{width:100%;aspect-ratio:9/16;display:block;object-fit:cover}
.angle-demos figure{margin:0}.angle-demos figcaption{padding:.8rem 0 0;color:#c6becb;text-align:center;font-weight:600}
@media(max-width:700px){.radial-demos{grid-template-columns:1fr;max-width:420px;margin-inline:auto}}
.control__inner{display:block}.control__inner>div:first-child{max-width:760px}.integration-gallery{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:1.5rem;margin-top:3rem}.integration-gallery figure{min-width:0;margin:0}.integration-gallery__diagram{grid-column:1/-1}.integration-gallery a{display:block;background:#0b0a0e}.integration-gallery img{width:100%;height:auto;display:block}.integration-gallery__diagram img{max-height:700px;object-fit:contain}.integration-gallery figcaption{padding:.7rem 0 0;color:#aaa4af;font-size:.8rem}
@media(max-width:700px){.integration-gallery{grid-template-columns:1fr}.integration-gallery__diagram{grid-column:auto}}
.casting{padding:6rem 0;border-top:1px solid rgba(255,255,255,.1)}.casting__scroll{overflow-x:auto}.casting-process{display:grid;grid-template-columns:repeat(8,minmax(0,1fr));gap:1rem;min-width:1050px;margin:2rem 0 0;padding:0;list-style:none}.casting-process li{position:relative;min-height:112px;padding:.8rem;background:#17151b;border-top:2px solid var(--lime);font-size:.8rem;line-height:1.35;font-weight:600}.casting-process li span{display:block;margin-bottom:1.4rem;color:var(--lime);font:600 .72rem var(--font-mono)}.casting-process li:not(:last-child)::after{content:'→';position:absolute;right:-.8rem;top:46%;color:var(--lime);z-index:1}.casting-gallery{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:1rem;min-width:900px;margin-top:2.5rem}.casting-gallery figure{min-width:0;margin:0}.casting-gallery img{width:100%;aspect-ratio:4/3;display:block;object-fit:contain;background:#17151b}.casting-gallery figcaption{padding:.7rem 0 0;color:#aaa4af;font-size:.78rem;line-height:1.4}
@media(max-width:900px){.casting{padding:4rem 0}}
.concept{padding:6rem 0;border-top:1px solid rgba(255,255,255,.1)}.concept-gallery{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:1rem;margin-top:2.5rem}.concept-gallery figure{min-width:0;margin:0}.concept-gallery img{width:100%;aspect-ratio:1;display:block;object-fit:cover;background:#f5f5f7}.concept-gallery figcaption{padding:.7rem 0 0;color:#aaa4af;font-size:.78rem}
@media(max-width:700px){.concept{padding:4rem 0}.concept-gallery{grid-template-columns:1fr}}
.simulation{padding:6rem 0;border-top:1px solid rgba(255,255,255,.1)}.simulation>.prose{max-width:800px;margin-top:1.5rem}.simulation-gallery{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:1.5rem;margin-top:3rem}.simulation-gallery figure{min-width:0;margin:0}.simulation-gallery img,.simulation-gallery video{width:100%;aspect-ratio:4/3;display:block;object-fit:contain;background:#111015}.simulation-gallery figcaption{padding:.7rem 0 0;color:#aaa4af;font-size:.8rem}.simulation-parameters{padding:1.5rem;background:#17151b;border-top:2px solid var(--lime)}.simulation-parameters h3{margin:0 0 1.5rem;font-size:1.2rem}.simulation-parameters ol{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:1.5rem 1rem;margin:0;padding:0;list-style:none;counter-reset:parameter}.simulation-parameters li{display:flex;align-items:center;gap:.75rem;font-size:.88rem;line-height:1.35}.simulation-parameters li::before{counter-increment:parameter;content:counter(parameter,decimal-leading-zero);flex:none;width:2.2rem;height:2.2rem;display:grid;place-items:center;border:1px solid var(--lime);border-radius:50%;color:var(--lime);font:600 .68rem var(--font-mono)}
@media(max-width:700px){.simulation{padding:4rem 0}.simulation-gallery{grid-template-columns:1fr}}
</style>
