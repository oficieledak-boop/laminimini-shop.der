# laminimini-shop.der
متجر LAMINIMINI SHOP الإلكتروني
<!doctype html>
<html lang="ar" dir="rtl">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>LAMINIMINI SHOP | متجر إلكتروني</title>
<style>
:root{--green:#477b67;--green2:#e8f1ec;--ink:#26332e;--muted:#718078;--line:#e7ece8;--bg:#f7faf8;--white:#fff}
*{box-sizing:border-box}body{margin:0;background:var(--bg);color:var(--ink);font-family:Tahoma,Arial,sans-serif}
header{background:var(--white);border-bottom:1px solid var(--line);position:sticky;top:0;z-index:5}
.wrap{max-width:1120px;margin:auto;padding:0 18px}
.top{height:76px;display:flex;align-items:center;justify-content:space-between;gap:14px}
.brand{font-size:22px;font-weight:800;color:var(--green);letter-spacing:.3px}.brand small{display:block;font-size:11px;color:var(--muted);font-weight:400;letter-spacing:0;margin-top:3px}
.cartbtn,.primary{background:var(--green);color:white;border:0;border-radius:12px;padding:11px 16px;font-weight:700;cursor:pointer}
.hero{margin:24px auto 18px;background:linear-gradient(115deg,#e9f2ed,#f8fbf9);border:1px solid #dce9e1;border-radius:22px;padding:30px 28px;display:flex;align-items:center;justify-content:space-between;gap:20px}
.hero h1{font-size:clamp(25px,4vw,38px);margin:0 0 10px}.hero p{color:var(--muted);line-height:1.8;margin:0 0 17px}.heroicon{font-size:76px;min-width:100px;text-align:center}
.tools{display:flex;gap:10px;flex-wrap:wrap;margin:18px 0}
input,select{font:inherit;border:1px solid var(--line);background:white;border-radius:11px;padding:12px;color:var(--ink);min-width:0}
#search{flex:1;min-width:190px}.cats{display:flex;gap:8px;overflow:auto;padding:2px 0 12px}
.cat{border:1px solid var(--line);background:white;border-radius:30px;padding:9px 15px;white-space:nowrap;cursor:pointer;color:var(--ink)}
.cat.active{background:var(--green2);border-color:#b9d2c3;color:var(--green);font-weight:700}
.sectionhead{display:flex;align-items:center;justify-content:space-between;margin:12px 0}.sectionhead h2{font-size:20px;margin:0}.muted{color:var(--muted);font-size:13px}
.grid{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:15px;margin-bottom:35px}
.product{background:white;border:1px solid var(--line);border-radius:17px;padding:12px;display:flex;flex-direction:column;min-width:0}
.pic{height:145px;border-radius:12px;background:var(--green2);display:grid;place-items:center;font-size:57px;margin-bottom:12px}
.product h3{font-size:15px;margin:0 0 6px}.product .desc{font-size:12px;color:var(--muted);min-height:32px;line-height:1.5}
.price{font-weight:800;color:var(--green);margin:10px 0}.product button{width:100%;margin-top:auto}
footer{text-align:center;padding:22px;color:var(--muted);font-size:12px;border-top:1px solid var(--line)}
.overlay{display:none;position:fixed;inset:0;background:#17221dcc;z-index:10;align-items:center;justify-content:center;padding:15px}
.modal{background:white;border-radius:18px;width:min(520px,100%);max-height:90vh;overflow:auto;padding:20px}
.modalhead{display:flex;justify-content:space-between;align-items:center}.close{border:0;background:#f0f4f1;border-radius:9px;padding:8px 12px;cursor:pointer}
.cartline{display:flex;justify-content:space-between;gap:12px;padding:12px 0;border-bottom:1px solid var(--line);font-size:14px}
.qty{display:flex;align-items:center;gap:8px}.qty button{border:0;border-radius:7px;padding:4px 9px;background:var(--green2);cursor:pointer}
.total{display:flex;justify-content:space-between;font-weight:800;padding:16px 0}
.formgrid{display:grid;gap:10px;margin-top:15px}.formgrid input{width:100%}
.note{font-size:12px;line-height:1.7;color:var(--muted);background:#f5f8f6;border-radius:10px;padding:10px}
.empty{text-align:center;padding:25px;color:var(--muted)}
@media(max-width:850px){.grid{grid-template-columns:repeat(3,minmax(0,1fr))}}
@media(max-width:600px){.wrap{padding:0 13px}.top{height:66px}.brand{font-size:18px}.hero{padding:22px 17px}.heroicon{font-size:52px;min-width:60px}.grid{grid-template-columns:repeat(2,minmax(0,1fr));gap:10px}.pic{height:120px;font-size:48px}.product{padding:9px}.product h3{font-size:14px}}
</style>
</head>
<body>
<header><div class="wrap top"><div class="brand">LAMINIMINI SHOP<small>كل ما تحتاجه… في مكان واحد</small></div><button class="cartbtn" onclick="openCart()">🛒 السلة <span id="cartCount">0</span></button></div></header>
<main class="wrap">
<section class="hero"><div><h1>مرحبا بك في LAMINIMINI SHOP</h1><p>اكتشف منتجات متنوعة للهواتف، الملابس، والإكسسوارات<br>تسوق بسهولة واطلب عبر واتساب.</p><button class="primary" onclick="document.getElementById('products').scrollIntoView({behavior:'smooth'})">تسوق الآن</button></div><div class="heroicon">🛍️</div></section>
<div class="tools"><input id="search" placeholder="ابحث عن منتج..." oninput="renderProducts()"><select id="sort" onchange="renderProducts()"><option value="default">ترتيب المنتجات</option><option value="low">الثمن: من الأقل للأعلى</option><option value="high">الثمن: من الأعلى للأقل</option></select></div>
<nav class="cats" id="cats"></nav>
<div class="sectionhead" id="products"><h2>منتجاتنا</h2><span class="muted" id="productCount"></span></div>
<section class="grid" id="grid"></section>
</main>
<footer>© 2026 LAMINIMINI SHOP · متجر تجريبي قابل للتخصيص</footer>
<div class="overlay" id="overlay" onclick="if(event.target===this)closeCart()"><div class="modal">
<div class="modalhead"><h2>سلة المشتريات</h2><button class="close" onclick="closeCart()">إغلاق ✕</button></div>
<div id="cartItems"></div><div class="total"><span>المجموع</span><span id="total">0 درهم</span></div>
<div class="formgrid"><h3>معلومات التوصيل</h3><input id="customer" placeholder="الاسم الكامل"><input id="phone" placeholder="رقم الهاتف" inputmode="tel"><input id="city" placeholder="المدينة"><input id="address" placeholder="العنوان بالتفصيل"><button class="primary" onclick="checkout()">إرسال الطلب عبر واتساب</button><div class="note">ملاحظة: هذا نموذج أولي. قبل استقبال طلبات الزبائن، يجب وضع رقم واتساب المتجر الصحيح داخل إعدادات الموقع.</div></div>
</div></div>
<script>
const products=[
{id:1,name:"سماعات لاسلكية",cat:"الهواتف",price:129,emoji:"🎧",desc:"سماعات عملية للاستعمال اليومي"},
{id:2,name:"حافظة هاتف",cat:"الهواتف",price:39,emoji:"📱",desc:"حماية أنيقة لهاتفك"},
{id:3,name:"شاحن سريع",cat:"الهواتف",price:89,emoji:"🔌",desc:"شاحن للاستخدام اليومي"},
{id:4,name:"ساعة يد",cat:"الإلكترونيات",price:149,emoji:"⌚",desc:"تصميم بسيط وأنيق"},
{id:5,name:"قميص يومي",cat:"الملابس",price:99,emoji:"👕",desc:"قميص مريح وأنيق"},
{id:6,name:"حذاء رياضي",cat:"الملابس",price:219,emoji:"👟",desc:"حذاء للاستعمال اليومي"},
{id:7,name:"حقيبة",cat:"الإكسسوارات",price:139,emoji:"👜",desc:"حقيبة عملية وخفيفة"},
{id:8,name:"نظارات شمسية",cat:"الإكسسوارات",price:79,emoji:"🕶️",desc:"إكسسوار بإطلالة عصرية"},
{id:9,name:"مصباح منزلي",cat:"المنزل",price:69,emoji:"💡",desc:"إضافة عملية للمنزل"},
{id:10,name:"قارورة ماء",cat:"المنزل",price:45,emoji:"🧴",desc:"قارورة للاستعمال اليومي"},
{id:11,name:"محفظة",cat:"الإكسسوارات",price:59,emoji:"👛",desc:"محفظة صغيرة وعملية"},
{id:12,name:"حامل هاتف",cat:"الهواتف",price:49,emoji:"📲",desc:"حامل للهاتف على المكتب"}
];
let category="الكل",cart={};
const categories=["الكل",...new Set(products.map(p=>p.cat))];
document.getElementById("cats").innerHTML=categories.map(c=>`<button class="cat ${c==="الكل"?"active":""}" onclick="setCategory('${c}',this)">${c}</button>`).join("");
function setCategory(c,el){category=c;document.querySelectorAll(".cat").forEach(x=>x.classList.remove("active"));el.classList.add("active");renderProducts()}
function renderProducts(){
let list=products.filter(p=>(category==="الكل"||p.cat===category)&&(`${p.name} ${p.cat}`).includes(document.getElementById("search").value.trim()));
let sort=document.getElementById("sort").value;if(sort==="low")list.sort((a,b)=>a.price-b.price);if(sort==="high")list.sort((a,b)=>b.price-a.price);
document.getElementById("productCount").textContent=list.length+" منتجات";
document.getElementById("grid").innerHTML=list.length?list.map(p=>`<article class="product"><div class="pic">${p.emoji}</div><h3>${p.name}</h3><div class="desc">${p.desc}</div><div class="price">${p.price} درهم</div><button class="primary" onclick="add(${p.id})">أضف إلى السلة</button></article>`).join(""):'<div class="empty">لا توجد منتجات مطابقة للبحث.</div>';
}
function add(id){cart[id]=(cart[id]||0)+1;updateCount()}
function updateCount(){document.getElementById("cartCount").textContent=Object.values(cart).reduce((a,b)=>a+b,0)}
function openCart(){renderCart();document.getElementById("overlay").style.display="flex"}
function closeCart(){document.getElementById("overlay").style.display="none"}
function renderCart(){
let entries=Object.entries(cart).filter(([id,q])=>q>0);
document.getElementById("cartItems").innerHTML=entries.length?entries.map(([id,q])=>{let p=products.find(x=>x.id==id);return `<div class="cartline"><div><b>${p.name}</b><br><span class="muted">${p.price} درهم</span></div><div class="qty"><button onclick="changeQty(${id},-1)">−</button>${q}<button onclick="changeQty(${id},1)">+</button></div></div>`}).join(""):'<div class="empty">السلة فارغة حاليا.</div>';
document.getElementById("total").textContent=entries.reduce((s,[id,q])=>s+products.find(p=>p.id==id).price*q,0)+" درهم";
}
function changeQty(id,d){cart[id]=(cart[id]||0)+d;if(cart[id]<=0)delete cart[id];updateCount();renderCart()}
function checkout(){
let entries=Object.entries(cart).filter(([id,q])=>q>0);if(!entries.length){alert("السلة فارغة.");return}
let name=document.getElementById("customer").value.trim(),phone=document.getElementById("phone").value.trim(),city=document.getElementById("city").value.trim(),address=document.getElementById("address").value.trim();
if(!name||!phone||!city||!address){alert("يرجى ملء جميع معلومات التوصيل.");return}
let total=0,lines=entries.map(([id,q])=>{let p=products.find(x=>x.id==id);total+=p.price*q;return `- ${p.name} × ${q} = ${p.price*q} درهم`});
let msg=`طلب جديد من LAMINIMINI SHOP%0A${encodeURIComponent(lines.join("\n"))}%0Aالمجموع: ${total} درهم%0Aالاسم: ${encodeURIComponent(name)}%0Aالهاتف: ${encodeURIComponent(phone)}%0Aالمدينة: ${encodeURIComponent(city)}%0Aالعنوان: ${encodeURIComponent(address)}`;
const STORE_WHATSAPP="212600000000"; // بدّل هذا الرقم برقم واتساب المتجر مع رمز الدولة
window.open(`https://wa.me/${STORE_WHATSAPP}?text=${msg}`,"_blank");
}
renderProducts();
</script>
</body></html>
