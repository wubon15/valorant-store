# 登入 Riot

登入網址約一分鐘就失效，請先看完再開始。

1. 先在另一個分頁打開[執行頁面](https://github.com/wubon15/valorant-store/actions/workflows/store.yml)，按 **Run workflow** 展開表單。
2. 打開 [Riot 官方登入頁](https://auth.riotgames.com/authorize?client_id=riot-client&redirect_uri=http%3A%2F%2Flocalhost%2Fredirect&response_type=code&scope=openid+link+ban+lol_region+account+offline_access&nonce=1)登入。網址開頭必須是 `auth.riotgames.com` 或 `authenticate.riotgames.com`。
3. 登入後會停在「無法連上 localhost」的頁面，這是正常的。複製網址列的整串網址。
4. 立刻回到執行頁面，貼進表單，按綠色的 **Run workflow**。

那串網址等同一次性的登入憑證，不要傳給任何人。要讓登入全部失效，改 Riot 密碼即可。
