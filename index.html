# index.html
<!doctype html>
<html lang="fa" dir="rtl">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1">
  <meta name="theme-color" content="#101827">
  <title>مینی‌اپ سوم هوش</title>
  <script src="https://tapi.bale.ai/miniapp.js?3"></script>
  <style>
    :root{color-scheme:dark;--bg:#101827;--card:#1b293b;--text:#f4f7fb;--muted:#a9b7c9;--accent:#5d9cec;--line:#34465d}
    *{box-sizing:border-box}body{margin:0;background:var(--bg);color:var(--text);font-family:Tahoma,Arial,sans-serif;padding:22px 16px 40px}
    main{max-width:560px;margin:auto}.brand{font-size:13px;color:var(--muted);margin-bottom:8px}.hero{font-size:25px;font-weight:800;margin:0 0 8px}.sub{color:var(--muted);line-height:1.9;font-size:13px;margin:0 0 20px}
    .card{background:var(--card);border:1px solid var(--line);border-radius:18px;padding:17px;margin:12px 0}.label{display:block;font-size:13px;margin:12px 0 7px;color:#d6e2f1}
    input,textarea,select{width:100%;border:1px solid var(--line);border-radius:12px;background:#111d2c;color:var(--text);padding:13px;font:inherit;outline:none}
    textarea{min-height:110px;resize:vertical;line-height:1.8}button{border:0;border-radius:13px;padding:14px 16px;background:var(--accent);color:#071321;font-weight:800;font:inherit;width:100%;margin-top:14px}
    .hint{font-size:12px;line-height:1.9;color:var(--muted);margin-top:10px}.status{font-size:13px;min-height:24px;color:#9bd6a7;margin-top:12px}
  </style>
</head>
<body>
<main>
  <div class="brand">دستیار مدیریت ربات</div>
  <h1 class="hero">مینی‌اپ سوم هوش</h1>
  <p class="sub">تنظیم پیام خوش‌آمدگویی و پیام خروج گروه. ذخیره نهایی فقط پس از بررسی دسترسی مدیریتی شما توسط خود ربات انجام می‌شود.</p>
  <section class="card">
    <label class="label" for="chat">شناسه عددی گروه</label>
    <input id="chat" inputmode="numeric" placeholder="مثلاً ‎-1001234567890">
    <label class="label" for="kind">نوع تنظیم</label>
    <select id="kind"><option value="welcome_text">پیام خوش‌آمدگویی</option><option value="goodbye_text">پیام خروج</option></select>
    <label class="label" for="value">متن پیام</label>
    <textarea id="value" maxlength="900" placeholder="مثلاً: به گروه سوم هوش خوش آمدی {name} 🌷"></textarea>
    <div class="hint">برای خاموش‌کردن پیام، متن را خالی بگذار. متغیرهای قابل استفاده: {name} و {id}. پس از ارسال، پنجره مینی‌اپ بسته می‌شود.</div>
    <button id="save">ارسال برای ذخیره در ربات</button>
    <div class="status" id="status"></div>
  </section>
  <p class="hint">اگر این صفحه خارج از برنامه بله باز شده باشد، ارسال مستقیم ممکن است در دسترس نباشد. آن را از دکمه مینی‌اپ داخل گفت‌وگوی ربات باز کنید.</p>
</main>
<script>
(function(){
  const app = window.Bale && window.Bale.WebApp ? window.Bale.WebApp : null;
  if(app && typeof app.ready === 'function') app.ready();
  if(app && typeof app.expand === 'function') app.expand();
  const status = document.getElementById('status');
  document.getElementById('save').addEventListener('click', function(){
    const chatId = document.getElementById('chat').value.trim();
    const key = document.getElementById('kind').value;
    const value = document.getElementById('value').value;
    if(!/^-?\d{4,20}$/.test(chatId)){status.textContent='شناسه گروه را به‌صورت عددی وارد کن.';return;}
    if(value.length > 900){status.textContent='متن پیام بیش از حد طولانی است.';return;}
    if(!app || typeof app.sendData !== 'function'){status.textContent='ارتباط با برنامه بله در دسترس نیست؛ صفحه را از داخل بله باز کن.';return;}
    const payload = {action:'set_group_setting',chat_id:Number(chatId),key:key,value:value};
    try{app.sendData(JSON.stringify(payload));status.textContent='درخواست ارسال شد؛ نتیجه را در گفت‌وگوی ربات ببین.';}
    catch(e){status.textContent='ارسال انجام نشد. دوباره تلاش کن.';}
  });
})();
</script>
</body>
</html>
