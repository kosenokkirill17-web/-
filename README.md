[index (2).html](https://github.com/user-attachments/files/36720135/index.2.html)
<!doctype html><html lang="ru"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Расписание пар</title>
<meta name="claude:search" content="Расписание учебных пар по чётным и нечётным неделям. Мини-приложение: показывает текущую или следующую пару, дни переключаются внизу или свайпом, видны время, предмет и аудитория.">
<script src="https://telegram.org/js/telegram-web-app.js"></script>
<style>
:root{box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px);--bg:#eef2f5;--card:#fff;--ink:#132a3e;--mut:#5d6f7f;--line:#cfd9e1;--acc:#0e6e8c;--on:#fff;color-scheme:light}
@media(prefers-color-scheme:dark){:root:not([data-theme=light]){--bg:#0d1b28;--card:#152737;--ink:#e8f0f6;--mut:#94a9ba;--line:#2a4154;--acc:#59c3df;--on:#06202b;color-scheme:dark}}
:root[data-theme=dark]{--bg:#0d1b28;--card:#152737;--ink:#e8f0f6;--mut:#94a9ba;--line:#2a4154;--acc:#59c3df;--on:#06202b;color-scheme:dark}
*{box-sizing:border-box}body{margin:0;background:var(--bg);color:var(--ink);font:16px/1.4 system-ui,sans-serif}
main{max-width:520px;margin:auto;padding:20px 16px}h1{margin:0 0 14px;font-size:28px}
.row{display:flex;gap:6px;margin-bottom:10px}
button{flex:1;min-height:44px;border:1px solid var(--line);border-radius:10px;background:var(--card);color:var(--ink);font:inherit;cursor:pointer}
button[aria-pressed=true]{background:var(--acc);border-color:var(--acc);color:var(--on);font-weight:700}
button.today{text-decoration:underline;text-underline-offset:4px}
ol{list-style:none;margin:16px 0;padding:0;background:var(--card);border-radius:14px}
li{display:flex;gap:14px;padding:14px;border-bottom:1px solid var(--line)}li:last-child{border:0}
li.now{box-shadow:inset 4px 0 var(--acc)}
time{width:52px;font-weight:700;font-variant-numeric:tabular-nums}small{display:block;color:var(--mut);font-weight:400;font-size:13px}
b{font-size:17px}main{padding-bottom:90px}#next{background:var(--acc);color:var(--on);border-radius:14px;padding:16px;margin-bottom:14px}#next b{display:block;font-size:24px}#d{position:fixed;left:0;right:0;bottom:0;margin:0;padding:8px 12px calc(8px + env(safe-area-inset-bottom,0px));background:var(--card);border-top:1px solid var(--line)}#fix{width:100%;font-size:14px}p{color:var(--mut);font-size:13px}
</style></head><body><main>
<h1>Расписание пар</h1>
<section id="next" aria-live="polite"></section><div class="row" id="w"></div><ol id="l"></ol><nav class="row" id="d" aria-label="Дни недели"></nav>
<button id="fix"></button><p>Даты лекций по экономике взяты из осеннего расписания.</p></main>
<script>
const T=[["9:00","10:30"],["10:40","12:10"],["12:20","13:50"],["14:00","15:30"],["15:40","17:10"]];
const a=(n,s,i)=>[n,s,i||""];
const opd=x=>[a(4,"ОПД",x),a(5,"ОПД",x)];
const mon=[a(1,"ТОЭ","лаб. занятие, ауд. 268"),a(2,"Математика","ауд. 412/8"),a(3,"ТОЭ","лекция, ауд. 0225")];
const el=a(1,"Электроника","лаб. занятие, ауд. 308/8"),ec=a(1,"Экономика","ауд. 326"),fz=a(1,"Физ-ра","ауд. 0143, 343, спортзал 4/10");
const tm=a(1,"Теормеханика","ауд. 0408"),e2=a(2,"Электроника","ауд. 419/8");
const S=[[mon,
[tm,e2,a(3,"Математика","ауд. 419/8"),...opd()],
[el,a(2,"Физика","лаб. занятие, ауд. 0311"),a(3,"Экономика","лекция, ауд. 0302 (23.09, 07.10, 21.10)")],
[ec,a(2,"Материаловедение","лекция, ауд. 0225"),a(3,"Радиоизмерения","лекция, ауд. 313/8")],
[fz,a(2,"История транспорта","ауд. 326"),a(3,"Материаловедение","лаб. занятие, ауд. 0117"),a(4,"Правоведение","лекция, ауд. 0302")]],
[mon,
[tm,e2,a(3,"Теормеханика","лекция, ауд. 0408"),...opd()],
[el,a(2,"Химия","лекция, ауд. 0436"),a(3,"Химия","лаб. занятие, ауд. 0425, 0434")],
[ec,a(2,"Физика","лекция, ауд. 0225"),a(3,"Физика","ауд. 0216")],
[fz,a(2,"Правоведение","ауд. 0118"),a(3,"Радиоизмерения","ауд. 313/8"),a(4,"История транспорта","лекция, ауд. 0302")]]];
let now=new Date();const wd=(now.getDay()+6)%7;
const wk=Math.round((Date.UTC(now.getFullYear(),now.getMonth(),now.getDate()-wd)-Date.UTC(2026,0,5))/6048e5);
let off=null;try{const v=localStorage.getItem("off");if(v!==null)off=+v}catch(e){}
const cur=()=>off===null?null:(((wk+off)%2)+2)%2;
let w=cur()??0,d=wd<5?wd:0;
function row(el,names,sel,set,today){el.replaceChildren(...names.map((n,i)=>{const b=document.createElement("button");b.textContent=n;b.setAttribute("aria-pressed",i===sel);if(i===today)b.className="today";b.onclick=()=>{set(i);draw()};return b}))}
function upcoming(){
if(cur()===null)return "<b>Какая сейчас неделя?</b>Выбери её и нажми «Запомнить» под списком.";
const m=now.getHours()*60+now.getMinutes();
for(let k=0;k<15;k++){const t=wd+k,day=t%7;if(day>4)continue;
for(const[n,s,i]of S[(cur()+Math.floor(t/7))%2][day]){const[x,y]=T[n-1],[h,z]=y.split(":");if(k===0&&+h*60+ +z<m)continue;
const[p,q]=x.split(":"),live=k===0&&m>=+p*60+ +q;
const when=live?"Сейчас идёт, до "+y:(k===0?"Дальше сегодня":k===1?"Завтра":["В понедельник","Во вторник","В среду","В четверг","В пятницу"][day])+" в "+x;
return `${when}<b>${s}</b>${i}`}}return ""}
function draw(){
document.getElementById("next").innerHTML=upcoming();
row(document.getElementById("w"),["Чётная","Нечётная"],w,i=>w=i,cur());
row(document.getElementById("d"),["Пн","Вт","Ср","Чт","Пт"],d,i=>d=i,wd);
const m=now.getHours()*60+now.getMinutes(),min=s=>{const[h,x]=s.split(":");return h*60+ +x};
document.getElementById("l").innerHTML=S[w][d].map(([n,s,i])=>{const[x,y]=T[n-1],on=cur()===w&&d===wd&&m>=min(x)&&m<=min(y);return `<li${on?' class="now"':''}><time>${x}<small>${y}</small></time><div><b>${s}</b><small>${i}</small></div></li>`}).join("");
document.getElementById("fix").textContent=cur()===w?"Эта неделя отмечена как "+(w?"нечётная":"чётная"):"Запомнить: сейчас "+(w?"нечётная":"чётная")+" неделя"}
document.getElementById("fix").onclick=()=>{off=(((w-wk)%2)+2)%2;try{localStorage.setItem("off",off)}catch(e){}draw()};
draw();window.Telegram?.WebApp.ready();window.Telegram?.WebApp.expand();
setInterval(()=>{const t=new Date();if(t.getDate()!==now.getDate())location.reload();else{now=t;draw()}},30000);
let sx=0,sy=0;addEventListener("touchstart",e=>{sx=e.touches[0].clientX;sy=e.touches[0].clientY},{passive:true});
addEventListener("touchend",e=>{const x=e.changedTouches[0].clientX-sx,y=e.changedTouches[0].clientY-sy;if(Math.abs(x)>60&&Math.abs(x)>2*Math.abs(y)){d=Math.max(0,Math.min(4,d+(x<0?1:-1)));draw()}});
</script></body></html>
