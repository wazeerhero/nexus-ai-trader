index.html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>NEXUS AI TRADER</title>
<style>
*{box-sizing:border-box}
body{margin:0;padding:15px;background:#061321;color:white;font-family:Arial}
header,.card{background:#10243a;border:1px solid #24506c;border-radius:15px;padding:16px;margin-bottom:14px}
header{text-align:center}
h1{color:#32d9ff;font-size:25px}
p{color:#9db7ce}
label{display:block;margin:13px 0 7px}
select,input,button{width:100%;padding:13px;border-radius:9px;border:1px solid #34536d;background:#071727;color:white;font-size:16px}
button{background:#087eae;border:0;font-weight:bold;margin-top:15px}
.price{font-size:27px;color:#35d9ff}
.signal{text-align:center;font-size:30px;font-weight:bold;padding:20px;background:#071727;border-radius:12px}
.buy{color:#25e69b}.sell{color:#ff626f}.wait{color:#ffd166}
.grid{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.item{background:#071727;padding:12px;border-radius:9px}
.small{font-size:12px;color:#9db7ce}
</style>
</head>
<body>
<header>
<h1>⚡ NEXUS AI TRADER</h1>
<p>VIP PRO MAX • LIVE MARKET SCANNER</p>
</header>

<div class="card">
<label>SELECT MARKET</label>
<select id="market">
<option>XAU/USD</option>
<option>BTC/USD</option>
<option>ETH/USD</option>
<option>EUR/USD</option>
<option>GBP/USD</option>
<option>USD/JPY</option>
<option>AUD/USD</option>
<option>USD/CAD</option>
<option>USD/CHF</option>
<option>NZD/USD</option>
<option>GBP/JPY</option>
<option>EUR/JPY</option>
</select>
<label>TIMEFRAME</label>
<select id="tf">
<option value="1min">1 Minute</option>
<option value="5min" selected>5 Minutes</option>
<option value="15min">15 Minutes</option>
<option value="30min">30 Minutes</option>
<option value="1h">1 Hour</option>
<option value="4h">4 Hours</option>
</select>
<label>TWELVE DATA API KEY</label>
<input id="api" placeholder="Enter API key">
<button onclick="scan()">🔍 SCAN MARKET</button>
</div>

<div class="card">
<p>LIVE PRICE</p>
<div class="price" id="price">---</div>
<div id="status">Ready</div>
<div id="signal" class="signal wait">WAIT</div>
<div class="grid">
<div class="item">ENTRY <h3 id="entry">---</h3></div>
<div class="item">STOP LOSS <h3 id="sl">---</h3></div>
<div class="item">TARGET 1 <h3 id="tp1">---</h3></div>
<div class="item">TARGET 2 <h3 id="tp2">---</h3></div>
<div class="item">TARGET 3 <h3 id="tp3">---</h3></div>
<div class="item">STRENGTH <h3 id="strength">---</h3></div>
</div>
</div>
<div class="card">
<h3>TECHNICAL ANALYSIS</h3>
<p id="analysis">Waiting for market data...</p>
</div>

<script>
async function scan(){
const key=document.getElementById("api").value.trim();
const market=document.getElementById("market").value;
const tf=document.getElementById("tf").value;
const status=document.getElementById("status");
const sig=document.getElementById("signal");
if(!key){status.textContent="Enter Twelve Data API key";return}
status.textContent="Loading live candles...";
sig.textContent="WAIT";
try{
const url="https://api.twelvedata.com/time_series?symbol="+encodeURIComponent(market)+"&interval="+tf+"&outputsize=100&apikey="+encodeURIComponent(key);
const res=await fetch(url);
const data=await res.json();
if(!data.values||data.values.length<30)throw Error(data.message||"Insufficient candle data");
const c=data.values.map(x=>({o:+x.open,h:+x.high,l:+x.low,c:+x.close})).reverse();
const closes=c.map(x=>x.c);
const price=closes.at(-1);
function ema(a,n){
let v=a.slice(0,n).reduce((x,y)=>x+y,0)/n;
const k=2/(n+1);
for(let i=n;i<a.length;i++)v=a[i]*k+v*(1-k);
return v;
}
let gains=0,loss=0;
for(let i=closes.length-14;i<closes.length;i++){
let d=closes[i]-closes[i-1];
if(d>0)gains+=d;else loss-=d;
}
const rsi=loss===0?100:100-100/(1+gains/loss);
const e9=ema(closes,9),e21=ema(closes,21);
const last=c.at(-1),prev=c.at(-2);
const bullish=e9>e21&&rsi>52&&last.c>last.o&&last.c>prev.c;
const bearish=e9<e21&&rsi<48&&last.c<last.o&&last.c<prev.c;
let direction="WAIT",cls="wait";
if(bullish){direction="BUY";cls="buy"}
if(bearish){direction="SELL";cls="sell"}
const range=Math.max(...c.slice(-15).map(x=>x.h))-Math.min(...c.slice(-15).map(x=>x.l));
const risk=Math.max(range*.35,price*.001);
const digits=price<10?5:price<1000?3:2;
const fmt=x=>x.toFixed(digits);
document.getElementById("price").textContent=fmt(price);
sig.textContent=direction;
sig.className="signal "+cls;
document.getElementById("entry").textContent=fmt(price);
document.getElementById("sl").textContent=direction==="BUY"?fmt(price-risk):direction==="SELL"?fmt(price+risk):"---";
document.getElementById("tp1").textContent=direction==="BUY"?fmt(price+risk):direction==="SELL"?fmt(price-risk):"---";
document.getElementById("tp2").textContent=direction==="BUY"?fmt(price+2*risk):direction==="SELL"?fmt(price-2*risk):"---";
document.getElementById("tp3").textContent=direction==="BUY"?fmt(price+3*risk):direction==="SELL"?fmt(price-3*risk):"---";
document.getElementById("strength").textContent=direction==="WAIT"?"Weak": "Trend confirmed";
document.getElementById("analysis").textContent="EMA 9: "+fmt(e9)+" | EMA 21: "+fmt(e21)+" | RSI: "+rsi.toFixed(1)+" | Candle: "+(last.c>last.o?"Bullish":"Bearish")+". This is technical rule-based analysis, not a trained AI prediction.";
status.textContent="Data timestamp: "+data.values[0].datetime;
}catch(e){
status.textContent="DATA ERROR: "+e.message;
document.getElementById("analysis").textContent="Check API key, symbol and data access.";
}
}
</script>
</body>
</html>
