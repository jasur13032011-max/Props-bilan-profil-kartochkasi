# Props-bilan-profil-kartochkasi
Mana React komponentlari va ularni App komponentida qanday ishlatish bo'yicha to'liq kod namunalari.

Bu yerda keltirilgan barcha komponentlar React loyihangizda toza va qayta ishlatiladigan (reusable) tuzilmani hosil qiladi.

1. Komponentlar Kodlari
Layout.jsx (children prop bilan)
Bu komponent sahifaning umumiy ko'rinishini (masalan, chekka joylar va markazlashtirish) boshqaradi.

JavaScript
import React from 'react';

export default function Layout({ children }) {
  return (
    <div style={{
      maxWidth: '1200px',
      margin: '0 auto',
      padding: '20px',
      fontFamily: 'sans-serif',
      backgroundColor: '#f5f5f5',
      minHeight: '100vh'
    }}>
      <header style={{ marginBottom: '30px', textAlign: 'center' }}>
        <h2>Mening React Loyiham</h2>
      </header>
      <main>{children}</main>
    </div>
  );
}
Card.jsx (Default props bilan)
rang propsiga qiymat berilmasa, u avtomatik ravishda 'kok' (ko'k) rangni oladi.

JavaScript
import React from 'react';

export default function Card({ sarlavha, matn, rang = 'kok' }) {
  // Ranglar palitrasi
  const ranglar = {
    kok: '#3b82f6',
    yashil: '#10b981',
    qizil: '#ef4444',
    sariq: '#f59e0b'
  };

  const tanlanganRang = ranglar[rang] || ranglar.kok;

  return (
    <div style={{
      border: `2px solid ${tanlanganRang}`,
      borderRadius: '8px',
      padding: '20px',
      margin: '10px',
      backgroundColor: '#fff',
      boxShadow: '0 4px 6px rgba(0,0,0,0.1)',
      flex: '1 1 250px'
    }}>
      <h3 style={{ color: tanlanganRang, marginTop: 0 }}>{sarlavha}</h3>
      <p style={{ color: '#555' }}>{matn}</p>
    </div>
  );
}
Tugma.jsx (Funksiya prop bilan)
JavaScript
import React from 'react';

export default function Tugma({ label, onClick }) {
  return (
    <button 
      onClick={onClick}
      style={{
        padding: '10px 20px',
        backgroundColor: '#4f46e5',
        color: 'white',
        border: 'none',
        borderRadius: '5px',
        cursor: 'pointer',
        fontSize: '16px',
        margin: '10px 0'
      }}
    >
      {label}
    </button>
  );
}
Input.jsx (Rest props bilan)
...rest orqali placeholder, type, value kabi istalgan qo'shimcha input atributlarini qabul qiladi.

JavaScript
import React from 'react';

export default function Input({ label, ...rest }) {
  return (
    <div style={{ marginBottom: '15px', display: 'flex', flexDirection: 'column', maxWidth: '300px' }}>
      <label style={{ marginBottom: '5px', fontWeight: 'bold' }}>{label}</label>
      <input 
        style={{
          padding: '8px',
          borderRadius: '4px',
          border: '1px solid #ccc',
          fontSize: '14px'
        }}
        {...rest} 
      />
    </div>
  );
}
2. App.jsx ichida komponentlarni birlashtirish
Barcha yaratilgan komponentlarni App ichida ishlatamiz. Card komponentidan 4 ta har xil holatda foydalanilgan.

JavaScript
import React from 'react';
import Layout from './Layout';
import Card from './Card';
import Tugma from './Tugma';
import Input from './Input';

export default function App() {
  const xabarBer = () => {
    alert("Tugma muvaffaqiyatli bosildi!");
  };

  return (
    <Layout>
      {/* Input va Tugma bo'limi */}
      <section style={{ backgroundColor: '#fff', padding: '20px', borderRadius: '8px', marginBottom: '30px' }}>
        <h3>Forma elementlari wrapperlari</h3>
        <Input label="Foydalanuvchi nomi" type="text" placeholder="Ismingizni kiriting..." />
        <Input label="Parol" type="password" placeholder="Min 6 ta belgi" />
        <Tugma label="Yuborish" onClick={xabarBer} />
      </section>

      {/* Turli xil Card-lar joylashgan bo'lim */}
      <h3>Bizning Kartalar (Card)</h3>
      <div style={{ display: 'flex', flexWrap: 'wrap', gap: '15px' }}>
        
        {/* Default rangli Card (ko'k bo'ladi) */}
        <Card 
          sarlavha="Standart Karta" 
          matn="Bu kartaga rang berilmadi, shuning uchun default holatda ko'k rangda chiqdi." 
        />

        {/* Yashil rangli Card */}
        <Card 
          sarlavha="Muvaffaqiyat" 
          matn="Amaliyot muvaffaqiyatli yakunlandi. Yashil rangli karta ko'rinishi." 
          rang="yashil" 
        />

        {/* Qizil rangli Card */}
        <Card 
          sarlavha="Xatolik!" 
          matn="Tizimda kutilmagan xatolik yuz berdi. Iltimos qayta urinib ko'ring." 
          rang="qizil" 
        />

        {/* Sariq rangli Card */}
        <Card 
          sarlavha="Ogohlantirish" 
          matn="Diqqat qiling, parolingiz muddati yaqin orada tugaydi." 
          rang="sariq" 
        />

      </div>
    </Layout>
  );
}
3. Ekran ko'rinishi (Screenshot o'rniga vizual struktura)
Kod brauzerda ishga tushganda sahifa taxminan quyidagicha ko'rinishga ega bo'ladi:

Plaintext
+-------------------------------------------------------------------------+
|                          Mening React Loyiham                           |
+-------------------------------------------------------------------------+
|                                                                         |
|  [ Forma elementlari wrapperlari ]                                      |
|  Foydalanuvchi nomi                                                     |
|  [ Ismingizni kiriting...       ]                                       |
|  Parol                                                                  |
|  [ ************ ]                                       |
|  [ Yuborish ]                                                           |
|                                                                         |
|-------------------------------------------------------------------------|
|  Bizning Kartalar (Card)                                                |
|                                                                         |
|  +-------------------+  +-------------------+  +-------------------+    |
|  | Standart Karta    |  | Muvaffaqiyat      |  | Xatolik!          |    |
|  | (Ko'k hoshiya)    |  | (Yashil hoshiya)  |  | (Qizil hoshiya)   |    |
|  | Bu kartaga rang   |  | Amaliyot muvaffaq |  | Tizimda kutilma   |    |
|  | berilmadi...      |  | iyatli yakunlandi |  | gan xatolik...    |    |
|  +-------------------+  +-------------------+  +-------------------+    |
|                                                                         |
+-------------------------------------------------------------------------+
