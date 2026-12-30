# Aik-Din | Wife birthday book

Is ZIP mein sirf **Wife** ki website hai. Har website ke liye alag GitHub repository banayein. Main Admin ke **Receiver** page se doosri website select karke uski apni ZIP lein. GitHub par is ZIP ka Admin sirf isi book ko edit karta hai. Private Admin PIN common hai.

**Extract All** ke baad sab se bahar wali **`index.html`** kholein. Is mein download ke waqt ki saved book, intro aur reader shamil hain. Saath wale `docs/` aur `offline/` folders ko bhi rakhein. Editing sirf online hai. Nayi edits lene ke liye dobara ZIP download karein.

Agar `offline/online-media.txt` hai, usmein un video links ki list hai jinhein chalane ke liye internet chahiye. Sirf link hone ki wajah se TikTok jaise embedded players ki video file ZIP mein nahi aati.

**Private rakhein:** bahar wali `index.html` aur `offline/` mein personal content ho sakta hai. Inhein public repository mein upload na karein.

**GitHub ke liye sirf `docs/` folder upload karein.** GitHub Pages mein apni branch aur **`/docs`** select karein. `offline/` private rakhein. Naya backend, database, keys ya npm build ki zaroorat nahi.

**Live Admin ke liye internet zaroori hai.** GitHub Pages frontend host karta hai. `docs/site-config.js` pehle se **https://with-love-birthday-book-2vsl.arcada.app** ki API se connected hai. Login, content, countdown, Admin aur uploads ke liye yeh server aur iska Supabase database aur Storage chalte rehne chahiye.

**Dono sites ek hi book hain.** Admin mein save karne par original website aur GitHub Pages dono update honge. Content badalne ke liye ZIP dobara upload nahi karni. Design ya code ki nayi release ke liye fresh ZIP se public files update karein.

## 1. Windows par seedha kholein — local server nahi chahiye

1. **Admin → Publish & ZIP → Download ZIP** se nayi `with-love-birthday-book.zip` lein. Source code ya `dist` folder ki `index.html` offline reader nahi hai.
2. Windows mein ZIP par right-click → **Extract All…** → aik **naya, khaali folder** select karein. ZIP ke andar se file na chalayein. Purani export ke saath files mix na karein.
3. Extracted folder mein sab se bahar wali **`index.html`** Chrome ya Edge mein kholein. Is file mein book, script, styles aur fonts embedded hain. `docs/` mein artwork, films aur music hain aur `offline/` mein uploaded media hai. Sirf HTML copy na karein.
4. Doosri copy **`offline/index.html`** mein hai. JavaScript enabled hona chahiye. Browser ki security settings disable karne ki zaroorat nahi.

Local copy download ke waqt ki read-only book hai. Letters, illustrations, games, included videos aur music ke liye Node, npm, internet ya server nahi chahiye. Agar password on tha to wahi visitor code lagega. External video links, live updates, Admin login, changes save karna aur uploads ke liye internet aur online backend chahiye. Admin ke liye `https://with-love-birthday-book-2vsl.arcada.app/Admin` ya apni published site ka `Admin/` kholein.

## 2. GitHub Pages par publish karein

1. GitHub par repository banayein. GitHub Desktop mein **File → Clone repository** se uski local copy banayein.
2. ZIP se **poora `docs` folder** repository ke andar copy karein. Repository mein `docs/index.html`, `docs/Admin/index.html` aur `docs/Aik-Din/1/index.html` dikhne chahiye, `docs/docs/` nahi. `docs/` mein JS, CSS, fonts, art, films, MP3s, icons, manifests, `.nojekyll`, config aur API kit sab shamil hain. Naam aur uppercase/lowercase na badlein.
3. GitHub Desktop mein changed files check karein, summary likhein, **Commit** phir **Push origin** karein. Terminal ka alternative: `git add docs`, `git status`, `git commit -m "Publish Aik-Din"`, `git push`. **Bahar wali ZIP, `offline/`, `.env`, PINs ya keys upload na karein.** Git history mein purani files reh sakti hain.
4. Repository **Settings → Pages → Build and deployment → Deploy from a branch** mein apni branch (jaise `main`) aur folder **`/docs`** select karke **Save** karein. Deployment ke baad Pages ka HTTPS address kholein. Address mein `docs/` khud se na lagayein.
5. Agar pehle se **`/(root)`** se publish kar rahe hain, to `docs/` ke **andar ki saari files** seedha repository root mein rakhein aur `/(root)` hi select rehne dein. Dono tareeqe mix na karein. `docs/assets/book-api.zip` ko assets folder mein hi rehne dein; Admin ise agle export mein use karta hai.

## 3. Website aur Admin check karein

Pages ke diye huye address ke aakhir mein yeh paths lagayein. Agar address mein repository ka naam hai to use na hatayein.

- **`Aik-Din/1/`** — pehla page. Misal: `https://username.github.io/repo/Aik-Din/1/`. Doosre pages ke liye 1 ki jagah 2 se 24 tak ka number lagayein. Direct link aur refresh dono kaam karte hain.
- **`Admin/`** — misal: `https://username.github.io/repo/Admin/`. Wahi private 8-digit admin PIN use karein. Visitor ka 6-digit code alag hai. Is PIN ko kisi file, URL ya public repository mein na likhein. GitHub par editor session sirf khuli tab ki memory mein hai; reload, expiry ya sign out ke baad dobara sign in karein.
- **Check:** Admin mein Book settings aur Photo library khol kar dekhein. View book se reader kholein. Save ki hui changes doosri tab mein focus karne ya refresh karne par nazar aayengi. Access dekhne ke liye private browser window mein reader kholein.
- **Custom domain:** Agar `CNAME` include kiya hai to usi hostname ko Pages settings mein set aur verify karein. Domain provider par Pages ke dikhaye DNS records lagayein aur HTTPS enable karein. Custom domain use nahi karna to `CNAME` hata dein. Backend address ko Pages address se replace na karein.

### Google indexing

Sirf public website index ho sakti hai. **Password → Visitor login** off karne par koi bhi book parh sakta hai. Public export mein har chapter ka apna title, description aur canonical link hai. **Publish & ZIP** mein apna GitHub Pages URL (repository ka naam bhi shamil karein) ya custom domain likhein to `docs/sitemap.xml` bhi banegi. Address abhi nahi pata to baad mein sahi address ke saath nayi ZIP le kar `docs/` update karein. Har website ki apni property Google Search Console mein verify kar ke us ke published address ke aakhir mein `sitemap.xml` submit karein. Google indexing ki guarantee nahi hai. Login setting ya domain badlein to public files dobara export aur publish karein; private copy publish na karein.

### AI crawlers aur tasveerein

Public ZIP ki `docs/llms.txt` mein sirf isi book ke 24 chapters aur tasveeron ke links hain. Har link par server pehle check karta hai ke book public hai. **Visitor login** on karne par yeh links bhi band ho jaate hain. Admin aur offline copy is list mein nahi hain. GitHub Pages par pehle se site lagi hai to purane `docs/` ko nayi ZIP ke `docs/` se replace karein. Pehle se download ya index ho chuki copies wapas nahi li ja sakti.

## 4. Backend setup (sirf agar API ko doosri jagah host karna hai)

Default setup mein yeh section skip karein. GitHub Pages khud Node API ya database nahi chalata. Existing backend ka public health check: `https://with-love-birthday-book-2vsl.arcada.app/api/entry?countdown=1`. Yahan JSON mein countdown aur visitor-login setting aani chahiye, HTML nahi.

1. `docs/assets/book-api.zip` ko repository se **bahar** alag directory mein extract karein. Ismein `api/`, `server/` aur `package.json` hain; koi credentials ya database backup nahi. Is project ko alag private GitHub repository mein rakhein. `.env` kabhi commit na karein.
2. Vercel mein us private repository ko new project ki tarah import karein. Root woh directory hai jahan `package.json` aur `api/` hain. Framework **Other** rakhein. Dependencies install hone dein; frontend build ya output directory ki zaroorat nahi hai.
3. Supabase project ka owner Vercel ki **server-side Environment Variables** mein `NEXT_PUBLIC_SUPABASE_URL` aur `SUPABASE_SERVICE_ROLE_KEY` ko **usi existing Supabase project** se configure kare. Service role sirf backend par rahe, kabhi Pages, `site-config.js` ya browser mein nahi. Project access na ho to original preconfigured backend hi use karein.
4. Agar **database bhi badalna** ho, pehle neeche wali migration complete karein. Sirf API badalne ke liye yeh zaroori nahi hai.
5. Backend deploy karne ke baad uske HTTPS address par `/api/entry?countdown=1` check karein. `docs/site-config.js` mein sirf quoted HTTPS origin badlein, jaise `https://my-book-api.vercel.app` (aakhir mein `/api`, `/Admin` ya `/Aik-Din/1` nahi). Commit aur push karein. Reader, sign-in, save, uploads aur sign out check karein.

### Sirf alag Supabase database par migrate karne ke liye

- Khaali database ya offline reader se Admin restore nahi hota. Project owner original Supabase ka private backup le aur naye project mein public schema, defaults, foreign keys, RLS policies aur data restore kare. Backup ko GitHub par kabhi na rakhein.
- Check karein: `birthday_pages`, `birthday_postscripts`, `birthday_verses`, `birthday_scene_lines`, `birthday_editions`, `birthday_book_paths`, `birthday_receivers`, `birthday_receiver_pages`, `birthday_media`, `birthday_countdown`, `birthday_access`, `birthday_invitation` aur khaali session tables `birthday_admissions`, `birthday_admin_sessions`. Purani active sessions copy na karein. Admin PIN aur visitor code ki verification sirf server par rahe.
- Supabase Storage ke `birthday-photos`, `birthday-gifs`, `birthday-music` aur `birthday-videos` buckets, unki permissions aur actual objects bhi transfer karein. Folder aur file names same rakhein. `birthday_media.url` aur `birthday_editions.entries` ke uploaded media addresses ko naye Storage origin se update karein. Local `/art/` aur `/films/` paths ko na badlein.
- Naye backend mein naye project ke server variables set karke redeploy karein. Pehle test copy par Admin aur reader dono verify karein. Alag database ki edits original website pe sync nahi hongi.

## Agar kuch na chale

- **404:** Pages folder, `index.html` ki location, repository prefix aur `Admin` ka capital A check karein. `Aik-Din/` ke numbered folders bhi upload hone chahiye.
- **Connection error:** API ka JSON check karein. `site-config.js` mein HTTPS backend ka origin hona chahiye, GitHub Pages ka nahi. API ko internet se accessible hona chahiye aur `OPTIONS`, `Content-Type` aur `Authorization` allow karne chahiye. Included API inhein support karti hai.
- **Offline copy:** Ismein live updates ya Admin writes nahi hote. Latest local snapshot ke liye nayi ZIP nikalein. Online access badalne se pehle se downloaded files ya public Git history delete nahi hoti.
