<script lang="ts">
  import { onMount } from 'svelte';
  import './+page.css';
  import { content } from './content';

  let menuOpen = $state(false);
  let language = $state<'es' | 'en'>('es');
  let t = $derived(content[language]);

  onMount(() => {
    const saved = localStorage.getItem('portfolio-language');
    if (saved === 'es' || saved === 'en') language = saved;
    document.documentElement.lang = language;
  });

  function setLanguage(next: 'es' | 'en') {
    language = next;
    localStorage.setItem('portfolio-language', next);
    document.documentElement.lang = next;
  }
</script>

<svelte:head>
  <title>{t.title}</title>
  <meta name="description" content={t.description} />
</svelte:head>

<header class="header">
  <a class="logo" href="#inicio"><span>&gt;</span> andreacit<span class="cursor">_</span></a>
  <button class="menu-button" aria-label={t.menu} aria-expanded={menuOpen} onclick={() => menuOpen = !menuOpen}>☰</button>
  <nav class:open={menuOpen} aria-label="Navigation">
    <a href="#inicio" onclick={() => menuOpen = false}>{t.navHome}</a>
    <a href="#portafolio" onclick={() => menuOpen = false}>{t.navPortfolio}</a>
    <a href="#sobre-mi" onclick={() => menuOpen = false}>{t.navAbout}</a>
  </nav>
  <div class="language-switch" aria-label="Language / Idioma">
    <button class:active={language === 'es'} aria-pressed={language === 'es'} onclick={() => setLanguage('es')}>ES</button>
    <span>/</span>
    <button class:active={language === 'en'} aria-pressed={language === 'en'} onclick={() => setLanguage('en')}>EN</button>
  </div>
  <span class="availability"><i></i> {t.available}</span>
</header>

<main>
  <section class="hero wrap" id="inicio">
    <div class="hero-copy">
      <p class="eyebrow"><span>andreacit@portfolio</span>:~$ whoami</p>
      <h1>{t.greeting} <em>Andrea Citlalli<span>.</span></em></h1>
      <p class="role">{t.role} <b>//</b> {t.focus}</p>
      <p class="intro">{t.intro}</p>
      <a class="cta" href="#portafolio"><span>&gt;_</span> {t.explore} <span>↗</span></a>
    </div>
    <div class="terminal" aria-label={t.terminalLabel}>
      <div class="terminal-bar"><span class="dots"><i></i><i></i><i></i></span><span>andreacit@portfolio: ~</span><span>⌘</span></div>
      <div class="terminal-body">
        <p><span class="mint">andreacit@portfolio</span>:<span class="lavender">~</span>$ cat profile.json</p>
        <div class="json">&#123;
          <p><span class="lavender">"role"</span>: <span class="peach">"{t.jsonRole}"</span>,</p>
          <p><span class="lavender">"interests"</span>: [<span class="peach">"{t.jsonInterests[0]}"</span>, <span class="peach">"{t.jsonInterests[1]}"</span>],</p>
          <p><span class="lavender">"status"</span>: <span class="peach">"{t.jsonStatus}"</span></p>
        &#125;</div>
        <p class="gap"><span class="mint">andreacit@portfolio</span>:<span class="lavender">~</span>$ ls projects/</p>
        <p><span class="peach">unrealircd-case/</span> &nbsp; <span class="yellow">labcode/</span></p>
        <p class="gap"><span class="mint">andreacit@portfolio</span>:<span class="lavender">~</span>$ <span class="block-cursor"></span></p>
      </div>
    </div>
  </section>

  <section class="portfolio wrap" id="portafolio">
    <div class="section-rule"><span>01 / {t.portfolio}</span><span>INDEX.HTML</span></div>
    <div class="section-intro"><h2>{t.featured}<span>.</span></h2><p>{t.featuredDescription}</p></div>
    <article class="case">
      <div class="panel-bar"><span class="dots"><i></i><i></i><i></i></span><span>unrealircd-case / README.md</span><span>{t.academic}</span></div>
      <div class="case-inner">
        <div class="case-heading">
          <div><p class="label"><span>&gt;</span> {t.security}</p><h3>UnrealIRCd <em>3.2.8.1</em></h3><p>{t.caseSubtitle}</p></div>
          <div class="cve"><span>{t.vulnerability}</span><strong>CVE-2010-2075</strong></div>
          <figure class="case-visual"><img src="/case-collage.png" alt={t.caseImageAlt} loading="lazy" /></figure>
        </div>
        <p class="case-description">{t.caseDescription}</p>
        <div class="tags"><span>NMAP</span><span>NESSUS ESSENTIALS</span><span>METASPLOIT</span><span>VMWARE</span></div>
        <div class="subheading"><span>01 — {t.methods}</span><span>{t.fourPhases}</span></div>
        <div class="phases">
          {#each t.phases as phase, index}
            <div class="phase"><span class="phase-id">0{index + 1}</span><div><h4>{phase.name}</h4><code><span>$</span> {phase.command}</code><p>{phase.detail}</p></div></div>
          {/each}
        </div>
        <div class="results">
          <div><span>{t.observed}</span><h4>{t.observedTitle} <em>root</em></h4><p>{t.observedText}</p></div>
          <div><span>{t.mitigation}</span><h4>{t.mitigationTitle}</h4><p>{t.mitigationText}</p></div>
        </div>
        <p class="scope">ⓘ {t.scope}</p>
      </div>
    </article>

    <article class="labcode">
      <div class="labcode-intro">
        <p class="label"><span>&gt;</span> {t.software}</p>
        <h3>LabCode<span>.</span></h3>
        <div class="labcode-objective"><span>{t.objectiveLabel}</span><p>{t.objective}</p></div>
        <p>{t.labOne}</p>
        <p>{t.labTwo}</p>
        <div class="tags"><span>SVELTEKIT</span><span>TYPESCRIPT</span><span>POSTGRESQL</span><span>API REST</span><span>{t.agentTag}</span></div>
      </div>
      <div class="labcode-showcase">
        <figure><div class="labcode-frame"><img src="/labcode-web.png" alt={t.webAlt} loading="lazy" /></div><figcaption>01 / {t.webCaption}</figcaption></figure>
        <figure><div class="labcode-frame"><img src="/labcode-cli.png" alt={t.agentAlt} loading="lazy" /></div><figcaption>02 / {t.agentCaption}</figcaption></figure>
      </div>
    </article>
  </section>

  <section class="about wrap" id="sobre-mi">
    <div><p class="label"><span>&gt;</span> ABOUT.MD</p><h2>{t.aboutTitle}<span>.</span></h2></div>
    <div><p>{t.aboutText}</p><div class="facts">
      <div><span>{t.location}</span><strong>{t.city}</strong></div>
      <div><span>{t.languages}</span><strong>{t.spanish} · {t.english}</strong></div>
      <div><span>{t.badges}</span><strong>Introduction to Cybersecurity<br />CCNA: Introduction to Networks</strong></div>
    </div>
      <div class="contact-links"><span>{t.contact}</span><a href="mailto:andreacit003@gmail.com">{t.emailLabel} ↗</a><a href="https://www.linkedin.com/in/andreacit" target="_blank" rel="noopener noreferrer">LinkedIn ↗</a></div>
    </div>
  </section>
</main>
<footer><div class="wrap footer-inner"><a class="logo" href="#inicio"><span>&gt;</span> andreacit<span class="cursor">_</span></a><span>© 2026 · {t.footer}</span><a href="#inicio">{t.back} ↑</a></div></footer>
