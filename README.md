# Happy-
<img src="https://upload.wikimedia.org/wikipedia/commons/1/1d/Microscope_icon.svg" class="instrument" alt="Микроскоп">
    <img src="https://upload.wikimedia.org/wikipedia/commons/4/44/Test-tube_icon.svg" class="instrument" alt="Пробирка">
  </div>
</header>

<section id="about" class="card">
<h2>О Ольге Анатольевне</h2>
<p>Стаж работы: <strong>более 22 лет</strong></p>
<p>Высшее образование: <strong>специалист, магистратура</strong></p>
<p>Московский ордена Трудового Красного Знамени областной педагогический институт им. Н.К. Крупской</p>
<p>Направление подготовки — Физика, квалификация — учитель физики</p>
</section>

<section id="teacher" class="card">
<h2>Наш любимый учитель</h2>
<p>Нас собрали с разных классов, но по итогу мы стали дружной семьёй, без Ольги Анатольевны этого бы не было, она наш проводник не только к знаниям, но и к взаимопониманию.</p>
</section>

<section id="wishes" class="card wishes">
<h2>Пожелания Ольге Анатольевне</h2>
<form id="wishForm">
<input type="text" id="name" placeholder="Ваше имя (или никнейм)">
<input type="text" id="subject" placeholder="Заголовок (необязательно)">
<textarea id="message" placeholder="Ваше пожелание" required></textarea>
<button type="submit">Отправить</button>
<button type="button" id="clearAll">Очистить все пожелания</button>
</form>
<div class="list" id="wishesList"></div>
</section>

<footer>С любовью, от всего 10А ❤️</footer>

<script type="module">
import { initializeApp } from "https://www.gstatic.com/firebasejs/11.0.1/firebase-app.js";
import { getFirestore, collection, addDoc, getDocs, orderBy, query, serverTimestamp, deleteDoc, doc } from "https://www.gstatic.com/firebasejs/11.0.1/firebase-firestore.js";

const firebaseConfig = {
  apiKey: "AIzaSyAgr7Ftr60g3v2yKtsVOaMKaW5BFHVhp-0",
  authDomain: "pozdravlenie-60d26.firebaseapp.com",
  projectId: "pozdravlenie-60d26",
  storageBucket: "pozdravlenie-60d26.firebasestorage.app",
  messagingSenderId: "418469964073",
  appId: "1:418469964073:web:7192c4fc1929edd351af38"
};

const app = initializeApp(firebaseConfig);
const db = getFirestore(app);
const wishesRef = collection(db, "wishes");

const form = document.getElementById('wishForm');
const listEl = document.getElementById('wishesList');
const clearBtn = document.getElementById('clearAll');

async function renderWishes(){
  listEl.innerHTML = '<div class="muted">Загружается...</div>';
  const q = query(wishesRef, orderBy('ts','desc'));
  const snap = await getDocs(q);
  listEl.innerHTML = '';
  if(snap.empty){listEl.innerHTML='<div class="muted">Пока нет пожеланий — будьте первыми!</div>';return;}
  snap.forEach(d=>{
    const w=d.data();
    const div=document.createElement('div');
    div.innerHTML=<div><strong>${w.name||'Аноним'}</strong> — ${w.subject||''} <small>${w.ts?.toDate().toLocaleString('ru-RU')}</small></div><div>${w.message}</div>;
    listEl.appendChild(div);
  });
}

form.addEventListener('submit', async e=>{
  e.preventDefault();
  const name = document.getElementById('name').value.trim();
  const subject = document.getElementById('subject').value.trim();
  const message = document.getElementById('message').value.trim();
  if(!message){alert('Введите пожелание');return;}
  await addDoc(wishesRef,{name,subject,message,ts:serverTimestamp()});
  form.reset();
  renderWishes();
});

clearBtn.addEventListener('click', async ()=>{
  if(confirm('Вы уверены, что хотите удалить все пожелания?')){
    const snap = await getDocs(wishesRef);
    snap.forEach(async d => await deleteDoc(doc(db,'wishes',d.id)));
    renderWishes();
  }
});

renderWishes();

const sections = document.querySelectorAll('section');
window.addEventListener('scroll', ()=>{
  const triggerBottom = window.innerHeight * 0.85;
  sections.forEach(sec => { if(sec.getBoundingClientRect().top < triggerBottom){ sec.classList.add('visible'); } });
});
</script>
</body>
</html>
