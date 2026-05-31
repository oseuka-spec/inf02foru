cat > /mnt/user-data/outputs/INF02_egzamin.html << 'ENDOFFILE'
<!DOCTYPE html>
<html lang="pl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>INF.02 — Kompletna Baza Egzaminacyjna 2025</title>
<link href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400;600;700&family=Syne:wght@400;700;800;900&display=swap" rel="stylesheet">
<style>
:root{
  --bg:#070b12;--s1:#0d1320;--s2:#111b2e;--s3:#162040;
  --border:#1a2640;--border2:#243655;
  --c:#00d4ff;--c2:#7c3aed;--c3:#f59e0b;--c4:#10b981;--c5:#ef4444;
  --txt:#dde6f5;--muted:#5a7090;--muted2:#3d5070;
  --mono:'JetBrains Mono',monospace;--display:'Syne',sans-serif;
}
*,*::before,*::after{box-sizing:border-box;margin:0;padding:0}
html{scroll-behavior:smooth}
body{background:var(--bg);color:var(--txt);font-family:var(--mono);font-size:13px;line-height:1.65;min-height:100vh}
#topbar{position:sticky;top:0;z-index:200;background:rgba(7,11,18,.97);backdrop-filter:blur(14px);border-bottom:1px solid var(--border);display:flex;align-items:center;gap:0;height:48px;overflow:hidden}
.tb-logo{font-family:var(--display);font-weight:900;font-size:1rem;color:var(--c);padding:0 1.2rem;white-space:nowrap;border-right:1px solid var(--border);height:100%;display:flex;align-items:center}
.tb-logo span{color:var(--muted);font-weight:400;font-size:.75rem;margin-left:.4rem}
#nav-tabs{display:flex;height:100%;overflow-x:auto;flex:1;scrollbar-width:none}
#nav-tabs::-webkit-scrollbar{display:none}
.ntab{height:100%;padding:0 .9rem;font-family:var(--display);font-weight:700;font-size:.68rem;color:var(--muted);text-decoration:none;white-space:nowrap;display:flex;align-items:center;border-bottom:2px solid transparent;transition:all .15s}
.ntab:hover{color:var(--c);border-bottom-color:rgba(0,212,255,.3)}
.ntab.active{color:var(--c);border-bottom-color:var(--c);background:rgba(0,212,255,.04)}
.tb-score{margin-left:auto;padding:0 1rem;font-size:.7rem;color:var(--c3);white-space:nowrap;border-left:1px solid var(--border);height:100%;display:flex;align-items:center}
.hero{padding:3.5rem 1.5rem 2.5rem;text-align:center;position:relative;overflow:hidden}
.hero::before{content:'';position:absolute;inset:0;background:radial-gradient(ellipse 55% 40% at 50% 0%,rgba(0,212,255,.07) 0%,transparent 70%),radial-gradient(ellipse 30% 25% at 80% 80%,rgba(124,58,237,.06) 0%,transparent 70%);pointer-events:none}
.hero h1{font-family:var(--display);font-weight:900;font-size:clamp(1.8rem,5vw,3rem);letter-spacing:-1.5px;line-height:1.05}
.hero h1 em{color:var(--c);font-style:normal}
.hero p{color:var(--muted);margin-top:.6rem;font-size:.8rem}
.pill-row{display:flex;justify-content:center;gap:.4rem;flex-wrap:wrap;margin-top:1.2rem}
.pill{border-radius:999px;padding:.25rem .8rem;font-size:.68rem;background:var(--s1);border:1px solid var(--border);color:var(--muted)}
.pill.hi{border-color:var(--c);color:var(--c)}
.pill.hi2{border-color:var(--c4);color:var(--c4)}
.pill.hi3{border-color:var(--c3);color:var(--c3)}
main{max-width:1100px;margin:0 auto;padding:0 1rem 5rem}
.sec{margin-bottom:1.5rem;opacity:0;transform:translateY(16px);animation:fu .4s ease forwards}
@keyframes fu{to{opacity:1;transform:none}}
.sec:nth-child(1){animation-delay:.04s}.sec:nth-child(2){animation-delay:.08s}.sec:nth-child(3){animation-delay:.12s}.sec:nth-child(4){animation-delay:.16s}.sec:nth-child(5){animation-delay:.20s}.sec:nth-child(6){animation-delay:.24s}.sec:nth-child(7){animation-delay:.28s}.sec:nth-child(8){animation-delay:.32s}.sec:nth-child(9){animation-delay:.36s}.sec:nth-child(10){animation-delay:.40s}.sec:nth-child(11){animation-delay:.44s}.sec:nth-child(12){animation-delay:.48s}.sec:nth-child(13){animation-delay:.52s}.sec:nth-child(14){animation-delay:.56s}.sec:nth-child(15){animation-delay:.60s}
.sec-hd{display:flex;align-items:center;gap:.7rem;background:var(--s1);border:1px solid var(--border);border-radius:8px 8px 0 0;border-bottom:none;padding:.6rem .9rem;cursor:pointer;user-select:none;transition:border-color .2s}
.sec-hd:hover{border-color:var(--c)}
.sec-hd.open{border-color:var(--border2)}
.sec-ico{width:30px;height:30px;flex-shrink:0;background:var(--s2);border:1px solid var(--border);border-radius:6px;display:flex;align-items:center;justify-content:center;font-size:.9rem}
.sec-ttl{font-family:var(--display);font-weight:800;font-size:.9rem;color:var(--txt)}
.sec-sub{font-size:.66rem;color:var(--muted);margin-top:.05rem}
.chevron{margin-left:auto;color:var(--muted);font-size:.7rem;transition:transform .22s}
.sec-hd.open .chevron{transform:rotate(180deg)}
.sec-bd{background:var(--s1);border:1px solid var(--border2);border-top:none;border-radius:0 0 8px 8px;padding:1.2rem;display:none}
.sec-bd.open{display:block}
.grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(270px,1fr));gap:.75rem}
.grid2{display:grid;grid-template-columns:repeat(auto-fill,minmax(220px,1fr));gap:.6rem}
.grid3{display:grid;grid-template-columns:repeat(auto-fill,minmax(300px,1fr));gap:.75rem}
.card{background:var(--s2);border:1px solid var(--border);border-radius:7px;padding:.9rem 1rem;transition:border-color .2s}
.card:hover{border-color:var(--c2)}
.card h4{font-family:var(--display);font-weight:800;font-size:.78rem;color:var(--c);margin-bottom:.5rem;display:flex;align-items:center;gap:.35rem;flex-wrap:wrap}
.tag{background:rgba(239,68,68,.15);color:var(--c5);border-radius:4px;padding:.1rem .4rem;font-size:.62rem;font-family:var(--mono);font-weight:700;flex-shrink:0}
.tag2{background:rgba(245,158,11,.15);color:var(--c3);border-radius:4px;padding:.1rem .4rem;font-size:.62rem;font-family:var(--mono);font-weight:700;flex-shrink:0}
.tag3{background:rgba(16,185,129,.15);color:var(--c4);border-radius:4px;padding:.1rem .4rem;font-size:.62rem;font-family:var(--mono);font-weight:700;flex-shrink:0}
.card ul{list-style:none;padding:0}
.card ul li{font-size:.74rem;color:var(--muted);padding:.15rem 0;border-bottom:1px solid rgba(255,255,255,.03);display:flex;gap:.4rem;align-items:baseline}
.card ul li:last-child{border-bottom:none}
.card ul li::before{content:'▸';color:var(--c);flex-shrink:0;font-size:.6rem}
.card p{font-size:.74rem;color:var(--muted);line-height:1.6}
.tbl-wrap{overflow-x:auto;margin:.5rem 0}
table{width:100%;border-collapse:collapse;font-size:.74rem}
thead th{background:var(--s3);color:var(--c);font-family:var(--display);font-weight:800;font-size:.72rem;text-align:left;padding:.5rem .7rem;border-bottom:2px solid var(--border2);white-space:nowrap}
tbody td{padding:.4rem .7rem;border-bottom:1px solid var(--border);color:var(--muted);vertical-align:top}
tbody tr:hover td{background:rgba(255,255,255,.015)}
.mono{font-family:var(--mono);color:var(--c3)}
.g{color:var(--c4)!important}.r{color:var(--c5)!important}.b{color:var(--c)!important}.p{color:var(--c2)!important}.o{color:var(--c3)!important}
.note{background:rgba(245,158,11,.06);border-left:3px solid var(--c3);border-radius:0 6px 6px 0;padding:.65rem .9rem;font-size:.74rem;color:var(--muted);margin:.75rem 0;line-height:1.7}
.note strong{color:var(--c3)}
.note.blue{background:rgba(0,212,255,.06);border-left-color:var(--c)}.note.blue strong{color:var(--c)}
.note.green{background:rgba(16,185,129,.06);border-left-color:var(--c4)}.note.green strong{color:var(--c4)}
.note.red{background:rgba(239,68,68,.06);border-left-color:var(--c5)}.note.red strong{color:var(--c5)}
.calc{background:var(--s2);border:1px solid var(--border);border-radius:7px;padding:1rem;margin:.75rem 0}
.calc h4{font-family:var(--display);font-weight:800;font-size:.82rem;color:var(--c3);margin-bottom:.8rem}
.calc-row{display:flex;gap:.6rem;flex-wrap:wrap;align-items:flex-end;margin-bottom:.6rem}
.calc-row label{display:block;font-size:.65rem;color:var(--muted);margin-bottom:.25rem}
.finput{background:var(--bg);border:1px solid var(--border);color:var(--txt);font-family:var(--mono);font-size:.82rem;padding:.4rem .6rem;border-radius:5px;outline:none;transition:border-color .15s}
.finput:focus{border-color:var(--c)}
.finput[type=number]{width:90px}
.finput.wide{width:160px}
select.finput{cursor:pointer}
.btn{background:var(--c);color:var(--bg);border:none;cursor:pointer;font-family:var(--display);font-weight:800;font-size:.74rem;padding:.4rem 1rem;border-radius:5px;transition:opacity .15s;white-space:nowrap}
.btn:hover{opacity:.85}
.btn.sec2{background:transparent;color:var(--c);border:1px solid var(--c)}
.btn.sec3{background:transparent;color:var(--c3);border:1px solid var(--c3)}
.res{background:var(--bg);border:1px solid var(--border);border-radius:5px;padding:.6rem .8rem;font-size:.76rem;color:var(--c4);min-height:2.2rem;line-height:1.8}
.res-row{display:flex;justify-content:space-between;gap:.5rem;margin-bottom:.2rem;flex-wrap:wrap}
.res-row .lbl{color:var(--muted)}
.bits-row{display:flex;gap:2px;flex-wrap:wrap;margin-top:.4rem}
.bit{width:26px;height:26px;border-radius:4px;display:flex;align-items:center;justify-content:center;font-family:var(--mono);font-size:.76rem;font-weight:700;border:1px solid var(--border)}
.bit.one{background:rgba(0,212,255,.12);color:var(--c);border-color:var(--c)}
.bit.zero{color:var(--muted2)}
/* QUIZ */
.qbox{background:var(--s2);border:1px solid var(--border);border-radius:7px;padding:1rem;margin-bottom:.75rem;transition:border-color .2s}
.qbox.cor{border-color:var(--c4)}.qbox.wrg{border-color:var(--c5)}
.q-txt{font-size:.8rem;color:var(--txt);margin-bottom:.75rem;line-height:1.6;font-weight:600}
.q-num{font-family:var(--display);font-weight:800;font-size:.66rem;color:var(--muted);margin-bottom:.3rem;display:flex;align-items:center;gap:.5rem}
.q-cat{background:var(--s3);border:1px solid var(--border);border-radius:3px;padding:.05rem .35rem;font-size:.6rem;color:var(--muted)}
.opts{display:flex;flex-direction:column;gap:.35rem}
.opt{background:var(--bg);border:1px solid var(--border);color:var(--muted);font-family:var(--mono);font-size:.74rem;padding:.4rem .8rem;border-radius:5px;cursor:pointer;text-align:left;transition:all .12s;line-height:1.5}
.opt:hover:not(:disabled){border-color:var(--c);color:var(--txt)}
.opt:disabled{cursor:default}
.opt.cor{border-color:var(--c4)!important;color:var(--c4)!important;background:rgba(16,185,129,.07)!important}
.opt.wrg{border-color:var(--c5)!important;color:var(--c5)!important;background:rgba(239,68,68,.07)!important}
.q-exp{margin-top:.6rem;font-size:.72rem;color:var(--muted);padding:.5rem .7rem;background:rgba(255,255,255,.03);border-radius:4px;display:none;line-height:1.6;border-left:3px solid var(--c4)}
.q-exp.show{display:block}
.q-exp.wrg-exp{border-left-color:var(--c5)}
.qz-ctrl{display:flex;gap:.6rem;align-items:center;flex-wrap:wrap;margin-bottom:.9rem}
.sc-pill{background:var(--s2);border:1px solid var(--border);border-radius:999px;padding:.25rem .75rem;font-size:.72rem;color:var(--c3)}
.qz-progress{height:3px;background:var(--border);border-radius:2px;margin-bottom:.9rem;overflow:hidden}
.qz-fill{height:100%;background:linear-gradient(90deg,var(--c),var(--c2));border-radius:2px;transition:width .3s}
/* QUICK QUIZ */
.qqbox{background:var(--s2);border:1px solid var(--border);border-radius:7px;padding:.7rem .9rem;margin-bottom:.5rem;cursor:pointer;transition:border-color .2s;user-select:none}
.qqbox:hover{border-color:var(--c)}
.qq-q{font-size:.78rem;color:var(--txt);margin-bottom:.4rem;font-weight:600}
.qq-a{font-size:.75rem;color:var(--c4);display:none;padding:.3rem .5rem;background:rgba(16,185,129,.06);border-radius:4px;border-left:3px solid var(--c4)}
.qqbox.open .qq-a{display:block}
/* OSI */
.osi-row{display:grid;grid-template-columns:36px 120px 1fr 80px;gap:.4rem;align-items:center;padding:.45rem .7rem;border-radius:5px;margin-bottom:.25rem;font-size:.73rem}
.osi-row:hover{background:var(--s2)}
.osi-n{font-family:var(--display);font-weight:900;font-size:1rem;color:var(--c)}
.osi-name{font-weight:700;color:var(--txt);white-space:nowrap}
.osi-p{color:var(--c3);font-size:.68rem}
.osi-pdu{color:var(--muted);font-size:.68rem;text-align:right}
.badge{display:inline-block;border-radius:4px;padding:.1rem .45rem;font-size:.66rem;font-family:var(--display);font-weight:700}
.bc{background:rgba(0,212,255,.12);color:var(--c)}
.bg{background:rgba(16,185,129,.12);color:var(--c4)}
.bo{background:rgba(245,158,11,.12);color:var(--c3)}
.sh{font-family:var(--display);font-weight:800;font-size:.8rem;color:var(--c);margin:1rem 0 .5rem;display:flex;align-items:center;gap:.4rem}
.sh::after{content:'';flex:1;height:1px;background:var(--border)}
.cmd-row{display:flex;align-items:baseline;gap:.5rem;padding:.3rem 0;border-bottom:1px solid var(--border);font-size:.74rem}
.cmd-row:last-child{border-bottom:none}
.cmd{font-family:var(--mono);color:var(--c3);white-space:nowrap;flex-shrink:0;font-size:.71rem}
.cmd-desc{color:var(--muted);font-size:.72rem}
.big-warn{background:rgba(239,68,68,.07);border:1px solid rgba(239,68,68,.3);border-radius:7px;padding:.7rem 1rem;margin:.6rem 0;font-size:.74rem;color:var(--c5);line-height:1.7}
/* QUIZ FILTER */
.qz-filter{display:flex;gap:.4rem;flex-wrap:wrap;margin-bottom:.8rem}
.qf-btn{background:var(--s2);border:1px solid var(--border);color:var(--muted);font-family:var(--display);font-weight:700;font-size:.65rem;padding:.25rem .65rem;border-radius:4px;cursor:pointer;transition:all .15s}
.qf-btn:hover,.qf-btn.active{border-color:var(--c);color:var(--c);background:rgba(0,212,255,.06)}
/* SCORE BAR */
.score-ring{display:inline-flex;align-items:center;gap:.5rem}
.pct-bar{width:80px;height:6px;background:var(--border);border-radius:3px;overflow:hidden}
.pct-fill{height:100%;background:var(--c4);border-radius:3px;transition:width .4s}
@media(max-width:520px){
  .osi-row{grid-template-columns:32px 90px 1fr}
  .osi-pdu{display:none}
  .grid{grid-template-columns:1fr}
  .grid3{grid-template-columns:1fr}
  .finput.wide{width:130px}
  .tb-logo span{display:none}
  .qz-filter{gap:.3rem}
}
</style>
</head>
<body>

<div id="topbar">
  <div class="tb-logo">INF.02 <span>2025</span></div>
  <div id="nav-tabs">
    <a class="ntab" href="#s-liczby">🔢 Liczby</a>
    <a class="ntab" href="#s-sprzet">🖥 Sprzęt</a>
    <a class="ntab" href="#s-dyski">💾 Dyski/RAID</a>
    <a class="ntab" href="#s-peryferia">🖨 Peryferia</a>
    <a class="ntab" href="#s-osi">📶 OSI</a>
    <a class="ntab" href="#s-ip">🌐 IP/Sieci</a>
    <a class="ntab" href="#s-kable">🔌 Kable</a>
    <a class="ntab" href="#s-protokoly">⚡ Protokoły</a>
    <a class="ntab" href="#s-os">⚙️ Windows</a>
    <a class="ntab" href="#s-linux">🐧 Linux</a>
    <a class="ntab" href="#s-bezp">🔒 Bezp.</a>
    <a class="ntab" href="#s-bhp">🦺 BHP</a>
    <a class="ntab" href="#s-szybkie">⚡ Szybkie Q</a>
    <a class="ntab" href="#s-quiz">🎯 Quiz</a>
  </div>
  <div class="tb-score" id="tb-score">Quiz: 0/0</div>
</div>

<div class="hero">
  <h1><em>INSTAGRAM:</em> user93747225<br>INF 02 TEORIA</h1>
  <p>Reforma 2019 · baza CKE · discord INF.02 · tylko to co naprawdę wychodzi · 40 pytań · 60 min</p>
  <div class="pill-row">
    <div class="pill hi">40 pytań zamkniętych</div>
    <div class="pill hi2">≥50% = zdany · cel 75%</div>
    <div class="pill hi3">60 pytań quizowych</div>
    <div class="pill">Systemy liczb & U2</div>
    <div class="pill">Sieci TCP/IP & CIDR</div>
    <div class="pill">Sprzęt, BIOS, RAID</div>
    <div class="pill">OSI / Protokoły / Porty</div>
    <div class="pill">Linux & Windows</div>
    <div class="pill">BHP & bezpieczeństwo</div>
  </div>
</div>

<main>

<!-- ══ SYSTEMY LICZBOWE ══ -->
<div class="sec" id="s-liczby">
  <div class="sec-hd open" onclick="tog(this)">
    <div class="sec-ico">🔢</div>
    <div><div class="sec-ttl">Systemy liczbowe, kody, operacje bitowe</div>
    <div class="sec-sub">BIN · OCT · HEX · NKB · U1 · U2 · AND/OR/XOR · ALU · przeliczanie</div></div>
    <span class="chevron">▾</span>
  </div>
  <div class="sec-bd open">
    <div class="grid">
      <div class="card">
        <h4>Systemy pozycyjne <span class="tag">EGZAMIN!</span></h4>
        <ul>
          <li><strong class="b">BIN (2)</strong> — cyfry: 0, 1 — podstawa 2</li>
          <li><strong class="b">OCT (8)</strong> — cyfry: 0–7 — podstawa 8</li>
          <li><strong class="o">DEC (10)</strong> — dziesiętny, codzienny</li>
          <li><strong class="g">HEX (16)</strong> — 0–9, A(10), B(11), C(12), D(13), E(14), F(15)</li>
          <li>1 bajt = 8 bitów = 2 cyfry HEX</li>
          <li>1 nibble = 4 bity = 1 cyfra HEX</li>
          <li>FF(HEX) = 255(DEC) = 11111111(BIN)</li>
        </ul>
      </div>
      <div class="card">
        <h4>Kody liczb całkowitych <span class="tag">EGZAMIN!</span></h4>
        <ul>
          <li><strong class="g">NKB</strong> — naturalny kod binarny, tylko liczby +</li>
          <li><strong class="o">U1</strong> — odwróć WSZYSTKIE bity NKB liczby |x|</li>
          <li><strong class="p">U2 = U1 + 1</strong> — standard dla ujemnych w komputerach!</li>
          <li>MSB=0 → liczba +; MSB=1 → liczba −</li>
          <li>8-bit U2: zakres −128 do +127</li>
          <li>16-bit U2: zakres −32768 do +32767</li>
          <li>Sprawdzenie: +n + (−n) = 0 (przepełnienie)</li>
        </ul>
      </div>
      <div class="card">
        <h4>Przykłady U2 — pamięć! <span class="tag">EGZAMIN!</span></h4>
        <ul>
          <li>−1 = <span class="o">11111111</span></li>
          <li>−5: NKB=00000101 → U1=11111010 → <strong class="g">U2=11111011</strong></li>
          <li>−128 = <span class="o">10000000</span></li>
          <li>−127 = <span class="o">10000001</span></li>
          <li>+127 = <span class="g">01111111</span></li>
          <li>Odczyt uj. U2: odejmij 256 od wartości DEC</li>
        </ul>
      </div>
      <div class="card">
        <h4>Operacje bitowe (ALU) <span class="tag">EGZAMIN!</span></h4>
        <ul>
          <li><strong class="b">AND (&)</strong> — 1 gdy OBAJ=1: 1100 AND 1010 = 1000</li>
          <li><strong class="b">OR (|)</strong> — 1 gdy MIN.JEDEN=1: 1100 OR 1010 = 1110</li>
          <li><strong class="b">XOR (^)</strong> — 1 gdy RÓŻNE: 1100 XOR 1010 = 0110</li>
          <li><strong class="b">NOT (~)</strong> — odwraca wszystkie bity</li>
          <li><strong class="b">NAND/NOR</strong> — negacja AND/OR</li>
          <li>Shift ≪1 = ×2; Shift ≫1 = ÷2</li>
        </ul>
      </div>
      <div class="card">
        <h4>Wartości DEC→BIN (maski!) <span class="tag">EGZAMIN!</span></h4>
        <ul>
          <li>128 = <span class="o">10000000</span></li>
          <li>192 = <span class="o">11000000</span></li>
          <li>224 = <span class="o">11100000</span></li>
          <li>240 = <span class="o">11110000</span></li>
          <li>248 = <span class="o">11111000</span></li>
          <li>252 = <span class="o">11111100</span></li>
          <li>254 = <span class="o">11111110</span></li>
          <li>255 = <span class="o">11111111</span> = FF(HEX)</li>
        </ul>
      </div>
      <div class="card">
        <h4>Przeliczanie — metody <span class="tag2">WZORY</span></h4>
        <ul>
          <li>DEC→BIN: dziel przez 2, reszty od dołu</li>
          <li>BIN→DEC: suma potęg 2 na pozycjach z "1"</li>
          <li>BIN→HEX: grupuj po 4 bity od prawej</li>
          <li>HEX→BIN: każdą cyfrę HEX rozwiń do 4 bitów</li>
          <li>600 DEC = 512+64+16+8 = <strong class="g">1001011000</strong></li>
          <li>255 DEC = <strong class="g">FF HEX = 11111111 BIN</strong></li>
          <li>1010 BIN = <strong class="g">10 DEC = A HEX</strong></li>
        </ul>
      </div>
    </div>
    <div class="note"><strong>📌 Typowe pytania egzaminacyjne:</strong> Ile wynosi 600 DEC w BIN? → 1001011000. Zapisz −5 w U2 na 8 bitach → 11111011. Wynik 1010 AND 1100 = ? → 1000. Co to ALU? → jednostka arytmetyczno-logiczna. Co robi NOT? → odwraca bity. Przesunięcie &lt;&lt;1 = ? → mnożenie ×2. Co to nibble? → 4 bity.</div>
    <div class="calc">
      <h4>🧮 Kalkulator konwersji liczb</h4>
      <div class="calc-row">
        <div><label>Wartość</label><input class="finput wide" id="cv-in" placeholder="np. 255 lub FF"></div>
        <div><label>Z systemu</label>
          <select class="finput" id="cv-from">
            <option value="10">DEC (10)</option>
            <option value="2">BIN (2)</option>
            <option value="8">OCT (8)</option>
            <option value="16">HEX (16)</option>
          </select>
        </div>
        <button class="btn" onclick="doConv()">Przelicz</button>
      </div>
      <div class="res" id="cv-res">Wpisz wartość i kliknij Przelicz</div>
    </div>
    <div class="calc">
      <h4>🔁 Kalkulator U2</h4>
      <div class="calc-row">
        <div><label>Liczba dziesiętna</label><input type="number" class="finput" id="u2-in" placeholder="-25"></div>
        <div><label>Bitów</label>
          <select class="finput" id="u2-bits"><option value="8">8</option><option value="16">16</option></select>
        </div>
        <button class="btn" onclick="doU2()">Oblicz</button>
      </div>
      <div class="res" id="u2-res">Wpisz liczbę</div>
      <div class="bits-row" id="u2-bd"></div>
    </div>
  </div>
</div>

<!-- ══ SPRZĘT ══ -->
<div class="sec" id="s-sprzet">
  <div class="sec-hd" onclick="tog(this)">
    <div class="sec-ico">🖥</div>
    <div><div class="sec-ttl">Sprzęt komputerowy</div>
    <div class="sec-sub">CPU · RAM · typy pamięci · złącza · BIOS/UEFI · POST · Plug&Play · IRQ · DMA</div></div>
    <span class="chevron">▾</span>
  </div>
  <div class="sec-bd">
    <div class="grid">
      <div class="card">
        <h4>Procesor CPU <span class="tag">EGZAMIN!</span></h4>
        <ul>
          <li><strong class="b">ALU</strong> — arytmetyczno-logiczna: +, −, AND, OR, XOR</li>
          <li><strong class="b">CU</strong> — Control Unit: steruje wykonaniem instrukcji</li>
          <li><strong class="b">Rejestry</strong> — AX (akumulator), IP/PC (licznik rozkazów)</li>
          <li>Cache: L1 (najszybszy, w rdzeniu) → L2 → L3</li>
          <li>Intel: LGA (nóżki na płycie głównej)</li>
          <li>AMD: AM4/AM5 — PGA (nóżki w procesorze)</li>
          <li>TDP — cieplna moc obliczeniowa w watach</li>
        </ul>
      </div>
      <div class="card">
        <h4>Typy pamięci <span class="tag">EGZAMIN!</span></h4>
        <ul>
          <li><strong class="r">RAM</strong> — ulotna, odczyt i zapis (traci przy wyłączeniu)</li>
          <li><strong class="g">ROM</strong> — nieulotna, tylko odczyt (BIOS)</li>
          <li><strong class="b">EPROM</strong> — kasowana UV (promieniowanie UV)</li>
          <li><strong class="b">EEPROM</strong> — kasowana elektrycznie (napięciem)</li>
          <li><strong class="b">Flash</strong> — EEPROM sektorowo (SSD, pendrive, SD)</li>
          <li><strong class="o">CMOS</strong> — ustawienia BIOS, zasil. baterią CR2032</li>
        </ul>
      </div>
      <div class="card">
        <h4>RAM — szczegóły</h4>
        <ul>
          <li>DDR4 / DDR5 — synchroniczna SDRAM</li>
          <li>DIMM (desktop, 288 pin) vs SO-DIMM (laptop, 260 pin)</li>
          <li>Dual Channel = 2 kości tej samej serii (sloty 1+3 lub 2+4)</li>
          <li>ECC — korekcja błędów jednobitowych (serwery)</li>
          <li>Memtest86+ — narzędzie do testowania RAM (boot z USB)</li>
          <li>CPU-Z — odczyt info o RAM (nie test!)</li>
        </ul>
      </div>
      <div class="card">
        <h4>BIOS / UEFI <span class="tag">EGZAMIN!</span></h4>
        <ul>
          <li><strong class="o">POST</strong> — Power-On Self Test: test sprzętu przy starcie</li>
          <li>Beep codes — dźwiękowe sygnały błędów POST</li>
          <li><strong class="r">BIOS</strong> — legacy, 16-bit, tylko MBR, dyski &lt;2TB</li>
          <li><strong class="g">UEFI</strong> — nowoczesny, 64-bit, GPT, Secure Boot, GUI</li>
          <li>CMOS — przechowuje czas i ustawienia (bateria!)</li>
          <li>diskpart → konwersja MBR↔GPT</li>
        </ul>
      </div>
      <div class="card">
        <h4>Złącza płyty głównej <span class="tag">EGZAMIN!</span></h4>
        <ul>
          <li><strong class="b">PCIe x16</strong> — karta graficzna GPU</li>
          <li><strong class="b">M.2</strong> — dysk NVMe PCIe lub SATA SSD</li>
          <li><strong class="b">SATA III</strong> — HDD/SSD, max 6 Gb/s (~600 MB/s)</li>
          <li><strong class="g">20+4 pin ATX</strong> — zasilanie płyty głównej</li>
          <li><strong class="g">4+4 pin EPS12V</strong> — zasilanie CPU</li>
          <li><strong class="g">6+2 pin PCIe</strong> — zasilanie GPU</li>
        </ul>
      </div>
      <div class="card">
        <h4>Złącza zewnętrzne <span class="tag">EGZAMIN!</span></h4>
        <ul>
          <li><strong class="b">USB 3.0</strong> — niebieski port, 5 Gbps</li>
          <li><strong class="b">USB-C / TB4</strong> — do 40 Gbps, Thunderbolt 4</li>
          <li><strong class="b">HDMI</strong> — cyfrowy obraz + dźwięk</li>
          <li><strong class="b">DisplayPort</strong> — wysokie rozdzielczości/odświeżanie</li>
          <li><strong class="b">RJ-45</strong> — ethernet, NIC (karta sieciowa)</li>
          <li><strong class="o">VGA (D-Sub 15pin)</strong> — stary, analogowy obraz</li>
          <li><strong class="o">PS/2</strong> — stara mysz/klawiatura (okrągłe, 6-pin)</li>
        </ul>
      </div>
      <div class="card">
        <h4>Plug and Play & IRQ <span class="tag">EGZAMIN!</span></h4>
        <ul>
          <li><strong class="b">Plug and Play (PnP)</strong> — auto-przydzielanie zasobów nowemu urządzeniu</li>
          <li>Zasoby: IRQ, DMA, adresy I/O, adresy pamięci</li>
          <li><strong class="o">IRQ</strong> — Interrupt Request: sygnał przerwania do CPU</li>
          <li>DMA — Direct Memory Access (omija CPU)</li>
          <li>Menedżer urządzeń — zarządzanie PnP w Windows</li>
        </ul>
      </div>
      <div class="card">
        <h4>Narzędzia diagnostyczne <span class="tag">EGZAMIN!</span></h4>
        <ul>
          <li><strong class="b">CPU-Z</strong> — info: CPU, RAM, płyta główna, napięcia</li>
          <li><strong class="b">GPU-Z</strong> — info o karcie graficznej</li>
          <li><strong class="g">Memtest86+</strong> — test błędów pamięci RAM</li>
          <li><strong class="g">S.M.A.R.T</strong> — samotest zdrowa dysku HDD/SSD</li>
          <li><strong class="g">CrystalDiskInfo</strong> — odczyt S.M.A.R.T., temp. dysku</li>
          <li><strong class="o">HWMonitor</strong> — temperatury, napięcia, wentylatory</li>
        </ul>
      </div>
    </div>
    <div class="note"><strong>📌 Egzamin:</strong> "Co robi ALU?" → operacje arytm./logiczne. "POST = ?" → Power-On Self Test. "UEFI vs BIOS?" → UEFI: GPT, dyski >2TB, Secure Boot, 64-bit. "Memtest86+ = ?" → test RAM. "Plug and Play = ?" → auto-przydzielanie IRQ/DMA. "Bateria CR2032?" → zasila CMOS/BIOS. "EPROM kasuje?" → UV. "EEPROM kasuje?" → napięcie.</div>
  </div>
</div>

<!-- ══ DYSKI / RAID ══ -->
<div class="sec" id="s-dyski">
  <div class="sec-hd" onclick="tog(this)">
    <div class="sec-ico">💾</div>
    <div><div class="sec-ttl">Dyski, systemy plików, partycje, RAID</div>
    <div class="sec-sub">HDD · SSD · NVMe · NTFS · FAT32 · exFAT · ext4 · MBR · GPT · RAID 0/1/5/6/10</div></div>
    <span class="chevron">▾</span>
  </div>
  <div class="sec-bd">
    <div class="grid">
      <div class="card">
        <h4>Typy dysków <span class="tag">EGZAMIN!</span></h4>
        <ul>
          <li><strong class="o">HDD</strong> — magnetyczny, talerze+głowice, RPM: 5400/7200/10000/15000</li>
          <li><strong class="g">SSD SATA</strong> — flash, max ~550 MB/s, SATA III</li>
          <li><strong class="b">NVMe M.2</strong> — PCIe, najszybszy: 3.5–7 GB/s</li>
          <li>SATA III = max 6 Gb/s (~600 MB/s)</li>
          <li>S.M.A.R.T — diagnostyka stanu dysku</li>
          <li>SLC/MLC/TLC/QLC — typy komórek NAND</li>
        </ul>
      </div>
      <div class="card">
        <h4>Systemy plików <span class="tag">EGZAMIN!</span></h4>
        <ul>
          <li><strong class="b">NTFS</strong> — Windows: uprawnienia, EFS, journaling</li>
          <li><strong class="o">FAT32</strong> — max plik <strong class="r">4 GB</strong>; obsługuje UEFI boot</li>
          <li><strong class="o">exFAT</strong> — USB/SD, pliki >4 GB, brak journaling</li>
          <li><strong class="g">ext4</strong> — Linux domyślny, journaling</li>
          <li><strong class="g">ext2/ext3</strong> — starsze Linux (ext3 = ext2 + journaling)</li>
          <li><strong class="p">Btrfs/ZFS</strong> — nowoczesne (copy-on-write)</li>
        </ul>
      </div>
      <div class="card">
        <h4>MBR vs GPT <span class="tag">EGZAMIN!</span></h4>
        <ul>
          <li><strong class="r">MBR</strong> — max <strong class="r">4 partycje podstawowe</strong>, dyski &lt;2 TB</li>
          <li>MBR: 3 podstawowe + 1 rozszerzona + logiczne</li>
          <li><strong class="g">GPT</strong> — <strong class="g">128 partycji</strong>, dyski >2 TB, wymaga UEFI</li>
          <li>GPT — kopia tablicy partycji na końcu dysku</li>
          <li>diskpart — konwersja MBR↔GPT (Windows)</li>
          <li>gparted — graficzne narzędzie partycjonowania Linux</li>
        </ul>
      </div>
      <div class="card">
        <h4>RAID — macierze <span class="tag">EGZAMIN!</span></h4>
        <ul>
          <li><strong class="r">RAID 0</strong> — pasowanie, szybkość, BRAK redundancji (min 2)</li>
          <li><strong class="g">RAID 1</strong> — mirroring, pełna kopia (min 2 dyski)</li>
          <li><strong class="b">RAID 5</strong> — pasowanie+parzystość, traci <strong>1 dysk</strong> (min 3)</li>
          <li><strong class="b">RAID 6</strong> — jak 5, traci <strong>2 dyski</strong> (min 4)</li>
          <li><strong class="p">RAID 10</strong> — RAID 1+0, szybki+bezpieczny (min 4)</li>
        </ul>
      </div>
    </div>
    <div class="sh">Tabela porównawcza RAID</div>
    <div class="tbl-wrap">
      <table>
        <thead><tr><th>RAID</th><th>Min. dysków</th><th>Pojemność</th><th>Przeżywa awarię</th><th>Redundancja</th><th>Zastosowanie</th></tr></thead>
        <tbody>
          <tr><td class="r">0</td><td>2</td><td>n×dysk</td><td class="r">0 dysków</td><td class="r">BRAK</td><td>max szybkość odczytu</td></tr>
          <tr><td class="g">1</td><td>2</td><td>1×dysk</td><td class="g">1 dysk</td><td class="g">TAK</td><td>bezpieczeństwo danych</td></tr>
          <tr><td class="b">5</td><td>3</td><td>(n-1)×dysk</td><td class="g">1 dysk</td><td class="g">TAK</td><td>serwery plików</td></tr>
          <tr><td class="b">6</td><td>4</td><td>(n-2)×dysk</td><td class="g">2 dyski</td><td class="g">TAK</td><td>duże macierze</td></tr>
          <tr><td class="p">10</td><td>4</td><td>n/2×dysk</td><td class="g">1/lustro</td><td class="g">TAK</td><td>bazy danych</td></tr>
        </tbody>
      </table>
    </div>
    <div class="note"><strong>📌 Egzamin:</strong> "Ile dysków traci RAID 5?" → 1. "Jaki RAID bez redundancji?" → RAID 0. "Limit pliku FAT32?" → 4 GB. "Ile partycji MBR?" → max 4 podstawowe. "GPT wymaga?" → UEFI. "Jaki system plików Linux z journaling?" → ext4. "RAID 6 vs RAID 5?" → RAID 6 traci 2 dyski zamiast 1.</div>
  </div>
</div>

<!-- ══ PERYFERIA ══ -->
<div class="sec" id="s-peryferia">
  <div class="sec-hd" onclick="tog(this)">
    <div class="sec-ico">🖨</div>
    <div><div class="sec-ttl">Urządzenia peryferyjne i standardy bezprzewodowe</div>
    <div class="sec-sub">drukarki · UPS · monitory · WiFi 802.11 · Bluetooth · IEEE 802 · Ethernet</div></div>
    <span class="chevron">▾</span>
  </div>
  <div class="sec-bd">
    <div class="grid">
      <div class="card">
        <h4>Drukarki — typy <span class="tag">EGZAMIN!</span></h4>
        <ul>
          <li><strong class="b">Laserowa</strong> — <strong class="b">bęben fotoelektryczny</strong>, toner, laser, utrwalacz (fuser)</li>
          <li><strong class="g">Atramentowa</strong> — głowica piezoelektryczna/termiczna, tusz</li>
          <li><strong class="o">Igłowa/mozaikowa</strong> — <strong class="o">taśma barwiąca</strong> + igły, druk przez uderzenie</li>
          <li><strong class="p">Termiczna</strong> — papier termosensytywny, zero tuszu/tonera</li>
          <li>Ploter — wielkoformatowa (architektura, mapy)</li>
          <li>DPI — rozdzielczość wydruku (dots per inch)</li>
        </ul>
      </div>
      <div class="card">
        <h4>Skanery i urządzenia I/O</h4>
        <ul>
          <li><strong class="b">Skaner płaski</strong> — CCD/CIS, skanuje dokumenty/zdjęcia</li>
          <li><strong class="g">Skaner bębnowy</strong> — najwyższa jakość, PMT</li>
          <li><strong class="o">Czytnik kodów</strong> — 1D (kod kreskowy), 2D (QR)</li>
          <li>OCR — rozpoznawanie znaków ze skanu</li>
          <li>Digitizer/tablet graficzny — wejście rysunkowe</li>
          <li>Monitor dotykowy — rezystancyjny lub pojemnościowy</li>
        </ul>
      </div>
      <div class="card">
        <h4>UPS — zasilanie awaryjne <span class="tag">EGZAMIN!</span></h4>
        <ul>
          <li><strong class="o">UPS offline</strong> — przełącza tylko gdy zanik napięcia</li>
          <li><strong class="g">UPS line-interactive</strong> — AVR + przełączanie</li>
          <li><strong class="b">UPS online (true)</strong> — stały inwerter, najlepsza ochrona!</li>
          <li>AVR — Automatic Voltage Regulator</li>
          <li>VA — moc pozorna; W — moc czynna (aktywna)</li>
          <li>Czas podtrzymania = pojemność AkU / pobór mocy</li>
        </ul>
      </div>
      <div class="card">
        <h4>Standardy WiFi 802.11 <span class="tag">EGZAMIN!</span></h4>
        <ul>
          <li><strong class="r">802.11b</strong> — 11 Mb/s, 2.4 GHz (najstarszy popularny)</li>
          <li><strong class="o">802.11g</strong> — 54 Mb/s, 2.4 GHz</li>
          <li><strong class="g">802.11n</strong> — 600 Mb/s, 2.4/5 GHz (WiFi 4), MIMO</li>
          <li><strong class="g">802.11ac</strong> — 1+ Gb/s, 5 GHz (WiFi 5)</li>
          <li><strong class="b">802.11ax</strong> — 9.6 Gb/s (WiFi 6), OFDMA</li>
          <li><strong class="p">802.15.1 = BLUETOOTH!</strong></li>
        </ul>
      </div>
      <div class="card">
        <h4>IEEE 802 — Ethernet <span class="tag">EGZAMIN!</span></h4>
        <ul>
          <li><strong class="o">802.3</strong> — Ethernet 10 Mb/s</li>
          <li><strong class="o">802.3u</strong> — Fast Ethernet 100 Mb/s</li>
          <li><strong class="g">802.3ab</strong> — Gigabit Ethernet UTP (1000Base-T)</li>
          <li><strong class="g">802.3z</strong> — Gigabit Ethernet światłowód</li>
          <li><strong class="b">802.1Q</strong> — tagowanie VLAN!</li>
          <li>1000Base-LX — SM światłowód do 5 km</li>
          <li>1000Base-SX — MM światłowód do 550 m</li>
        </ul>
      </div>
      <div class="card">
        <h4>Monitory i parametry</h4>
        <ul>
          <li>Hz — odświeżanie (60/75/144/165/240 Hz)</li>
          <li>ms — czas reakcji matrycy (GTG)</li>
          <li>IPS — lepsze kolory/kąty; TN — najszybszy; VA — kontrast</li>
          <li>nit — jasność (cd/m²)</li>
          <li>HDR — High Dynamic Range</li>
          <li>Rozdzielczości: FHD(1920×1080) QHD(2560×1440) UHD/4K(3840×2160)</li>
        </ul>
      </div>
    </div>
    <div class="note"><strong>📌 Egzamin:</strong> "802.15.1 = ?" → Bluetooth. "Najlepsza ochrona UPS?" → online/true online. "802.1Q = ?" → tagowanie VLAN. "Drukarka laserowa używa?" → bębna fotoelektrycznego + tonera. "Drukarka igłowa drukuje przez?" → taśmę barwiącą + igły. "WiFi 6 = ?" → 802.11ax. "802.3ab = ?" → Gigabit Ethernet UTP.</div>
  </div>
</div>

<!-- ══ MODEL OSI ══ -->
<div class="sec" id="s-osi">
  <div class="sec-hd" onclick="tog(this)">
    <div class="sec-ico">📶</div>
    <div><div class="sec-ttl">Model OSI i TCP/IP</div>
    <div class="sec-sub">7 warstw · PDU · protokoły · urządzenia sieciowe · TCP vs UDP · 3-way handshake</div></div>
    <span class="chevron">▾</span>
  </div>
  <div class="sec-bd">
    <div class="note blue"><strong>Mnemotechnika (od 7↓1):</strong> "Wszystkie Psy Sesji Transportują Sieci Do Fizyki" &nbsp;|&nbsp; (od 1↑7): "Fizyczne Łącza Nie Transportują Sprytnie Prezentacji Aplikacji"</div>
    <div style="margin:1rem 0">
      <div style="display:grid;grid-template-columns:36px 120px 1fr 80px;gap:.4rem;padding:.3rem .7rem;font-size:.65rem;color:var(--muted);border-bottom:1px solid var(--border)">
        <span>#</span><span>Warstwa</span><span>Protokoły / Urządzenia</span><span style="text-align:right">PDU</span>
      </div>
      <div class="osi-row" style="background:rgba(124,58,237,.08)">
        <span class="osi-n">7</span><span class="osi-name">Aplikacji</span>
        <span class="osi-p">HTTP, HTTPS, FTP, DNS, SMTP, POP3, IMAP, DHCP, SNMP, SSH, Telnet, RDP</span>
        <span class="osi-pdu"><span class="badge bc">Dane</span></span>
      </div>
      <div class="osi-row" style="background:rgba(124,58,237,.06)">
        <span class="osi-n">6</span><span class="osi-name">Prezentacji</span>
        <span class="osi-p">SSL/TLS, JPEG, MPEG, ASCII, Unicode, GIF — kodowanie/szyfrowanie/kompresja</span>
        <span class="osi-pdu"><span class="badge bc">Dane</span></span>
      </div>
      <div class="osi-row" style="background:rgba(124,58,237,.04)">
        <span class="osi-n">5</span><span class="osi-name">Sesji</span>
        <span class="osi-p">NetBIOS, SQL, RPC, NFS, SMB — otwieranie/zarządzanie/zamykanie sesji</span>
        <span class="osi-pdu"><span class="badge bc">Dane</span></span>
      </div>
      <div class="osi-row" style="background:rgba(0,212,255,.06)">
        <span class="osi-n">4</span><span class="osi-name">Transportu</span>
        <span class="osi-p">TCP (niezawodny, połączeniowy), UDP (szybki, bezpołączeniowy) — numery portów</span>
        <span class="osi-pdu"><span class="badge bg">Segment</span></span>
      </div>
      <div class="osi-row" style="background:rgba(16,185,129,.08)">
        <span class="osi-n">3</span><span class="osi-name">Sieci</span>
        <span class="osi-p">IP, ICMP, ARP, OSPF, BGP, RIP — <strong>Router</strong> — adresy IP</span>
        <span class="osi-pdu"><span class="badge bg">Pakiet</span></span>
      </div>
      <div class="osi-row" style="background:rgba(16,185,129,.04)">
        <span class="osi-n">2</span><span class="osi-name">Łącza danych</span>
        <span class="osi-p">Ethernet, MAC, 802.3, 802.1Q — <strong>Switch, Bridge</strong> — adresy MAC</span>
        <span class="osi-pdu"><span class="badge bo">Ramka</span></span>
      </div>
      <div class="osi-row" style="background:rgba(245,158,11,.04)">
        <span class="osi-n">1</span><span class="osi-name">Fizyczna</span>
        <span class="osi-p">Kable UTP/STP, sygnały elektryczne/optyczne — <strong>Hub, Repeater, Modem</strong></span>
        <span class="osi-pdu"><span class="badge bo">Bit</span></span>
      </div>
    </div>
    <div class="sh">TCP vs UDP</div>
    <div class="tbl-wrap">
      <table>
        <thead><tr><th>Cecha</th><th>TCP</th><th>UDP</th></tr></thead>
        <tbody>
          <tr><td>Połączenie</td><td class="g">Połączeniowy (3-way handshake)</td><td class="r">Bezpołączeniowy</td></tr>
          <tr><td>Niezawodność</td><td class="g">Potwierdzenia ACK, retransmisja</td><td class="r">Brak gwarancji dostarczenia</td></tr>
          <tr><td>Szybkość</td><td class="r">Wolniejszy (overhead nagłówkowy)</td><td class="g">Szybszy, mniejszy narzut</td></tr>
          <tr><td>Kolejność</td><td class="g">Zachowuje kolejność segmentów</td><td class="r">Nie gwarantuje kolejności</td></tr>
          <tr><td>Zastosowania</td><td>HTTP, HTTPS, FTP, SMTP, SSH</td><td>DNS, DHCP, VoIP, streaming, TFTP</td></tr>
        </tbody>
      </table>
    </div>
    <div class="note"><strong>📌 Egzamin:</strong> "Switch działa w warstwie?" → 2. "Router w warstwie?" → 3. "Hub w warstwie?" → 1. "PDU w warstwie 2?" → ramka. "PDU w warstwie 4?" → segment. "ARP jest w warstwie?" → 2 (mapuje IP→MAC). "TCP vs UDP — co jest niezawodne?" → TCP. "3-way handshake TCP?" → SYN → SYN-ACK → ACK.</div>
  </div>
</div>

<!-- ══ IP / SIECI ══ -->
<div class="sec" id="s-ip">
  <div class="sec-hd" onclick="tog(this)">
    <div class="sec-ico">🌐</div>
    <div><div class="sec-ttl">Adresacja IP i podsieci</div>
    <div class="sec-sub">klasy A/B/C · adresy prywatne · CIDR · maski · broadcast · topologie · VLAN · NAT · IPv6</div></div>
    <span class="chevron">▾</span>
  </div>
  <div class="sec-bd">
    <div class="grid">
      <div class="card">
        <h4>Klasy adresów IPv4 <span class="tag">EGZAMIN!</span></h4>
        <ul>
          <li><strong class="b">Klasa A</strong> — 1–126.x.x.x, maska /8 (255.0.0.0)</li>
          <li><strong class="g">Klasa B</strong> — 128–191.x.x.x, maska /16 (255.255.0.0)</li>
          <li><strong class="o">Klasa C</strong> — 192–223.x.x.x, maska /24 (255.255.255.0)</li>
          <li><strong class="p">Klasa D</strong> — 224–239.x.x.x (multicast)</li>
          <li><strong class="r">Klasa E</strong> — 240–255.x.x.x (eksperymentalna)</li>
          <li>127.x.x.x — zarezerwowane (loopback)</li>
        </ul>
      </div>
      <div class="card">
        <h4>Adresy specjalne <span class="tag">EGZAMIN!</span></h4>
        <ul>
          <li><strong class="g">10.0.0.0/8</strong> — prywatna klasa A</li>
          <li><strong class="g">172.16–31.x.x/12</strong> — prywatna klasa B</li>
          <li><strong class="g">192.168.x.x/16</strong> — prywatna klasa C</li>
          <li><strong class="b">127.0.0.1</strong> — loopback (test stosu TCP/IP)</li>
          <li><strong class="o">169.254.x.x</strong> — APIPA (brak odpowiedzi DHCP!)</li>
          <li><strong class="r">255.255.255.255</strong> — broadcast globalny</li>
        </ul>
      </div>
      <div class="card">
        <h4>Maski CIDR — pamięć! <span class="tag">EGZAMIN!</span></h4>
        <ul>
          <li>/8 → 255.0.0.0</li>
          <li>/16 → 255.255.0.0</li>
          <li>/21 → 255.255.248.0</li>
          <li>/24 → 255.255.255.0 → <strong class="g">254 hosty</strong></li>
          <li>/25 → 255.255.255.128 → <strong class="g">126 hostów</strong></li>
          <li>/26 → 255.255.255.192 → <strong class="g">62 hosty</strong></li>
          <li>/27 → 255.255.255.224 → <strong class="g">30 hostów</strong></li>
          <li>/28 → 255.255.255.240 → <strong class="g">14 hostów</strong></li>
          <li>/29 → 255.255.255.248 → <strong class="g">6 hostów</strong></li>
          <li>/30 → 255.255.255.252 → <strong class="g">2 hosty (p2p)</strong></li>
        </ul>
      </div>
      <div class="card">
        <h4>Wzory obliczeniowe <span class="tag2">WZORY</span></h4>
        <ul>
          <li><strong class="b">Hosty = 2^(32−CIDR) − 2</strong></li>
          <li>/24 → 2^8−2 = 254 hosty</li>
          <li>/25 → 2^7−2 = 126 hostów</li>
          <li>/30 → 2^2−2 = 2 hosty</li>
          <li>Adres sieci = IP AND maska</li>
          <li>Broadcast = sieć OR (NOT maska)</li>
          <li>Pierwszy host = adres sieci + 1</li>
          <li>Ostatni host = broadcast − 1</li>
        </ul>
      </div>
      <div class="card">
        <h4>VLAN, NAT, ARP, ICMP <span class="tag">EGZAMIN!</span></h4>
        <ul>
          <li><strong class="b">VLAN</strong> — logiczny podział sieci w 1 switchu (802.1Q)</li>
          <li>Trunk port — przesyła wiele VLAN; Access — jeden VLAN</li>
          <li><strong class="g">NAT</strong> — ukrywa prywatne IP za 1 publicznym</li>
          <li><strong class="o">ARP</strong> — mapuje IP→MAC (warstwa 2, broadcast)</li>
          <li><strong class="o">ICMP</strong> — diagnostyka: ping (echo req/reply), tracert</li>
          <li>arp -a — tablica ARP (Windows i Linux)</li>
        </ul>
      </div>
      <div class="card">
        <h4>IPv6 — podstawy <span class="tag">EGZAMIN!</span></h4>
        <ul>
          <li>128 bitów, zapis HEX po 16 bitów, rozdzielnik ":"</li>
          <li>Przykład: 2001:0db8:85a3::8a2e:0370:7334</li>
          <li>:: = ciągłe grupy zer (używane raz na adres)</li>
          <li><strong class="b">::1</strong> — loopback IPv6 (= 127.0.0.1)</li>
          <li><strong class="g">fe80::/10</strong> — link-local (nie trasowany)</li>
          <li>Brak NAT; brak broadcast; jest multicast i anycast</li>
        </ul>
      </div>
    </div>
    <div class="sh">Kalkulator podsieci</div>
    <div class="calc">
      <h4>🔧 Subnet Calculator</h4>
      <div class="calc-row">
        <div><label>Adres IP</label><input class="finput wide" id="ip-in" value="192.168.1.0"></div>
        <div><label>CIDR (/)</label><input type="number" class="finput" id="cidr-in" value="24" min="1" max="30"></div>
        <button class="btn" onclick="doSubnet()">Oblicz</button>
      </div>
      <div class="res" id="sn-res">Kliknij Oblicz</div>
    </div>
    <div class="sh">Topologie sieci</div>
    <div class="tbl-wrap">
      <table>
        <thead><tr><th>Topologia</th><th>Opis</th><th>Zaleta</th><th>Wada</th></tr></thead>
        <tbody>
          <tr><td class="b">Gwiazda (Star)</td><td>Centralny switch/hub</td><td class="g">Awaria węzła nie psuje sieci</td><td class="r">Awaria centrum = brak sieci</td></tr>
          <tr><td class="o">Magistrala (Bus)</td><td>Wspólny kabel + terminatory</td><td class="g">Prosta i tania</td><td class="r">Awaria kabla = cała sieć</td></tr>
          <tr><td class="g">Pierścień (Ring)</td><td>Token Ring, dane krążą</td><td class="g">Deterministyczny dostęp</td><td class="r">Awaria węzła = brak sieci</td></tr>
          <tr><td class="p">Siatka pełna (Mesh)</td><td>Każdy z każdym</td><td class="g">Max niezawodność!</td><td class="r">Bardzo droga, złożona</td></tr>
          <tr><td>Siatka częściowa</td><td>Wybrane połączenia</td><td class="g">Niezawodna, tańsza</td><td class="r">Złożona konfiguracja</td></tr>
          <tr><td class="o">Drzewo (Tree)</td><td>Hierarchiczna gwiazda</td><td class="g">Skalowalna</td><td class="r">Awaria korzenia = koniec</td></tr>
        </tbody>
      </table>
    </div>
    <div class="note"><strong>📌 Egzamin:</strong> "Ile hostów /24?" → 254. "APIPA = ?" → 169.254.x.x, brak DHCP. "Klasa B zakres?" → 128–191. "Maska /21?" → 255.255.248.0. "Topologia każdy z każdym?" → siatka pełna (mesh). "NAT?" → ukrywa adresy prywatne. "IPv6 loopback?" → ::1. "VLAN tagowanie?" → 802.1Q. "ARP = ?" → mapuje IP na MAC.</div>
  </div>
</div>

<!-- ══ OKABLOWANIE ══ -->
<div class="sec" id="s-kable">
  <div class="sec-hd" onclick="tog(this)">
    <div class="sec-ico">🔌</div>
    <div><div class="sec-ttl">Okablowanie strukturalne</div>
    <div class="sec-sub">UTP/FTP/S-FTP · kategorie · T568A/B · narzędzia · światłowód · RACK · MDF/IDF</div></div>
    <span class="chevron">▾</span>
  </div>
  <div class="sec-bd">
    <div class="grid">
      <div class="card">
        <h4>Typy skrętki <span class="tag">EGZAMIN!</span></h4>
        <ul>
          <li><strong class="g">U/UTP</strong> — nieekranowana (stara nazwa: UTP)</li>
          <li><strong class="b">F/UTP</strong> — folia na całość (stara: FTP)</li>
          <li><strong class="b">S/UTP</strong> — siatka na całość (stara: STP)</li>
          <li><strong class="p">SF/UTP</strong> — folia + siatka na całość</li>
          <li><strong class="p">S/FTP</strong> — siatka na całość + folia na każdą parę (max EMI)</li>
          <li>Złącze: wtyk/gniazdo RJ-45 (8P8C)</li>
        </ul>
      </div>
      <div class="card">
        <h4>Kategorie kabli <span class="tag">EGZAMIN!</span></h4>
        <ul>
          <li><strong class="r">Cat5</strong> — 100 Mb/s, 100 m (przestarzała)</li>
          <li><strong class="o">Cat5e</strong> — 1 Gb/s, 100 m (nadal popularna)</li>
          <li><strong class="g">Cat6</strong> — 10 Gb/s do 55 m; 1 Gb/s do 100 m</li>
          <li><strong class="g">Cat6a</strong> — 10 Gb/s, 100 m (augmented)</li>
          <li><strong class="b">Cat7</strong> — 10 Gb/s, 100 m, S/FTP</li>
          <li>Max segment poziomy: <strong class="r">100 metrów!</strong></li>
        </ul>
      </div>
      <div class="card">
        <h4>T568A vs T568B <span class="tag">EGZAMIN!</span></h4>
        <ul>
          <li><strong class="g">T568A (piny 1–8):</strong> zieł-biała, ziel., pom-biała, nieb., nieb-biała, pom., brąz-biała, brąz.</li>
          <li><strong class="b">T568B (piny 1–8):</strong> pom-biała, pom., zieł-biała, nieb., nieb-biała, ziel., brąz-biała, brąz.</li>
          <li><strong class="r">Na egzaminie INF.02 = T568B po OBU stronach!</strong></li>
          <li>Kabel prosty (patch): obydwa końce T568B</li>
          <li>Kabel crossover: jeden T568A, drugi T568B</li>
        </ul>
      </div>
      <div class="card">
        <h4>Narzędzia sieciowe <span class="tag">EGZAMIN!</span></h4>
        <ul>
          <li><strong class="b">Zaciskarka RJ-45</strong> — montuje wtyk na kablu UTP</li>
          <li><strong class="b">Narzędzie uderzeniowe Krone/110</strong> — wbija przewody w gniazdo keystone lub panel krosowy</li>
          <li><strong class="g">Tester UTP</strong> — sprawdza ciągłość i kolejność par</li>
          <li><strong class="p">Reflektometr TDR</strong> — mierzy długość kabla, lokalizuje uszkodzenia</li>
          <li>Spawarka światłowodowa — łączy włókna optyczne</li>
          <li>Stripper — zdejmuje izolację z kabla</li>
        </ul>
      </div>
      <div class="card">
        <h4>Światłowód <span class="tag">EGZAMIN!</span></h4>
        <ul>
          <li><strong class="g">Jednomodowy (SM/OS)</strong> — 1 tryb, zasięg &gt;10 km, laser (9 µm rdzeń)</li>
          <li><strong class="b">Wielomodowy (MM/OM)</strong> — wiele trybów, do 550m–2km, LED/laser (50/62.5 µm)</li>
          <li>1000Base-SX — MM, do 550 m</li>
          <li>1000Base-LX — SM, do 5 km</li>
          <li>Złącza: SC (push-pull), LC (mały), ST (skręt), FC</li>
          <li>Zalety: separacja galwaniczna, odporność na EMI</li>
        </ul>
      </div>
      <div class="card">
        <h4>Struktura okablowania & RACK <span class="tag">EGZAMIN!</span></h4>
        <ul>
          <li><strong class="b">Poziome</strong> — gniazdo RJ-45 → PPR/IDF, max 90 m</li>
          <li><strong class="g">Pionowe</strong> — MDF↔IDF między piętrami (światłowód)</li>
          <li><strong class="p">Kampusowe</strong> — między budynkami (światłowód)</li>
          <li>MDF (GPR) — Główny Punkt Rozdzielczy</li>
          <li>IDF (PPR) — Piętowy Punkt Rozdzielczy</li>
          <li>RACK 19" — <strong class="o">1U = 44,45 mm</strong></li>
        </ul>
      </div>
    </div>
    <div class="note"><strong>📌 Egzamin:</strong> "Narzędzie krone = ?" → wbija przewody w keystone/panel krosowy. "S/FTP = ?" → siatka na całość + folia na każdą parę. "Max segment UTP?" → 100 m. "INF.02 = T568B". "SM vs MM?" → SM &gt;10km, MM do 550m. "Co łączy okablowanie pionowe?" → MDF↔IDF. "1U RACK = ?" → 44,45 mm. "T568A od T568B różni?" → para pomarańczowa i zielona zamieniona.</div>
  </div>
</div>

<!-- ══ PROTOKOŁY I PORTY ══ -->
<div class="sec" id="s-protokoly">
  <div class="sec-hd" onclick="tog(this)">
    <div class="sec-ico">⚡</div>
    <div><div class="sec-ttl">Protokoły sieciowe i porty — musisz wiedzieć na pamięć!</div>
    <div class="sec-sub">FTP · SSH · SMTP · DNS · DHCP · HTTP(S) · POP3 · IMAP · RDP · LDAP · SNMP</div></div>
    <span class="chevron">▾</span>
  </div>
  <div class="sec-bd">
    <div class="tbl-wrap">
      <table>
        <thead><tr><th>Protokół</th><th>Port</th><th>TCP/UDP</th><th>Opis</th></tr></thead>
        <tbody>
          <tr><td class="b">FTP (dane)</td><td class="mono">20</td><td>TCP</td><td>transfer plików — kanał danych (passive mode)</td></tr>
          <tr><td class="b">FTP (sterowanie)</td><td class="mono">21</td><td>TCP</td><td>transfer plików — komendy/sterowanie</td></tr>
          <tr><td class="g">SSH</td><td class="mono">22</td><td>TCP</td><td>bezpieczny terminal + SFTP (szyfrowany!)</td></tr>
          <tr><td class="o">Telnet</td><td class="mono">23</td><td>TCP</td><td>terminal — NIESZYFROWANY! (zastąpiony SSH)</td></tr>
          <tr><td class="b">SMTP</td><td class="mono">25</td><td>TCP</td><td>wysyłanie e-mail (serwer→serwer)</td></tr>
          <tr><td class="g">DNS</td><td class="mono">53</td><td>TCP+UDP</td><td>rozwiązywanie nazw domenowych na adresy IP</td></tr>
          <tr><td class="p">DHCP serwer</td><td class="mono">67</td><td>UDP</td><td>serwer przydziela adresy IP klientom</td></tr>
          <tr><td class="p">DHCP klient</td><td class="mono">68</td><td>UDP</td><td>klient żąda adresu IP od serwera</td></tr>
          <tr><td class="p">TFTP</td><td class="mono">69</td><td>UDP</td><td>prosty FTP bez uwierzytelniania (PXE boot)</td></tr>
          <tr><td class="g">HTTP</td><td class="mono">80</td><td>TCP</td><td>strony WWW — nieszyfrowane</td></tr>
          <tr><td class="o">POP3</td><td class="mono">110</td><td>TCP</td><td>odbieranie e-mail — pobiera i usuwa z serwera</td></tr>
          <tr><td class="p">SNMP</td><td class="mono">161</td><td>UDP</td><td>zarządzanie urządzeniami sieciowymi</td></tr>
          <tr><td class="o">IMAP</td><td class="mono">143</td><td>TCP</td><td>e-mail pozostaje na serwerze, synchronizacja</td></tr>
          <tr><td class="r">LDAP</td><td class="mono">389</td><td>TCP</td><td>dostęp do katalogu Active Directory</td></tr>
          <tr><td class="g">HTTPS</td><td class="mono">443</td><td>TCP</td><td>HTTP szyfrowany TLS/SSL</td></tr>
          <tr><td class="o">SMB/CIFS</td><td class="mono">445</td><td>TCP</td><td>udostępnianie plików/drukarek Windows</td></tr>
          <tr><td class="o">POP3S</td><td class="mono">995</td><td>TCP</td><td>POP3 szyfrowany (TLS)</td></tr>
          <tr><td class="o">IMAPS</td><td class="mono">993</td><td>TCP</td><td>IMAP szyfrowany (TLS)</td></tr>
          <tr><td class="b">SMTPS</td><td class="mono">465/587</td><td>TCP</td><td>SMTP szyfrowany (TLS)</td></tr>
          <tr><td class="b">RDP</td><td class="mono">3389</td><td>TCP</td><td>Remote Desktop Protocol — pulpit zdalny Windows</td></tr>
        </tbody>
      </table>
    </div>
    <div class="grid2" style="margin-top:.75rem">
      <div class="card">
        <h4>E-mail — protokoły <span class="tag">EGZAMIN!</span></h4>
        <ul>
          <li><strong class="b">SMTP (25/465/587)</strong> — <em>WYSYŁANIE</em> wiadomości</li>
          <li><strong class="o">POP3 (110)</strong> — ODBIERANIE, pobiera na dysk, usuwa z serwera</li>
          <li><strong class="o">IMAP (143)</strong> — ODBIERANIE, pozostaje na serwerze, sync</li>
          <li>POP3S = 995 (szyfrowany)</li>
          <li>IMAPS = 993 (szyfrowany)</li>
        </ul>
      </div>
      <div class="card">
        <h4>DNS — działanie <span class="tag">EGZAMIN!</span></h4>
        <ul>
          <li>Tłumaczy nazwę domenową na adres IP</li>
          <li>Port 53 UDP (krótkie) i TCP (duże transfery)</li>
          <li>Rekord A — nazwa → IPv4</li>
          <li>Rekord AAAA — nazwa → IPv6</li>
          <li>Rekord MX — serwer poczty domeny</li>
          <li>Rekord CNAME — alias/przekierowanie</li>
          <li>nslookup, dig — zapytania DNS</li>
        </ul>
      </div>
      <div class="card">
        <h4>DHCP — DORA <span class="tag">EGZAMIN!</span></h4>
        <ul>
          <li>Przydziela: IP, maskę, bramę domyślną, DNS</li>
          <li>4 kroki: <strong class="b">D</strong>iscover→<strong class="b">O</strong>ffer→<strong class="b">R</strong>equest→<strong class="b">A</strong>ck</li>
          <li>Serwer: UDP 67; klient: UDP 68</li>
          <li>Lease (dzierżawa) — adres IP na określony czas</li>
          <li>Brak DHCP → APIPA (169.254.x.x)</li>
        </ul>
      </div>
      <div class="card">
        <h4>Szyfrowanie AES/RSA <span class="tag">EGZAMIN!</span></h4>
        <ul>
          <li><strong class="g">AES</strong> — symetryczny (1 klucz), 128/192/256 bit</li>
          <li>AES = następca DES (56-bit, złamany!)</li>
          <li>AES można wdrożyć sprzętowo (dedykowane chipy)</li>
          <li><strong class="b">RSA</strong> — asymetryczny (klucz pub + prywatny)</li>
          <li>TLS 1.3 — aktualny standard HTTPS</li>
          <li><strong class="r">WEP</strong> = złamany! <strong class="g">WPA2</strong> = AES/CCMP (ok)</li>
        </ul>
      </div>
      <div class="card">
        <h4>WiFi — bezpieczeństwo <span class="tag">EGZAMIN!</span></h4>
        <ul>
          <li><strong class="r">WEP</strong> — złamany, nie używać (RC4, 40/104 bit)</li>
          <li><strong class="o">WPA</strong> — TKIP, też słaby</li>
          <li><strong class="g">WPA2</strong> — AES/CCMP, bezpieczny (802.11i)</li>
          <li><strong class="b">WPA3</strong> — najnowszy, SAE zamiast PSK</li>
          <li>SSID — nazwa sieci WiFi</li>
          <li>Ukrywanie SSID — słaba ochrona!</li>
        </ul>
      </div>
      <div class="card">
        <h4>Protokoły routingu</h4>
        <ul>
          <li><strong class="b">RIP</strong> — distance vector, max 15 hopów, UDP 520</li>
          <li><strong class="g">OSPF</strong> — link state, duże sieci enterprise</li>
          <li><strong class="g">BGP</strong> — zewnętrzny, routing w internecie (między AS)</li>
          <li>Trasa domyślna: 0.0.0.0/0 → "last resort"</li>
          <li>Brama domyślna — adres routera wyjściowego</li>
        </ul>
      </div>
    </div>
    <div class="note"><strong>📌 Egzamin:</strong> "Port 443?" → HTTPS. "DNS = ?" → port 53. "DHCP = ?" → UDP 67/68. "SMTP wysyła czy odbiera?" → WYSYŁA. "POP3 vs IMAP?" → POP3 pobiera na dysk, IMAP zostawia na serwerze. "AES = ?" → symetryczny, następca DES. "SSH vs Telnet?" → SSH szyfrowany (22), Telnet nie (23). "WPA2 = ?" → AES/CCMP. "RDP = ?" → port 3389.</div>
  </div>
</div>

<!-- ══ WINDOWS ══ -->
<div class="sec" id="s-os">
  <div class="sec-hd" onclick="tog(this)">
    <div class="sec-ico">⚙️</div>
    <div><div class="sec-ttl">Systemy operacyjne Windows</div>
    <div class="sec-sub">CMD · diskpart · Rejestr · Active Directory · NTFS · BitLocker · wirtualizacja · EFS</div></div>
    <span class="chevron">▾</span>
  </div>
  <div class="sec-bd">
    <div class="grid">
      <div class="card">
        <h4>Polecenia CMD — sieć <span class="tag">EGZAMIN!</span></h4>
        <div class="cmd-row"><span class="cmd">ipconfig /all</span><span class="cmd-desc">pełna konfiguracja IP, MAC, serwery DHCP/DNS</span></div>
        <div class="cmd-row"><span class="cmd">ipconfig /release</span><span class="cmd-desc">zwolnienie adresu DHCP</span></div>
        <div class="cmd-row"><span class="cmd">ipconfig /renew</span><span class="cmd-desc">odnowienie adresu DHCP</span></div>
        <div class="cmd-row"><span class="cmd">ipconfig /flushdns</span><span class="cmd-desc">czyszczenie cache DNS</span></div>
        <div class="cmd-row"><span class="cmd">ping 8.8.8.8</span><span class="cmd-desc">test połączenia przez ICMP echo</span></div>
        <div class="cmd-row"><span class="cmd">tracert 8.8.8.8</span><span class="cmd-desc">trasa pakietów hop po hopie</span></div>
        <div class="cmd-row"><span class="cmd">netstat -an</span><span class="cmd-desc">aktywne połączenia + otwarte porty</span></div>
        <div class="cmd-row"><span class="cmd">nslookup wp.pl</span><span class="cmd-desc">rozwiązywanie nazw DNS</span></div>
        <div class="cmd-row"><span class="cmd">arp -a</span><span class="cmd-desc">tablica ARP (IP→MAC)</span></div>
        <div class="cmd-row"><span class="cmd">route print</span><span class="cmd-desc">tablica routingu</span></div>
      </div>
      <div class="card">
        <h4>Polecenia CMD — system <span class="tag">EGZAMIN!</span></h4>
        <div class="cmd-row"><span class="cmd">diskpart</span><span class="cmd-desc">zarządzanie dyskami, konwersja GPT↔MBR</span></div>
        <div class="cmd-row"><span class="cmd">bcdedit</span><span class="cmd-desc">edytor konfiguracji rozruchu (BCD)</span></div>
        <div class="cmd-row"><span class="cmd">net user</span><span class="cmd-desc">zarządzanie kontami użytkowników</span></div>
        <div class="cmd-row"><span class="cmd">net localgroup</span><span class="cmd-desc">zarządzanie grupami lokalnymi</span></div>
        <div class="cmd-row"><span class="cmd">cipher /e /r:plik</span><span class="cmd-desc">szyfrowanie EFS</span></div>
        <div class="cmd-row"><span class="cmd">sfc /scannow</span><span class="cmd-desc">naprawa plików systemowych Windows</span></div>
        <div class="cmd-row"><span class="cmd">chkdsk /f /r</span><span class="cmd-desc">sprawdzenie i naprawa błędów dysku</span></div>
        <div class="cmd-row"><span class="cmd">tasklist / taskkill</span><span class="cmd-desc">lista procesów / kończenie procesu</span></div>
        <div class="cmd-row"><span class="cmd">msconfig</span><span class="cmd-desc">konfiguracja rozruchu systemu</span></div>
      </div>
      <div class="card">
        <h4>Rejestr Windows <span class="tag">EGZAMIN!</span></h4>
        <ul>
          <li><strong class="b">HKLM</strong> — ustawienia systemu i sprzętu (wszyscy users)</li>
          <li><strong class="b">HKCU</strong> — profil zalogowanego użytkownika</li>
          <li><strong class="r">HKCR</strong> — powiązania typów plików z aplikacjami! (.docx→Word)</li>
          <li><strong class="b">HKU</strong> — profile wszystkich użytkowników</li>
          <li><strong class="b">HKCC</strong> — bieżący profil sprzętowy</li>
          <li>regedit.exe — edytor rejestru Windows</li>
        </ul>
      </div>
      <div class="card">
        <h4>Active Directory (AD) <span class="tag">EGZAMIN!</span></h4>
        <ul>
          <li><strong class="b">DC</strong> — Domain Controller: kontroler domeny</li>
          <li><strong class="b">GPO</strong> — Group Policy Object: zasady grupy</li>
          <li><strong class="b">OU</strong> — Organizational Unit: j. organizacyjna</li>
          <li><strong class="b">LDAP</strong> — protokół dostępu do katalogu, port 389</li>
          <li><strong class="b">Kerberos</strong> — protokół uwierzytelniania w domenie</li>
          <li>DNS zintegrowany z AD — wymagany!</li>
        </ul>
      </div>
      <div class="card">
        <h4>Uprawnienia NTFS <span class="tag">EGZAMIN!</span></h4>
        <ul>
          <li><strong>Pełna kontrola</strong> — wszystko + zmiana uprawnień</li>
          <li><strong>Modyfikacja</strong> — odczyt, zapis, usuwanie</li>
          <li><strong>Odczyt i wykonywanie</strong> — przeglądanie + uruchamianie</li>
          <li><strong>Odczyt</strong> — tylko przeglądanie</li>
          <li><strong>Zapis</strong> — tworzenie i modyfikowanie</li>
          <li class="r"><strong class="r">DENY zawsze wygrywa nad ALLOW!</strong></li>
        </ul>
      </div>
      <div class="card">
        <h4>BitLocker, EFS, wirtualizacja <span class="tag">EGZAMIN!</span></h4>
        <ul>
          <li><strong class="b">BitLocker</strong> — szyfrowanie całego dysku (Enterprise/Pro)</li>
          <li>Wymaga TPM (Trusted Platform Module) lub klucza USB</li>
          <li><strong class="b">EFS</strong> — Encrypting File System: szyfruje pliki NTFS</li>
          <li><strong class="g">Hypervisor typ 1</strong> — na gołym sprzęcie (VMware ESXi, Hyper-V)</li>
          <li><strong class="b">Hypervisor typ 2</strong> — na OS hosta (VirtualBox, VMware Workstation)</li>
          <li>Snapshot — migawka stanu VM</li>
        </ul>
      </div>
    </div>
    <div class="note"><strong>📌 Egzamin:</strong> "Powiązania typów plików?" → HKEY_CLASSES_ROOT. "GPT→MBR = ?" → diskpart. "GPO = ?" → zasady grupy Active Directory. "BitLocker = ?" → szyfrowanie dysku, wymaga TPM. "Hypervisor typ 1?" → bezpośrednio na sprzęcie (ESXi). "DENY vs ALLOW?" → DENY zawsze wygrywa. "Kerberos = ?" → uwierzytelnianie w domenie AD. "EFS = ?" → szyfruje pliki/foldery NTFS.</div>
  </div>
</div>

<!-- ══ LINUX ══ -->
<div class="sec" id="s-linux">
  <div class="sec-hd" onclick="tog(this)">
    <div class="sec-ico">🐧</div>
    <div><div class="sec-ttl">Linux — polecenia i administracja</div>
    <div class="sec-sub">chmod · chown · uprawnienia · sieć · dd · ln · pliki konfig. · pakiety · procesy</div></div>
    <span class="chevron">▾</span>
  </div>
  <div class="sec-bd">
    <div class="grid">
      <div class="card">
        <h4>Uprawnienia chmod <span class="tag">EGZAMIN!</span></h4>
        <ul>
          <li>r = 4 (odczyt), w = 2 (zapis), x = 1 (wykonanie)</li>
          <li>Kolejność: <strong class="b">właściciel | grupa | pozostali</strong></li>
          <li><strong class="r">777</strong> = rwxrwxrwx (niebezpieczne!)</li>
          <li><strong class="g">755</strong> = rwxr-xr-x (standardowe dla programów)</li>
          <li><strong class="g">644</strong> = rw-r--r-- (standardowe dla plików)</li>
          <li><strong class="b">600</strong> = rw------- (tylko właściciel, klucze SSH)</li>
          <li>Symboliczny: chmod u+x, chmod g-w</li>
        </ul>
      </div>
      <div class="card">
        <h4>Kalkulator chmod</h4>
        <div class="calc-row" style="margin-bottom:.5rem">
          <div><label>Liczba chmod (np. 755)</label><input class="finput" id="ch-in" maxlength="3" placeholder="755" style="width:80px"></div>
          <button class="btn" onclick="doChmod()">Rozkoduj</button>
        </div>
        <div class="res" id="ch-res">np. wpisz 755</div>
      </div>
      <div class="card">
        <h4>Polecenia administracyjne <span class="tag">EGZAMIN!</span></h4>
        <div class="cmd-row"><span class="cmd">ls -la</span><span class="cmd-desc">lista plików z uprawnieniami i ukrytymi</span></div>
        <div class="cmd-row"><span class="cmd">chmod 755 plik</span><span class="cmd-desc">zmiana uprawnień (numerycznie)</span></div>
        <div class="cmd-row"><span class="cmd">chown user:grp plik</span><span class="cmd-desc">zmiana właściciela i grupy</span></div>
        <div class="cmd-row"><span class="cmd">passwd</span><span class="cmd-desc">zmiana hasła użytkownika</span></div>
        <div class="cmd-row"><span class="cmd">sudo / su</span><span class="cmd-desc">wykonanie jako root / przełączenie na roota</span></div>
        <div class="cmd-row"><span class="cmd">useradd / usermod</span><span class="cmd-desc">dodawanie / modyfikacja użytkownika</span></div>
        <div class="cmd-row"><span class="cmd">groupadd / groups</span><span class="cmd-desc">zarządzanie grupami</span></div>
        <div class="cmd-row"><span class="cmd">uname -a</span><span class="cmd-desc">info o systemie i wersja jądra</span></div>
        <div class="cmd-row"><span class="cmd">ps aux / top</span><span class="cmd-desc">procesy, obciążenie systemu</span></div>
      </div>
      <div class="card">
        <h4>Sieć w Linuxie <span class="tag">EGZAMIN!</span></h4>
        <div class="cmd-row"><span class="cmd">ifconfig / ip addr</span><span class="cmd-desc">konfiguracja interfejsów sieciowych</span></div>
        <div class="cmd-row"><span class="cmd">ip route</span><span class="cmd-desc">tablica routingu</span></div>
        <div class="cmd-row"><span class="cmd">ping / traceroute</span><span class="cmd-desc">test połączenia / trasa ICMP</span></div>
        <div class="cmd-row"><span class="cmd">netstat / ss</span><span class="cmd-desc">aktywne połączenia i otwarte porty</span></div>
        <div class="cmd-row"><span class="cmd">nslookup / dig</span><span class="cmd-desc">zapytania DNS</span></div>
        <div class="cmd-row"><span class="cmd">iptables / nftables</span><span class="cmd-desc">reguły firewall systemu Linux</span></div>
        <div class="cmd-row"><span class="cmd">ssh user@host</span><span class="cmd-desc">połączenie SSH do zdalnej maszyny</span></div>
      </div>
      <div class="card">
        <h4>Dyski i pliki <span class="tag">EGZAMIN!</span></h4>
        <div class="cmd-row"><span class="cmd">dd if=wej of=wyj</span><span class="cmd-desc">kopia blokowa dysku / obraz ISO</span></div>
        <div class="cmd-row"><span class="cmd">ln -s plik link</span><span class="cmd-desc">dowiązanie symboliczne (symlink)</span></div>
        <div class="cmd-row"><span class="cmd">ln plik link</span><span class="cmd-desc">twarde dowiązanie (ten sam inode)</span></div>
        <div class="cmd-row"><span class="cmd">mount / umount</span><span class="cmd-desc">montowanie / odmontowywanie dysków</span></div>
        <div class="cmd-row"><span class="cmd">df -h</span><span class="cmd-desc">zajętość dysków (human-readable)</span></div>
        <div class="cmd-row"><span class="cmd">fdisk / gdisk</span><span class="cmd-desc">partycjonowanie: MBR / GPT</span></div>
        <div class="cmd-row"><span class="cmd">mkfs.ext4 /dev/sdX</span><span class="cmd-desc">formatowanie partycji na ext4</span></div>
        <div class="cmd-row"><span class="cmd">tar -czvf plik.tar.gz</span><span class="cmd-desc">archiwizacja z kompresją gzip</span></div>
      </div>
      <div class="card">
        <h4>Pliki konfiguracyjne <span class="tag">EGZAMIN!</span></h4>
        <ul>
          <li><strong class="b">/etc/passwd</strong> — lista użytkowników (login:x:UID:GID)</li>
          <li><strong class="r">/etc/shadow</strong> — zahaszowane hasła (tylko root!)</li>
          <li><strong class="b">/etc/hosts</strong> — lokalne wpisy DNS (IP → nazwa)</li>
          <li><strong class="b">/etc/resolv.conf</strong> — adresy serwerów DNS</li>
          <li><strong class="b">/etc/fstab</strong> — auto-montowanie przy starcie</li>
          <li><strong class="b">/etc/sudoers</strong> — konfiguracja uprawnień sudo</li>
          <li><strong class="b">/etc/hostname</strong> — nazwa hosta systemu</li>
        </ul>
      </div>
    </div>
    <div class="note"><strong>📌 Egzamin:</strong> "dd robi?" → kopię blokową / obraz dysku. "ln -s = ?" → symlink (dowiązanie symboliczne). "chmod 755 = ?" → rwxr-xr-x. "uname -a = ?" → info o kernelu. "Hasła Linux?" → /etc/shadow. "r=4, w=2, x=1 — chmod 644 = ?" → rw-r--r--. "ifconfig nowszy odpowiednik?" → ip addr. "diff hard link vs symlink?" → hard link = ten sam inode, symlink = wskaźnik.</div>
  </div>
</div>

<!-- ══ BEZPIECZEŃSTWO ══ -->
<div class="sec" id="s-bezp">
  <div class="sec-hd" onclick="tog(this)">
    <div class="sec-ico">🔒</div>
    <div><div class="sec-ttl">Bezpieczeństwo IT, zagrożenia, licencje, znaki</div>
    <div class="sec-sub">malware · ataki · backup 3-2-1 · szyfrowanie · licencje · CE · WEEE · RoHS · firewall · VPN</div></div>
    <span class="chevron">▾</span>
  </div>
  <div class="sec-bd">
    <div class="grid">
      <div class="card">
        <h4>Typy złośliwego oprogramowania <span class="tag">EGZAMIN!</span></h4>
        <ul>
          <li><strong class="r">Wirus</strong> — infekuje pliki, wymaga nosiciela do replikacji</li>
          <li><strong class="r">Robak (Worm)</strong> — samoreplikuje przez sieć BEZ nosiciela</li>
          <li><strong class="r">Trojan</strong> — ukrywa szkodliwy kod pod pozornie użytecznym programem</li>
          <li><strong class="r">Ransomware</strong> — szyfruje dane i żąda okupu (krypto)</li>
          <li><strong class="r">Spyware</strong> — szpieguje użytkownika bez wiedzy</li>
          <li><strong class="r">Adware</strong> — wyświetla niechciane reklamy</li>
          <li><strong class="o">Rootkit</strong> — ukrywa obecność malware w OS</li>
          <li><strong class="o">Keylogger</strong> — rejestruje naciśnięcia klawiszy</li>
        </ul>
      </div>
      <div class="card">
        <h4>Ataki sieciowe <span class="tag">EGZAMIN!</span></h4>
        <ul>
          <li><strong class="r">DoS/DDoS</strong> — zalanie ruchem, brak dostępności usługi</li>
          <li><strong class="r">Man-in-the-Middle (MitM)</strong> — przechwycenie komunikacji</li>
          <li><strong class="r">Phishing</strong> — fałszywe e-maile/strony wyłudzające dane</li>
          <li><strong class="r">Spoofing</strong> — podszywanie: ARP, IP, DNS spoofing</li>
          <li><strong class="r">Sniffing</strong> — przechwytywanie pakietów sieciowych</li>
          <li><strong class="r">SQL Injection</strong> — wstrzykiwanie kodu SQL do aplikacji</li>
          <li><strong class="o">Brute force</strong> — łamanie haseł siłowo</li>
        </ul>
      </div>
      <div class="card">
        <h4>Backup danych <span class="tag">EGZAMIN!</span></h4>
        <ul>
          <li><strong class="b">Pełny (Full)</strong> — kopia całości; najwolniejszy zapis, najszybszy odzysk</li>
          <li><strong class="g">Różnicowy (Differential)</strong> — zmiany od ostatniego PEŁNEGO</li>
          <li><strong class="o">Przyrostowy (Incremental)</strong> — zmiany od ostatniego BACKUPU (dowolnego)</li>
          <li>Zasada <strong class="r">3-2-1</strong>: 3 kopie, 2 nośniki, 1 offsite</li>
          <li>RTO — Recovery Time Objective (max czas przestoju)</li>
          <li>RPO — Recovery Point Objective (max utrata danych)</li>
        </ul>
      </div>
      <div class="card">
        <h4>Licencje oprogramowania <span class="tag">EGZAMIN!</span></h4>
        <ul>
          <li><strong class="g">Open Source / GNU GPL</strong> — dostęp do kodu źródłowego, modyfikacja, dystrybucja</li>
          <li><strong class="b">Freeware</strong> — bezpłatne, BEZ kodu źródłowego</li>
          <li><strong class="o">Shareware</strong> — próbna, potem płatna</li>
          <li><strong class="r">Proprietary</strong> — zamknięte, komercyjne</li>
          <li><strong class="p">Postcardware</strong> — wysyłasz kartkę autorowi</li>
          <li>OEM — licencja wiązana ze sprzętem</li>
        </ul>
      </div>
      <div class="card">
        <h4>Znaki i dyrektywy UE <span class="tag">EGZAMIN!</span></h4>
        <ul>
          <li><strong class="g">CE</strong> — Conformité Européenne: znak bezpieczeństwa UE</li>
          <li><strong class="r">WEEE (przekreślony kosz)</strong> — zakaz wyrzucania el. do śmietnika</li>
          <li><strong class="b">RoHS</strong> — ograniczenie substancji niebezpiecznych w elektronice</li>
          <li>ESD (⚡) — urządzenie wrażliwe na wyładowania</li>
          <li>Recykling elektrośmieci — PSZOK, sklepy elektryczne</li>
        </ul>
      </div>
      <div class="card">
        <h4>Ochrona sieci <span class="tag">EGZAMIN!</span></h4>
        <ul>
          <li><strong class="b">Firewall</strong> — filtruje ruch sieciowy wg reguł ACL</li>
          <li><strong class="b">DMZ</strong> — strefa zdemilitaryzowana (serwery publiczne)</li>
          <li><strong class="b">Proxy</strong> — pośrednik w komunikacji sieciowej</li>
          <li><strong class="g">VPN</strong> — szyfrowany tunel (L2TP+IPsec, OpenVPN, WireGuard)</li>
          <li>IDS/IPS — systemy detekcji/zapobiegania włamaniom</li>
          <li>Honeypot — pułapka dla atakujących</li>
        </ul>
      </div>
    </div>
    <div class="note"><strong>📌 Egzamin:</strong> "Backup różnicowy = ?" → zmiany od ostatniego PEŁNEGO (nie przyrostowego). "Sniffing = ?" → przechwytywanie pakietów. "Licencja z kodem źródłowym?" → Open Source/GPL. "CE = ?" → bezpieczeństwo UE. "Przekreślony kosz = ?" → WEEE, nie wyrzucać do śmietnika. "Wirus vs robak?" → wirus potrzebuje nosiciela, robak nie. "Ransomware = ?" → szyfruje i żąda okupu.</div>
  </div>
</div>

<!-- ══ BHP ══ -->
<div class="sec" id="s-bhp">
  <div class="sec-hd" onclick="tog(this)">
    <div class="sec-ico">🦺</div>
    <div><div class="sec-ttl">BHP, ergonomia i ESD</div>
    <div class="sec-sub">wyładowania ESD · ergonomia · napięcia · przepisy · przerwy · ochrona ppoż.</div></div>
    <span class="chevron">▾</span>
  </div>
  <div class="sec-bd">
    <div class="grid">
      <div class="card">
        <h4>ESD — ElectroStatic Discharge <span class="tag">EGZAMIN!</span></h4>
        <ul>
          <li><strong class="b">Opaska antystatyczna</strong> — uziemia nadgarstek operatora</li>
          <li><strong class="b">Mata antystatyczna</strong> — na stole podczas montażu</li>
          <li><strong class="b">Torba antystatyczna</strong> — transport podzespołów</li>
          <li>ESD uszkadza od ~100V (człowiek nie czuje!)</li>
          <li>Zawsze odłącz zasilanie przed montażem!</li>
          <li>Nie dotykaj styków złącz i układów scalonych</li>
        </ul>
      </div>
      <div class="card">
        <h4>Ergonomia stanowiska <span class="tag">EGZAMIN!</span></h4>
        <ul>
          <li>Odległość od monitora: <strong class="g">50–70 cm</strong></li>
          <li>Górna krawędź ekranu = poziom oczu lub niżej</li>
          <li>Kąt kolana = 90°, stopy płasko na podłodze</li>
          <li>Kąt łokcia = 90°, nadgarstki proste</li>
          <li>Oświetlenie: <strong class="g">300–500 lux</strong>, bez odblasków</li>
          <li>Przerwa: <strong class="g">5 min co 50 min</strong> (Kodeks pracy)</li>
        </ul>
      </div>
      <div class="card">
        <h4>Napięcia i elektryczność <span class="tag">EGZAMIN!</span></h4>
        <ul>
          <li>Sieć w Polsce: <strong class="o">230V AC, 50 Hz</strong></li>
          <li>Próg śmiertelny: ~100 mA przez serce przez 1s</li>
          <li>Zasilacz ATX: 3.3V, 5V, +12V, -12V, +5VSB</li>
          <li>Nigdy nie otwierać zasilacza ani monitora CRT!</li>
          <li>Uziemienie (PE) — ochrona przed porażeniem</li>
          <li>Bezpiecznik — chroni przed zwarciem</li>
        </ul>
      </div>
      <div class="card">
        <h4>Przepisy i normy <span class="tag">EGZAMIN!</span></h4>
        <ul>
          <li>Kodeks pracy — reguluje warunki BHP</li>
          <li>Stanowisko &gt;4h/dzień → przepisy obligatoryjne</li>
          <li>Temperatura biuro: <strong class="g">18–22°C</strong></li>
          <li>Wilgotność: <strong class="g">40–60% RH</strong></li>
          <li>Szkolenie BHP — obowiązkowe przed pracą</li>
          <li>Instrukcja BHP przy stanowisku roboczym</li>
        </ul>
      </div>
    </div>
    <div class="note"><strong>📌 Egzamin:</strong> "Jak chronić przed ESD?" → opaska antystatyczna. "Odległość od monitora?" → 50–70 cm. "Jak często przerwa?" → 5 min co 50 min. "Napięcie sieci PL?" → 230V AC, 50 Hz. "Zasilacz ATX napięcia?" → 3.3V, 5V, 12V. "ESD od jakiego napięcia szkodzi?" → już od ~100V (nieodczuwalnych dla człowieka).</div>
  </div>
</div>

<!-- ══ SZYBKIE PYTANIA ══ -->
<div class="sec" id="s-szybkie">
  <div class="sec-hd open" onclick="tog(this)">
    <div class="sec-ico">⚡</div>
    <div><div class="sec-ttl">Szybkie pytania — kliknij, żeby zobaczyć odpowiedź</div>
    <div class="sec-sub">Najczęstsze pytania z discordów i baz CKE — kliknij pytanie = odpowiedź</div></div>
    <span class="chevron">▾</span>
  </div>
  <div class="sec-bd open">
    <div style="margin-bottom:.6rem;font-size:.72rem;color:var(--muted)">👆 Kliknij pytanie, żeby rozwinąć odpowiedź</div>
    <div class="grid3">
      <div>
        <div class="sh">🔢 Liczby i systemy</div>
        <div class="qqbox" onclick="this.classList.toggle('open')"><div class="qq-q">Co to ALU?</div><div class="qq-a">Arithmetic Logic Unit — jednostka arytmetyczno-logiczna procesora. Wykonuje operacje: +, −, AND, OR, XOR, NOT, porównania.</div></div>
        <div class="qqbox" onclick="this.classList.toggle('open')"><div class="qq-q">Ile wynosi 600 DEC w BIN?</div><div class="qq-a">1001011000 (512+64+16+8 = 600)</div></div>
        <div class="qqbox" onclick="this.classList.toggle('open')"><div class="qq-q">Zapisz −5 w U2 na 8 bitach</div><div class="qq-a">|5| = 00000101 (NKB) → U1 = 11111010 → U2 = 11111011</div></div>
        <div class="qqbox" onclick="this.classList.toggle('open')"><div class="qq-q">1010 AND 1100 = ?</div><div class="qq-a">1000 (AND daje 1 tylko gdy obydwa bity = 1)</div></div>
        <div class="qqbox" onclick="this.classList.toggle('open')"><div class="qq-q">1010 OR 1100 = ?</div><div class="qq-a">1110 (OR daje 1 gdy przynajmniej jeden bit = 1)</div></div>
        <div class="qqbox" onclick="this.classList.toggle('open')"><div class="qq-q">1010 XOR 1100 = ?</div><div class="qq-a">0110 (XOR daje 1 gdy bity są różne)</div></div>
        <div class="qqbox" onclick="this.classList.toggle('open')"><div class="qq-q">Co robi przesunięcie bitowe << 1?</div><div class="qq-a">Mnoży liczbę przez 2. Np. 0011 (3) << 1 = 0110 (6)</div></div>
        <div class="qqbox" onclick="this.classList.toggle('open')"><div class="qq-q">FF HEX = ? DEC</div><div class="qq-a">255 DEC (F=15, FF = 15×16 + 15 = 255)</div></div>
        <div class="qqbox" onclick="this.classList.toggle('open')"><div class="qq-q">Zakres 8-bitowego U2?</div><div class="qq-a">Od −128 do +127</div></div>
        <div class="qqbox" onclick="this.classList.toggle('open')"><div class="qq-q">Co to nibble?</div><div class="qq-a">Połowa bajtu = 4 bity = 1 cyfra HEX</div></div>
        <div class="qqbox" onclick="this.classList.toggle('open')"><div class="qq-q">192 DEC w BIN = ?</div><div class="qq-a">11000000 (128+64 = 192)</div></div>
        <div class="qqbox" onclick="this.classList.toggle('open')"><div class="qq-q">240 DEC w BIN = ?</div><div class="qq-a">11110000 (128+64+32+16 = 240)</div></div>
      </div>
      <div>
        <div class="sh">🌐 Sieci i IP</div>
        <div class="qqbox" onclick="this.classList.toggle('open')"><div class="qq-q">Ile hostów ma sieć /24?</div><div class="qq-a">254 hosty (2^8 − 2 = 256 − 2 = 254)</div></div>
        <div class="qqbox" onclick="this.classList.toggle('open')"><div class="qq-q">Ile hostów ma sieć /25?</div><div class="qq-a">126 hostów (2^7 − 2 = 128 − 2 = 126)</div></div>
        <div class="qqbox" onclick="this.classList.toggle('open')"><div class="qq-q">Ile hostów ma sieć /30?</div><div class="qq-a">2 hosty (2^2 − 2 = 4 − 2 = 2) — do połączeń punkt-punkt</div></div>
        <div class="qqbox" onclick="this.classList.toggle('open')"><div class="qq-q">Adres APIPA to co?</div><div class="qq-a">169.254.x.x — przydzielany automatycznie, gdy DHCP nie odpowie</div></div>
        <div class="qqbox" onclick="this.classList.toggle('open')"><div class="qq-q">Co to adres loopback?</div><div class="qq-a">127.0.0.1 — pętla zwrotna, używana do testu stosu TCP/IP lokalnie</div></div>
        <div class="qqbox" onclick="this.classList.toggle('open')"><div class="qq-q">Maska /26 w DEC?</div><div class="qq-a">255.255.255.192</div></div>
        <div class="qqbox" onclick="this.classList.toggle('open')"><div class="qq-q">Maska /21 w DEC?</div><div class="qq-a">255.255.248.0</div></div>
        <div class="qqbox" onclick="this.classList.toggle('open')"><div class="qq-q">Klasa B — zakres adresów?</div><div class="qq-a">128.0.0.0 do 191.255.255.255 (pierwsza para: 128–191)</div></div>
        <div class="qqbox" onclick="this.classList.toggle('open')"><div class="qq-q">Co to NAT?</div><div class="qq-a">Network Address Translation — ukrywa adresy prywatne za jednym publicznym IP</div></div>
        <div class="qqbox" onclick="this.classList.toggle('open')"><div class="qq-q">Co to ARP?</div><div class="qq-a">Address Resolution Protocol — mapuje adres IP na adres MAC (warstwa 2)</div></div>
        <div class="qqbox" onclick="this.classList.toggle('open')"><div class="qq-q">IPv6 loopback = ?</div><div class="qq-a">::1 (odpowiednik 127.0.0.1 w IPv4)</div></div>
        <div class="qqbox" onclick="this.classList.toggle('open')"><div class="qq-q">Co to VLAN 802.1Q?</div><div class="qq-a">Standard tagowania ramek VLAN — pozwala na logiczny podział sieci w jednym switchu</div></div>
        <div class="qqbox" onclick="this.classList.toggle('open')"><div class="qq-q">DHCP DORA co to?</div><div class="qq-a">Discover → Offer → Request → Acknowledge — 4 kroki przydzielania adresu IP</div></div>
      </div>
      <div>
        <div class="sh">📶 OSI i protokoły</div>
        <div class="qqbox" onclick="this.classList.toggle('open')"><div class="qq-q">Switch działa w warstwie OSI nr?</div><div class="qq-a">Warstwie 2 (łącza danych) — decyzje na podstawie adresu MAC</div></div>
        <div class="qqbox" onclick="this.classList.toggle('open')"><div class="qq-q">Router działa w warstwie OSI nr?</div><div class="qq-a">Warstwie 3 (sieci) — decyzje na podstawie adresu IP</div></div>
        <div class="qqbox" onclick="this.classList.toggle('open')"><div class="qq-q">Hub działa w warstwie OSI nr?</div><div class="qq-a">Warstwie 1 (fizycznej) — powtarza sygnał do wszystkich portów</div></div>
        <div class="qqbox" onclick="this.classList.toggle('open')"><div class="qq-q">PDU warstwy 4 (transportu)?</div><div class="qq-a">Segment (TCP) lub Datagram (UDP)</div></div>
        <div class="qqbox" onclick="this.classList.toggle('open')"><div class="qq-q">PDU warstwy 2 (łącza danych)?</div><div class="qq-a">Ramka (Frame)</div></div>
        <div class="qqbox" onclick="this.classList.toggle('open')"><div class="qq-q">PDU warstwy 3 (sieci)?</div><div class="qq-a">Pakiet (Packet)</div></div>
        <div class="qqbox" onclick="this.classList.toggle('open')"><div class="qq-q">Port SSH = ?</div><div class="qq-a">22 TCP (szyfrowany terminal i SFTP)</div></div>
        <div class="qqbox" onclick="this.classList.toggle('open')"><div class="qq-q">Port HTTPS = ?</div><div class="qq-a">443 TCP</div></div>
        <div class="qqbox" onclick="this.classList.toggle('open')"><div class="qq-q">Port RDP = ?</div><div class="qq-a">3389 TCP (Remote Desktop Protocol)</div></div>
        <div class="qqbox" onclick="this.classList.toggle('open')"><div class="qq-q">Port LDAP = ?</div><div class="qq-a">389 TCP (dostęp do Active Directory)</div></div>
        <div class="qqbox" onclick="this.classList.toggle('open')"><div class="qq-q">SMTP wysyła czy odbiera?</div><div class="qq-a">WYSYŁA (port 25). Odbieranie: POP3 (110) lub IMAP (143)</div></div>
        <div class="qqbox" onclick="this.classList.toggle('open')"><div class="qq-q">POP3 vs IMAP — różnica?</div><div class="qq-a">POP3 pobiera e-mail na dysk i usuwa z serwera. IMAP pozostawia na serwerze i synchronizuje urządzenia.</div></div>
        <div class="qqbox" onclick="this.classList.toggle('open')"><div class="qq-q">TCP 3-way handshake?</div><div class="qq-a">SYN → SYN-ACK → ACK (nawiązanie połączenia TCP)</div></div>
      </div>
      <div>
        <div class="sh">🖥 Sprzęt i systemy</div>
        <div class="qqbox" onclick="this.classList.toggle('open')"><div class="qq-q">POST = ?</div><div class="qq-a">Power-On Self Test — test sprzętu wykonywany przez BIOS/UEFI przy starcie komputera</div></div>
        <div class="qqbox" onclick="this.classList.toggle('open')"><div class="qq-q">UEFI vs BIOS — różnice?</div><div class="qq-a">UEFI: 64-bit, obsługuje GPT, dyski >2TB, Secure Boot, GUI. BIOS: 16-bit, tylko MBR, dyski <2TB, tekstowy.</div></div>
        <div class="qqbox" onclick="this.classList.toggle('open')"><div class="qq-q">Bateria CR2032 w PC do czego?</div><div class="qq-a">Zasila układ CMOS, który przechowuje ustawienia BIOS i zegar RTC gdy komputer jest wyłączony</div></div>
        <div class="qqbox" onclick="this.classList.toggle('open')"><div class="qq-q">Plug and Play = ?</div><div class="qq-a">Automatyczne przydzielanie zasobów (IRQ, DMA, adresy I/O) nowo podłączonemu urządzeniu</div></div>
        <div class="qqbox" onclick="this.classList.toggle('open')"><div class="qq-q">EPROM kasuje się jak?</div><div class="qq-a">Promieniowaniem ultrafioletowym (UV)</div></div>
        <div class="qqbox" onclick="this.classList.toggle('open')"><div class="qq-q">EEPROM kasuje się jak?</div><div class="qq-a">Elektrycznie (napięciem)</div></div>
        <div class="qqbox" onclick="this.classList.toggle('open')"><div class="qq-q">Memtest86+ robi co?</div><div class="qq-a">Testuje błędy pamięci RAM. Uruchamia się z USB/CD przed załadowaniem OS.</div></div>
        <div class="qqbox" onclick="this.classList.toggle('open')"><div class="qq-q">HKEY_CLASSES_ROOT = ?</div><div class="qq-a">Klucz rejestru Windows przechowujący powiązania typów plików z aplikacjami (.docx→Word, .pdf→Adobe)</div></div>
        <div class="qqbox" onclick="this.classList.toggle('open')"><div class="qq-q">BitLocker wymaga czego?</div><div class="qq-a">TPM (Trusted Platform Module) lub klucza USB. Szyfruje cały dysk.</div></div>
        <div class="qqbox" onclick="this.classList.toggle('open')"><div class="qq-q">Hypervisor typ 1 vs typ 2?</div><div class="qq-a">Typ 1 = na gołym sprzęcie (VMware ESXi, Hyper-V). Typ 2 = na OS hosta (VirtualBox, VMware Workstation).</div></div>
        <div class="qqbox" onclick="this.classList.toggle('open')"><div class="qq-q">dd w Linuxie robi co?</div><div class="qq-a">Kopię blokową dysku lub tworzy/nagrywa obraz ISO. Kopiuje bajt po bajcie.</div></div>
        <div class="qqbox" onclick="this.classList.toggle('open')"><div class="qq-q">ln -s vs ln — różnica?</div><div class="qq-a">ln -s = symlink (dowiązanie symboliczne, jak skrót). ln = hard link (ten sam inode na dysku).</div></div>
      </div>
      <div>
        <div class="sh">💾 Dyski i RAID</div>
        <div class="qqbox" onclick="this.classList.toggle('open')"><div class="qq-q">Limit pliku FAT32?</div><div class="qq-a">4 GB − 1 bajt (32-bitowy licznik rozmiaru pliku). exFAT nie ma tego limitu.</div></div>
        <div class="qqbox" onclick="this.classList.toggle('open')"><div class="qq-q">Ile partycji MBR?</div><div class="qq-a">Maksymalnie 4 podstawowe. Alternatywnie: 3 podstawowe + 1 rozszerzona + partycje logiczne w rozszerzonej.</div></div>
        <div class="qqbox" onclick="this.classList.toggle('open')"><div class="qq-q">Ile partycji GPT?</div><div class="qq-a">Maksymalnie 128 partycji (w Windows). Wymaga UEFI.</div></div>
        <div class="qqbox" onclick="this.classList.toggle('open')"><div class="qq-q">RAID 5 — ile dysków minimalnie?</div><div class="qq-a">Minimum 3 dyski. Może przeżyć awarię 1 dysku.</div></div>
        <div class="qqbox" onclick="this.classList.toggle('open')"><div class="qq-q">RAID 0 — redundancja?</div><div class="qq-a">BRAK redundancji. Pasowanie danych = max szybkość, zero bezpieczeństwa.</div></div>
        <div class="qqbox" onclick="this.classList.toggle('open')"><div class="qq-q">S.M.A.R.T. to co?</div><div class="qq-a">Self-Monitoring, Analysis and Reporting Technology — system samonadzoru dysków HDD/SSD</div></div>
        <div class="qqbox" onclick="this.classList.toggle('open')"><div class="qq-q">NVMe vs SATA SSD — prędkość?</div><div class="qq-a">NVMe PCIe: 3.5–7 GB/s. SATA SSD: do ~550 MB/s. NVMe jest ~10× szybszy.</div></div>
        <div class="qqbox" onclick="this.classList.toggle('open')"><div class="qq-q">diskpart do czego służy?</div><div class="qq-a">Zarządzanie dyskami i partycjami w Windows. Umożliwia konwersję MBR↔GPT.</div></div>
        <div class="qqbox" onclick="this.classList.toggle('open')"><div class="qq-q">System plików Linux z journaling?</div><div class="qq-a">ext3, ext4. ext2 nie ma journaling. ext4 jest domyślnym w większości dystrybucji.</div></div>
      </div>
      <div>
        <div class="sh">🔒 Bezpieczeństwo i BHP</div>
        <div class="qqbox" onclick="this.classList.toggle('open')"><div class="qq-q">Zasada backup 3-2-1?</div><div class="qq-a">3 kopie danych, na 2 różnych nośnikach, 1 kopia przechowywana poza biurem (offsite).</div></div>
        <div class="qqbox" onclick="this.classList.toggle('open')"><div class="qq-q">Różnicowy vs przyrostowy backup?</div><div class="qq-a">Różnicowy = zmiany od ostatniego PEŁNEGO. Przyrostowy = zmiany od ostatniego BACKUPU (dowolnego).</div></div>
        <div class="qqbox" onclick="this.classList.toggle('open')"><div class="qq-q">AES — symetryczny czy asymetryczny?</div><div class="qq-a">Symetryczny (ten sam klucz do szyfrowania i odszyfrowania). RSA = asymetryczny.</div></div>
        <div class="qqbox" onclick="this.classList.toggle('open')"><div class="qq-q">WEEE — co oznacza?</div><div class="qq-a">Waste of Electrical and Electronic Equipment — zakaz wyrzucania sprzętu elektronicznego do zwykłych śmietników (przekreślony kosz na śmietnik).</div></div>
        <div class="qqbox" onclick="this.classList.toggle('open')"><div class="qq-q">GPL vs Freeware?</div><div class="qq-a">GPL = Open Source, dostęp do kodu źródłowego, możliwość modyfikacji. Freeware = bezpłatne, ale BEZ kodu źródłowego.</div></div>
        <div class="qqbox" onclick="this.classList.toggle('open')"><div class="qq-q">Ochrona ESD?</div><div class="qq-a">Opaska antystatyczna na nadgarstek + mata antystatyczna. Zawsze odłącz zasilanie przed montażem.</div></div>
        <div class="qqbox" onclick="this.classList.toggle('open')"><div class="qq-q">Napięcie sieci w Polsce?</div><div class="qq-a">230V AC, 50 Hz (standard europejski IEC 60038)</div></div>
        <div class="qqbox" onclick="this.classList.toggle('open')"><div class="qq-q">Odległość oczu od monitora?</div><div class="qq-a">50–70 cm. Górna krawędź monitora = poziom oczu.</div></div>
        <div class="qqbox" onclick="this.classList.toggle('open')"><div class="qq-q">Przerwa przy komputerze?</div><div class="qq-a">5 minut po każdych 50 minutach nieprzerwanej pracy (Kodeks pracy, BHP).</div></div>
      </div>
      <div>
        <div class="sh">🔌 Kable i okablowanie</div>
        <div class="qqbox" onclick="this.classList.toggle('open')"><div class="qq-q">T568B vs T568A — co na egzaminie?</div><div class="qq-a">T568B po OBU stronach patchcordu na egzaminie INF.02. T568A różni się zamienioną parą pomarańczową i zieloną.</div></div>
        <div class="qqbox" onclick="this.classList.toggle('open')"><div class="qq-q">Narzędzie krone do czego?</div><div class="qq-a">Narzędzie uderzeniowe (punch-down tool) — wbija przewody w gniazdo keystone lub panel krosowy 110.</div></div>
        <div class="qqbox" onclick="this.classList.toggle('open')"><div class="qq-q">Max segment UTP/FTP?</div><div class="qq-a">100 metrów (standard IEEE 802.3 dla okablowania poziomego)</div></div>
        <div class="qqbox" onclick="this.classList.toggle('open')"><div class="qq-q">S/FTP co to?</div><div class="qq-a">Siatka (shield) na całości + folia (foil) na każdej parze — maksymalna ochrona przed EMI.</div></div>
        <div class="qqbox" onclick="this.classList.toggle('open')"><div class="qq-q">SM vs MM światłowód?</div><div class="qq-a">Single Mode (SM): 1 tryb, laser, zasięg >10km. Multi Mode (MM): wiele trybów, LED, do 550m.</div></div>
        <div class="qqbox" onclick="this.classList.toggle('open')"><div class="qq-q">1U w szafie RACK?</div><div class="qq-a">44,45 mm (1,75 cala) — standard szaf 19"</div></div>
        <div class="qqbox" onclick="this.classList.toggle('open')"><div class="qq-q">MDF vs IDF = ?</div><div class="qq-a">MDF (GPR) = Główny Punkt Rozdzielczy. IDF (PPR) = Piętowy Punkt Rozdzielczy.</div></div>
        <div class="qqbox" onclick="this.classList.toggle('open')"><div class="qq-q">802.15.1 = ?</div><div class="qq-a">Bluetooth! (Personal Area Network, PAN)</div></div>
        <div class="qqbox" onclick="this.classList.toggle('open')"><div class="qq-q">Cat6 max prędkość i zasięg?</div><div class="qq-a">10 Gb/s do 55 m lub 1 Gb/s do 100 m. Cat6a = 10 Gb/s do 100 m.</div></div>
      </div>
    </div>
  </div>
</div>

<!-- ══ QUIZ ══ -->
<div class="sec" id="s-quiz">
  <div class="sec-hd open" onclick="tog(this)">
    <div class="sec-ico">🎯</div>
    <div><div class="sec-ttl">Quiz egzaminacyjny — 60 pytań z bazy CKE</div>
    <div class="sec-sub">Klikaj odpowiedzi · Czytaj wyjaśnienia · Cel: ≥75% · Filtruj po kategorii</div></div>
    <span class="chevron">▾</span>
  </div>
  <div class="sec-bd open">
    <div class="qz-ctrl">
      <span class="sc-pill" id="sc-pill">Wynik: 0 / 0 (z 0) — 0%</span>
      <div class="score-ring"><div class="pct-bar"><div class="pct-fill" id="pct-bar" style="width:0%"></div></div></div>
      <button class="btn sec2" onclick="resetQz()">↺ Reset</button>
      <button class="btn sec3" onclick="shuffleQz()">🔀 Losuj pytania</button>
    </div>
    <div class="qz-filter" id="qz-filter"></div>
    <div class="qz-progress"><div class="qz-fill" id="qz-bar" style="width:0%"></div></div>
    <div id="qz-container"></div>
  </div>
</div>

</main>

<script>
// ══ TOGGLE SECTIONS ══
function tog(hd){
  hd.classList.toggle('open');
  hd.nextElementSibling.classList.toggle('open');
}

// ══ NAV ACTIVE ══
const ntabs=document.querySelectorAll('.ntab');
const secs=document.querySelectorAll('.sec');
window.addEventListener('scroll',()=>{
  let cur='';
  secs.forEach(s=>{if(window.scrollY>=s.offsetTop-70)cur=s.id});
  ntabs.forEach(a=>{a.classList.toggle('active',a.getAttribute('href')==='#'+cur)});
},{passive:true});

// ══ KONWERSJA LICZB ══
function doConv(){
  const v=document.getElementById('cv-in').value.trim().toUpperCase();
  const f=parseInt(document.getElementById('cv-from').value);
  const el=document.getElementById('cv-res');
  if(!v){el.innerHTML='Wpisz wartość';return;}
  const d=parseInt(v,f);
  if(isNaN(d)||d<0){el.innerHTML='<span style="color:var(--c5)">Nieprawidłowa wartość</span>';return;}
  el.innerHTML=`<div class="res-row"><span class="lbl">DEC:</span><span>${d}</span></div>
    <div class="res-row"><span class="lbl">BIN:</span><span style="color:var(--c3)">${d.toString(2)}</span></div>
    <div class="res-row"><span class="lbl">OCT:</span><span style="color:var(--c2)">${d.toString(8)}</span></div>
    <div class="res-row"><span class="lbl">HEX:</span><span style="color:var(--c)">${d.toString(16).toUpperCase()}</span></div>`;
}

// ══ U2 ══
function doU2(){
  const v=parseInt(document.getElementById('u2-in').value);
  const b=parseInt(document.getElementById('u2-bits').value);
  const el=document.getElementById('u2-res');
  const bd=document.getElementById('u2-bd');
  if(isNaN(v)){el.textContent='Wpisz liczbę';return;}
  const max=Math.pow(2,b);
  const u2=(v>=0)?v:(max+v);
  const nkb=Math.abs(v).toString(2).padStart(b,'0');
  const u1s=v<0?nkb.split('').map(x=>x==='0'?'1':'0').join(''):'N/D (liczba dodatnia)';
  const u2s=u2.toString(2).padStart(b,'0');
  el.innerHTML=`<div class="res-row"><span class="lbl">|${v}| NKB (${b}-bit):</span><span style="color:var(--muted)">${nkb}</span></div>
    <div class="res-row"><span class="lbl">U1 (odwrócenie bitów):</span><span style="color:var(--c3)">${u1s}</span></div>
    <div class="res-row"><span class="lbl">U2 (wynik końcowy):</span><span style="color:var(--c4)">${u2s}</span></div>`;
  bd.innerHTML=u2s.split('').map(x=>`<div class="bit ${x==='1'?'one':'zero'}">${x}</div>`).join('');
}

// ══ SUBNET CALC ══
function doSubnet(){
  const ip=document.getElementById('ip-in').value.trim();
  const cidr=parseInt(document.getElementById('cidr-in').value);
  const el=document.getElementById('sn-res');
  const p=ip.split('.').map(Number);
  if(p.length!==4||p.some(x=>isNaN(x)||x<0||x>255)){el.innerHTML='<span style="color:var(--c5)">Nieprawidłowy IP</span>';return;}
  if(isNaN(cidr)||cidr<1||cidr>30){el.innerHTML='<span style="color:var(--c5)">CIDR musi być 1–30</span>';return;}
  const mk=(0xFFFFFFFF<<(32-cidr))>>>0;
  const ipN=((p[0]<<24)|(p[1]<<16)|(p[2]<<8)|p[3])>>>0;
  const net=ipN&mk;const bcast=net|(~mk>>>0);
  const hosts=bcast-net-1;
  const f=n=>[24,16,8,0].map(s=>(n>>>s)&255).join('.');
  el.innerHTML=`<div class="res-row"><span class="lbl">Adres sieci:</span><span class="b">${f(net)}</span></div>
    <div class="res-row"><span class="lbl">Maska:</span><span>${f(mk)}</span></div>
    <div class="res-row"><span class="lbl">Broadcast:</span><span class="r">${f(bcast)}</span></div>
    <div class="res-row"><span class="lbl">Pierwszy host:</span><span class="g">${f(net+1)}</span></div>
    <div class="res-row"><span class="lbl">Ostatni host:</span><span class="g">${f(bcast-1)}</span></div>
    <div class="res-row"><span class="lbl">Liczba hostów:</span><span class="o">${hosts>0?hosts:0}</span></div>`;
}

// ══ CHMOD CALC ══
function doChmod(){
  const v=document.getElementById('ch-in').value.trim();
  const el=document.getElementById('ch-res');
  if(!/^[0-7]{3}$/.test(v)){el.innerHTML='<span style="color:var(--c5)">Wpisz 3 cyfry 0–7</span>';return;}
  const sym=n=>[(n&4)?'r':'-',(n&2)?'w':'-',(n&1)?'x':'-'].join('');
  const a=parseInt(v[0]),b=parseInt(v[1]),c=parseInt(v[2]);
  el.innerHTML=`<div class="res-row"><span class="lbl">Właściciel (${v[0]}):</span><span class="g">${sym(a)}</span></div>
    <div class="res-row"><span class="lbl">Grupa (${v[1]}):</span><span class="b">${sym(b)}</span></div>
    <div class="res-row"><span class="lbl">Pozostali (${v[2]}):</span><span class="o">${sym(c)}</span></div>
    <div class="res-row"><span class="lbl">Symboliczny:</span><span>${sym(a)}${sym(b)}${sym(c)}</span></div>`;
}

// ══ BAZA PYTAŃ ══
const ALLQS=[
  // ── LICZBY ──
  {c:'Liczby',q:'Ile wynosi 600 (dziesiętnie) w systemie binarnym?',o:['1001010000','1001011000','1010011000','1000011000'],a:1,e:'600 = 512+64+16+8 = 2^9+2^6+2^4+2^3 = 1001011000'},
  {c:'Liczby',q:'Jak zapisać liczbę −5 w kodzie U2 na 8 bitach?',o:['11111010','11111011','11110101','10000101'],a:1,e:'|5|=00000101 (NKB) → U1=11111010 → U2=11111011'},
  {c:'Liczby',q:'Wynik operacji 1010 AND 1100 = ?',o:['1110','1000','0110','0100'],a:1,e:'AND daje 1 tylko gdy OBA bity = 1. Pozycja po pozycji: 1&1=1, 0&1=0, 1&0=0, 0&0=0 → 1000'},
  {c:'Liczby',q:'Co wykonuje jednostka ALU (Arithmetic Logic Unit)?',o:['Przechowuje dane na stałe','Steruje wykonaniem instrukcji','Wykonuje operacje arytmetyczne i logiczne','Zarządza pamięcią RAM'],a:2,e:'ALU = Arithmetic Logic Unit: wykonuje dodawanie, odejmowanie, AND, OR, XOR, porównania.'},
  {c:'Liczby',q:'Wynik operacji 1010 XOR 1100 = ?',o:['1000','1110','0110','0100'],a:2,e:'XOR daje 1 gdy bity są RÓŻNE: 1⊕1=0, 0⊕1=1, 1⊕0=1, 0⊕0=0 → 0110'},
  {c:'Liczby',q:'Ile wynosi FF w systemie HEX przeliczone na DEC?',o:['240','250','255','256'],a:2,e:'FF = 15×16 + 15 = 240 + 15 = 255. Zawsze warto zapamiętać: FF HEX = 255 DEC = 11111111 BIN'},
  {c:'Liczby',q:'Co oznacza pojęcie nibble w kontekście danych?',o:['8 bitów (jeden bajt)','4 bity (pół bajtu)','16 bitów','2 bajty'],a:1,e:'Nibble = 4 bity = pół bajtu = 1 cyfra HEX. Ważny termin egzaminacyjny.'},
  {c:'Liczby',q:'Przesunięcie bitowe << 1 (left shift) odpowiada operacji:',o:['Dzieleniu przez 2','Mnożeniu przez 2','Dodaniu 1','Odejmowaniu 1'],a:1,e:'Left shift o 1 bit = mnożenie ×2. Right shift o 1 bit (>> 1) = dzielenie ÷2.'},
  {c:'Liczby',q:'Ile wynosi 192 dziesiętnie w systemie binarnym?',o:['10000000','11100000','11000000','11000100'],a:2,e:'192 = 128+64 = 2^7+2^6 = 11000000. Kluczowa wartość dla masek sieciowych!'},
  {c:'Liczby',q:'Zakres liczb dla 8-bitowego kodu U2 to:',o:['0 do 255','-128 do +127','-127 do +128','-256 do +255'],a:1,e:'8-bitowy U2: od -128 do +127. Najniższa: 10000000 (-128). Najwyższa: 01111111 (+127).'},
  // ── SPRZĘT ──
  {c:'Sprzęt',q:'Co wykonuje procedura POST podczas uruchamiania komputera?',o:['Ładuje system operacyjny','Testuje podzespoły sprzętowe komputera','Inicjalizuje kartę sieciową','Formatuje partycję systemową'],a:1,e:'POST (Power-On Self Test) = test sprzętu wykonywany przez BIOS/UEFI przy każdym starcie. Sprawdza CPU, RAM, dyski.'},
  {c:'Sprzęt',q:'Który typ pamięci jest kasowany promieniowaniem ultrafioletowym?',o:['RAM','ROM','EPROM','EEPROM'],a:2,e:'EPROM = Erasable Programmable ROM. Kasowanie = UV. EEPROM = kasowanie elektryczne. Flash = EEPROM sektorowo.'},
  {c:'Sprzęt',q:'Do czego służy bateria CR2032 w komputerze stacjonarnym?',o:['Zasilania dysku SSD w razie awarii','Zasilania układu CMOS i zegara RTC','Podtrzymania pamięci RAM','Zasilania karty graficznej'],a:1,e:'CR2032 zasila układ CMOS, który przechowuje ustawienia BIOS i zegar RTC (Real Time Clock) gdy komputer jest wyłączony.'},
  {c:'Sprzęt',q:'Jaka technologia BIOS-a obsługuje dyski większe niż 2 TB i partycjonowanie GPT?',o:['BIOS Legacy','BIOS ACPI','UEFI','POST'],a:2,e:'UEFI (Unified Extensible Firmware Interface) = nowoczesny następca BIOS. Obsługuje: GPT, dyski >2TB, Secure Boot, GUI, 64-bit.'},
  {c:'Sprzęt',q:'Co oznacza technologia Plug and Play (PnP)?',o:['Automatyczna instalacja sterowników z internetu','Automatyczne przydzielanie zasobów (IRQ, DMA) nowym urządzeniom','Bezprzewodowe połączenie urządzeń','Funkcja klonowania dysku systemowego'],a:1,e:'PnP = system automatycznego wykrywania i konfigurowania nowych urządzeń. Przydziela IRQ, DMA, adresy I/O.'},
  {c:'Sprzęt',q:'Które narzędzie diagnostyczne testuje błędy pamięci RAM?',o:['CPU-Z','GPU-Z','Memtest86+','CrystalDiskInfo'],a:2,e:'Memtest86+ = narzędzie do testowania RAM. Uruchamia się z USB/CD przed załadowaniem OS. CPU-Z tylko odczytuje info o RAM, nie testuje.'},
  // ── DYSKI ──
  {c:'Dyski/RAID',q:'Który typ RAID zapewnia redundancję danych, ale nie zwiększa pojemności?',o:['RAID 0','RAID 1','RAID 5','RAID 6'],a:1,e:'RAID 1 (mirroring) = lustrzane kopiowanie na 2 dyskach. Pojemność = 1 dysk. Pełna redundancja, brak przyspieszenia zapisu.'},
  {c:'Dyski/RAID',q:'Ile dysków minimalnie wymaga RAID 5?',o:['2','3','4','5'],a:1,e:'RAID 5 wymaga minimum 3 dysków. Używa pasowania danych + parzystości. Może przeżyć awarię 1 dysku.'},
  {c:'Dyski/RAID',q:'Jaki jest limit rozmiaru pojedynczego pliku w systemie FAT32?',o:['2 GB','4 GB','8 GB','Brak limitu'],a:1,e:'FAT32 obsługuje pliki do 4 GB − 1 bajt (32-bitowy licznik). exFAT nie ma tego ograniczenia.'},
  {c:'Dyski/RAID',q:'System GPT obsługuje maksymalnie ile partycji w Windows?',o:['4','26','64','128'],a:3,e:'GPT (GUID Partition Table) obsługuje do 128 partycji w Windows. MBR = max 4 podstawowe. GPT wymaga UEFI.'},
  {c:'Dyski/RAID',q:'Który system plików jest domyślny w Linux i obsługuje journaling?',o:['FAT32','NTFS','ext4','exFAT'],a:2,e:'ext4 = domyślny system plików w większości dystrybucji Linux. Ma journaling, obsługuje duże pliki i systemy.'},
  {c:'Dyski/RAID',q:'Ile dysków może utracić macierz RAID 6 bez utraty danych?',o:['0','1','2','3'],a:2,e:'RAID 6 używa podwójnej parzystości — może przeżyć awarię 2 dysków jednocześnie. Wymaga minimum 4 dysków.'},
  // ── SIECI ──
  {c:'Sieci/IP',q:'Ile hostów można zaadresować w sieci z maską /24?',o:['252','253','254','256'],a:2,e:'/24 = 2^(32-24)-2 = 2^8-2 = 256-2 = 254 hosty (odejmujemy adres sieci i broadcast)'},
  {c:'Sieci/IP',q:'Co oznacza adres 169.254.x.x przydzielony komputerowi?',o:['Adres klasy B z zakresu prywatnego','Adres APIPA — brak odpowiedzi serwera DHCP','Adres multicast sieci LAN','Adres loopback IPv6'],a:1,e:'APIPA (Automatic Private IP Addressing) = 169.254.x.x. Windows przydziela go automatycznie gdy DHCP nie odpowiada.'},
  {c:'Sieci/IP',q:'Jaka maska odpowiada prefiksowi /26?',o:['255.255.255.128','255.255.255.192','255.255.255.224','255.255.255.240'],a:1,e:'/26 = 26 bitów maski. Ostatni oktet: 11000000 = 192. Maska: 255.255.255.192. Hosty: 2^6-2 = 62.'},
  {c:'Sieci/IP',q:'Który adres IPv6 jest odpowiednikiem loopback 127.0.0.1?',o:['::0','::1','fe80::1','ff02::1'],a:1,e:'::1 = adres loopback IPv6 (skrócony zapis 0:0:0:0:0:0:0:1). Odpowiednik 127.0.0.1 w IPv4.'},
  {c:'Sieci/IP',q:'Co to protokół ARP i w której warstwie OSI działa?',o:['Protokół routingu, warstwa 3','Mapuje IP na MAC, warstwa 2 (łącza danych)','Protokół DNS, warstwa 7','Protokół szyfrowania, warstwa 6'],a:1,e:'ARP (Address Resolution Protocol) mapuje adres IP na adres MAC. Działa w warstwie 2 (łącza danych). Wysyła broadcast.'},
  {c:'Sieci/IP',q:'Ile hostów mieści sieć /30?',o:['2','4','6','8'],a:0,e:'/30 = 2^(32-30)-2 = 2^2-2 = 4-2 = 2 hosty. Używana do połączeń punkt-punkt (np. między routerami).'},
  {c:'Sieci/IP',q:'Standard 802.1Q w sieciach Ethernet służy do:',o:['Tagowania ramek VLAN','Szyfrowania komunikacji Wi-Fi','Definiowania prędkości Gigabit Ethernet','Zarządzania adresami MAC'],a:0,e:'802.1Q = standard IEEE dla tagowania VLAN. Dodaje 4-bajtowy tag do ramki Ethernet identyfikujący VLAN.'},
  {c:'Sieci/IP',q:'Która topologia sieciowa jest najbardziej niezawodna?',o:['Gwiazda (Star)','Magistrala (Bus)','Siatka pełna (Full Mesh)','Pierścień (Ring)'],a:2,e:'Full Mesh = każde urządzenie połączone z każdym. Najwyższa niezawodność i redundancja, ale najdroższe i złożone.'},
  // ── OSI / PROTOKOŁY ──
  {c:'OSI/Protokoły',q:'W której warstwie modelu OSI pracuje switch Ethernet?',o:['Warstwie 1 (fizycznej)','Warstwie 2 (łącza danych)','Warstwie 3 (sieci)','Warstwie 4 (transportu)'],a:1,e:'Switch = warstwa 2 (łącza danych). Decyzje podejmuje na podstawie adresów MAC z tablicy MAC. Router = warstwa 3 (IP).'},
  {c:'OSI/Protokoły',q:'Jakie PDU (Protocol Data Unit) przetwarza warstwa 4 (transportu)?',o:['Bit','Ramka','Pakiet','Segment'],a:3,e:'Warstwa 4 (Transport): PDU = Segment (TCP) lub Datagram (UDP). Warstwa 3: Pakiet. Warstwa 2: Ramka. Warstwa 1: Bit.'},
  {c:'OSI/Protokoły',q:'Na jakim porcie działa protokół SSH?',o:['21','22','23','25'],a:1,e:'SSH (Secure Shell) = port 22 TCP. Szyfrowany terminal zdalny. Zastąpił nieszyfrowany Telnet (port 23). Obsługuje też SFTP.'},
  {c:'OSI/Protokoły',q:'Który protokół służy do wysyłania poczty e-mail?',o:['IMAP','POP3','SMTP','FTP'],a:2,e:'SMTP (Simple Mail Transfer Protocol) = wysyłanie poczty. Port 25. Szyfrowany: 465 lub 587. POP3/IMAP = odbieranie.'},
  {c:'OSI/Protokoły',q:'Jaka jest różnica między POP3 a IMAP?',o:['POP3 jest szyfrowany, IMAP nie','POP3 pobiera e-mail na dysk i usuwa z serwera; IMAP zostawia na serwerze','POP3 używa UDP, IMAP używa TCP','POP3 jest nowszy od IMAP'],a:1,e:'POP3 (port 110): pobiera e-mail lokalnie i usuwa z serwera. IMAP (port 143): synchronizuje, poczta zostaje na serwerze.'},
  {c:'OSI/Protokoły',q:'Na jakim porcie pracuje protokół HTTPS?',o:['80','443','8080','3389'],a:1,e:'HTTPS = HTTP + TLS. Port 443 TCP. HTTP = port 80. HTTPS używa certyfikatów SSL/TLS do szyfrowania komunikacji.'},
  {c:'OSI/Protokoły',q:'Co to jest protokół DHCP i jakie porty wykorzystuje?',o:['Tłumaczy nazwy na IP, port 53','Przydziela adresy IP automatycznie, UDP 67/68','Szyfruje połączenia sieciowe, port 443','Kontroluje dostęp do AD, port 389'],a:1,e:'DHCP przydziela automatycznie: IP, maskę, bramę, DNS. Serwer DHCP = UDP 67. Klient DHCP = UDP 68. Brak DHCP → APIPA.'},
  {c:'OSI/Protokoły',q:'Na jakim porcie pracuje protokół RDP (Remote Desktop)?',o:['22','3306','3389','8080'],a:2,e:'RDP (Remote Desktop Protocol) = port 3389 TCP. Umożliwia zdalne zarządzanie pulpitem Windows. Firmy często go filtrują.'},
  {c:'OSI/Protokoły',q:'Który protokół szyfrowania jest symetryczny (używa jednego klucza)?',o:['RSA','DSA','AES','ECC'],a:2,e:'AES (Advanced Encryption Standard) = symetryczny: ten sam klucz do szyfrowania i odszyfrowania. Klucze: 128/192/256 bit. RSA = asymetryczny.'},
  {c:'OSI/Protokoły',q:'Jaki jest port protokołu LDAP używanego przez Active Directory?',o:['53','161','389','443'],a:2,e:'LDAP (Lightweight Directory Access Protocol) = port 389 TCP. Protokół dostępu do katalogów jak Active Directory. LDAPS (szyfrowany) = 636.'},
  // ── OKABLOWANIE ──
  {c:'Okablowanie',q:'Jaki standard sekwencji par stosuje się przy wykonywaniu patchcordów na egzaminie INF.02?',o:['T568A','T568B','T568C','Crossover'],a:1,e:'Na egzaminie INF.02 stosuje się T568B po OBU końcach patchcordu (kabel prosty). T568A różni się zamienioną parą pomarańczową i zieloną.'},
  {c:'Okablowanie',q:'Jaka jest maksymalna długość segmentu poziomego kabla UTP w okablowaniu strukturalnym?',o:['50 m','75 m','100 m','150 m'],a:2,e:'Standard IEEE 802.3 = max 100 m dla segmentu poziomego UTP/FTP Cat5e i wyżej. Kabel roboczy do 90m, patchcord do 10m.'},
  {c:'Okablowanie',q:'Oznaczenie kabla S/FTP oznacza skrętkę:',o:['Nieekranowaną','Z folią tylko na całości','Z siatką na całości i folią na każdej parze osobno','Z siatką tylko na całości'],a:2,e:'S/FTP: S = siatka (shield) na całości + F = folia (foil) na każdej parze. Maksymalna ochrona przed EMI.'},
  {c:'Okablowanie',q:'Do czego służy narzędzie uderzeniowe (krone/punch-down)?',o:['Zaciskania wtyku RJ-45','Wbijania przewodów w gniazdo keystone lub panel krosowy','Mierzenia długości kabla','Spawania włókien optycznych'],a:1,e:'Narzędzie krone (punch-down) wciska przewody w kontakty gniazda keystone lub panelu krosowego 110.'},
  {c:'Okablowanie',q:'Światłowód jednomodowy (Single Mode) cechuje się:',o:['Zasięgiem do 550 m i LED','Zasięgiem do 2 km, wiele modów','Zasięgiem powyżej 10 km, laser, 1 tryb propagacji','Prędkością 100 Mb/s'],a:2,e:'SM (Single Mode): 1 tryb propagacji, laser (9 µm rdzeń), zasięg >10 km. MM (Multi Mode): wiele modów, LED, do 550m-2km.'},
  {c:'Okablowanie',q:'Co to 1U w standardzie szaf RACK 19"?',o:['22,23 mm','33,33 mm','44,45 mm','55,56 mm'],a:2,e:'1U (1 unit) w szafie RACK 19" = 44,45 mm (1,75 cala). Jednostka wysokości urządzeń rackowych.'},
  // ── WINDOWS ──
  {c:'Windows',q:'Który klucz rejestru Windows przechowuje powiązania rozszerzeń plików z aplikacjami?',o:['HKEY_LOCAL_MACHINE','HKEY_CURRENT_USER','HKEY_CLASSES_ROOT','HKEY_USERS'],a:2,e:'HKEY_CLASSES_ROOT (HKCR) przechowuje mapowanie rozszerzeń (.docx→Word, .pdf→Adobe) z programami.'},
  {c:'Windows',q:'Jakie polecenie CMD służy do zarządzania dyskami i konwersji MBR↔GPT?',o:['fdisk','gparted','diskpart','bcdedit'],a:2,e:'diskpart = narzędzie Windows do zarządzania dyskami i partycjami. Umożliwia konwersję MBR↔GPT, tworzenie/usuwanie partycji.'},
  {c:'Windows',q:'Co to GPO (Group Policy Object) w Active Directory?',o:['Protokół dostępu do katalogu','Obiekt zasad grupy do zbiorczej konfiguracji użytkowników i komputerów','Kontroler domeny AD','Jednostka organizacyjna w AD'],a:1,e:'GPO = Group Policy Object: narzędzie do zbiorczej konfiguracji komputerów i użytkowników w domenie Active Directory.'},
  {c:'Windows',q:'Które narzędzie Windows szyfruje cały dysk i wymaga modułu TPM?',o:['EFS','BitLocker','VeraCrypt','NTFS Compress'],a:1,e:'BitLocker = szyfrowanie całego dysku. Wymaga TPM (Trusted Platform Module) lub klucza USB. Dostępny w Pro/Enterprise.'},
  {c:'Windows',q:'Jaki hypervisor działa bezpośrednio na sprzęcie (bare-metal)?',o:['VirtualBox','VMware Workstation','VMware ESXi / Hyper-V Server','QEMU z KVM'],a:2,e:'Typ 1 (bare-metal): VMware ESXi, Hyper-V Server, Xen. Typ 2 (na OS hosta): VirtualBox, VMware Workstation, QEMU.'},
  {c:'Windows',q:'Która reguła uprawnień NTFS zawsze ma pierwszeństwo?',o:['Uprawnienia właściciela','Uprawnienia grupy DENY','Uprawnienia DENY zawsze wygrywają z ALLOW','Uprawnienia dziedziczone'],a:2,e:'W NTFS: DENY zawsze wygrywa nad ALLOW. Jeśli użytkownik ma DENY i ALLOW jednocześnie, dostęp jest ZABLOKOWANY.'},
  // ── LINUX ──
  {c:'Linux',q:'Co oznacza wartość 755 w poleceniu chmod?',o:['rwxrwxrwx','rw-r--r--','rwxr-xr-x','rwxrwx---'],a:2,e:'755: właściciel=7(rwx), grupa=5(r-x), pozostali=5(r-x). r=4, w=2, x=1. Standardowe uprawnienia dla plików wykonywalnych.'},
  {c:'Linux',q:'Gdzie Linux przechowuje zahaszowane hasła użytkowników?',o:['/etc/passwd','/etc/shadow','/etc/users','/etc/security'],a:1,e:'/etc/shadow = zahaszowane hasła, dostępny tylko dla root. /etc/passwd = lista użytkowników (bez haseł, zastąpione przez "x").'},
  {c:'Linux',q:'Jakie polecenie Linux tworzy kopię blokową dysku lub obraz ISO?',o:['cp','tar','dd','rsync'],a:2,e:'dd (disk dump) = kopiuje dane blok po bloku. dd if=wejście of=wyjście. Używany do tworzenia/nagrywania obrazów dysków.'},
  {c:'Linux',q:'Co robi polecenie "ln -s plik link"?',o:['Tworzy twarde dowiązanie (hard link)','Tworzy dowiązanie symboliczne (symlink)','Kopiuje plik','Przenosi plik'],a:1,e:'ln -s = symlink (dowiązanie symboliczne, jak skrót). ln (bez -s) = hard link (ten sam inode). Symlink wskazuje na ścieżkę.'},
  {c:'Linux',q:'Co zawiera plik /etc/fstab?',o:['Listę użytkowników systemu','Konfigurację serwera DNS','Tabele automatycznego montowania partycji przy starcie','Reguły firewall systemu'],a:2,e:'/etc/fstab = filesystem table. Zawiera konfigurację partycji i systemów plików montowanych automatycznie przy starcie Linux.'},
  {c:'Linux',q:'Jakie polecenie Linux wyświetla informację o wersji jądra i systemie?',o:['whoami','uname -a','lscpu','dmesg'],a:1,e:'uname -a = wyświetla: nazwę systemu, hostname, wersję jądra, datę buildu, architekturę. Kluczowe polecenie diagnostyczne.'},
  // ── BEZPIECZEŃSTWO ──
  {c:'Bezpieczeństwo',q:'Która licencja oprogramowania wymaga udostępnienia kodu źródłowego?',o:['Freeware','Shareware','GNU/GPL (Open Source)','Proprietary/Commercial'],a:2,e:'GNU/GPL = Open Source. Kod źródłowy musi być dostępny, modyfikowalny i redystrybuowalny. Freeware = darmowe, ale bez kodu.'},
  {c:'Bezpieczeństwo',q:'Co oznacza zasada backup 3-2-1?',o:['3 dyski RAID, 2 serwery, 1 chmura','3 kopie, 2 różne nośniki, 1 kopia offsite (poza biurem)','3 backupy tygodniowo, 2 miesięczne, 1 roczny','3 serwery, 2 lokalizacje, 1 test odzysku'],a:1,e:'3-2-1: przynajmniej 3 kopie danych, na 2 różnych typach nośników, 1 kopia przechowywana poza lokalizacją (offsite).'},
  {c:'Bezpieczeństwo',q:'Jaki rodzaj backupu kopiuje tylko zmiany od ostatniego PEŁNEGO backupu?',o:['Backup pełny (full)','Backup przyrostowy (incremental)','Backup różnicowy (differential)','Backup ciągły (continuous)'],a:2,e:'Różnicowy = zmiany od ostatniego PEŁNEGO. Przyrostowy = zmiany od ostatniego BACKUPU (dowolnego rodzaju).'},
  {c:'Bezpieczeństwo',q:'Co oznacza symbol przekreślonego kosza na śmietnik na elektronice?',o:['Urządzenie jest wodoodporne','Zakaz wyrzucania do zwykłych śmietników (dyrektywa WEEE)','Produkt jest przyjazny środowisku','Urządzenie wymaga specjalnej utylizacji chemicznej'],a:1,e:'WEEE (Waste of Electrical and Electronic Equipment) = zakaz wyrzucania sprzętu elektrycznego do zwykłych śmietników.'},
  {c:'Bezpieczeństwo',q:'Który algorytm szyfrowania używa pary kluczy (publiczny/prywatny)?',o:['AES','DES','RSA','SHA-256'],a:2,e:'RSA = asymetryczny: klucz publiczny szyfruje, klucz prywatny odszyfrowuje. AES/DES = symetryczne (1 klucz).'},
  // ── BHP ──
  {c:'BHP',q:'Jaka jest zalecana odległość oczu od monitora według zasad ergonomii?',o:['20–30 cm','35–45 cm','50–70 cm','80–100 cm'],a:2,e:'Zalecana odległość: 50–70 cm. Górna krawędź monitora = poziom oczu lub niżej. Zapobiega zmęczeniu oczu i szyi.'},
  {c:'BHP',q:'Co ile czasu pracownik przy komputerze powinien robić przerwę?',o:['Co 30 minut, 10 minut przerwy','Co 45 minut, 15 minut przerwy','Co 50 minut, 5 minut przerwy','Co 60 minut, 20 minut przerwy'],a:2,e:'Kodeks pracy, BHP: przerwa co najmniej 5 minut po każdych 50 minutach nieprzerwanej pracy przy monitorze.'},
  {c:'BHP',q:'Jakie napięcie sieci elektrycznej obowiązuje w Polsce?',o:['110V AC, 60 Hz','220V AC, 50 Hz','230V AC, 50 Hz','240V AC, 60 Hz'],a:2,e:'Polska i UE: 230V AC, 50 Hz (norma IEC 60038). USA: 120V, 60 Hz. Ważna informacja egzaminacyjna.'},
  {c:'BHP',q:'Co to ESD i jak chronić podzespoły komputera?',o:['Protokół sieciowy — stosować VPN','Wyładowanie elektrostatyczne — używać opaski antystatycznej','Atak sieciowy — stosować firewall','Błąd dysku — robić regularny backup'],a:1,e:'ESD (ElectroStatic Discharge) = wyładowanie elektrostatyczne. Może uszkodzić podzespoły już od ~100V. Ochrona: opaska antystatyczna.'},
  {c:'BHP',q:'Jakie napięcia dostarcza złącze 20+4 pin ATX z zasilacza komputerowego?',o:['5V i 12V','3.3V, 5V i 12V','12V i 24V','3.3V i 5V'],a:1,e:'Zasilacz ATX dostarcza: +3.3V, +5V, +12V, -12V, +5VSB (standby). Złącze 20+4 pin = zasilanie płyty głównej.'},
  // ── PERYFERIA ══
  {c:'Peryferia',q:'Które urządzenie sieciowe IEEE 802.15.1 jest popularnym standardem bezprzewodowym?',o:['WiFi (802.11n)','Bluetooth','ZigBee','NFC'],a:1,e:'IEEE 802.15.1 definiuje standard Bluetooth (Personal Area Network, PAN). 802.11 = WiFi. 802.3 = Ethernet.'},
  {c:'Peryferia',q:'Który typ UPS zapewnia najlepszą ochronę — stały inwerter niezależnie od stanu sieci?',o:['UPS offline','UPS line-interactive','UPS online (true online)','UPS modułowy'],a:2,e:'UPS online/true online = stały inwerter. Zasilanie zawsze przez akumulator. Najlepsza ochrona, zero czasu przełączania.'},
  {c:'Peryferia',q:'Drukarka laserowa używa jakiego elementu do nanoszenia tonera na papier?',o:['Głowicy piezoelektrycznej','Taśmy barwiącej i igieł','Bębna fotoelektrycznego','Papieru termosensytywnego'],a:2,e:'Drukarka laserowa: laser → bęben fotoelektryczny → toner → papier → utrwalacz (fuser). Drukarka igłowa = taśma + igły.'},
];

let score=0,total=0,activeFilter='Wszystkie';
let currentQs=[...ALLQS];

// Build category filter
function buildFilter(){
  const cats=['Wszystkie',...new Set(ALLQS.map(q=>q.c))];
  const f=document.getElementById('qz-filter');
  f.innerHTML=cats.map(c=>`<button class="qf-btn ${c===activeFilter?'active':''}" onclick="setFilter('${c}')">${c}</button>`).join('');
}

function setFilter(cat){
  activeFilter=cat;
  currentQs=cat==='Wszystkie'?[...ALLQS]:ALLQS.filter(q=>q.c===cat);
  resetQz();
  buildFilter();
}

function shuffleQz(){
  currentQs=[...currentQs].sort(()=>Math.random()-.5);
  resetQz();
}

function buildQuiz(){
  const c=document.getElementById('qz-container');
  c.innerHTML='';
  currentQs.forEach((q,i)=>{
    const d=document.createElement('div');
    d.className='qbox';
    d.id='q'+i;
    d.innerHTML=`<div class="q-num">Pytanie ${i+1} z ${currentQs.length} <span class="q-cat">${q.c}</span></div>
      <div class="q-txt">${q.q}</div>
      <div class="opts">${q.o.map((o,j)=>`<button class="opt" onclick="ans(${i},${j})">${String.fromCharCode(65+j)}) ${o}</button>`).join('')}</div>
      <div class="q-exp" id="exp${i}">${q.e}</div>`;
    c.appendChild(d);
  });
  updateScore();
}

function ans(qi,chosen){
  const box=document.getElementById('q'+qi);
  if(box.classList.contains('cor')||box.classList.contains('wrg'))return;
  const q=currentQs[qi];
  const opts=box.querySelectorAll('.opt');
  opts.forEach(o=>o.disabled=true);
  opts[q.a].classList.add('cor');
  const exp=document.getElementById('exp'+qi);
  if(chosen===q.a){score++;box.classList.add('cor');exp.classList.add('show');}
  else{opts[chosen].classList.add('wrg');box.classList.add('wrg');exp.classList.add('show','wrg-exp');}
  total++;
  updateScore();
}

function updateScore(){
  const pct=total?Math.round(score/total*100):0;
  document.getElementById('sc-pill').textContent=`Wynik: ${score} / ${total} (z ${currentQs.length}) — ${pct}%`;
  document.getElementById('tb-score').textContent=`Quiz: ${score}/${total} (${pct}%)`;
  document.getElementById('qz-bar').style.width=(total/currentQs.length*100)+'%';
  document.getElementById('pct-bar').style.width=pct+'%';
  document.getElementById('pct-bar').style.background=pct>=75?'var(--c4)':pct>=50?'var(--c3)':'var(--c5)';
}

function resetQz(){score=0;total=0;buildQuiz();updateScore();}

buildFilter();
buildQuiz();
</script>
</body>
</html>
ENDOFFILE
echo "Gotowe! Sprawdzam..."
wc -l /mnt/user-data/outputs/INF02_egzamin.html
ls -lh /mnt/user-data/outputs/INF02_egzamin.html
