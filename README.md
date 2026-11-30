# 🚀 Deploy `firebase-sample.html` lên GitHub Pages — Hướng dẫn A→Z

Mục tiêu: ai đó clone repo này về, làm theo từng bước, **~15 phút sau** có 1 URL public:

```
https://<username>.github.io/<repo>/firebase-sample.html
```

Mở lên thêm note, F5 reload, note vẫn còn → thành công.

---

## Mục lục

- [Phần A — Chuẩn bị](#phần-a--chuẩn-bị)
- [Phần B — Tạo Firebase project](#phần-b--tạo-firebase-project)
- [Phần C — Setup repo + upload file](#phần-c--setup-repo--upload-file)
- [Phần D — Bật GitHub Pages](#phần-d--bật-github-pages)
- [Phần E — Sửa file với config mới](#phần-e--sửa-file-với-config-mới)
- [Phần F — Add domain vào Firebase](#phần-f--add-domain-vào-firebase)
- [Phần G — Test](#phần-g--test)
- [Phần H — Troubleshooting](#phần-h--troubleshooting)

---

## Phần A — Chuẩn bị

Bạn cần:

- [x] Google account (bất kỳ gmail) — để login Firebase
- [x] GitHub account — để tạo repo + Pages
- [x] File `firebase-sample.html` — lấy ở đây: https://raw.githubusercontent.com/huuddd/tool-html/main/firebase-sample.html
  - Right-click → **Save As** → lưu về desktop

**Không cần:** cài gì thêm, không cần Node.js, không cần git CLI.

---

## Phần B — Tạo Firebase project

### B.1. Tạo project

1. Vào https://console.firebase.google.com
2. Click **Add project**
3. **Project name:** đặt tên bất kỳ (vd: `my-sample`)
4. **Continue** → tắt Google Analytics (toggle off) → **Create project**
5. Chờ ~30s → **Continue**

### B.2. Register Web App để lấy config

1. Trong trang Overview, click biểu tượng **`</>`** (giữa trang)
2. **App nickname:** `web` → click **Register app**
3. Firebase hiện đoạn code có `const firebaseConfig = {...}`
4. **Copy nguyên object đó** vào notepad — sẽ dùng ở Phần E:

   ```js
   const firebaseConfig = {
     apiKey: "AIzaSyXXXXXXXXXXXXXXXXX",
     authDomain: "my-sample-xxxxx.firebaseapp.com",
     projectId: "my-sample-xxxxx",
     storageBucket: "my-sample-xxxxx.firebasestorage.app",
     messagingSenderId: "1234567890",
     appId: "1:1234567890:web:abcdef"
   };
   ```

5. Click **Continue to console**

### B.3. Bật Anonymous Authentication

> Anonymous auth cho phép user dùng app ngay không cần đăng ký. Firebase tự tạo uid random lưu trong IndexedDB.

1. Menu trái → **Build** → **Authentication** → click **Get started**
2. Tab **Sign-in method**
3. Click row **Anonymous**
4. Toggle **Enable** (xanh) → **Save**

Bạn sẽ thấy Anonymous xuất hiện trong list Providers với status "Enabled" ✅.

### B.4. Tạo Firestore Database

1. Menu trái → **Build** → **Firestore Database** → **Create database**
2. **Name:** để default `(default)`
3. **Location:** chọn `asia-southeast1` (Singapore — gần Việt Nam nhất)

   ⚠️ **Lưu ý:** Location KHÔNG đổi được sau khi tạo!

4. Mode: **Start in production mode** → **Create**
5. Chờ ~30s

### B.5. Paste Firestore Rules

1. Tab **Rules** (cạnh tab "Data")
2. Xóa hết nội dung → paste:

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /artifacts/{appId}/users/{userId}/{document=**} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
  }
}
```

3. Click **Publish**

**Giải thích:** Rule này cho phép mỗi user chỉ đọc/ghi được path của chính họ (`users/{uid}/...`), không đọc được data của user khác.

---

## Phần C — Setup repo + upload file

### C.1. Tạo repo mới

1. Vào https://github.com/new
2. **Repository name:** đặt gì cũng được (vd: `sample-app`)

   💡 Nếu muốn URL ngắn `<username>.github.io/firebase-sample.html` (không có prefix repo name) → đặt tên repo chính xác bằng `<username>.github.io`

3. **Public** ← bắt buộc cho GitHub Pages free tier
4. ✅ Tick **Add a README file**
5. Click **Create repository**

### C.2. Upload file HTML

1. Repo vừa tạo → click nút **Add file** (góc phải trên) → **Upload files**
2. Kéo thả file `firebase-sample.html` vào trang upload
3. Phần dưới: **Commit changes**
   - Message: `add firebase sample`
   - Chọn **Commit directly to main**
4. Click **Commit changes**

File đã có trên repo.

---

## Phần D — Bật GitHub Pages

1. Repo → tab **Settings** (góc phải trên, bên cạnh Insights)
2. Menu trái → **Pages**
3. Section **Build and deployment**:
   - **Source:** click dropdown → chọn **"Deploy from a branch"**
   - **Branch:** chọn `main`
   - **Folder:** để `/ (root)`
4. Click **Save**

5. Chờ 1-2 phút → reload trang Settings/Pages. Khi thấy:

   ```
   ✅ Your site is live at https://<username>.github.io/<repo-name>/
   ```

   → Deploy thành công.

   📍 Check tiến độ chi tiết: tab **Actions** của repo, thấy workflow "pages build and deployment" với icon ✅.

**URL file sample của bạn:**

```
https://<username>.github.io/<repo-name>/firebase-sample.html
```

---

## Phần E — Sửa file với config mới

Giờ sửa `firebase-sample.html` để dùng Firebase project **bạn vừa tạo** (không phải default của repo mẫu).

### E.1. Mở file trên GitHub

1. Repo → click file `firebase-sample.html`
2. Click biểu tượng ✏️ **Edit** (góc phải trên viewer)

### E.2. Thay config

Tìm block này trong code (~dòng 120):

```js
// 1️⃣ Firebase config — thay bằng config của project bạn
const firebaseConfig = {
    apiKey: "AIzaSyBJLiVAa9Wk7UpnbgdxpElUyvR2JPCRHJs",
    authDomain: "ai-chat-assistant-ace7e.firebaseapp.com",
    projectId: "ai-chat-assistant-ace7e",
    storageBucket: "ai-chat-assistant-ace7e.firebasestorage.app",
    messagingSenderId: "953900555303",
    appId: "1:953900555303:web:15dc353d3f7eea7dab8202"
};
```

**Thay toàn bộ object bằng config bạn đã copy ở Phần B.2.**

### E.3. Commit

Scroll xuống cuối trang:

1. Message: `use my firebase config`
2. Chọn **Commit directly to main branch**
3. Click **Commit changes**

### E.4. Chờ auto-deploy

GitHub Pages auto deploy khi có commit mới. Chờ 1-2 phút.

Check tab **Actions** → icon ✅ khi xong.

---

## Phần F — Add domain vào Firebase

> Bước này **BẮT BUỘC**. Nếu bỏ qua → lỗi `auth/unauthorized-domain` khi mở app.

1. Vào Firebase Console → project của bạn
2. Menu trái → **Authentication** → tab **Settings** (trên cùng, cạnh "Users")
3. Kéo xuống phần **Authorized domains**
4. Click **Add domain**
5. Nhập (không có `https://`, không có path):

   ```
   <username>.github.io
   ```

   (Thay `<username>` bằng GitHub username của bạn)

6. Click **Add**

---

## Phần G — Test

### G.1. Mở URL

Mở tab mới → vào:

```
https://<username>.github.io/<repo-name>/firebase-sample.html
```

### G.2. Kiểm tra UI

Bạn phải thấy:

- ✅ Status badge **"Connected"** màu xanh
- ✅ User ID hiển thị dạng `abc12345…`
- ✅ Collection path hiển thị
- ✅ Form thêm note hoạt động

Nếu thấy **"Đang kết nối..."** mãi hoặc **"Auth failed..."** → xem Phần H.

### G.3. Test persist

1. Gõ `Hello Firebase` vào ô input → **Thêm**
2. Note xuất hiện ngay trong list bên dưới
3. **F5 reload trang**
4. Note vẫn còn nguyên ✅ → persist thành công

### G.4. Verify trên Firebase Console

Vào https://console.firebase.google.com → project của bạn → **Firestore Database** → tab **Data**.

Bạn sẽ thấy structure:

```
📁 artifacts
  📁 sample
    📁 users
      📁 {random-uid}
        📁 notes
          📄 {random-id}
            text: "Hello Firebase"
            created_at: Timestamp
```

---

## Phần H — Troubleshooting

### ❌ "auth/unauthorized-domain"

> Domain `<username>.github.io` chưa có trong Firebase Authorized domains.

**Fix:** Phần F lại từ đầu. Đảm bảo gõ chính xác domain (không có `https://`, không có `/`).

### ❌ "permission-denied" khi thêm note

> Firestore Rules chưa đúng, hoặc Anonymous auth chưa enable.

**Fix:**
1. Kiểm tra Phần B.3 — Anonymous auth phải Enabled
2. Kiểm tra Phần B.5 — Rules phải khớp exact với snippet trên

### ❌ 404 khi mở URL

> GitHub Pages chưa deploy xong, hoặc sai tên file trong URL.

**Fix:**
- Chờ thêm 1-2 phút, F5 lại
- Check tab **Actions** xem workflow có fail không
- Đảm bảo URL có `.html` đầy đủ: `.../firebase-sample.html`
- URL phân biệt chữ hoa thường

### ❌ Thấy README thay vì file HTML

> URL thiếu tên file.

**Fix:** Gõ full path `https://<username>.github.io/<repo>/firebase-sample.html`

### ❌ "Firebase: Error (auth/invalid-api-key)"

> Config paste sai hoặc thiếu field.

**Fix:**
- Mở file HTML trên GitHub, verify config giống y hệt object Firebase đã cung cấp
- Không thiếu `apiKey`, `projectId`, `appId`

### ❌ Status "Connected" nhưng thêm note bị loading mãi

> Có thể do network bị block, hoặc Rules chặn.

**Fix:**
- Mở DevTools (F12) → tab **Console** → tìm error đỏ
- Copy error đầy đủ, search Google hoặc dùng để debug tiếp

### ❌ Note xuất hiện rồi biến mất sau 1s

> Firestore reject write (hiện optimistic UI trước khi server confirm).

**Fix:** Check Rules + Auth status.

---

## 🎯 Checklist tổng

Đánh dấu khi hoàn thành:

```
☐ B.1  Tạo Firebase project
☐ B.2  Copy firebaseConfig vào notepad
☐ B.3  Enable Anonymous auth
☐ B.4  Create Firestore (production mode, asia-southeast1)
☐ B.5  Paste Rules + Publish
☐ C.1  Tạo repo GitHub (Public)
☐ C.2  Upload firebase-sample.html
☐ D    Enable GitHub Pages (main / root)
☐ E.2  Thay firebaseConfig trong file
☐ E.3  Commit
☐ F    Add <username>.github.io vào Authorized domains
☐ G    Mở URL, thêm note, F5, note vẫn còn ✅
```

---

## Bước tiếp theo

- Dùng file này làm **template**: copy → đổi tên → modify DOM/logic cho app khác của bạn
- Thêm nhiều file HTML khác vào repo → mỗi file = 1 app public riêng (cùng share Firebase)
- Setup Google Sign-In nếu muốn uid stable qua nhiều browser (nâng cao)
- Bảo mật: restrict API key theo HTTP referrer trong Google Cloud Console

Nếu có vướng mắc, mở issue tại https://github.com/huuddd/tool-html/issues
