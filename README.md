<!doctype html>
<html lang="ar">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>SAM STORE — صفحة المنتجات</title>
  <style>
    :root{
      --bg:#f5f6f8; --card:#ffffff; --accent:#1f2937; --muted:#6b7280;
      --primary:#0b74de;
    }
    *{box-sizing:border-box}
    body{
      margin:0;font-family:Inter, "Segoe UI", Roboto, "Helvetica Neue", Arial;
      background:var(--bg); color:var(--accent); -webkit-font-smoothing:antialiased;
    }

    header{
      display:flex;align-items:center;gap:12px;padding:18px 20px;
      background:linear-gradient(90deg,#ffffff,#f7fbff);
      border-bottom:1px solid rgba(0,0,0,0.06);
    }
    .logo{
      display:flex;align-items:center;gap:12px;
    }
    .logo img{height:44px;width:44px;object-fit:contain;border-radius:6px}
    .store-name{font-weight:700;font-size:18px}
    .top-actions{margin-left:auto;display:flex;gap:8px;align-items:center}
    .btn{background:var(--primary);color:#fff;padding:10px 14px;border-radius:8px;border:0;cursor:pointer;font-weight:600}
    .btn.ghost{background:transparent;color:var(--primary);border:1px solid rgba(11,116,222,0.18)}
    .container{max-width:1100px;margin:20px auto;padding:0 16px}

    .controls{display:flex;flex-wrap:wrap;gap:12px;margin-bottom:16px;align-items:center}
    .search{flex:1;min-width:180px}
    input[type="text"], input[type="number"], select, textarea{
      width:100%;padding:10px;border-radius:8px;border:1px solid rgba(0,0,0,0.08);
      background:white;font-size:14px;
    }

    .grid{
      display:grid;grid-template-columns:repeat(auto-fill,minmax(220px,1fr));gap:14px;
    }

    .card{
      background:var(--card);border-radius:10px;padding:12px;box-shadow:0 6px 18px rgba(16,24,40,0.04);
      display:flex;flex-direction:column;gap:10px;
    }
    .thumb{height:160px;border-radius:8px;background:#f0f2f5;display:flex;align-items:center;justify-content:center;overflow:hidden}
    .thumb img{width:100%;height:100%;object-fit:cover}

    .title{font-weight:700;font-size:15px}
    .price{color:var(--primary);font-weight:800}
    .meta{display:flex;justify-content:space-between;align-items:center;gap:8px}
    .small{font-size:13px;color:var(--muted)}

    .card-actions{display:flex;gap:8px;margin-top:auto}
    .small-btn{padding:8px 10px;border-radius:8px;border:1px solid rgba(0,0,0,0.06);background:transparent;cursor:pointer;font-size:13px}

    /* form */
    .form-panel{background:linear-gradient(180deg,#ffffff,#fbfeff);padding:14px;border-radius:10px;border:1px solid rgba(0,0,0,0.04)}
    .cols{display:grid;grid-template-columns:1fr 260px;gap:12px}
    .field{margin-bottom:8px}

    /* modal */
    .modal-back{position:fixed;inset:0;background:rgba(2,6,23,0.5);display:none;align-items:center;justify-content:center;padding:20px}
    .modal{background:white;border-radius:10px;max-width:800px;width:100%;padding:18px;box-shadow:0 20px 60px rgba(2,6,23,0.35)}
    .modal.show{display:block}

    /* responsive */
    @media (max-width:880px){
      .cols{grid-template-columns:1fr}
      .logo .store-name{display:none}
      .thumb{height:140px}
    }
  </style>
</head>
<body>
  <header>
    <div class="logo">
      <img id="storeLogo" src="data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg' width='64' height='64'><rect width='100%' height='100%' fill='%230b74de'/><text x='50%' y='55%' font-size='28' text-anchor='middle' fill='white' font-family='Arial' font-weight='700'>SS</text></svg>" alt="logo">
      <div>
        <div class="store-name" id="storeName">SAM STORE</div>
        <div class="small" style="font-size:12px">صفحة عرض المنتجات جاهزة للنشر</div>
      </div>
    </div>

    <div class="top-actions">
      <button class="btn" id="openAdd">أضف منتج</button>
      <button class="btn ghost" id="resetData">إعادة تعيين</button>
    </div>
  </header>

  <main class="container">
    <section class="controls">
      <input class="search" id="q" type="text" placeholder="ابحث باسم المنتج أو الوصف..." />
      <select id="cat">
        <option value="">جميع الأقسام</option>
      </select>
      <select id="sort">
        <option value="new">الأحدث</option>
        <option value="price-asc">السعر (تصاعدي)</option>
        <option value="price-desc">السعر (تنازلي)</option>
      </select>
      <button class="btn ghost" id="clearFilter">مسح الفلاتر</button>
    </section>

    <section style="display:grid;gap:12px">
      <div class="form-panel" id="addPanel" style="display:none">
        <div style="display:flex;justify-content:space-between;align-items:center">
          <strong>نموذج إضافة / تحرير منتج</strong>
          <button class="small-btn" id="closeAdd">إغلاق</button>
        </div>
        <div class="cols" style="margin-top:12px">
          <div>
            <div class="field">
              <label>اسم المنتج</label>
              <input id="pName" type="text" placeholder="مثال: قميص رجالي" />
            </div>
            <div class="field">
              <label>السعر (USD)</label>
              <input id="pPrice" type="number" min="0" placeholder="مثال: 29.99" />
            </div>
            <div class="field">
              <label>الفئة</label>
              <input id="pCat" type="text" placeholder="مثال: ملابس" />
            </div>
            <div class="field">
              <label>وصف مختصر</label>
              <textarea id="pDesc" rows="4" placeholder="وصف المنتج"></textarea>
            </div>
            <div style="display:flex;gap:8px">
              <button class="btn" id="saveProduct">حفظ المنتج</button>
              <button class="btn ghost" id="resetForm">تفريغ الحقول</button>
            </div>
          </div>

          <div>
            <div class="field">
              <label>صورة المنتج (رفع أو رابط)</label>
              <input id="pImageURL" type="text" placeholder="أدخل رابط صورة أو ارفع صورة بالأسفل" />
            </div>
            <div class="field">
              <label>رفع صورة من الجهاز</label>
              <input id="pImageFile" type="file" accept="image/*" />
            </div>
            <div class="field">
              <label>معاينة الصورة</label>
              <div class="thumb" id="preview" style="height:220px">
                <span class="small">لا توجد صورة</span>
              </div>
            </div>
          </div>
        </div>
      </div>

      <div class="grid" id="productsGrid">
        <!-- بطاقات المنتجات تظهر هنا -->
      </div>
    </section>
  </main>

  <!-- مودال تفاصيل المنتج -->
  <div class="modal-back" id="modalBack">
    <div class="modal" id="productModal">
      <div style="display:flex;gap:12px;align-items:center">
        <div style="flex:1">
          <div style="display:flex;gap:12px;align-items:center">
            <div style="width:120px;height:120px;border-radius:8px;overflow:hidden;background:#f3f5f7" id="modalThumb"><img style="width:100%;height:100%;object-fit:cover" id="modalImg" src="" alt=""></div>
            <div>
              <h2 id="modalTitle" style="margin:0"></h2>
              <div class="price" id="modalPrice"></div>
              <div class="small" id="modalCat"></div>
            </div>
          </div>
          <p id="modalDesc" style="margin-top:12px;color:var(--muted)"></p>
        </div>
        <div style="display:flex;flex-direction:column;gap:8px">
          <button class="btn" id="modalEdit">تعديل</button>
          <button class="btn ghost" id="modalClose">إغلاق</button>
        </div>
      </div>
    </div>
  </div>

  <script>
    // --- بيانات تجريبية افتراضية (يمكن حذفها لاحقاً) ---
    const SAMPLE = [
      {id: genId(), name: "قميص رجالي أنيق", price: 29.99, cat: "ملابس", desc: "قماش ناعم، مقاسات متعددة.", img: "https://images.unsplash.com/photo-1520975911574-2d4a6248b6c6?q=80&w=1200&auto=format&fit=crop&ixlib=rb-4.0.3&s=0a1a2b" },
      {id: genId(), name: "عطر فواح", price: 49.5, cat: "عطور", desc: "رائحة تدوم طويلاً.", img: "https://images.unsplash.com/photo-1600180758890-9b3f5c6f4b3a?q=80&w=1200&auto=format&fit=crop&ixlib=rb-4.0.3&s=1e2f3a" },
      {id: genId(), name: "محفظة جلدية", price: 19.0, cat: "اكسسوارات", desc: "جلد طبيعي مع مساحة متعددة.", img: "https://images.unsplash.com/photo-1542291026-7eec264c27ff?q=80&w=1200&auto=format&fit=crop&ixlib=rb-4.0.3&s=7d7c8e" }
    ];

    // --- عناصر DOM ---
    const productsGrid = document.getElementById('productsGrid');
    const addPanel = document.getElementById('addPanel');
    const openAdd = document.getElementById('openAdd');
    const closeAdd = document.getElementById('closeAdd');
    const saveProduct = document.getElementById('saveProduct');
    const resetForm = document.getElementById('resetForm');
    const pName = document.getElementById('pName');
    const pPrice = document.getElementById('pPrice');
    const pCat = document.getElementById('pCat');
    const pDesc = document.getElementById('pDesc');
    const pImageURL = document.getElementById('pImageURL');
    const pImageFile = document.getElementById('pImageFile');
    const preview = document.getElementById('preview');
    const q = document.getElementById('q');
    const cat = document.getElementById('cat');
    const sort = document.getElementById('sort');
    const clearFilter = document.getElementById('clearFilter');
    const resetData = document.getElementById('resetData');

    const modalBack = document.getElementById('modalBack');
    const modalTitle = document.getElementById('modalTitle');
    const modalDesc = document.getElementById('modalDesc');
    const modalImg = document.getElementById('modalImg');
    const modalPrice = document.getElementById('modalPrice');
    const modalCat = document.getElementById('modalCat');
    const modalClose = document.getElementById('modalClose');
    const modalEdit = document.getElementById('modalEdit');

    // --- حالة ---
    let products = loadProducts();
    let editingId = null;

    // --- تهيئة ---
    render();
    populateCategories();

    // --- أحداث الواجهة ---
    openAdd.addEventListener('click', ()=> { addPanel.style.display='block'; window.scrollTo({top:0,behavior:"smooth"}); });
    closeAdd.addEventListener('click', ()=> { addPanel.style.display='none'; clearForm(); });
    resetForm.addEventListener('click', clearForm);
    saveProduct.addEventListener('click', onSaveProduct);
    pImageURL.addEventListener('change', ()=> previewImageFromURL(pImageURL.value));
    pImageFile.addEventListener('change', onFileSelect);
    q.addEventListener('input', render);
    cat.addEventListener('change', render);
    sort.addEventListener('change', render);
    clearFilter.addEventListener('click', ()=>{ q.value=''; cat.value=''; sort.value='new'; render(); });
    resetData.addEventListener('click', ()=>{ if(confirm('هل تريد إزالة كل المنتجات وإعادة البيانات الافتراضية؟')){ products=SAMPLE.slice(); saveProducts(); render(); populateCategories(); }});

    modalClose.addEventListener('click', ()=> modalBack.style.display='none');
    modalBack.addEventListener('click', (e)=> { if(e.target===modalBack) modalBack.style.display='none'; });

    modalEdit.addEventListener('click', ()=> {
      if(editingId){
        const p = products.find(x=>x.id===editingId);
        if(p){ // املأ النموذج بالقيم واظهره
          pName.value = p.name; pPrice.value = p.price; pCat.value = p.cat; pDesc.value = p.desc; pImageURL.value = p.img; previewImageFromURL(p.img);
          addPanel.style.display='block'; modalBack.style.display='none'; scrollTo({top:0,behavior:'smooth'});
        }
      }
    });

    // --- دوال مساعدة ---
    function genId(){ return 'p_' + Math.random().toString(36).slice(2,9); }

    function loadProducts(){
      try{
        const raw = localStorage.getItem('products_v1');
        if(raw) return JSON.parse(raw);
      }catch(e){}
      // لأول مرة، استخدم عينات صغيرة (SAMPLE) ثم خزنها
      localStorage.setItem('products_v1', JSON.stringify(SAMPLE));
      return SAMPLE.slice();
    }
    function saveProducts(){
      localStorage.setItem('products_v1', JSON.stringify(products));
    }

    function render(){
      productsGrid.innerHTML = '';
      const qv = q.value.trim().toLowerCase();
      const catv = cat.value;
      let list = products.slice();

      // فلترة
      if(qv) list = list.filter(p => (p.name + ' ' + (p.desc||'')).toLowerCase().includes(qv));
      if(catv) list = list.filter(p => p.cat === catv);

      // ترتيب
      const sortv = sort.value;
      if(sortv === 'price-asc') list.sort((a,b)=> a.price - b.price);
      else if(sortv === 'price-desc') list.sort((a,b)=> b.price - a.price);
      else list.sort((a,b)=> 0); // افتراضي: نعرض كما هو (يمكن تعديل لعرض الأحدث)

      // عرض
      if(list.length === 0){
        productsGrid.innerHTML = '<div style="grid-column:1/-1;padding:28px;background:white;border-radius:10px;text-align:center;color:var(--muted)">لا توجد منتجات مطابقة.</div>';
        return;
      }

      for(const p of list){
        const card = document.createElement('div'); card.className='card';
        card.innerHTML = `
          <div class="thumb" onclick="openModal('${p.id}')">
            <img src="${escapeHtml(p.img || '')}" alt="${escapeHtml(p.name)}" onerror="this.src='data:image/svg+xml;utf8,<svg xmlns=\\'http://www.w3.org/2000/svg\\' width=600 height=400><rect fill=\\'%23f3f4f6\\' width=100% height=100%/><text x=50% y=50% fill=\\'%23999\\' font-size=18 text-anchor=middle font-family=Arial dy=.3em>صورة غير متوفرة</text></svg>'">
          </div>
          <div>
            <div class="title">${escapeHtml(p.name)}</div>
            <div class="meta"><div class="small">${escapeHtml(p.cat || '')}</div><div class="price">${Number(p.price).toFixed(2)} $</div></div>
            <div class="small" style="margin-top:6px">${escapeHtml(p.desc || '').slice(0,80)}${(p.desc||'').length>80? '...':''}</div>
          </div>
          <div class="card-actions">
            <button class="small-btn" onclick="onEdit('${p.id}', event)">تعديل</button>
            <button class="small-btn" onclick="onDelete('${p.id}', event)">حذف</button>
            <button class="small-btn" onclick="openModal('${p.id}', event)">عرض</button>
          </div>
        `;
        productsGrid.appendChild(card);
      }
    }

    // تعرض قائمة الفئات في select
    function populateCategories(){
      const set = new Set(products.map(p=>p.cat).filter(Boolean));
      cat.innerHTML = '<option value="">جميع الأقسام</option>';
      for(const c of set){ const opt=document.createElement('option'); opt.value=c; opt.textContent=c; cat.appendChild(opt); }
    }

    // حفظ/إضافة منتج
    function onSaveProduct(){
      const name = pName.value.trim(); const price = parseFloat(pPrice.value || 0); const category = pCat.value.trim(); const desc = pDesc.value.trim();
      let img = (pImageURL.value || '').trim();
      if(!name){ alert('أدخل اسم المنتج'); return; }
      if(isNaN(price)){ alert('حدد سعر صالح'); return; }

      // إذا لم يكن هناك رابط وصورة مرفوعة، اترك صورة فارغة
      if(!img && preview.dataset.img) img = preview.dataset.img;

      if(editingId){
        // تحرير
        const idx = products.findIndex(x=>x.id===editingId);
        if(idx !== -1){
          products[idx] = { ...products[idx], name, price, cat:category, desc, img };
        }
        editingId = null;
      }else{
        // إضافة
        const newP = { id: genId(), name, price, cat: category, desc, img: img || '' };
        products.unshift(newP);
      }

      saveProducts();
      populateCategories();
      render();
      clearForm();
      addPanel.style.display='none';
    }

    function clearForm(){
      editingId = null;
      pName.value=''; pPrice.value=''; pCat.value=''; pDesc.value=''; pImageURL.value=''; pImageFile.value = '';
      preview.innerHTML = '<span class="small">لا توجد صورة</span>'; delete preview.dataset.img;
    }

    function previewImageFromURL(url){
      if(!url) return;
      const img = new Image();
      img.onload = ()=> {
        preview.innerHTML = ''; img.style.width='100%'; img.style.height='100%'; img.style.objectFit='cover';
        preview.appendChild(img); preview.dataset.img = url;
      };
      img.onerror = ()=> {
        preview.innerHTML = '<span class="small">تعذر تحميل الصورة من الرابط</span>'; delete preview.dataset.img;
      };
      img.src = url;
    }

    function onFileSelect(e){
      const file = e.target.files[0];
      if(!file) return;
      const reader = new FileReader();
      reader.onload = function(ev){
        const data = ev.target.result;
        preview.innerHTML = '';
        const img = document.createElement('img'); img.src = data; img.style.width='100%'; img.style.height='100%'; img.style.objectFit='cover';
        preview.appendChild(img); preview.dataset.img = data;
        pImageURL.value = ''; // فضّل ملف محلي على الرابط
      };
      reader.readAsDataURL(file);
    }

    // حذف وتعديل
    function onDelete(id, e){
      if(e) e.stopPropagation();
      if(!confirm('هل تريد حذف هذا المنتج؟')) return;
      products = products.filter(x=>x.id !== id);
      saveProducts();
      populateCategories();
      render();
    }

    function onEdit(id, e){
      if(e) e.stopPropagation();
      const p = products.find(x=>x.id===id);
      if(!p) return;
      editingId = id;
      pName.value = p.name; pPrice.value = p.price; pCat.value = p.cat; pDesc.value = p.desc; pImageURL.value = p.img;
      previewImageFromURL(p.img || '');
      addPanel.style.display='block';
      window.scrollTo({top:0,behavior:"smooth"});
    }

    // عرض داخل المودال
    window.openModal = function(id, e){
      if(e) e.stopPropagation();
      const p = products.find(x=>x.id===id); if(!p) return;
      editingId = id;
      modalTitle.textContent = p.name;
      modalDesc.textContent = p.desc || '';
      modalImg.src = p.img || '';
      modalPrice.textContent = Number(p.price).toFixed(2) + ' $';
      modalCat.textContent = p.cat || '';
      modalBack.style.display='flex';
    }

    // HTML escape (سلامة)
    function escapeHtml(s){ if(!s) return ''; return s.replace(/[&<>"']/g, function(m){ return {'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[m]; }); }

    // --- نهاية الكود ---
  </script>
</body>
</html>
