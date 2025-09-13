# 📚 SQL Giriş – Uygulamalı Proje (Kütüphane Envanteri)

## 🔹 Proje Hakkında
Bu proje, SQL’in temel sorgularını (`SELECT`, `WHERE`, `BETWEEN`, `IN`, `LIKE`, `ORDER BY`, `LIMIT/TOP`) öğrenmek ve uygulamak amacıyla hazırlanmıştır.  
Senaryo olarak **Kütüphane – Kitap Envanteri** seçilmiş ve tek tablo üzerinden çalışmalar yapılmıştır.

---

## 🔹 Tablo Yapısı
Tablo adı: **books**

| Alan Adı       | Veri Tipi   | Açıklama |
|----------------|-------------|----------|
| book_id        | INT (PK)    | Birincil anahtar, otomatik artan |
| title          | VARCHAR     | Kitap adı (NOT NULL) |
| author         | VARCHAR     | Yazar adı (NOT NULL) |
| genre          | VARCHAR     | Tür (örn: roman, bilim, tarih, çocuk, kişisel gelişim) |
| price          | DECIMAL     | Kitap fiyatı (0’dan küçük olamaz) |
| stock_qty      | INT         | Stok adedi (negatif olamaz) |
| published_year | INT         | Yayın yılı (1900–2025 arası) |
| added_at       | DATE        | Envantere eklenme tarihi |

---

## 🔹 Veri Seti
Tabloya **15 kitap** eklenmiştir.  
Örnek kitaplar:

- Kayıp Zamanın İzinde  
- Simyacı  
- Sapiens  
- İnce Memed  
- Körlük  
- Dune  
- Hayvan Çiftliği  
- 1984  
- Nutuk  
- Küçük Prens  
- Başlangıç  
- Atomik Alışkanlıklar  
- Zamanın Kısa Tarihi  
- Şeker Portakalı  
- Bir İdam Mahkûmunun Son Günü  

---

## 🔹 Görevler
Projede aşağıdaki SQL sorguları uygulanmıştır:

1. Tüm kitapların **title, author, price** alanlarını **fiyatı artan şekilde** listeleme.  
2. Türü **'roman'** olan kitapları **A→Z** sırayla gösterme.  
3. Fiyatı **80–120** arasındaki kitapları listeleme (`BETWEEN`).  
4. **Stok < 20** olan kitapları bulma.  
5. Başlığında **'zaman'** geçen kitapları (`LIKE`).  
6. Türü **'roman'** veya **'bilim'** olanları (`IN`).  
7. Yayın yılı **2000 ve sonrası** kitapları, **en yeni → eski** sırayla listeleme.  
8. **Son 10 gün** içinde eklenen kitapları bulma.  
9. **En pahalı 5 kitap** (fiyat azalan sırada).  
10. **Stok 30–60** arası olanları, **fiyat artan** şekilde sıralama.  

---

