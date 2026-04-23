<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Module 52: Blogging SEO | The Creator Plug Academy</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    html { scroll-behavior: smooth; }
    body {
      background: #080f0a;
      color: #d4dde3;
      font-family: Arial, Helvetica, sans-serif;
      line-height: 1.65;
    }
    a { color: #4ade80; }
    .page { max-width: 1140px; margin: 0 auto; padding: 28px; }
    .hero {
      background: radial-gradient(circle at 80% 20%, rgba(74,222,128,0.15), transparent 30%),
        linear-gradient(135deg, #020804 0%, #061209 52%, #0d1a0e 100%);
      border: 1px solid rgba(255,255,255,0.08);
      border-radius: 10px;
      color: white;
      display: grid;
      gap: 28px;
      grid-template-columns: 1.1fr 0.9fr;
      padding: 44px;
    }
    .badge {
      background: linear-gradient(90deg, #16a34a, #d97706);
      border-radius: 8px;
      display: inline-block;
      font-size: 12px;
      font-weight: 900;
      letter-spacing: 1px;
      margin-bottom: 18px;
      padding: 8px 12px;
      text-transform: uppercase;
    }
    h1 {
      font-size: clamp(42px, 7vw, 78px);
      line-height: 0.95;
      letter-spacing: -2px;
      margin-bottom: 18px;
    }
    .subtitle { color: rgba(255,255,255,0.84); font-size: 20px; max-width: 640px; }
    .nav { display: flex; flex-wrap: wrap; gap: 10px; margin-top: 24px; }
    .nav a {
      background: rgba(255,255,255,0.08);
      border: 1px solid rgba(255,255,255,0.18);
      border-radius: 8px;
      color: white;
      font-weight: 800;
      padding: 10px 14px;
      text-decoration: none;
      transition: background 0.2s;
    }
    .nav a:hover { background: rgba(255,255,255,0.15); }
    .stats { display: grid; gap: 12px; grid-template-columns: repeat(3, 1fr); margin-top: 26px; }
    .stat {
      background: rgba(255,255,255,0.06);
      border: 1px solid rgba(255,255,255,0.12);
      border-radius: 8px;
      padding: 16px;
      color: rgba(255,255,255,0.85);
    }
    .stat strong {
      color: #4ade80;
      display: block;
      font-size: 13px;
      letter-spacing: 1px;
      margin-bottom: 6px;
      text-transform: uppercase;
    }
    .blog-mock {
      background: rgba(0,0,0,0.4);
      border: 1px solid rgba(255,255,255,0.12);
      border-radius: 10px;
      padding: 22px;
    }
    .mock-browser {
      background: #0a1a0c;
      border: 1px solid rgba(74,222,128,0.2);
      border-radius: 8px;
      padding: 16px;
      min-height: 310px;
    }
    .mock-url {
      background: rgba(255,255,255,0.06);
      border-radius: 6px;
      color: #4ade80;
      font-size: 11px;
      font-weight: 700;
      letter-spacing: 0.5px;
      margin-bottom: 14px;
      padding: 7px 12px;
    }
    .mock-serp {
      background: rgba(255,255,255,0.04);
      border: 1px solid rgba(74,222,128,0.15);
      border-radius: 6px;
      margin-top: 10px;
      padding: 12px;
    }
    .mock-serp-title { color: #86efac; font-size: 14px; font-weight: 700; }
    .mock-serp-url { color: #16a34a; font-size: 11px; margin: 3px 0; }
    .mock-serp-desc { color: rgba(255,255,255,0.55); font-size: 12px; }
    .mock-rank {
      align-items: center;
      display: flex;
      gap: 8px;
      margin-top: 14px;
      flex-wrap: wrap;
    }
    .mock-rank span {
      background: rgba(74,222,128,0.12);
      border: 1px solid rgba(74,222,128,0.28);
      border-radius: 6px;
      color: #86efac;
      font-size: 11px;
      font-weight: 800;
      padding: 6px 9px;
    }
    .section {
      background: #0d1a10;
      border: 1px solid rgba(255,255,255,0.07);
      border-radius: 10px;
      margin-top: 20px;
      padding: 30px;
    }
    .section h2 {
      color: #4ade80;
      font-size: 32px;
      margin-bottom: 12px;
    }
    .section h3 {
      color: #fbbf24;
      font-size: 20px;
      margin: 22px 0 8px;
    }
    .lead {
      color: #9fb3be;
      font-size: 17px;
      max-width: 900px;
    }
    .grid { display: grid; gap: 14px; grid-template-columns: repeat(2, 1fr); margin-top: 18px; }
    .grid-3 { display: grid; gap: 14px; grid-template-columns: repeat(3, 1fr); margin-top: 18px; }
    .card {
      background: #112016;
      border: 1px solid rgba(74,222,128,0.12);
      border-radius: 8px;
      padding: 20px;
    }
    .card h3 {
      color: #4ade80;
      font-size: 17px;
      margin: 0 0 8px;
    }
    .card p, .card li { color: #b8cad4; }
    .section p, .section li, .section td, .section ol, .section ul { color: #b8cad4; }
    .section strong { color: #e2eaf0; }
    ul, ol { margin: 10px 0 0 22px; }
    li { margin: 8px 0; }
    table {
      border: 1px solid rgba(255,255,255,0.08);
      border-collapse: collapse;
      margin-top: 14px;
      width: 100%;
    }
    th, td {
      border-bottom: 1px solid rgba(255,255,255,0.07);
      padding: 12px;
      text-align: left;
      vertical-align: top;
    }
    th {
      background: #091510;
      color: #4ade80;
      font-size: 12px;
      letter-spacing: 1px;
      text-transform: uppercase;
    }
    tr:nth-child(even) td { background: rgba(255,255,255,0.025); }
    .callout {
      background: rgba(74,222,128,0.07);
      border-left: 4px solid #4ade80;
      border-radius: 8px;
      color: #a7f3c0;
      margin-top: 18px;
      padding: 16px 18px;
    }
    .callout strong { color: #4ade80; }
    .amber {
      background: rgba(251,191,36,0.08);
      border-left-color: #fbbf24;
      color: #fde68a;
    }
    .amber strong { color: #fbbf24; }
    .warning {
      background: rgba(239,68,68,0.08);
      border-left-color: #ef4444;
      color: #fecaca;
    }
    .warning strong { color: #ef4444; }
    .lesson {
      border-top: 1px solid rgba(255,255,255,0.07);
      margin-top: 26px;
      padding-top: 26px;
    }
    .lesson:first-of-type { border-top: 0; margin-top: 0; padding-top: 0; }
    .step-pill {
      background: linear-gradient(90deg, #16a34a, #d97706);
      border-radius: 20px;
      display: inline-block;
      font-size: 11px;
      font-weight: 900;
      letter-spacing: 1px;
      margin-bottom: 10px;
      padding: 4px 14px;
      text-transform: uppercase;
    }
    .footer { color: #3e5260; font-size: 14px; margin-top: 24px; text-align: center; }
    @media (max-width: 880px) {
      .hero, .grid, .grid-3, .stats { grid-template-columns: 1fr; }
      .hero { padding: 28px; }
      table, thead, tbody, th, td, tr { display: block; }
      th { display: none; }
    }
  </style>
</head>
<body>
  <main class="page">
    <section class="hero">
      <div>
        <span class="badge">Module 52</span>
        <h1>Blogging SEO</h1>
        <p class="subtitle">Build a blog that ranks on Google, grows organic traffic on autopilot, and turns readers into revenue — from niche selection to your first $10K month.</p>
        <nav class="nav">
          <a href="#foundation">Foundation</a>
          <a href="#keywords">Keywords</a>
          <a href="#content">Content</a>
          <a href="#technical">Technical</a>
          <a href="#monetize">Monetize</a>
          <a href="#scale">Scale</a>
          <a href="#plan">90-Day Plan</a>
        </nav>
        <div class="stats">
          <div class="stat"><strong>68% of Clicks</strong>Go to the top 5 Google results. Position 1 gets 27%+ of all clicks.</div>
          <div class="stat"><strong>Passive Income</strong>A ranked post earns traffic and revenue 24/7 with no ad spend.</div>
          <div class="stat"><strong>Compound Asset</strong>Content ranks longer the older and stronger your site becomes.</div>
        </div>
      </div>
      <div class="blog-mock">
        <div class="mock-browser">
          <div class="mock-url">🔍 google.com/search?q=best+productivity+tools+2025</div>
          <div class="mock-serp">
            <div class="mock-serp-title">15 Best Productivity Tools for 2025 (Tested &amp; Ranked)</div>
            <div class="mock-serp-url">yourblog.com › productivity › best-tools-2025</div>
            <div class="mock-serp-desc">We tested 40+ tools so you don't have to. Here's what actually works for getting more done every day...</div>
          </div>
          <div class="mock-serp">
            <div class="mock-serp-title" style="color:rgba(134,239,172,0.5)">Top 10 Apps to Be More Productive — Forbes</div>
            <div class="mock-serp-url" style="color:rgba(22,163,74,0.4)">forbes.com › productivity</div>
            <div class="mock-serp-desc" style="color:rgba(255,255,255,0.3)">A list of popular apps...</div>
          </div>
          <div class="mock-rank">
            <span>#1 Ranked</span><span>2,400 visits/mo</span><span>$840 affiliate/mo</span>
          </div>
        </div>
      </div>
    </section>
    <section id="foundation" class="section">
      <h2>Part 1: Foundation</h2>
      <p class="lead">Before you write a single word, you need to make three decisions that determine whether your blog succeeds or struggles: niche, platform, and domain. Getting these right compounds over time. Getting them wrong costs months.</p>

      <article class="lesson">
        <h3>Lesson 1: Choosing Your Niche</h3>
        <p>A good niche sits at the intersection of three things: audience demand, monetization potential, and your ability to consistently create content about it. Pick too broad and you compete with every major media site. Pick too narrow and there is no audience to find.</p>
        <table>
          <thead><tr><th>Niche Type</th><th>Examples</th><th>Monetization Fit</th><th>Competition</th></tr></thead>
          <tbody>
            <tr><td>Personal finance</td><td>Budgeting, credit cards, investing basics</td><td>Very high — affiliate + ads</td><td>High, but sub-niches are winnable</td></tr>
            <tr><td>Health &amp; wellness</td><td>Sleep, nutrition, fitness for moms</td><td>High — products + courses</td><td>High — requires E-E-A-T signals</td></tr>
            <tr><td>Home &amp; lifestyle</td><td>Organization, decor, DIY projects</td><td>Medium — ads + Amazon affiliate</td><td>Medium — visual content wins</td></tr>
            <tr><td>Food &amp; recipes</td><td>Quick dinners, meal prep, dietary niches</td><td>Medium — ads + brand deals</td><td>High — focus on a dietary angle</td></tr>
            <tr><td>Business &amp; side hustles</td><td>Freelancing, content creation, passive income</td><td>Very high — digital products + affiliate</td><td>Medium — people buy solutions</td></tr>
            <tr><td>Travel</td><td>Budget travel, van life, solo female travel</td><td>Medium — affiliate + ads</td><td>High — sub-niches survive</td></tr>
            <tr><td>Tech &amp; software</td><td>AI tools, SaaS reviews, coding for beginners</td><td>Very high — SaaS affiliate</td><td>Medium — moves fast</td></tr>
          </tbody>
        </table>
        <div class="callout amber">
          <strong>Niche Selection Test:</strong> Can you write 100 posts about this topic? Is there real money in it (products, affiliate programs, ads)? Can you rank in it without being a giant brand? If yes to all three, proceed.
        </div>
      </article>

      <article class="lesson">
        <h3>Lesson 2: Platform &amp; Hosting</h3>
        <div class="grid">
          <div class="card">
            <h3>WordPress.org (Recommended)</h3>
            <ul>
              <li>Full control over SEO, design, and monetization.</li>
              <li>Thousands of SEO plugins (Rank Math, Yoast).</li>
              <li>No platform restrictions on affiliate links or ads.</li>
              <li>Pair with Cloudflare for speed and security.</li>
            </ul>
          </div>
          <div class="card">
            <h3>Hosting Choices</h3>
            <ul>
              <li><strong>Starter:</strong> Hostinger or SiteGround (~$3–6/mo).</li>
              <li><strong>Growing:</strong> WP Engine or Kinsta for speed.</li>
              <li><strong>Must-have:</strong> SSL certificate (HTTPS) — Google ranks it.</li>
              <li>Page speed is a ranking factor — choose a fast host.</li>
            </ul>
          </div>
        </div>
      </article>

      <article class="lesson">
        <h3>Lesson 3: Domain &amp; Branding</h3>
        <ul>
          <li>Choose a <strong>.com</strong> domain — it's still the most trusted TLD.</li>
          <li>Keep it short, memorable, and easy to spell.</li>
          <li>Avoid exact-match domains (bestbudgetingtools.com) — they look spammy to Google now.</li>
          <li>Brand names beat keyword-stuffed domains (NerdWallet beats bestcreditcards.com).</li>
          <li>Check social media handle availability to keep branding consistent.</li>
        </ul>
        <div class="callout">
          <strong>Pro tip:</strong> A new domain takes 3–6 months to gain authority in Google's eyes. This is called the "Google Sandbox." Start publishing immediately — the clock starts when your first post is indexed.
        </div>
      </article>
    </section>

    <section id="keywords" class="section">
      <h2>Part 2: Keyword Research</h2>
      <p class="lead">Keyword research is deciding which battles to fight. You want keywords where real people are searching, where the intent matches your content, and where your new blog has a realistic chance of ranking on page one.</p>

      <article class="lesson">
        <h3>Lesson 4: Keyword Fundamentals</h3>
        <table>
          <thead><tr><th>Term</th><th>What It Means</th><th>Why It Matters</th></tr></thead>
          <tbody>
            <tr><td>Search Volume</td><td>How many times per month a keyword is searched.</td><td>High volume = more potential traffic, but usually more competition.</td></tr>
            <tr><td>Keyword Difficulty (KD)</td><td>How hard it is to rank on page one. Scored 0–100.</td><td>New blogs should target KD under 30 to start.</td></tr>
            <tr><td>Search Intent</td><td>What the searcher actually wants: information, comparison, or to buy.</td><td>Matching intent is as important as using the keyword.</td></tr>
            <tr><td>Long-Tail Keywords</td><td>3–5+ word phrases that are specific and lower volume.</td><td>Easier to rank, higher intent, faster results for new blogs.</td></tr>
            <tr><td>CPC (Cost Per Click)</td><td>What advertisers pay per click on that keyword.</td><td>High CPC = high commercial value = good affiliate or ad potential.</td></tr>
          </tbody>
        </table>
      </article>

      <article class="lesson">
        <h3>Lesson 5: Keyword Research Tools</h3>
        <div class="grid">
          <div class="card">
            <h3>Free Tools</h3>
            <ul>
              <li><strong>Google Search (autocomplete)</strong> — Type a keyword and see what Google suggests.</li>
              <li><strong>Google Search Console</strong> — See what keywords your existing pages rank for.</li>
              <li><strong>AnswerThePublic</strong> — Find questions people ask around a topic.</li>
              <li><strong>Google Keyword Planner</strong> — Free with a Google Ads account.</li>
            </ul>
          </div>
          <div class="card">
            <h3>Paid Tools (Worth It)</h3>
            <ul>
              <li><strong>Ahrefs</strong> — Best for competitor research and backlink analysis.</li>
              <li><strong>Semrush</strong> — Strong for keyword clusters and content gaps.</li>
              <li><strong>Mangools (KWFinder)</strong> — Budget-friendly, beginner-friendly UI.</li>
              <li><strong>Rank Math Pro</strong> — WordPress plugin with built-in keyword data.</li>
            </ul>
          </div>
        </div>
      </article>

      <article class="lesson">
        <h3>Lesson 6: The Keyword Targeting Strategy</h3>
        <p>New blogs should use a tiered keyword strategy. Start with low-competition keywords to build authority, then target mid-level keywords as your domain rating grows.</p>
        <table>
          <thead><tr><th>Stage</th><th>Target KD</th><th>Volume Range</th><th>Goal</th></tr></thead>
          <tbody>
            <tr><td>Months 1–3 (New Blog)</td><td>0–20</td><td>100–1,000/mo</td><td>Get indexed, build topical authority, earn first rankings.</td></tr>
            <tr><td>Months 4–9 (Growing)</td><td>20–40</td><td>1,000–5,000/mo</td><td>Build traffic and domain rating with consistent publishing.</td></tr>
            <tr><td>Month 10+ (Established)</td><td>40–60+</td><td>5,000–50,000/mo</td><td>Target high-value competitive terms backed by authority.</td></tr>
          </tbody>
        </table>
        <div class="callout">
          <strong>Topical Authority:</strong> Google rewards blogs that deeply cover a topic. Write 10–20 posts that cover every angle of your niche before diversifying. A cluster of related posts lifts all of them.
        </div>
      </article>
    </section>

    <section id="content" class="section">
      <h2>Part 3: Content Creation System</h2>
      <p class="lead">SEO content is not just good writing — it's writing that answers what searchers actually want, demonstrates expertise, and is structured so Google can understand and rank it.</p>

      <article class="lesson">
        <h3>Lesson 7: The 4 Search Intent Types</h3>
        <div class="grid">
          <div class="card">
            <h3>Informational</h3>
            <p>"How to start a blog" / "What is SEO" — The searcher wants to learn. Write detailed how-to guides and educational posts. Best for top-of-funnel and ad revenue.</p>
          </div>
          <div class="card">
            <h3>Navigational</h3>
            <p>"Ahrefs login" / "NerdWallet credit cards" — Searcher wants a specific site. Target these only if you're that brand.</p>
          </div>
          <div class="card">
            <h3>Commercial Investigation</h3>
            <p>"Best budgeting apps 2025" / "Ahrefs vs Semrush" — Searcher is comparing options before buying. Best for affiliate revenue.</p>
          </div>
          <div class="card">
            <h3>Transactional</h3>
            <p>"Buy Hostinger hosting" / "Rank Math coupon" — Searcher is ready to purchase. High conversion, very competitive.</p>
          </div>
        </div>
      </article>

      <article class="lesson">
        <h3>Lesson 8: On-Page SEO Essentials</h3>
        <table>
          <thead><tr><th>Element</th><th>Best Practice</th></tr></thead>
          <tbody>
            <tr><td>Title Tag</td><td>Include your primary keyword near the start. Keep under 60 characters. Make it compelling — it's your Google headline.</td></tr>
            <tr><td>Meta Description</td><td>150–160 characters. Include keyword naturally. Write for clicks, not just description.</td></tr>
            <tr><td>H1 Heading</td><td>One per page. Include your primary keyword. Usually matches the title.</td></tr>
            <tr><td>H2 / H3 Subheadings</td><td>Use related keywords and semantic variations. These are what scanners read.</td></tr>
            <tr><td>URL Slug</td><td>Short, keyword-focused, no dates. yourblog.com/best-budgeting-apps not /2025/01/15/the-best...</td></tr>
            <tr><td>Images</td><td>Use descriptive file names and alt text with keywords. Compress all images for speed.</td></tr>
            <tr><td>Internal Links</td><td>Link to 3–5 related posts from every article. Keeps readers on site and distributes authority.</td></tr>
            <tr><td>Word Count</td><td>Match what ranks. Check the top 5 results — aim for similar depth, not just length.</td></tr>
          </tbody>
        </table>
      </article>

      <article class="lesson">
        <h3>Lesson 9: Content Structure That Ranks</h3>
        <p>Google reads structure. Well-structured posts earn Featured Snippets, "People Also Ask" boxes, and higher click-through rates from search results.</p>
        <div class="grid">
          <div class="card">
            <h3>Post Structure Template</h3>
            <ul>
              <li><strong>H1:</strong> Primary keyword + benefit or intrigue.</li>
              <li><strong>Intro (100–150 words):</strong> Hook, state the problem, preview the solution.</li>
              <li><strong>H2 sections:</strong> One main idea per section, keyword in heading.</li>
              <li><strong>H3 subsections:</strong> Break long sections into scannable chunks.</li>
              <li><strong>Summary or FAQ:</strong> Answer "People Also Ask" questions to earn SERP features.</li>
              <li><strong>CTA:</strong> Every post should have a next step — related post, opt-in, or affiliate offer.</li>
            </ul>
          </div>
          <div class="card">
            <h3>E-E-A-T Signals</h3>
            <p style="margin-bottom:10px;">Google's quality rater guidelines use E-E-A-T: Experience, Expertise, Authoritativeness, Trustworthiness.</p>
            <ul>
              <li>Add an About page that establishes your credentials.</li>
              <li>Include author bios on every post.</li>
              <li>Cite sources, studies, and data.</li>
              <li>Show real experience: photos, results, screenshots.</li>
              <li>Update old posts regularly with new data and dates.</li>
            </ul>
          </div>
        </div>
        <div class="callout amber">
          <strong>Content Calendar Rule:</strong> Publish consistently — 2–4 posts per week for the first 3 months. Volume plus quality builds topical authority faster than perfecting one post per month.
        </div>
      </article>
    </section>

    <section id="technical" class="section">
      <h2>Part 4: Technical SEO</h2>
      <p class="lead">Technical SEO ensures Google can find, crawl, and index your content. You do not need to be a developer. You need to get a handful of fundamentals right and then stop overthinking it.</p>

      <article class="lesson">
        <h3>Lesson 10: Technical Foundations Checklist</h3>
        <table>
          <thead><tr><th>Item</th><th>How to Do It</th><th>Priority</th></tr></thead>
          <tbody>
            <tr><td>SSL Certificate (HTTPS)</td><td>Enable through your host — most include it free. Google penalizes HTTP sites.</td><td>Critical</td></tr>
            <tr><td>XML Sitemap</td><td>Generated automatically by Rank Math or Yoast. Submit to Google Search Console.</td><td>Critical</td></tr>
            <tr><td>robots.txt</td><td>Tells Google what to crawl and what to skip. WordPress plugins handle this.</td><td>High</td></tr>
            <tr><td>Page Speed</td><td>Use WP Rocket or LiteSpeed Cache. Compress images with ShortPixel. Aim for &lt;3 second load time.</td><td>High</td></tr>
            <tr><td>Mobile Responsiveness</td><td>Use a mobile-responsive theme. Test with Google's Mobile-Friendly Test tool.</td><td>Critical</td></tr>
            <tr><td>Core Web Vitals</td><td>Google's speed metrics: LCP, FID, CLS. Check in Search Console under "Experience."</td><td>High</td></tr>
            <tr><td>Canonical Tags</td><td>Prevent duplicate content issues. Rank Math handles this automatically.</td><td>Medium</td></tr>
            <tr><td>Schema Markup</td><td>Structured data that helps Google understand your content. Use Rank Math's built-in schema.</td><td>Medium</td></tr>
          </tbody>
        </table>
      </article>

      <article class="lesson">
        <h3>Lesson 11: Google Search Console Setup</h3>
        <ol>
          <li>Go to search.google.com/search-console and add your property.</li>
          <li>Verify ownership via your DNS provider or HTML tag (Rank Math can do this automatically).</li>
          <li>Submit your XML sitemap under Sitemaps &rarr; paste your sitemap URL &rarr; Submit.</li>
          <li>Check Coverage report weekly — fix any "Excluded" or "Error" pages.</li>
          <li>Check Performance report to find which queries bring traffic and which pages need improvement.</li>
          <li>Use URL Inspection to request indexing of new posts immediately after publishing.</li>
        </ol>
        <div class="callout">
          <strong>Search Console is your most important free tool.</strong> It shows exactly which keywords Google is ranking you for, your average position, click-through rate, and any technical issues. Check it weekly.
        </div>
      </article>

      <article class="lesson">
        <h3>Lesson 12: Link Building Basics</h3>
        <p>Backlinks — other websites linking to yours — are one of Google's strongest ranking signals. A new blog needs to earn authority from external sites over time.</p>
        <div class="grid">
          <div class="card">
            <h3>Starter Link Building</h3>
            <ul>
              <li>Write genuinely useful, linkable content (stats posts, tools, ultimate guides).</li>
              <li>Guest post on other blogs in your niche — include a link back to your site.</li>
              <li>Answer questions on Reddit, Quora, and Facebook Groups with links to relevant posts.</li>
              <li>Reach out to bloggers who mention topics you've covered and suggest your post.</li>
            </ul>
          </div>
          <div class="card">
            <h3>What to Avoid</h3>
            <ul>
              <li>Buying backlinks — Google penalizes link schemes.</li>
              <li>Low-quality directory submissions and link farms.</li>
              <li>Reciprocal link swaps at scale ("link to me, I'll link to you").</li>
              <li>Spammy blog comment links.</li>
              <li>Private blog networks (PBNs) — high risk, short-term gains.</li>
            </ul>
          </div>
        </div>
      </article>
    </section>

    <section id="monetize" class="section">
      <h2>Part 5: Monetization</h2>
      <p class="lead">A blog with organic traffic is one of the most efficient monetization platforms that exists. Multiple income streams can run simultaneously from the same content.</p>

      <article class="lesson">
        <h3>Lesson 13: Monetization Streams</h3>
        <table>
          <thead><tr><th>Stream</th><th>How It Works</th><th>Traffic Needed</th><th>Earning Potential</th></tr></thead>
          <tbody>
            <tr><td>Display Ads</td><td>Place ad networks like Mediavine, Raptive, or AdSense on your blog. Earn per 1,000 pageviews (RPM).</td><td>Mediavine: 50K sessions/mo. AdSense: any traffic.</td><td>$10–$50+ RPM depending on niche.</td></tr>
            <tr><td>Affiliate Marketing</td><td>Recommend products with tracked links. Earn commission when readers buy.</td><td>Low traffic can work with high-intent posts.</td><td>$50–$500+ per sale depending on product.</td></tr>
            <tr><td>Digital Products</td><td>Sell templates, ebooks, courses, or printables to your audience.</td><td>Small engaged audience beats large disengaged one.</td><td>100% margin, unlimited scalability.</td></tr>
            <tr><td>Sponsored Posts</td><td>Brands pay to be featured in or alongside your content.</td><td>10K+ monthly visitors or strong niche authority.</td><td>$500–$5,000+ per post depending on audience.</td></tr>
            <tr><td>Email List</td><td>Build a list from blog traffic. Promote products, affiliate offers, and launches to subscribers.</td><td>Any traffic — start building from day one.</td><td>$1–$5 per subscriber per month is industry benchmark.</td></tr>
            <tr><td>Services / Coaching</td><td>Use your blog to attract clients for freelance work, consulting, or coaching.</td><td>Low traffic needed — you only need a few clients.</td><td>$500–$5,000+ per client.</td></tr>
          </tbody>
        </table>
        <div class="callout amber">
          <strong>Stack your streams:</strong> The most profitable blogs combine display ads (passive) + affiliate (passive) + digital products (owned). Each post can earn from all three simultaneously.
        </div>
      </article>

      <article class="lesson">
        <h3>Lesson 14: Affiliate SEO — The High-Value Play</h3>
        <p>Affiliate posts targeting commercial investigation keywords ("best X for Y") are the highest-converting content type for new bloggers. One well-ranked roundup post can generate hundreds of dollars per month in passive commissions.</p>
        <div class="grid">
          <div class="card">
            <h3>High-Converting Post Types</h3>
            <ul>
              <li>"Best [product] for [audience]" roundups.</li>
              <li>"[Product A] vs [Product B]" comparisons.</li>
              <li>"[Product] Review: Is It Worth It?" deep dives.</li>
              <li>"Alternatives to [popular product]" posts.</li>
              <li>"[Tool] Coupon / Discount" pages.</li>
            </ul>
          </div>
          <div class="card">
            <h3>Affiliate Networks to Join</h3>
            <ul>
              <li><strong>Amazon Associates</strong> — physical products, 1–4% commission.</li>
              <li><strong>ShareASale &amp; CJ Affiliate</strong> — thousands of brands.</li>
              <li><strong>Impact.com</strong> — premium SaaS and brand programs.</li>
              <li><strong>Individual programs</strong> — software companies pay 20–40% recurring.</li>
              <li><strong>Creator Plug programs</strong> — recommend tools you actually use.</li>
            </ul>
          </div>
        </div>
      </article>
    </section>

    <section id="scale" class="section">
      <h2>Part 6: Scaling Your Blog</h2>
      <p class="lead">Once your blog is earning, scaling means publishing more, ranking higher, building your email list, and turning one revenue stream into five — without working 5x harder.</p>

      <article class="lesson">
        <h3>Lesson 15: Content Refresh Strategy</h3>
        <p>Old content that dropped in rankings is often faster to fix than writing new posts. Google rewards freshness and depth updates.</p>
        <ul>
          <li>Use Search Console to find posts ranking in positions 8–20 — these are closest to page one.</li>
          <li>Add new sections, updated statistics, and better images to thin posts.</li>
          <li>Update the publish date after a substantial refresh to signal freshness.</li>
          <li>Improve internal linking — add links from new posts to old ones to boost authority flow.</li>
          <li>Add FAQ sections to target People Also Ask boxes in search results.</li>
        </ul>
      </article>

      <article class="lesson">
        <h3>Lesson 16: Email List Building from Blog Traffic</h3>
        <div class="grid">
          <div class="card">
            <h3>Lead Magnet Ideas</h3>
            <ul>
              <li>Checklist or cheat sheet related to your most popular post.</li>
              <li>Free template (budget spreadsheet, content calendar, etc.).</li>
              <li>Mini email course (5-day challenge).</li>
              <li>Resource library — curated tools and links.</li>
              <li>Exclusive discount or early access to your product.</li>
            </ul>
          </div>
          <div class="card">
            <h3>Placement That Converts</h3>
            <ul>
              <li>Inline opt-in box within the post body (after intro or midway).</li>
              <li>Exit-intent popup (triggers when mouse moves toward browser close).</li>
              <li>Hello bar / sticky header bar on all pages.</li>
              <li>Content upgrade — offer a bonus PDF version of the post.</li>
              <li>About page and sidebar opt-in forms.</li>
            </ul>
          </div>
        </div>
      </article>

      <article class="lesson">
        <h3>Lesson 17: AI-Assisted Content Workflow</h3>
        <p>AI tools can dramatically speed up your research, outlining, and drafting — but Google ranks content with genuine expertise and experience. Use AI to accelerate, not to replace your voice and insights.</p>
        <table>
          <thead><tr><th>Task</th><th>AI Use</th><th>Human Layer Required</th></tr></thead>
          <tbody>
            <tr><td>Keyword research</td><td>Generate topic clusters and related keyword ideas.</td><td>Validate volume and intent in your keyword tool.</td></tr>
            <tr><td>Post outlines</td><td>Generate H2/H3 structure based on the target keyword.</td><td>Reorder and customize to match search intent.</td></tr>
            <tr><td>First draft</td><td>Generate section content based on your outline.</td><td>Edit for accuracy, add personal experience, verify facts.</td></tr>
            <tr><td>Meta descriptions</td><td>Generate 3–5 options per post.</td><td>Pick the one that sounds most compelling and natural.</td></tr>
            <tr><td>Content refresh</td><td>Identify gaps and suggest new sections.</td><td>Add real updated data and your perspective.</td></tr>
          </tbody>
        </table>
      </article>
    </section>

    <section id="plan" class="section">
      <h2>90-Day Blog Launch Plan</h2>

      <div class="grid-3">
        <div class="card">
          <span class="step-pill">Month 1</span>
          <h3>Build the Foundation</h3>
          <ul>
            <li>Choose niche and validate monetization.</li>
            <li>Register domain and set up WordPress hosting.</li>
            <li>Install Rank Math, WP Rocket, and ShortPixel.</li>
            <li>Set up Google Search Console and Analytics.</li>
            <li>Research 50 low-competition keywords (KD &lt; 20).</li>
            <li>Publish 8–10 informational posts.</li>
            <li>Set up email list and create a lead magnet.</li>
          </ul>
        </div>
        <div class="card">
          <span class="step-pill">Month 2</span>
          <h3>Build Content &amp; Authority</h3>
          <ul>
            <li>Publish 10–12 more posts covering your keyword cluster.</li>
            <li>Write 2–3 affiliate roundup posts ("best X for Y").</li>
            <li>Submit sitemap; use URL Inspection to index each post.</li>
            <li>Guest post on 2 other blogs for backlinks.</li>
            <li>Start internal linking between all published posts.</li>
            <li>Join 1–2 affiliate programs relevant to your niche.</li>
          </ul>
        </div>
        <div class="card">
          <span class="step-pill">Month 3</span>
          <h3>Optimize &amp; Monetize</h3>
          <ul>
            <li>Check Search Console — identify posts in positions 8–20.</li>
            <li>Refresh and improve those posts first.</li>
            <li>Apply for Mediavine or Raptive once eligible.</li>
            <li>Build or launch your first digital product.</li>
            <li>Set up email welcome sequence for new subscribers.</li>
            <li>Plan content calendar for months 4–6.</li>
          </ul>
        </div>
      </div>

      <table style="margin-top:24px;">
        <thead><tr><th>Milestone</th><th>Key Driver</th><th>Realistic Timeline</th></tr></thead>
        <tbody>
          <tr><td>First Google ranking</td><td>Low-KD keyword, well-structured post, indexed fast.</td><td>Week 3–8.</td></tr>
          <tr><td>First affiliate commission</td><td>One commercial-intent post ranking on page one.</td><td>Month 2–4.</td></tr>
          <tr><td>1,000 monthly visitors</td><td>20–30 published posts in a tight topic cluster.</td><td>Month 3–5.</td></tr>
          <tr><td>$500/month</td><td>Ad revenue + affiliate commissions, 5,000+ monthly visitors.</td><td>Month 4–8.</td></tr>
          <tr><td>$2,000/month</td><td>Mediavine eligible + multiple affiliate posts ranking.</td><td>Month 8–14.</td></tr>
          <tr><td>$5,000–$10,000/month</td><td>Digital products + high-RPM ads + strong affiliate portfolio.</td><td>Month 14–24.</td></tr>
        </tbody>
      </table>

      <div class="callout" style="margin-top:20px;">
        <strong>The compounding truth:</strong> Most bloggers quit in month 3–4 right before their first real rankings come in. The Google Sandbox is real — push through it. Every post you publish in month one is quietly accumulating authority. Stay consistent.
      </div>
    </section>

    <section class="section">
      <h2>Essential Tools &amp; Resources</h2>
      <div class="grid">
        <div class="card"><h3>Rank Math</h3><p><a href="https://rankmath.com" target="_blank">rankmath.com</a> — Best free WordPress SEO plugin. Handles on-page SEO, schema, sitemaps, and Search Console integration.</p></div>
        <div class="card"><h3>Ahrefs</h3><p><a href="https://ahrefs.com" target="_blank">ahrefs.com</a> — Industry-standard SEO tool for keyword research, competitor analysis, and backlink tracking.</p></div>
        <div class="card"><h3>Google Search Console</h3><p><a href="https://search.google.com/search-console" target="_blank">search.google.com/search-console</a> — Free. Shows your rankings, clicks, impressions, and technical issues.</p></div>
        <div class="card"><h3>WP Rocket</h3><p><a href="https://wp-rocket.me" target="_blank">wp-rocket.me</a> — Best WordPress caching plugin for page speed. Core Web Vitals improvement out of the box.</p></div>
        <div class="card"><h3>Mediavine</h3><p><a href="https://mediavine.com" target="_blank">mediavine.com</a> — Premium ad network. Requires 50K sessions/month. RPMs of $20–$50+ in most niches.</p></div>
        <div class="card"><h3>ConvertKit (Kit)</h3><p><a href="https://kit.com" target="_blank">kit.com</a> — Email marketing built for creators. Free up to 1,000 subscribers. Build your list from day one.</p></div>
      </div>
    </section>

    <p class="footer">Module 52 Complete &mdash; The Creator Plug Academy</p>
  </main>
</body>
</html>
