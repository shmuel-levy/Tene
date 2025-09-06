# Tene 🍇🥒🍎
**Tene** ("תֵּנֶה" – סל בעברית) הוא מרקטפלייס דיגיטלי לחיבור ישיר בין חקלאים לצרכנים.  
המטרה: לאפשר לחקלאים בבקעת הירדן (ובהמשך בכל הארץ) למכור ישירות את התוצרת הטרייה שלהם ללקוחות פרטיים ועסקיים – בלי מתווכים, עם שקיפות מלאה, במחיר הוגן לשני הצדדים.  

---

## 🚀 חזון
- לחזק את הכלכלה המקומית והחקלאים הישראלים.  
- לספק ללקוחות מוצרים טריים, איכותיים וזולים יותר.  
- ליצור חוויית קניה אנושית וחמה – לא רק שוק, אלא קהילה.  

---

## 🎯 MVP – מה ייכנס לגרסה הראשונה
- עמוד עסק לכל חקלאי (תמונה, סיפור אישי, מוצרים זמינים).  
- קטלוג מוצרים עם חיפוש וסינון.  
- סל קניות אחד, גם אם המוצרים מגיעים מכמה חקלאים.  
- Checkout ותשלום (אשראי + Bit/PayBox).  
- עדכון חקלאים על הזמנות דרך WhatsApp/SMS.  
- נקודות איסוף (Pickup Points) – בשלב ראשון, בלי משלוחים עד הבית.  

---

## 🛠️ טכנולוגיות
- **Frontend**: React / Next.js (או React Native למובייל).  
- **Backend**: NestJS (Node.js).  
- **Database**: PostgreSQL.  
- **Notifications**: WhatsApp/SMS integration.  
- **Payments**: Pelecard / Tranzila + Bit/PayBox.  

---

## 🗂️ מבנה עבודה (Git & Commits)
- `main` → גרסת production.  
- `dev` → פיתוח מתמשך.  
- `feature/<name>` → לכל פיצ'ר / Issue חדש.  

**קומיטים לפי Conventional Commits**:  
- `feat:` – פיצ’ר חדש.  
- `fix:` – תיקון באג.  
- `refactor:` – שכתוב קוד.  
- `chore:` – עבודות תחזוקה.  
- `test:` – בדיקות.  

---

## 📅 Roadmap ראשוני
### Sprint 0 – Setup
- יצירת ריפו `tene`  
- קבצי בסיס: `README.md`, `CHANGELOG.md`, `.gitignore`, `.env.example`

### Sprint 1 – Backend בסיסי
- Skeleton של NestJS + חיבור ל-DB (Postgres)  
- יצירת Entities: Farmers, Products, Orders, OrderItems, Users, PickupPoints  

### Sprint 2 – Frontend Skeleton + Auth
- אפליקציה ב-Next.js/React Native  
- מסכים: התחברות/הרשמה, דף בית, דף חקלאי  

### Sprint 3 – קטלוג, סל קניות, Checkout
- קטלוג מוצרים עם חיפוש  
- דף מוצר + הוספה לעגלה  
- Checkout בסיסי  

### Sprint 4 – תשלום + התראות
- אינטגרציית תשלום אמיתית (Sandbox)  
- שליחת הודעות WhatsApp/SMS לחקלאים  

### Sprint 5 – לוגיסטיקה
- נקודות איסוף מוגדרות  
- Dashboard לניהול הזמנות ומשלוחים  

### Sprint 6 – Polish + Landing Page
- בדיקות (Unit + E2E)  
- CI/CD עם GitHub Actions  
- דף נחיתה לגיוס חקלאים לפיילוט  

---

## 📜 CHANGELOG
[ראו CHANGELOG.md](./CHANGELOG.md)  

---

## 🧑‍💻 איך להריץ לוקאלי
```bash
# Clone repo
git clone https://github.com/<your-username>/tene.git
cd tene

# Install dependencies
npm install

# Env setup
cp .env.example .env

# Run backend
cd backend
npm run start:dev

# Run frontend
cd frontend
npm run dev
