<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>ZV Auto Care | Detailing & Window Tint</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Archivo:wght@400;600;800&display=swap" rel="stylesheet">
<style>
:root{
  --bg:#0e0e0f; --surface:#171718; --line:#2a2a2c; --text:#ededeb; --muted:#9a9a9e; --orange:#ff6a13; --orange-d:#d9540a;
  color-scheme:dark; box-sizing:border-box;
  padding-top:env(safe-area-inset-top,0px); padding-bottom:env(safe-area-inset-bottom,0px);
}
*,*::before,*::after{box-sizing:inherit}
html{scroll-behavior:smooth;scroll-padding-top:env(safe-area-inset-top,0px)}
body{margin:0;background:var(--bg);color:var(--text);font-family:"Archivo",system-ui,-apple-system,"Segoe UI",Roboto,sans-serif;line-height:1.6;font-size:1rem}
a{color:inherit;text-decoration:none}
:focus-visible{outline:2px solid var(--orange);outline-offset:3px}

/* Header */
header{position:sticky;top:env(safe-area-inset-top,0px);z-index:5;background:rgba(14,14,15,.92);backdrop-filter:blur(8px);border-bottom:1px solid var(--line)}
.bar{max-width:1080px;margin:0 auto;padding:.9rem 1.25rem;display:flex;align-items:center;justify-content:space-between;gap:1rem}
.logo{position:relative;display:flex;align-items:center;gap:.5em;font-weight:800;font-size:1.2rem;line-height:1.2;letter-spacing:.02em;border:2px solid var(--orange);border-radius:.7em;background:var(--surface);padding:.35em .6em}
.mark{width:1.7em;height:1.25em;flex:none}
.spark{flex:none;align-self:flex-start;width:.55em;height:.55em;margin:.05em 0 0 -.3em}
.logo span{color:var(--orange)}
footer .logo{width:fit-content;margin:0 auto .75rem}
.logo b{color:var(--orange)}
nav{display:flex;gap:.25rem}
nav a{padding:.45rem .8rem;border-radius:999px;color:var(--muted);font-size:.92rem;font-weight:600;white-space:nowrap;transition:color .15s,background .15s}
nav a:hover{color:var(--text)}
body:not(:has(:target)) nav a[href="#home"],
body:has(#home:target) nav a[href="#home"],
body:has(#services:target) nav a[href="#services"],
body:has(#pricing:target) nav a[href="#pricing"],
body:has(#about:target) nav a[href="#about"],
body:has(#book:target) nav a.cta{background:var(--orange);color:#111}
nav a.cta{border:1px solid var(--orange);color:var(--orange)}
body:has(#book:target) nav a.cta{color:#111}

/* Pages: only the targeted one shows; Home is the default */
.page{display:none;max-width:1080px;margin:0 auto;padding:3.5rem 1.25rem 4rem;min-height:70vh}
.page:target{display:block}
body:not(:has(.page:target)) #home{display:block}
h1,h2,h3{line-height:1.1;margin:0 0 .75rem}
h1{font-size:clamp(2.4rem,8vw,5rem);font-weight:800;letter-spacing:-.03em}
h2{font-size:clamp(1.8rem,5vw,2.8rem);font-weight:800;letter-spacing:-.02em}
h3{font-size:1.15rem;font-weight:600}
p{margin:0 0 1rem;color:var(--muted);max-width:60ch}
.orange{color:var(--orange)}
.lead{font-size:1.15rem}

.btn{display:inline-block;background:var(--orange);color:#111;font-weight:800;padding:.9rem 1.6rem;border-radius:8px;border:0;font:inherit;font-weight:800;cursor:pointer;transition:background .15s}
.btn:hover{background:var(--orange-d)}
.btn.ghost{background:transparent;color:var(--text);border:1px solid var(--line)}
.btn.ghost:hover{border-color:var(--orange);color:var(--orange)}
.actions{display:flex;flex-wrap:wrap;gap:.75rem;margin-top:1.5rem}

/* Home */
.hero{padding:2rem 0 3rem;border-bottom:1px solid var(--line);margin-bottom:2.5rem;position:relative}
.hero::after{content:"";position:absolute;right:0;bottom:0;width:min(40%,260px);height:6px;background:var(--orange)}
.facts{display:grid;grid-template-columns:repeat(3,1fr);gap:1rem}
.facts div{border-left:3px solid var(--orange);padding-left:1rem}
.facts strong{display:block;font-size:1.05rem}
.facts span{color:var(--muted);font-size:.92rem}

/* Cards */
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(250px,1fr));gap:1.25rem;margin-top:2rem}
.card{background:var(--surface);border:1px solid var(--line);border-radius:12px;padding:1.5rem}
.card p{font-size:.95rem;margin:0}
.card ul{margin:1rem 0 0;padding:0;list-style:none;color:var(--muted);font-size:.95rem}
.card li{padding:.35rem 0;border-top:1px solid var(--line)}
.card li::before{content:"+ ";color:var(--orange);font-weight:800}
.price{font-size:2.4rem;font-weight:800;margin:.25rem 0 .5rem}
.price small{display:block;font-size:.9rem;line-height:1.3;color:var(--muted);font-weight:400}
.card.hot{border-color:var(--orange);box-shadow:0 0 0 1px var(--orange)}
.tag{display:inline-block;background:var(--orange);color:#111;font-size:.78rem;font-weight:800;padding:.15rem .6rem;border-radius:999px;margin-bottom:.75rem}
.sub{margin-top:3rem}
.rows{max-width:640px}
.rows li{display:flex;justify-content:space-between;gap:1rem;break-inside:avoid}
.rows li::before{content:none}
.rows li b{color:var(--text)}
.small{font-size:.85rem;color:var(--muted);margin-top:.75rem!important}
.note{font-size:.9rem;margin-top:1.5rem}

/* About */
.split{display:grid;grid-template-columns:1fr 1fr;gap:2.5rem;align-items:start}
.portrait{aspect-ratio:4/5;border-radius:12px;border:1px solid var(--line);background:
  linear-gradient(135deg,transparent 60%,rgba(255,106,19,.25)),repeating-linear-gradient(45deg,#151516 0 14px,#19191a 14px 28px);
  display:flex;flex-direction:column;align-items:center;justify-content:center;gap:.9rem;padding:1.25rem}
.portrait .logo{font-size:2rem}
.tagline{font-weight:800;font-size:clamp(1.5rem,6.5vw,2rem);letter-spacing:.02em;color:#fff;text-align:center}

/* Form */
form{display:grid;grid-template-columns:1fr 1fr;gap:1rem;margin-top:2rem;max-width:720px}
.full{grid-column:1/-1}
label{display:block;font-size:.9rem;font-weight:600;margin-bottom:.35rem}
input,select,textarea{width:100%;background:var(--surface);color:var(--text);border:1px solid var(--line);border-radius:8px;padding:.8rem .9rem;font:inherit;font-size:1rem}
input:focus,select:focus,textarea:focus{outline:none;border-color:var(--orange)}
textarea{min-height:110px;resize:vertical}

footer{border-top:1px solid var(--line);padding:2rem 1.25rem;text-align:center;color:var(--muted);font-size:.9rem}
footer a{color:var(--orange)}

@media (max-width:720px){
  .bar{flex-direction:column;align-items:stretch;gap:.5rem;padding:.7rem 1rem}
  .logo{align-self:center}
  nav{overflow-x:auto;justify-content:flex-start;scrollbar-width:none;padding-bottom:.1rem}
  nav::-webkit-scrollbar{display:none}
  .page{padding:2.25rem 1rem 3rem}
  .facts{grid-template-columns:1fr}
  .split{grid-template-columns:1fr}
  .portrait{aspect-ratio:16/9}
  form{grid-template-columns:1fr}
  .actions .btn{flex:1;text-align:center}
}
@media (prefers-reduced-motion:reduce){html{scroll-behavior:auto}*{transition:none!important}}
</style>
</head>
<body>
<svg width="0" height="0" style="position:absolute" aria-hidden="true">
  <symbol id="zv" viewBox="9 16 44 32">
    <path d="M13 20H28L13 44H28" fill="none" stroke="#ededeb" stroke-width="4.5" stroke-linejoin="round" stroke-linecap="round"/>
    <path d="M35 20L42 44L49 20" fill="none" stroke="#ededeb" stroke-width="4.5" stroke-linejoin="round" stroke-linecap="round"/>
  </symbol>
  <symbol id="spark" viewBox="0 0 14 14"><path d="M7 0L8.5 5.5L14 7L8.5 8.5L7 14L5.5 8.5L0 7L5.5 5.5Z" fill="#ff6a13"/></symbol>
</svg>

<header>
  <div class="bar">
    <a class="logo" href="#home" aria-label="ZV Auto Care home"><svg class="mark" aria-hidden="true"><use href="#zv"/></svg><span>Auto Care</span><svg class="spark" aria-hidden="true"><use href="#spark"/></svg></a>
    <nav aria-label="Main">
      <a href="#home">Home</a>
      <a href="#services">Services</a>
      <a href="#pricing">Pricing</a>
      <a href="#about">About</a>
      <a class="cta" href="#book">Book an Appointment</a>
    </nav>
  </div>
</header>

<main>
<!-- HOME -->
<section class="page" id="home">
  <div class="hero">
    <h1>Your car,<br>back to <span class="orange">showroom.</span></h1>
    <p class="lead">Hand-finished detailing and precision window tint. Every vehicle gets the same treatment, whether it’s a daily driver or a weekend car.</p>
    <div class="actions">
      <a class="btn" href="#book">Book an Appointment</a>
      <a class="btn ghost" href="#pricing">See pricing</a>
    </div>
  </div>
  <div class="facts">
    <div><strong>Premium products</strong><span>Ceramic-grade sealants and quality film</span></div>
    <div><strong>By appointment</strong><span>One car at a time, no rushing</span></div>
    <div><strong>Tint warranty</strong><span>Lifetime against bubbling and peeling</span></div>
  </div>
</section>

<!-- SERVICES -->
<section class="page" id="services">
  <h2>Services</h2>
  <div class="grid">
    <article class="card">
      <h3>Exterior detailing</h3>
      <p>A quick wash, a full decontamination and everything in between.</p>
      <ul><li>Hand wash</li><li>Wheel and tire deep clean</li><li>Wax or ceramic coating</li></ul>
    </article>
    <article class="card">
      <h3>Interior detailing</h3>
      <p>Make your interior look and smell like new.</p>
      <ul><li>Vacuum and steam clean</li><li>Leather and fabric treatment</li><li>Odor and stain removal</li></ul>
    </article>
    <article class="card">
      <h3>Window tint</h3>
      <p>Precision-cut film, installed bubble-free, with a clean edge.</p>
      <ul><li>Carbon and ceramic film</li><li>Heat and UV rejection</li><li>Legal shade guidance</li></ul>
    </article>
    <article class="card">
      <h3>Protection</h3>
      <p>Keep the finish looking fresh long after you drive away.</p>
      <ul><li>Ceramic coating</li><li>Headlight restoration</li><li>Maintenance washes</li></ul>
    </article>
  </div>
</section>

<!-- PRICING -->
<section class="page" id="pricing">
  <h2>Pricing</h2>
  <p class="lead">Flexible pricing for any budget. Larger vehicles and heavy soiling may adjust the quote.</p>

  <h3 class="sub">Packages</h3>
  <div class="grid">
    <article class="card">
      <h3>Express</h3>
      <div class="price"><small>Starting at*</small>$80</div>
      <ul><li>Quick interior vacuum</li><li>Exterior foam hand wash</li><li>Wheel and tire dressing</li><li>Windows cleaned</li></ul>
    </article>
    <article class="card">
      <h3>Basic</h3>
      <div class="price"><small>Starting at*</small>$150</div>
      <ul><li>Full interior vacuum</li><li>Mat cleaning</li><li>Dash cleaning</li><li>Exterior foam hand wash</li><li>Wheel and tire dressing</li><li>Windows cleaned</li></ul>
    </article>
    <article class="card">
      <h3>Premium</h3>
      <div class="price"><small>Starting at*</small>$200</div>
      <ul><li>Everything in Basic</li><li>Interior UV protection</li><li>Pet hair removal</li><li>Leather care package</li></ul>
    </article>
    <article class="card hot">
      <span class="tag">Most popular</span>
      <h3>Ultra</h3>
      <div class="price"><small>Starting at*</small>$250</div>
      <ul><li>Everything in Premium</li><li>Graphene nano-coating</li><li>Carpet deep cleaning</li><li>Spot stain removal</li></ul>
    </article>
  </div>
  <p class="small">Trucks and SUVs add $25. Minivans add $50.</p>

  <h3 class="sub">Individual services</h3>
  <article class="card">
    <p>Any service can be bought on its own or added to a package.</p>
    <ul class="rows">
      <li>Wheel cleaning and dressing <b>$25</b></li>
      <li>Spot stain removal <b>$30*</b></li>
      <li>Exterior foam hand wash <b>$35</b></li>
      <li>Full interior vacuum <b>$40</b></li>
      <li>Engine shampoo <b>$50</b></li>
      <li>Pet hair removal <b>$50*</b></li>
      <li>Carpet deep clean <b>$50*</b></li>
      <li>Leather care package <b>$75</b></li>
      <li>Ceramic headlight restoration <b>$100</b></li>
      <li>Graphene nano-coating <b>$100</b></li>
      <li>Clay bar and sealant <b>$200</b></li>
    </ul>
  </article>

  <h3 class="sub">Paint correction and disaster details</h3>
  <div class="grid">
    <article class="card">
      <h3>1-Step correction</h3>
      <div class="price"><small>Starting at</small>$300</div>
      <p>Removes light swirls and minor scratches. Includes clay bar and nano-coating.</p>
    </article>
    <article class="card">
      <h3>2-Step correction</h3>
      <div class="price"><small>Starting at</small>$500</div>
      <p>Removes heavy swirls and light scratches. Includes clay bar and nano-coating.</p>
    </article>
    <article class="card">
      <h3>Disaster detail</h3>
      <div class="price"><small>First 3 hours</small>$300</div>
      <p>Then $50 per hour. Full interior and exterior deep clean.</p>
    </article>
  </div>

  <h3 class="sub">Ceramic coating</h3>
  <article class="card">
    <p>Ceramic coating pricing depends on your vehicle and the level of protection you want. Contact me for a quote.</p>
  </article>

  <h3 class="sub">Window tint</h3>
  <div class="grid">
    <article class="card">
      <h3>Front two windows</h3>
      <div class="price"><small>Starting at</small>$120</div>
    </article>
    <article class="card hot">
      <span class="tag">Most popular</span>
      <h3>Full car</h3>
      <div class="price"><small>Starting at</small>$280</div>
      <p>All side and rear glass.</p>
    </article>
    <article class="card">
      <h3>Windshield strip</h3>
      <div class="price"><small>Starting at</small>$60</div>
    </article>
  </div>
  <p class="note">*Price subject to change based on severity and time required. Most details take at least 4 hours; paint correction and disaster details usually take 6–8 hours.</p>
  <div class="actions"><a class="btn" href="#book">Book an Appointment</a></div>
</section>

<!-- ABOUT -->
<section class="page" id="about">
  <div class="split">
    <div class="portrait"><div class="logo" role="img" aria-label="ZV Auto Care"><svg class="mark" aria-hidden="true"><use href="#zv"/></svg><span>Auto Care</span><svg class="spark" aria-hidden="true"><use href="#spark"/></svg></div><div class="tagline">Detailing &amp; Tinting</div></div>
    <div>
      <h2>About me</h2>
      <p>I started ZV Auto Care with a passion for detailing and bringing cars back to their showroom shine. With over 15 years of detailing experience, your car will look and feel cleaner than the day you bought it. I am also a certified professional tint installer.</p>
      <p>I work on one vehicle at a time, by appointment. That means no rushed jobs, no shortcuts, and I stand behind every finish and every piece of film I install.</p>
      <p>Before I start, I’ll walk around the car with you, address any issues you may have, and tell you honestly what’s worth doing. After the job is completed, you will receive care tips to make sure the shine lasts. If a ceramic coating has been installed, full aftercare tips will be provided to ensure the coating is cared for during the curing process.</p>
      <p>I look forward to working with you to make your vehicle shine!</p>
      <div class="actions"><a class="btn" href="#book">Book with me</a></div>
    </div>
  </div>
</section>

<!-- BOOK -->
<section class="page" id="book">
  <h2>Book an Appointment</h2>
  <p class="lead">Send your details and preferred date. I’ll confirm within one business day.</p>
  <form action="mailto:zvautocare@gmail.com" method="post" enctype="text/plain">
    <div><label for="name">Full name</label><input id="name" name="name" type="text" autocomplete="name" required></div>
    <div><label for="phone">Phone</label><input id="phone" name="phone" type="tel" autocomplete="tel" required></div>
    <div class="full"><label for="email">Email</label><input id="email" name="email" type="email" autocomplete="email" required></div>
    <div><label for="vehicle">Vehicle (year, make, model)</label><input id="vehicle" name="vehicle" type="text" required></div>
    <div><label for="service">Service</label>
      <select id="service" name="service" required>
        <option value="">Choose a service</option>
        <option>Express package</option><option>Basic package</option><option>Premium package</option><option>Ultra package</option>
        <option>1-Step paint correction</option><option>2-Step paint correction</option><option>Disaster detail</option>
        <option>Individual service</option><option>Ceramic coating quote</option><option>Window tint quote</option>
      </select></div>
    <div><label for="date">Preferred date</label><input id="date" name="date" type="date" required></div>
    <div><label for="time">Preferred time</label>
      <select id="time" name="time"><option>Morning</option><option>Afternoon</option></select></div>
    <div class="full"><label for="notes">Notes (optional)</label><textarea id="notes" name="notes" placeholder="Anything I should know about the car?"></textarea></div>
    <div class="full"><button class="btn" type="submit">Request appointment</button></div>
  </form>
</main>

<footer>
  <div class="logo" role="img" aria-label="ZV Auto Care"><svg class="mark" aria-hidden="true"><use href="#zv"/></svg><span>Auto Care</span><svg class="spark" aria-hidden="true"><use href="#spark"/></svg></div>
  © ZV Auto Care · <a href="mailto:zvautocare@gmail.com">zvautocare@gmail.com</a> · Hamilton, ON
</footer>

</body>
</html>
