<!DOCTYPE html><html lang="ar">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ScriptSearch</title>
<style>
  body {
    margin: 0;
    height: 100vh;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    background: #0a0a0a;
    overflow: hidden;
    font-family: 'Arial', sans-serif;
    color: #fff;
  }h1 { font-size: 3em; text-align: center; z-index: 1; margin-bottom: 20px; }

.star { position: absolute; background: white; border-radius: 50%; animation: twinkle 2s infinite; }

@keyframes twinkle { 0%, 100% { opacity: 0.5; } 50% { opacity: 1; } }

input[type=text] { padding: 10px; font-size: 1em; width: 250px; border-radius: 5px; border: none; margin-bottom: 10px; }

button { padding: 10px 20px; font-size: 1em; border-radius: 5px; border: none; cursor: pointer; background: orange; color: #000; font-weight: bold; }

.results { margin-top: 20px; text-align: center; } .script-item { background: #1a1a1a; padding: 10px; margin: 5px 0; border-radius: 5px; } </style>

</head>
<body>
<h1>أهلاً بك في موقع بحث السكربتات ✨</h1>
<input type="text" id="searchBox" placeholder="اكتب اسم السكربت">
<button onclick="searchScript()">ابحث</button>
<div class="results" id="results"></div><script>
  // إضافة النجوم
  const starCount = 100;
  for(let i = 0; i < starCount; i++) {
    const star = document.createElement('div');
    star.classList.add('star');
    star.style.top = Math.random() * window.innerHeight + 'px';
    star.style.left = Math.random() * window.innerWidth + 'px';
    star.style.width = star.style.height = Math.random() * 3 + 1 + 'px';
    star.style.animationDuration = (Math.random() * 3 + 2) + 's';
    document.body.appendChild(star);
  }

  // قاعدة بيانات تجريبية للسكربتات
  const scriptsDB = [
    {name: 'ESP Script', link: 'https://scriptblox.com/esp'},
    {name: 'Dex Explorer', link: 'https://scriptblox.com/dex'},
    {name: 'Kill All', link: 'https://scriptblox.com/killall'}
  ];

  function searchScript() {
    const query = document.getElementById('searchBox').value.toLowerCase();
    const resultsDiv = document.getElementById('results');
    resultsDiv.innerHTML = '';
    const found = scriptsDB.filter(s => s.name.toLowerCase().includes(query));

    if(found.length === 0) {
      resultsDiv.innerHTML = '<p>لم يتم العثور على سكربت مطابق.</p>';
    } else {
      found.forEach(s => {
        const div = document.createElement('div');
        div.classList.add('script-item');
        div.innerHTML = `<a href='${s.link}' target='_blank'>${s.name}</a>`;
        resultsDiv.appendChild(div);
      });
    }
  }
</script></body>
</html>
