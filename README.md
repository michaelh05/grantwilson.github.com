
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Mattoon Detail Co. — Detailing Packages</title>
  <meta name="description" content="Car detailing packages and add-ons — Mattoon, IL. Basic Wash, Deep Exterior, Basic Interior, Deep Interior, Maintenance, Add-ons, and pricing." />
  <style>
    :root{
      --bg:#0f1724;
      --card:#0b1220;
      --accent:#38bdf8;
      --muted:#99a3b2;
      --glass: rgba(255,255,255,0.03);
      --glass-2: rgba(255,255,255,0.02);
      --radius:14px;
    }
    *{box-sizing:border-box}
    html,body{height:100%}
    body{
      margin:0;
      font-family: Inter, ui-sans-serif, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
      background: linear-gradient(180deg,#071021 0%, #0b1b2a 100%);
      color:#e6eef6;
      -webkit-font-smoothing:antialiased;
      -moz-osx-font-smoothing:grayscale;
      padding:28px;
      line-height:1.45;
    }

    .container{
      max-width:1100px;
      margin:0 auto;
    }

    header{
      display:flex;
      gap:20px;
      align-items:center;
      margin-bottom:22px;
    }

    .logo {
      width:86px;
      height:86px;
      background:linear-gradient(135deg,var(--accent), #7c3aed);
      border-radius:18px;
      display:flex;
      align-items:center;
      justify-content:center;
      box-shadow: 0 6px 20px rgba(12,18,30,0.6), inset 0 -8px 20px rgba(255,255,255,0.04);
      flex-shrink:0;
    }
    .logo svg{filter: drop-shadow(0 6px 18px rgba(0,0,0,0.45));}

    h1{font-size:20px;margin:0}
    .sub{color:var(--muted); font-size:14px; margin-top:6px}

    .hero {
      display:grid;
      grid-template-columns: 1fr 360px;
      gap:18px;
      margin-top:18px;
      margin-bottom:26px;
    }

    .panel{
      background: linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01));
      border-radius: var(--radius);
      padding:18px;
      box-shadow: 0 8px 30px rgba(2,6,23,0.6);
      border: 1px solid rgba(255,255,255,0.03);
    }

    .lead{
      font-weight:600;
      color:#eaf7ff;
      margin-bottom:6px;
    }

    /* price card */
    .price-grid{
      display:grid;
      grid-template-columns: repeat(3,1fr);
      gap:10px;
      margin-top:12px;
    }
    .price-card{
      background:var(--glass);
      padding:12px;
      border-radius:10px;
      text-align:center;
      border:1px solid rgba(255,255,255,0.025);
    }
    .price-card .t{font-size:13px;color:var(--muted)}
    .price-card .p{font-weight:700;font-size:18px;margin-top:6px}

    /* packages list */
    .packages{
      display:grid;
      grid-template-columns: repeat(2, 1fr);
      gap:14px;
      margin-bottom:22px;
    }
    .pkg{
      background: linear-gradient(180deg, rgba(255,255,255,0.015), rgba(255,255,255,0.01));
      border-radius:12px;
      padding:14px;
      border:1px solid rgba(255,255,255,0.02);
    }
    .pkg h3{margin:0 0 6px 0}
    .pkg ul{margin:8px 0 0 18px;color:var(--muted); padding:0}
    .pkg .price-range{margin-top:10px;font-weight:700;color:#dff6ff}

    /* add-ons */
    .addons{display:flex;flex-direction:column;gap:10px}
    .addon{
      display:flex;justify-content:space-between;align-items:center;padding:10px;background:var(--glass-2);border-radius:10px;border:1px solid rgba(255,255,255,0.02);
    }

    .cta{
      display:flex;gap:10px;margin-top:12px;align-items:center;
    }
    .btn{
      background:linear-gradient(90deg,var(--accent), #7c3aed);
      color:#04202b;padding:10px 14px;border-radius:10px;font-weight:700;border:none;cursor:pointer;
      box-shadow: 0 8px 30px rgba(56,189,248,0.12);
      text-decoration:none;
    }
    .btn.secondary{
      background:transparent;border:1px solid rgba(255,255,255,0.06);color:var(--muted);font-weight:600;padding:10px 12px;border-radius:10px;
    }

    footer{margin-top:22px;color:var(--muted);font-size:13px;text-align:center}

    /* responsive */
    @media (max-width:900px){
      .hero{grid-template-columns:1fr}
      .packages{grid-template-columns:1fr}
      .price-grid{grid-template-columns:repeat(3,1fr)}
    }
    @media (max-width:480px){
      .price-grid{grid-template-columns:repeat(2,1fr)}
    }

    /* small visual flourish */
    .tag{
      display:inline-block;padding:6px 10px;border-radius:999px;background:rgba(255,255,255,0.03);color:var(--muted);font-size:13px;margin-right:6px;
    }

    /* print-friendly tweaks */
    @media print{
      body{background:white;color:black}
      .logo{display:none}
      .panel{box-shadow:none;border:none;background:transparent}
      .btn, .cta{display:none}
    }
  </style>
</head>
<body>
  <div class="container">
    <header>
      <div class="logo" aria-hidden="true">
        <!-- small car emblem SVG -->
        <svg width="56" height="56" viewBox="0 0 64 64" fill="none" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Car emblem">
          <rect x="0" y="0" width="64" height="64" rx="12" fill="white" fill-opacity="0.06"/>
          <path d="M8 36c0-8 6-16 20-16s20 8 28 8" stroke="white" stroke-opacity="0.98" stroke-width="2.6" stroke-linecap="round" stroke-linejoin="round"/>
          <path d="M12 40h40v6a3 3 0 0 1-3 3H15a3 3 0 0 1-3-3v-6z" fill="white" fill-opacity="0.06"/>
          <circle cx="22" cy="49" r="4" fill="white" fill-opacity="0.9"/>
          <circle cx="42" cy="49" r="4" fill="white" fill-opacity="0.9"/>
        </svg>
      </div>
      <div>
        <h1>Mattoon Detail Co. — Detailing Packages</h1>
        <div class="sub">Professional mobile & shop detailing — clear pricing, premium results. Serving Mattoon, IL & surrounding areas.</div>
      </div>
    </header>

    <section class="hero">
      <div class="panel">
        <div class="lead">Fast overview</div>
        <p class="sub">We offer exterior and interior packages, maintenance plans, and add-ons. Prices vary by vehicle size and condition — ranges below are typical for sedans, SUVs/trucks, and larger 3-row vehicles.</p>

        <div class="price-grid" aria-hidden="false">
          <div class="price-card" title="Sedan price examples">
            <div class="t">Standard Car (Sedan)</div>
            <div class="p">$60 – $280</div>
          </div>
          <div class="price-card" title="SUV / Truck price examples">
            <div class="t">SUV / Regular Truck</div>
            <div class="p">$75 – $350</div>
          </div>
          <div class="price-card" title="Large Truck / 3-row SUV price examples">
            <div class="t">Large Truck / 3-Row SUV</div>
            <div class="p">$90 – $420</div>
          </div>
        </div>

        <div class="cta">
          <a class="btn" href="mailto:info@mattoondetailco.com?subject=Detailing%20Inquiry">Email to Book</a>
          <a class="btn secondary" href="#packages">View Full Packages</a>
        </div>
      </div>

      <!-- inline graphic card -->
      <div class="panel" aria-hidden="false" style="display:flex;flex-direction:column;justify-content:center;align-items:center;gap:10px;">
        <!-- decorative SVG car with shine -->
        <svg width="320" height="180" viewBox="0 0 800 450" fill="none" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Car illustration">
          <defs>
            <linearGradient id="g1" x1="0" x2="1">
              <stop offset="0" stop-color="#38bdf8"/>
              <stop offset="1" stop-color="#7c3aed"/>
            </linearGradient>
            <filter id="f1" x="-20%" y="-20%" width="140%" height="140%">
              <feDropShadow dx="0" dy="14" stdDeviation="18" flood-color="#000" flood-opacity="0.45"/>
            </filter>
          </defs>

          <rect width="800" height="450" rx="20" fill="url(#g1)" fill-opacity="0.06" />

          <!-- road -->
          <rect x="0" y="350" width="800" height="100" rx="0" fill="#051523" />
          <g transform="translate(50,210)">
            <!-- car body -->
            <path d="M30 120 L80 80 L260 80 L340 120 L520 120 L540 150 L520 170 L80 170 L60 150 Z"
                  fill="#e6eef6" fill-opacity="0.06" stroke="white" stroke-opacity="0.06" stroke-width="2"/>
            <!-- main car shape -->
            <path d="M30 120 L80 80 L260 80 L340 120 L520 120 L540 150 L520 170 L80 170 L60 150 Z"
                  fill="url(#g1)" filter="url(#f1)" opacity="0.95"/>
            <!-- windows -->
            <path d="M95 88 L175 88 L225 104 L255 104 L305 88 L360 88 L360 120 L95 120 Z" fill="#0b1b2a" opacity="0.8"/>
            <rect x="120" y="92" width="70" height="22" fill="#ffffff" fill-opacity="0.06"/>
            <rect x="200" y="92" width="55" height="22" fill="#ffffff" fill-opacity="0.06"/>
            <!-- wheels -->
            <circle cx="160" cy="170" r="32" fill="#0b1220" />
            <circle cx="420" cy="170" r="32" fill="#0b1220" />
            <circle cx="160" cy="170" r="18" fill="#ffffff" fill-opacity="0.12"/>
            <circle cx="420" cy="170" r="18" fill="#ffffff" fill-opacity="0.12"/>
            <!-- shine -->
            <path d="M60 95 C160 65, 360 65, 480 95" stroke="white" stroke-width="3" stroke-opacity="0.08" fill="none" stroke-linecap="round"/>
          </g>
          <!-- tagline -->
          <text x="40" y="44" fill="#e6eef6" font-weight="700" font-size="20">Mattoon Detail Co.</text>
          <text x="40" y="72" fill="#bcdff0" font-size="13">Clean. Protect. Shine — Mobile & Shop Detailing</text>
        </svg>

        <div style="font-size:13px;color:var(--muted);text-align:center;padding:0 8px">
          <span class="tag">Mobile Friendly</span>
          <span class="tag">Premium Products</span>
          <span class="tag">Satisfaction Guarantee</span>
        </div>
      </div>
    </section>

    <!-- PACKAGES -->
    <section id="packages">
      <div style="display:flex;justify-content:space-between;align-items:end;gap:12px;margin-bottom:12px;">
        <div>
          <h2 style="margin:0;">Full Package Services</h2>
          <div class="sub">Detailed description of what's included with each package.</div>
        </div>
        <div style="color:var(--muted);font-size:13px">Prices shown are ranges. Final quote depends on vehicle condition.</div>
      </div>

      <div class="packages" role="list">
        <!-- Basic Wash -->
        <article class="pkg" role="listitem" aria-labelledby="bwash">
          <h3 id="bwash">Basic Wash</h3>
          <div class="tag">Quick exterior refresh</div>
          <ul>
            <li>Hand wash & decontaminate rims and tires</li>
            <li>pH-neutral hand wash</li>
            <li>Towel dry</li>
            <li>Hybrid ceramic spray wax (≈3 months paint protection)</li>
            <li>Exterior + interior window cleaning</li>
            <li>Tire dressing</li>
            <li>Door jamb cleaning</li>
          </ul>
          <div class="price-range">Sedan: $60–75 · SUV/Truck: $75–90 · Large: $90–110</div>
        </article>

        <!-- Deep Clean Exterior -->
        <article class="pkg" role="listitem" aria-labelledby="dcext">
          <h3 id="dcext">Deep Clean Exterior</h3>
          <div class="tag">Paint care + protection</div>
          <ul>
            <li>Hand wash & decontaminate rims and tires</li>
            <li>pH-neutral hand wash & towel dry</li>
            <li>Iron-remover paint decontamination + clay bar treatment</li>
            <li>Paint sealant + Carnauba wax (6–12 months protection)</li>
            <li>Exterior + interior window cleaning</li>
            <li>Tire + exterior trim/vinyl dressing</li>
            <li>Door jamb cleaning</li>
          </ul>
          <div class="price-range">Sedan: $120–150 · SUV/Truck: $150–180 · Large: $180–220</div>
        </article>

        <!-- Basic Interior -->
        <article class="pkg" role="listitem" aria-labelledby="bint">
          <h3 id="bint">Basic Interior</h3>
          <div class="tag">Clean inside, fast</div>
          <ul>
            <li>Full vacuum (carpet, seats, cargo)</li>
            <li>Floor mat shampoo + dressing</li>
            <li>All-surface scrub & wipe-down</li>
            <li>Dust/wipe vents & gauges</li>
            <li>Dust/wipe dash buttons</li>
            <li>Interior + exterior window cleaning</li>
          </ul>
          <div class="price-range">Sedan: $80–100 · SUV/Truck: $100–120 · Large: $120–140</div>
        </article>

        <!-- Deep Clean Interior -->
        <article class="pkg" role="listitem" aria-labelledby="dint">
          <h3 id="dint">Deep Clean Interior</h3>
          <div class="tag">Extraction, steam & deep sanitation</div>
          <ul>
            <li>Full vehicle blowout & vacuum</li>
            <li>Carpet shampoo + drill brush agitation</li>
            <li>Steam + hot-water extraction for carpets</li>
            <li>Shampoo / steam / extract fabric seats</li>
            <li>All-surface scrub, steam & wipe-down</li>
            <li>Clean/steam/wipe vents & gauges</li>
            <li>Plastic, vinyl, rubber & leather clean + dressing</li>
            <li>Interior + exterior window cleaning</li>
            <li>Detail nooks & crannies</li>
          </ul>
          <div class="price-range">Sedan: $150–180 · SUV/Truck: $180–220 · Large: $220–260</div>
        </article>
      </div>

      <!-- maintenance + full detail -->
      <div style="display:grid;grid-template-columns:1fr 1fr;gap:14px;margin-top:12px;">
        <div class="panel" style="padding:14px">
          <h3 style="margin:0 0 4px 0">Maintenance Detail (Monthly or Biweekly)</h3>
          <p class="sub" style="margin:0 0 8px 0">Convenient repeat service to keep your vehicle looking fresh.</p>
          <ul style="color:var(--muted);margin:0 0 8px 18px">
            <li>Hand wash & decontaminate rims and tires</li>
            <li>pH-neutral hand wash, towel dry</li>
            <li>Exterior + interior window cleaning</li>
            <li>Tire dressing & door jamb cleaning</li>
            <li>Vacuum, floor mat shampoo/dressing</li>
            <li>All-surface wipe-down, dust/wipe vents & gauges</li>
          </ul>
          <div class="price-range">Sedan: $110–130 · SUV/Truck: $130–160 · Large: $160–200</div>
        </div>

        <div class="panel" style="padding:14px">
          <h3 style="margin:0 0 4px 0">Full Detail — Interior & Exterior</h3>
          <p class="sub" style="margin:0 0 8px 0">Combine deep interior + deep exterior for a complete refurbishment.</p>
          <div style="color:var(--muted)">Best value when you want maximum results. We bundle the Deep Clean Interior and Deep Clean Exterior at a discounted combined rate when booked together.</div>
          <div class="price-range" style="margin-top:10px">Sedan: $240–280 · SUV/Truck: $300–350 · Large: $350–420</div>
        </div>
      </div>

      <!-- add-ons -->
      <div style="margin-top:18px" id="addons">
        <h3 style="margin-bottom:8px">Add-On Services</h3>
        <div class="addons">
          <div class="addon">
            <div>
              <strong>Carpet or Seat Shampoo</strong><div style="font-size:13px;color:var(--muted)">Deep cleaning for carpets & upholstery</div>
            </div>
            <div style="text-align:right">Sedan: $50–70<br>SUV/Truck: $60–80 · Large: $70–90</div>
          </div>

          <div class="addon">
            <div>
              <strong>Steam Clean (Vinyl/Plastic/Rubber/Seats/Carpet)</strong>
              <div style="font-size:13px;color:var(--muted)">Sanitizes surfaces, lifts grime from tight areas</div>
            </div>
            <div style="text-align:right">Sedan: $50–70<br>SUV/Truck: $60–80 · Large: $70–90</div>
          </div>

          <div class="addon">
            <div>
              <strong>Engine Detail</strong>
              <div style="font-size:13px;color:var(--muted)">Degrease, rinse (when safe), dress components — not for hot engines</div>
            </div>
            <div style="text-align:right">Sedan: $50–80<br>SUV/Truck: $60–90 · Large: $70–100</div>
          </div>

          <div class="addon">
            <div>
              <strong>Headlight Restoration</strong>
              <div style="font-size:13px;color:var(--muted)">Polish, UV-sealant for clearer lights and safety</div>
            </div>
            <div style="text-align:right">Sedan: $70–100<br>SUV/Truck: $80–110 · Large: $90–120</div>
          </div>
        </div>
      </div>
    </section>

    <footer>
      <div style="max-width:800px;margin:0 auto">
        <div style="display:flex;flex-wrap:wrap;justify-content:center;gap:12px;margin-bottom:8px">
          <a class="btn" href="mailto:info@mattoondetailco.com?subject=Booking%20Request">Request a Quote</a>
          <a class="btn secondary" href="tel:+13091234567">Call (309) 123-4567</a>
        </div>
        <div>Mattoon Detail Co. — Serving Mattoon, IL and surrounding towns. Prices may vary based on vehicle condition. For exact quotes please request an inspection or photos.</div>
      </div>
    </footer>
  </div>
</body>
</html>
