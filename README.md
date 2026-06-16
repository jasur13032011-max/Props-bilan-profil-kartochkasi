# Props-bilan-profil-kartochkasi
Mana siz so'ragan barcha React state amaliyotlari, patternlar va ko'p uchraydigan xatolikning tushuntirishi.

1. Komponentlar Amaliyoti
Counter.jsx (Functional Update bilan)
Bu yerda oddiy oshirish o'rniga setSon(prev => prev + 1) functional update usulidan foydalanilgan. Bu usul asinxron amallarda yoki ketma-ket bir nechta yangilanishda doimo eng oxirgi va to'g'ri state qiymati bilan ishlashni ta'minlaydi.

JavaScript
import React, { useState } from 'react';

export default function Counter() {
  const [son, setSon] = useState(0);

  return (
    <div style={{ padding: '20px', border: '1px solid #ccc', borderRadius: '8px', margin: '10px' }}>
      <h3>1. Counter: {son}</h3>
      {/* Functional update misollari */}
      <button onClick={() => setSon(s => s + 1)}>+</button>
      <button onClick={() => setSon(s => s - 1)} style={{ margin: '0 10px' }}>-</button>
      <button onClick={() => setSon(0)}>Reset</button>
    </div>
  );
}
DarkModeSwitch.jsx (useToggle Pattern)
Boolean qiymatni (true/false) teskarisiga o'zgartirish (toggle) patterni. Bunda ham functional update (v => !v) ishlatish eng xavfsiz yo'ldir.

JavaScript
import React, { useState } from 'react';

export default function DarkModeSwitch() {
  const [isDark, setIsDark] = useState(false);

  const toggle = () => setIsDark(prev => !prev);

  return (
    <div style={{ 
      padding: '20px', 
      backgroundColor: isDark ? '#333' : '#fff', 
      color: isDark ? '#fff' : '#333',
      border: '1px solid #ccc', 
      borderRadius: '8px',
      margin: '10px' 
    }}>
      <h3>2. Dark Mode Switch</h3>
      <p>Hozirgi rejim: {isDark ? 'Tungi' : 'Kunduzgi'}</p>
      <button onClick={toggle}>Rejimni o'zgartirish</button>
    </div>
  );
}
SalomLogin.jsx (Controlled Input)
Input qiymati React state-iga bog'lab qo'yiladi (value={ism}). Inputga yozilgan har bir belgi onChange orqali state-ni yangilaydi va UI-da aks etadi.

JavaScript
import React, { useState } from 'react';

export default function SalomLogin() {
  const [ism, setIsm] = useState('');

  return (
    <div style={{ padding: '20px', border: '1px solid #ccc', borderRadius: '8px', margin: '10px' }}>
      <h3>3. Salom Login (Controlled Input)</h3>
      <input 
        type="text" 
        value={ism} 
        onChange={(e) => setIsm(e.target.value)} 
        placeholder="Ismingizni kiriting"
      />
      {ism && <h4>Salom, {ism}!</h4>}
    </div>
  );
}
TodoOddiy.jsx (Array State)
Massivga yangi element qo'shishda massivni to'g'ridan-to'g'ri push qilib bo'lmaydi. Buning o'rniga spread (...) operatori yordamida yangi massiv yaratiladi.

JavaScript
import React, { useState } from 'react';

export default function TodoOddiy() {
  const [todos, setTodos] = useState([]);
  const [input, setInput] = useState('');

  const qo'shish = () => {
    if (input.trim() === '') return;
    // Eski massiv elementlarini yoyib (...), oxiriga yangisini qo'shamiz
    setTodos([...todos, input]);
    setInput(''); // Inputni tozalash
  };

  return (
    <div style={{ padding: '20px', border: '1px solid #ccc', borderRadius: '8px', margin: '10px' }}>
      <h3>4. Oddiy Todo (Array State)</h3>
      <input value={input} onChange={(e) => setInput(e.target.value)} placeholder="Yangi vazifa..." />
      <button onClick={qo'shish} style={{ marginLeft: '10px' }}>Qo'shish</button>
      
      <ul>
        {todos.map((todo, index) => (
          <li key={index}>{todo}</li>
        ))}
      </ul>
    </div>
  );
}
2. Object State-ni Spread bilan yangilash misoli
React-da object state-ni yangilayotganda, o'zgarmagan kalitlarni (property) saqlab qolish uchun ... (spread) operatoridan foydalanish shart. Aks holda, yozilmagan kalitlar o'chib ketadi.

JavaScript
const [user, setUser] = useState({ name: 'Ali', age: 20, City: 'Toshkent' });

// Faqat yoshni yangilash, ism va shaharni saqlab qolish:
setUser(prevUser => ({
  ...prevUser, // eski name va city shu yerga ko'chadi
  age: 21      // faqat age yangilanadi
}));
3. Ataylab xato: onClick={setSon(son + 1)} va uning sababi
Yangi o'rganuvchilar ko'p yo'l qo'yadigan xatolardan biri tugmaga hodisani bunday biriktirishdir:

JavaScript
// XATO KOD! (Infinite Loop - Cheksiz siklga olib keladi)
<button onClick={setSon(son + 1)}>Oshirish</button>
Nima uchun bu xato va nima sodir bo'ladi?
Darhol ishga tushish (Immediate Execution): JavaScript qoidasiga ko'ra, qavslar () funksiyani darhol chaqirishni anglatadi. Komponent ilk bor render bo'layotganda, React onClick ichidagi setSon(son + 1) ni ko'radi va tugma bosilishini kutmasdan, funksiyani o'sha zahoti ishga tushirib yuboradi.

Cheksiz sikl (Infinite Loop): * Komponent render bo'ldi -> setSon darhol bajariildi -> State o'zgardi.

State o'zgargani uchun React komponentni qayta render qiladi.

Qayta renderda setSon yana darhol bajariladi -> State yana o'zgaradi -> Yana render...

Natijada brauzer qotib qoladi va konsolda "Too many re-renders. React limits the number of renders to prevent an infinite loop." xatoligi chiqadi.

To'g'ri yozilish usuli:
onClick ichiga funksiyaning bajarilgan natijasini emas, funksiyaning o'zini (g'oya sifatida) berish kerak. Buning uchun anonim arrow funksiyadan foydalaniladi:

JavaScript
// TO'G'RI KOD
<button onClick={() => setSon(son + 1)}>Oshirish</button>
Bu ko'rinishda setSon darhol ishlamaydi, balki "Tugma bosilgandagina mana shu ichkaridagi funksiyani ishga tushir" degan buyruqqa aylanadi.
