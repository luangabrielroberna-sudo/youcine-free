<!doctype html>
<html lang="pt-br">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>YouCine Free — Avançado (Sem VIP)</title>
  <style>
    :root{--bg:#0b0b0b;--card:#141414;--muted:#9aa3a8;--accent:#ff3b3b}
    *{box-sizing:border-box}
    body{margin:0;font-family:Inter, system-ui, -apple-system, 'Segoe UI', Roboto, 'Helvetica Neue', Arial;background:var(--bg);color:#eee}
    header{display:flex;align-items:center;gap:14px;padding:14px 18px;border-bottom:1px solid #111}
    .logo{font-weight:700;font-size:20px}
    .searchbox{flex:1;display:flex;gap:8px}
    input[type=text]{flex:1;padding:9px 12px;border-radius:8px;border:0;background:#0f0f0f;color:#fff}
    select, button{padding:9px 12px;border-radius:8px;border:0;background:#161616;color:#fff}
    main{display:flex;gap:20px;padding:18px}
    .sidebar{width:220px}
    .card{background:var(--card);padding:10px;border-radius:10px}
    .filters h4{margin:6px 0 10px 0;color:var(--muted);font-size:12px}
    .categories button{display:block;width:100%;text-align:left;padding:8px;border-radius:8px;border:0;background:transparent;color:#ddd;margin:6px 0}
    .categories button.active{background:#071017}
    .grid{flex:1;display:grid;grid-template-columns:repeat(auto-fill,minmax(160px,1fr));gap:14px}
    .poster{border-radius:8px;overflow:hidden;cursor:pointer;background:#0a0a0a}
    .poster img{width:100%;height:240px;object-fit:cover;display:block}
    .poster h3{font-size:14px;margin:8px;padding:0}
    .meta{font-size:12px;color:var(--muted);margin-bottom:8px}
    footer{padding:12px;text-align:center;color:var(--muted)}
    .controls{display:flex;gap:8px;align-items:center}
    .topbar{display:flex;gap:8px;align-items:center}
    /* modal */
    .modal{position:fixed;inset:0;display:none;align-items:center;justify-content:center;padding:20px;background:rgba(0,0,0,.7)}
    .modal.open{display:flex}
    .playerBox{width:min(1000px,96%);background:#070707;border-radius:10px;overflow:hidden}
    .playerHeader{display:flex;justify-content:space-between;align-items:center;padding:10px 12px}
    .playerHeader h2{margin:0;font-size:18px}
    .playerFrame{width:100%;height:60vh;border:0;background:#000}
    /* add form */
    .form-row{display:flex;gap:8px;margin-bottom:8px}
    .form-row input,.form-row textarea{flex:1;padding:8px;border-radius:6px;border:0;background:#0e0e0e;color:#fff}
    .tiny{font-size:12px;color:var(--muted)}
    .empty{display:flex;align-items:center;justify-content:center;color:var(--muted);height:40vh;border:1px dashed #111;border-radius:8px}
    @media(max-width:880px){.sidebar{display:none}.poster img{height:180px}}
  </style>
</head>
<body>
  <header>
    <div class="logo">YouCine Free</div>
    <div class="searchbox">
      <input id="q" type="text" placeholder="Pesquisar filmes, séries, atores..." oninput="applyFilters()">
      <select id="sort" onchange="applyFilters()">
        <option value="recent">Mais recentes</option>
        <option value="az">A → Z</option>
        <option value="rating">Melhor avaliação</option>
      </select>
      <button onclick="openAdd()">+ Adicionar</button>
      <button onclick="resetSample()">Reset</button>
    </div>
  </header>

  <main>
    <aside class="sidebar">
      <div class="card filters">
        <h4>Categorias</h4>
        <div class="categories" id="cats"></div>
        <h4>Tags</h4>
        <div id="tagList" style="display:flex;flex-wrap:wrap;gap:8px"></div>
      </div>

      <div style="height:14px"></div>

      <div class="card">
        <h4>Admin local</h4>
        <p class="tiny">Os filmes adicionados ficam no seu navegador (localStorage). Sem VIP, sem contas.</p>
        <p class="tiny">Use capas públicas ou URLs de imagem.</p>
      </div>
    </aside>

    <section style="flex:1">
      <div id="listing" class="grid"></div>
      <div id="empty" class="empty" style="display:none">Nenhum título encontrado.</div>
    </section>
  </main>

  <footer>Feito pra usar, modificar e vender orgânico. Sem VIP. (Use conteúdo legal, ok?)</footer>

  <!-- Modal player -->
  <div id="modal" class="modal" onclick="if(event.target.id==='modal')closeModal()">
    <div class="playerBox">
      <div class="playerHeader">
        <h2 id="plTitle">Título</h2>
        <div style="display:flex;gap:8px;align-items:center">
          <button onclick="toggleFavorite()">♡ Favorito</button>
          <button onclick="closeModal()">Fechar ✕</button>
        </div>
      </div>
      <iframe id="playerFrame" class="playerFrame" allowfullscreen sandbox="allow-same-origin allow-scripts allow-forms"></iframe>
      <div style="padding:10px;color:var(--muted)" id="plDesc"></div>
    </div>
  </div>

  <!-- Add / Edit form modal (simple) -->
  <div id="addModal" class="modal" onclick="if(event.target.id==='addModal')closeAdd()">
    <div class="playerBox" style="max-width:720px;padding:12px;">
      <div class="playerHeader">
        <h2 id="addTitle">Adicionar Título</h2>
        <div><button onclick="closeAdd()">Fechar</button></div>
      </div>
      <div style="padding:10px">
        <div class="form-row"><input id="inTitle" placeholder="Título (ex: Meu Filme)"></div>
        <div class="form-row"><input id="inImage" placeholder="URL da capa (imagem)"></div>
        <div class="form-row"><input id="inLink" placeholder="Link do player (embed/http)"></div>
        <div class="form-row"><input id="inCats" placeholder="Categorias separadas por vírgula (ex: Ação,Drama)"></div>
        <div class="form-row"><input id="inTags" placeholder="Tags separadas por vírgula (ex: 2023,legendado)"></div>
        <div class="form-row"><textarea id="inDesc" placeholder="Descrição curta" rows="4"></textarea></div>
        <div style="display:flex;gap:8px;justify-content:flex-end"><button onclick="saveEntry()">Salvar</button></div>
      </div>
    </div>
  </div>

  <script>
    // --- Dados iniciais (você pode editar) ---
    const SAMPLE = [
      {id: id(),title:'Filme de Ação Exemplo',img:'https://picsum.photos/seed/acao/400/600',link:'https://www.youtube.com/embed/ysz5S6PUM-U',cats:['Ação'],tags:['2024','dublado'],desc:'Exemplo de ficha.'} ,
      {id: id(),title:'Série Exemplo',img:'https://picsum.photos/seed/serie/400/600',link:'https://www.youtube.com/embed/ScMzIvxBSi4',cats:['Série','Crime'],tags:['temporada1'],desc:'Série exemplo para teste.'},
      {id: id(),title:'Drama Romântico',img:'https://picsum.photos/seed/drama/400/600',link:'https://www.youtube.com/embed/tgbNymZ7vqY',cats:['Drama','Romance'],tags:['2022','legendado'],desc:'Um drama leve.'}
    ];

    // persistence
    const KEY = 'youcine_free_data_v1';
    let items = loadData();
    let current = null;

    function id(){return 'id_'+Math.random().toString(36).slice(2,9)}

    function loadData(){
      try{
        const raw = localStorage.getItem(KEY);
        if(!raw) { localStorage.setItem(KEY, JSON.stringify(SAMPLE)); return [...SAMPLE]; }
        return JSON.parse(raw);
      }catch(e){console.error(e); localStorage.removeItem(KEY); localStorage.setItem(KEY, JSON.stringify(SAMPLE)); return [...SAMPLE]; }
    }
    function saveData(){ localStorage.setItem(KEY, JSON.stringify(items)); }

    // render
    function render(){
      const grid = document.getElementById('listing');
      grid.innerHTML='';
      if(items.length===0){document.getElementById('empty').style.display='flex';return} else document.getElementById('empty').style.display='none';
      items.forEach(it=>{
        const el = document.createElement('div'); el.className='poster'; el.innerHTML = `\n          <img loading="lazy" src="${it.img}" alt="${it.title}" onerror="this.src='https://via.placeholder.com/300x450?text=Sem+imagem'">\n          <div style=\"padding:8px\">\n            <h3 title=\"${it.title}\">${it.title}</h3>\n            <div class=\"meta\">${it.cats?it.cats.join(', '):''} · ${it.tags?it.tags.join(', '):''}</div>\n            <div style=\"display:flex;gap:8px;justify-content:space-between\">\n              <button onclick=\"openPlayer('${it.id}')\">Assistir</button>\n              <div style=\"display:flex;gap:6px\">\n                <button onclick=\"editEntry('${it.id}')\">✎</button>\n                <button onclick=\"removeEntry('${it.id}')\">🗑</button>\n              </div>\n            </div>\n          </div>\n        `;
        grid.appendChild(el);
      })
      renderCats(); renderTags();
    }

    function renderCats(){
      const all = new Set(); items.forEach(i=> (i.cats||[]).forEach(c=>all.add(c)));
      const container = document.getElementById('cats'); container.innerHTML='';
      const btn = document.createElement('button'); btn.innerText='Todos'; btn.className='active'; btn.onclick=()=>{filterCategory(null); document.querySelectorAll('#cats button').forEach(b=>b.classList.remove('active')); btn.classList.add('active')}; container.appendChild(btn);
      Array.from(all).sort().forEach(c=>{ const b=document.createElement('button'); b.innerText=c; b.onclick=()=>{ filterCategory(c); document.querySelectorAll('#cats button').forEach(x=>x.classList.remove('active')); b.classList.add('active')}; container.appendChild(b); });
    }
    function renderTags(){ const tset=new Set(); items.forEach(i=> (i.tags||[]).forEach(t=>tset.add(t))); const div=document.getElementById('tagList'); div.innerHTML=''; Array.from(tset).slice(0,20).forEach(t=>{ const s=document.createElement('span'); s.innerText=t; s.style.padding='6px 8px'; s.style.borderRadius='8px'; s.style.background='#0f0f0f'; s.style.cursor='pointer'; s.onclick=()=>{ document.getElementById('q').value=t; applyFilters(); }; div.appendChild(s); }); }

    // filters
    let activeCategory = null;
    function filterCategory(cat){ activeCategory = cat; applyFilters(); }

    function applyFilters(){
      const q = (document.getElementById('q').value||'').toLowerCase();
      const sort = document.getElementById('sort').value;
      let out = items.filter(it=>{
        if(activeCategory && !(it.cats||[]).includes(activeCategory)) return false;
        if(q){ const hay = (it.title+' '+(it.tags||[]).join(' ')+' '+(it.cats||[]).join(' ')).toLowerCase(); if(!hay.includes(q)) return false }
        return true;
      });
      if(sort==='az') out.sort((a,b)=>a.title.localeCompare(b.title));
      if(sort==='rating') out.sort((a,b)=> (b.rating||0)-(a.rating||0));
      if(sort==='recent') out.sort((a,b)=> (b.added||0)-(a.added||0));
      // temporarily render filtered
      const grid = document.getElementById('listing'); grid.innerHTML=''; if(out.length===0){document.getElementById('empty').style.display='flex';} else document.getElementById('empty').style.display='none';
      out.forEach(it=>{
        const el = document.createElement('div'); el.className='poster'; el.innerHTML = `\n          <img loading="lazy" src="${it.img}" alt="${it.title}" onerror="this.src='https://via.placeholder.com/300x450?text=Sem+imagem'">\n          <div style=\"padding:8px\">\n            <h3 title=\"${it.title}\">${it.title}</h3>\n            <div class=\"meta\">${it.cats?it.cats.join(', '):''} · ${it.tags?it.tags.join(', '):''}</div>\n            <div style=\"display:flex;gap:8px;justify-content:space-between\">\n              <button onclick=\"openPlayer('${it.id}')\">Assistir</button>\n              <div style=\"display:flex;gap:6px\">\n                <button onclick=\"editEntry('${it.id}')\">✎</button>\n                <button onclick=\"removeEntry('${it.id}')\">🗑</button>\n              </div>\n            </div>\n          </div>\n        `; grid.appendChild(el);
      })
    }

    // player & modal
    function openPlayer(id){ current = items.find(x=>x.id===id); if(!current) return; document.getElementById('plTitle').innerText=current.title; document.getElementById('plDesc').innerText=current.desc||''; document.getElementById('playerFrame').src=current.link; document.getElementById('modal').classList.add('open'); }
    function closeModal(){ document.getElementById('playerFrame').src=''; document.getElementById('modal').classList.remove('open'); }

    // add/edit
    function openAdd(){ document.getElementById('addTitle').innerText='Adicionar Título'; document.getElementById('inTitle').value=''; document.getElementById('inImage').value=''; document.getElementById('inLink').value=''; document.getElementById('inCats').value=''; document.getElementById('inTags').value=''; document.getElementById('inDesc').value=''; document.getElementById('addModal').classList.add('open'); document.getElementById('addModal').id='addModal'; }
    function closeAdd(){ document.getElementById('addModal').classList.remove('open'); }
    function saveEntry(){ const t=document.getElementById('inTitle').value.trim(); if(!t){alert('Título é obrigatório');return} const e={ id:id(), title:t, img:document.getElementById('inImage').value||'https://via.placeholder.com/300x450?text=Sem+imagem', link:document.getElementById('inLink').value||'', cats:split(document.getElementById('inCats').value), tags:split(document.getElementById('inTags').value), desc:document.getElementById('inDesc').value||'', added:Date.now() }
      items.unshift(e); saveData(); applyFilters(); closeAdd(); }
    function split(s){ return s? s.split(',').map(x=>x.trim()).filter(x=>x):[] }

    function editEntry(id){ const it = items.find(x=>x.id===id); if(!it) return; document.getElementById('addTitle').innerText='Editar Título'; document.getElementById('inTitle').value=it.title; document.getElementById('inImage').value=it.img; document.getElementById('inLink').value=it.link; document.getElementById('inCats').value=(it.cats||[]).join(', '); document.getElementById('inTags').value=(it.tags||[]).join(', '); document.getElementById('inDesc').value=it.desc||''; document.getElementById('addModal').classList.add('open'); // overwrite save to update
      const saveBtn = document.querySelector('#addModal button[onclick^="saveEntry"]') || null; // ignore
      // override saveEntry temporarily for edit
      window.saveEntry = function(){ if(!document.getElementById('inTitle').value.trim()){alert('Título obrigatório');return} it.title=document.getElementById('inTitle').value; it.img=document.getElementById('inImage').value||it.img; it.link=document.getElementById('inLink').value||it.link; it.cats=split(document.getElementById('inCats').value); it.tags=split(document.getElementById('inTags').value); it.desc=document.getElementById('inDesc').value; saveData(); applyFilters(); closeAdd(); // restore
        window.saveEntry = saveEntry_original; } }

    // store original saved function
    const saveEntry_original = window.saveEntry || function(){ /* placeholder, overwritten later */ };

    function removeEntry(id){ if(!confirm('Remover este título?')) return; items = items.filter(x=>x.id!==id); saveData(); applyFilters(); }

    // favorites (simple)
    function toggleFavorite(){ if(!current) return; current.fav = !current.fav; saveData(); applyFilters(); }

    // reset sample
    function resetSample(){ if(!confirm('Resetar para amostra inicial? Perderá dados locais.')) return; localStorage.removeItem(KEY); items=loadData(); applyFilters(); }

    // small helpers
    function openAddWith(data){ openAdd(); document.getElementById('inTitle').value=data.title||''; }

    // initial
    document.addEventListener('DOMContentLoaded',()=>{ render(); applyFilters(); });
  </script>
</body>
</html>
