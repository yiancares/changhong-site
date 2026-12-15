# 長翊建設 沐日森 網站

上線步驟
1. 在 GitHub 建一個新的 repository（例如 changhong-site），設為 Public。
2. 把這個資料夾裡的所有檔案（index.html、images 資料夾、CNAME、.nojekyll）上傳到 repository。
3. Settings → Pages → Source 選 Deploy from a branch，Branch 選 main、資料夾選 / (root)，按 Save。
4. 到買網域的地方設定 DNS：
   - 4 筆 A 紀錄（主機名稱 @）：185.199.108.153、185.199.109.153、185.199.110.153、185.199.111.153
   - 1 筆 CNAME 紀錄（主機名稱 www）：指向 你的帳號.github.io
5. 回到 GitHub Pages 設定，Custom domain 填 changhong.com.tw，等 DNS 生效後勾選 Enforce HTTPS。

待補：坪數／公設比／車位、交通學區生活機能、LINE、接待中心、建照字號、預約表單接 Google Apps Script。
