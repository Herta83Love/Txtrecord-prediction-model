# txtrecord20261201 分類規則

這份只記這批已經做過、而且筆數對得回來的規則。沒有補新類。時間是 2026-12-02（Asia/Taipei）。

資料是 `txtfqdn_1.csv`、`txtfqdn_2.csv`、`txtfqdn_3.csv`。展開後 TXT 欄位 1,676,419。判斷前先做 `family_of` 的清理：去掉首尾空白，再去掉一層雙引號。這批 CSV 的每個 TXT 外面都多這一層匯出引號。下面的形狀和語法都看清理後的字串。一筆只進一個資料夾。已經進郵件驗證或亂碼用途標籤的，不再進後面的形狀。

全部資料夾列數 1,676,419。

## 1. 如何判斷

形狀互斥，先命中的先拿走。順序是：

1. 空白
2. `spf2.0`
3. `v=`
4. 鍵=值
5. 鍵:值
6. 驗證前綴
7. 轉址
8. 網址
9. email
10. UUID
11. 十六進位
12. 主機名
13. 句子
14. 亂碼

郵件驗證在這條形狀順序之前就先拿走。`family_of` 分成 SPF、DKIM、DMARC、OWNERSHIP 的，歸郵件驗證，不再進 `v=` 或其他形狀。

### 郵件驗證　1,251,279

清理後：

- SPF：以 `v=spf1` 開頭，後面是結尾、空白或分號。956,823。
- DKIM：以 `v=dkim1` 開頭，後面同樣是結尾、空白或分號。9,090。
- DMARC：以 `v=dmarc1` 開頭，後面同樣是結尾、空白或分號。5,013。
- OWNERSHIP：以這些前綴之一開頭：`google-site-verification=`、`ms=`、`apple-domain-verification=`、`facebook-domain-verification=`、`atlassian-domain-verification=`、`keybase-site-verification=`。280,353。

其餘是 `OTHER_UNREVIEWED`，改走形狀。

### 空白　24,589

清理後是空字串。系項是空白，不是未分。

### SPF2　1,575

以 `spf2.0` 開頭。這批沒有再分系。1,575 筆放在 `未知/SPF2`，不和 SPF 合併。

### v=　4,160

以 `v=` 開頭，而且不是上面的 SPF、DKIM、DMARC。這批沒有再分系。4,160 筆放在 `未知/v=`。`v=verifydomain` 留在這裡，沒有拆出去。

### 鍵=值　100,647

含有 `=`，不是 `http://` 或 `https://` 開頭，而且等號左邊是識別字。識別字以字母或底線開頭，只含字母、數字、`.`、`_`、`-`，裡面有字母，長度不超過 80；長過 24 必須含 `-` 或 `_`。

確定是網站或網域驗證、而且鍵名整段相等、沒有多餘引號或空白的，系項是網站驗證，55,252。鍵是：

- `yahoo-verification-key`
- `_globalsign-domain-verification`
- `globalsign-domain-verification`
- `zoho-verification`
- `dan-ownership-verification`
- `stripe-verification`
- `adobe-idp-site-verification`
- `openai-domain-verification`
- `klaviyo-site-verification`
- `protonmail-verification`
- `google-gws-recovery-domain-verification`
- `pinterest-site-verification`
- `knowbe4-site-verification`
- `sophos-domain-verification`
- `mailerlite-domain-verification`
- `hosting-site`
- `ms-domain-verification`
- `replit-verify`
- `canva-domain-verify`

同一個鍵，但多了引號、空白、大小寫或填白對不上，或鍵名黏了別的字，不升成網站驗證，改放類網站驗證，119。另一個廠商的鍵只是字尾碰巧相同（例如 `zenqms-domain-verification`）不升成網站驗證。

下面這些鍵名本身沒有被當成網站驗證，系項就用鍵名，仍放在鍵=值：`heritage`、`docusign`、`bio`、`mscid`、`apple-domain`、`csa-certified-host`、`forward-email`、`pod`、`asv`、`firebase`。其餘沒有具體系項的 33,050 筆放在 `未知/鍵=值`。

### 鍵:值　22,135

含有 `:`，不是網址開頭，冒號左邊是識別字，而且鍵裡沒有空白。已點名的鍵各成一系：`yandex-verification`、`brevo-code`、`mailru-verification`、`eset-oui`、`amazonses`、`sendinblue-code`、`mailru-domain`、`include`、`mailru`、`google-site-verification`、`ip4`。這裡的 `google-site-verification` 是冒號，156 筆，和驗證前綴那 7 筆連字號、也和郵件驗證的等號，不是同一批。沒點名的 1,206 筆放在 `未知/鍵:值`。

### 驗證前綴　15,157

含有 `-verification-`，而且沒有 `=`、沒有 `:`。已點名的前綴：`afternic-verification-` 系項 Afternic，14,346；`zone-ownership-verification-` 238；`vmware-cloud-verification-` 150；`google-site-verification-` 7。其餘 416 筆放在 `未知/驗證前綴`。

### 轉址提示　1,725

第一個 `|` 的右邊以 `http://` 或 `https://` 開頭，才進這個大項。

- 左邊是 `redirect` 或一到三位數，而且左右都沒有引號：轉址提示，1,328。
- 左邊不是這種狀態碼：397，放在 `未知/轉址提示`。這批沒有「左邊是狀態碼但語法不合規」的列，所以類轉址提示在轉址這個形狀裡是 0，沒有建資料夾。

沒寫協定、右邊是 `www.` 的 `代碼|網址` 不在這裡，在亂碼的類轉址提示。

### 網址　104

整段是 `http://` 或 `https://` 開頭的網址。104 筆放在 `未知/網址`。

### email　65

整段是一個 email，中間沒有空白。65 筆放在 `未知/email`。

### UUID　5,828

整段是 `8-4-4-4-12` 的十六進位 UUID。5,828 筆放在 `未知/UUID`。不併進十六進位。

### 十六進位　38,394

整段只含 `0-9a-fA-F`，至少 16 碼，而且還沒被前面的形狀拿走。只拆四條已經確定的權杖。比對不折大小寫；大小寫不同、長度差 1、或只撞前綴的不進這四條。

- 長度 40 的小寫十六進位，結尾是 `1ed6`：四十碼字尾1ed6權杖，26,475。
- 整筆等於上一批「單一四十碼權杖」裡那四個完整值。各只有一個字串，字首字尾是 `8d3b`/`4112`、`09ee`/`a40d`、`934c`/`a885`、`37a4`/`d4c3`。不用前綴硬套。單一四十碼權杖，497。
- 整筆等於上一批「三十二碼單一權杖」那一個值，字首字尾是 `d7fc`/`872b`。三十二碼單一權杖，28。
- 長度 42 的小寫十六進位，開頭是 `0ed1`：四十二碼0ed1前綴權杖，980。

其餘 10,414 筆放在 `未知/十六進位`。26,475 + 497 + 28 + 980 + 10,414 = 38,394。

### 主機名　44,633

沒有空白、沒有底線，至少一個點，尾段是字母。已點名的後兩段：`.cloudfront.net` 系項 CloudFront，22,484；`.onmicrosoft.com` 18,477；`.rediredge.com` 1,007；`.azurewebsites.net` 831；`.webflow.com` 329。其餘 1,505 筆放在 `未知/主機名`。

### 句子　27,480

有空白、至少三個詞、至少八個字母。這批注入是 0，沒有建注入系項。其餘互斥：

- 整句就是 `research on open dns resolvers`：研究掃描廣告，13,158。
- 含 `$Id`：RCS，8,668。
- `dig TXT`、`nslookup`、`sudo` / `curl` / `wget` / `chmod` / `powershell`、SQL 的 `drop table` / `insert into` / `delete from`，或 `please remove … hsts preload`、`please add … google ads`：自然語言，5。
- `te koop`、`for sale`、`buy this domain`、`domain name for sale`：買賣，61。
- 驗證說明用字（adding the txt record、instructions for your domain host、domain control、dcv、domain verification email、domain approval email、apple verification）：驗證說明，17。
- `point of contact`、`please contact`、`contact us`、`contact:`，而且沒有 expired、suspended、banned：聯絡，44。
- 其餘 5,527 筆沒有具體系項，放在 `未知/句子`。

13,158 + 8,668 + 5,527 + 61 + 44 + 17 + 5 = 27,480。

### 亂碼　138,648

形狀順序最後剩下的。只標值本身寫得出用途、而且語法對得上的固定值和廠商前綴。沒說死的 122,841 筆放在 `未知/亂碼`，不留在亂碼底下。不把 `ca3-`、`ppe-`、`sfmc`、`maltywls`、JWT、年份 64 碼、底線長度 32、高熵單值、小寫英數 26 或 32、8 碼十六進位、88 碼 base64、含空白、單一字元、純數字、`l|fr`、`wildcard-placeholder`、`elitedomains`、`shopify` 另立系項。

固定值，清理後整筆相等：

- `3|welcome`：7,948。
- `expired`：466。
- `p|https`：176。

廠商前綴，合格才用原標籤，語法不合規才用類標籤：

- Zoom 合格是 `zoom_verify_` 再接 22 碼 `[a-z0-9_-]`，總長 34。這批合格 0。前綴是 `ZOOM_verify_` 或長度不對的是類Zoom，1,488。
- Ahrefs 合格是 `ahrefs-site-verification_` 再接 64 碼小寫十六進位，總長 89。Ahrefs 站點驗證 1,177。長度不是 89 的是類Ahrefs，2。
- Mandrill 合格是 `mandrill_verify.` 再接 22 碼 `[a-z0-9_-]`，總長 38。這批合格 0。前綴對但有大寫、長度不對、或前綴不對的是類Mandrill，734。
- 1Password 合格是 `1password-site-verification=` 再接 26 碼 `[a-z0-9]`，總長 54。1Password 站點驗證 1。長度與前綴對、但後 26 碼有大寫的是類1Password，441。

`代碼|網址`：左邊是一到三位數，右邊是沒有協定的 `www.`。不能升成轉址提示。類轉址提示，3,374。

7,948 + 466 + 176 + 1,177 + 2 + 1,488 + 734 + 1 + 441 + 3,374 + 122,841 = 138,648。

### 類標籤

只有語法不合規才用類，不拿來收沒說死的形狀。這批實際有筆數的是：

- 類轉址提示：3,374，在亂碼。轉址提示底下的類轉址提示是 0。
- 類Zoom：1,488。
- 類Mandrill：734。
- 類1Password：441。
- 類Ahrefs：2。
- 類網站驗證：119，在鍵=值。

## 2. 標記後怎麼放

根目錄：

`/store/txtrecord-final-class/txtrecord20261201/by-group/`

路徑是 `大項/系項/`。一個系項一個資料夾。檔名見分批。`final_label` 寫「大項/系項」，和資料夾同一串字。

欄位依序是：

`source_file`、`line_no`、`field_index`、`hostname`、`final_label`、`txt`

`line_no` 是 CSV 的檔案列號，表頭是第 1 列。`field_index` 是該列 TXT 陣列裡的位置，從 0 起。

一筆只進一個資料夾。系項名直接用標籤。確定的空白是 `空白/空白`，不放未分。

沒有具體系項的不留在原大項，改放大項「未知」，系項用原來的大項名，`final_label` 是「未知/系項」。這批是 187,088 筆：

| 路徑 | 筆數 |
| --- | ---: |
| `未知/亂碼` | 122,841 |
| `未知/鍵=值` | 33,050 |
| `未知/十六進位` | 10,414 |
| `未知/UUID` | 5,828 |
| `未知/句子` | 5,527 |
| `未知/v=` | 4,160 |
| `未知/SPF2` | 1,575 |
| `未知/主機名` | 1,505 |
| `未知/鍵:值` | 1,206 |
| `未知/驗證前綴` | 416 |
| `未知/轉址提示` | 397 |
| `未知/網址` | 104 |
| `未知/email` | 65 |

已有具體系項的留在原大項，例如 `空白/空白`、`鍵=值/網站驗證`、十六進位的四條權杖，以及句子裡的研究掃描廣告、RCS、買賣、聯絡、驗證說明、自然語言。

### 私鑰外洩

私鑰 PEM 開頭才算。公鑰和憑證不算。放在 `句子/私鑰外洩`。

### 分批

每個系項按 20 萬筆拆成 labels-0001.tsv 起跳，含表頭，不滿也用這個檔名。

### 類郵件驗證

2026-12-09（Asia/Taipei）兩批都把語法不完整、但看得出是郵件驗證的列放進 `郵件驗證/`。`final_label` 用 `郵件驗證/類SPF`、`郵件驗證/類DKIM`、`郵件驗證/類DMARC`、`郵件驗證/類OWNERSHIP`。

合法的不要動。清理後以 `v=spf1`、`v=dkim1`、`v=dmarc1` 開頭，而且後面緊接結尾、空白或分號，才是合法 SPF、DKIM、DMARC。OWNERSHIP 是以 `google-site-verification=`、`ms=`、`apple-domain-verification=`、`facebook-domain-verification=`、`atlassian-domain-verification=`、`keybase-site-verification=` 開頭。比對不分大小寫。

完整的 `v=DKIM1`，而且 `p=` 後面帶金鑰的，留在原處。私鑰外洩不要改。以 `spf2.0` 開頭的留在原處。

類SPF：看得到獨立的 `spf1`，但不是合法 SPF。少了 `v=`、多了引號、或和別的紀錄黏在一起，都算。

類DKIM：看得到 `dkim1`，或 `_domainkey` 的 DKIM 寫法，但不是合法 DKIM，也不是上面那種完整金鑰。

2026-12-11（Asia/Taipei）。只看兩批 `未知/亂碼`。先做 `family_of`，去掉首尾空白和一層雙引號。含 `_domainkey`、而且是選擇器名稱、沒有 `v=DKIM1` 的，也是 `郵件驗證/類DKIM`。20261204 是 759，20261201 是 167。

類DMARC：看得到 `dmarc1`，同時有 `v=`、`p=` 的 none、quarantine、reject，或 `_dmarc`，但不是合法 DMARC。

類OWNERSHIP：上面那些鍵還在，只是多了引號、空白，或黏在別的紀錄上，沒有從開頭接等號。冒號和連字號前綴不算。`ms=` 只收後面接 `ms` 和數字的寫法。

說明文字、不確定是不是驗證紀錄的，不標。不新增別種驗證。

這次 20261204 是類SPF 6,624、類DKIM 205、類DMARC 426、類OWNERSHIP 1,997。20261201 是類SPF 1,889、類DKIM 59、類DMARC 88、類OWNERSHIP 384。

### 網域驗證與網站驗證

2026-12-09（Asia/Taipei）。只看兩批 `未知/鍵=值`。先做 `family_of`，去掉首尾空白和一層雙引號，再看第一個 `=` 左邊的鍵名。

- 鍵名含 `domain-verification` 或 `domain_verification`，大小寫不拘：`網域驗證/網域驗證`。
- 鍵名含 `site-verification`、`site_verification`、`website-verification` 或 `site-validation`，大小寫不拘：`網站驗證/網站驗證`。

對不上的留在 `未知/鍵=值`。鍵名沒有這些字樣的不搬，例如 `miro-verification`、`godaddyverification`、`have-i-been-pwned-verification`、`duo_sso_verification`、`docker-verification`、`loaderio`、`d365mktkey`、`k`。已在具名系項裡的不重標。

這次 20261204 是網域驗證 32,547、網站驗證 11,614，留下 63,200。20261201 是網域驗證 9,903、網站驗證 3,638，留下 19,441。

2026-12-11（Asia/Taipei）。只看兩批 `未知/亂碼`。先做 `family_of`，去掉首尾空白和一層雙引號。

整筆正好是 `atomic-domain-` 再接 64 個小寫十六進位，也是 `網域驗證/網域驗證`。這是 Pressable Atomic TXT，用來確認自有網域。前綴大小寫不同、別的 atomic 寫法、或後面不是 64 個小寫十六進位，都不收。

這次 20261204 是 949，亂碼留下 52,758。20261201 是 156，亂碼留下 11,071。20261201 另有 1 筆長度 79，留在亂碼。

2026-12-11（Asia/Taipei）。只看兩批 `未知/亂碼`。先做 `family_of`，去掉首尾空白和一層雙引號。大小寫不計。

名稱本身就是網域驗證或網域所有權驗證的，也是 `網域驗證/網域驗證`。這次收：

- 含 `cn-verify`。
- 以 `ciscocidomainverification=` 開頭。
- 整筆 `krystal-domain-verification`。
- 以 `mailer.domain.verification` 開頭。
- 整筆 `cloudhosting-domain-verification`。
- 整筆 `google-domain-verification`。其他以 `google-` 開頭、名稱不是 domain-verification 的不收。
- 名稱含 `domain-verification`、`domain_verification` 或 `domainverification`。後面可以是空的，也可以接驗證值。這次掃到的名稱還有 `webexdomainverification`、`facebook-domain-verification`、`facebookdomainverification`、`hostinger-domain-verification`、`hostingerdomainverification`、`apple-domain-verification`、`globalsign-domain-verification`、`globalsigndomainverification`、`2globalsign-domain-verification`、`validity-domain-verification`、`d4sign-domain-verification`、`2checkout-domain-verification`、`public-ca-domain-verification`、`flywheel-domain-verification`、`atlassian-domain-verification`，以及整筆就是這三種寫法、或別的前綴接這三種寫法。

當時不收、留在亂碼：`_domainkey`、`pardot_`、`HARICA-`、`fastly-`、`OSSRH-`、`gpaas-`、`bsi` 加數字、整筆 `notokenfound`、整筆 `test`、`google-site-verification`、`mentimeter-`、`notion_`、`tailscale-`、`mailruverify`、`verify_`、整筆 `pax8validate`、`ppkey-`、`iprota_`、`google-`。其中 `_domainkey`、`pardot_`、`HARICA-`、`fastly-`、`google-site-verification` 後來改收。整筆 `google-domain-verification` 已改收。其他以 `google-` 開頭、名稱不是 domain-verification 的仍留在亂碼。

這次 20261204 是 1,981，亂碼留下 50,777。其中含 `cn-verify` 768、`ciscocidomainverification=` 477、整筆 `krystal-domain-verification` 120、`mailer.domain.verification` 104、整筆 `cloudhosting-domain-verification` 30，名稱含那三種寫法而還沒被上面五行收走的 482。20261201 是 597，亂碼留下 10,474。同一順序是 82、151、19、93、5，另外 247。

接著補上整筆 `google-domain-verification`。20261204 是 1，亂碼留下 50,776。20261201 是 0，亂碼仍是 10,474。

2026-12-11（Asia/Taipei）。網站驗證再看兩批 `未知/亂碼`。先做 `family_of`，去掉首尾空白和一層雙引號。以 `google-site-verification` 開頭的也是 `網站驗證/網站驗證`。沒有等號的也收，含整筆只有名稱，以及值黏在名稱後面。20261204 是 80，20261201 是 31。

2026-12-11（Asia/Taipei）。網域驗證再收三個前綴，大小寫不計，都是 `網域驗證/網域驗證`。

- 以 `pardot_` 開頭。20261204 是 628，20261201 是 223。
- 以 `HARICA-` 開頭。20261204 是 659，20261201 是 156。
- 以 `fastly-` 開頭。20261204 是 360，20261201 是 302。

選擇器名稱、這三個前綴，以及沒有等號的 `google-site-verification` 以外的不收。亂碼留下 20261204 是 48,290，20261201 是 9,595。



### 未知鍵值剩下的五組

2026-12-09（Asia/Taipei）。只看兩批當時還留在 `未知/鍵=值` 的列。先做 `family_of`，去掉首尾空白和一層雙引號，再把第一個 `=` 分成鍵名和值。一列只進一組。搬完 `未知/鍵=值` 是 0。

值若是公鑰，`final_label` 是 `公鑰/公鑰`。公鑰指值含 `k=rsa`、去掉空白後以 `rsa;` 或 `rsa ;` 開頭，或值裡有 RSA 公鑰的固定編碼開頭。私鑰 PEM 不算公鑰，不放進這組。規則不寫鑰文本，也不寫那段編碼。

其餘沿用已分好的鍵名順序，不新增廠商：

- 鍵名含 verification、verify、validation、validate、ownership、challenge、certification、dcv、dvc，或字尾是 `-check`：`驗證/驗證`。
- 鍵名含 mail、email、smtp、dkim、dmarc、spf、domainkey、amazonses、abuse-report、sending_domain、security_contact，或鍵名是 `mx`、`tmes`：`郵件/郵件`。
- 鍵名對上既有具名服務才進 `具名服務/具名服務`：`d365`、`quovadis`、`fah-claim`、`caa`、`intacct-`、`redirhub`、`loaderio`、`nameshift`、`cryptomus`、`heleket`、`probely`、`probe.ly`、`ibmid`、`intersight`、`seobility`、`cloudhealth`、`visa`、`netlock`、`infoblox`、`unbounce`、`citrix.`、`pardot` 加數字、`d-trust`、`globalsign`、`sitelock`、`cloudflare`、`cerner-`、`elevenlabs`、`zoom`、`flywheel`、`iijid`、`soverin`、`whimsical`、`growsurf`、`certeurope`、`zerothreat`、`jumpdesktop`、`webaccel`、`axway-`、`pktriot`、`forti-`、`traction-guest`、`kaboozt-`、`adex-`、`directfedauthurl`、`oneidp`、`invoiless`、`aeyescan-`、`epik-`、`turingsign`、註冊用的 `enroll` 或 `osiagentregurl`、`validity-`、`ssl`、`did`、`asv_`、`asv-`。大小寫不拘。
- 剩下的是 `未知/看不出用途`。

這次 20261204 是公鑰 1,962、驗證 29,581、郵件 6,125、具名服務 15,073、看不出用途 10,459。20261201 是公鑰 411、驗證 10,086、郵件 1,574、具名服務 4,295、看不出用途 3,075。

### 冒號鍵的類驗證

2026-12-09（Asia/Taipei）。只看兩批 `未知/鍵:值`。先做 `family_of`，去掉首尾空白和一層雙引號，再看第一個 `:` 左邊的鍵名。

鍵名含 `verification`、`verify`、`validation` 或 `validate`，大小寫不拘，而且不含 `domain-verification`、`domain_verification`、`site-verification`、`site_verification`、`website-verification`、`site-validation`，`final_label` 是 `驗證/類驗證`。

沒有這些字樣的不搬，例如 `region`、`Error`、`__URL_REDIRECT_URI`、`Contact`、`openpgp4fpr`。完整的 `v=DKIM1` 而且帶金鑰的留在原地。冒號寫法的 OWNERSHIP 也留在原地。

這次 20261204 是 1,124。20261201 是 455。

### 語言與國家碼

2026-12-10（Asia/Taipei）。只看兩批 `未知/亂碼`。先做 `family_of`，去掉首尾空白和一層雙引號。

整筆正好是 `l|` 加兩個小寫字母，`final_label` 是 `語言/國家碼`。`we`、`qc` 形狀相同，一併收。大寫，或多於兩個字母，留在原地。

這次 20261204 是 21,898，亂碼留下 121,151。20261201 是 3,791，亂碼留下 14,707。

### 轉址紀錄

2026-12-10（Asia/Taipei）。只看兩批 `未知/亂碼`。先做 `family_of`，去掉首尾空白和一層雙引號。

左邊是一位數字 1、2、3 或 4，緊接 `|`，右邊不以 `www.`、`http://` 或 `https://` 開頭，`final_label` 是 `轉址/轉址紀錄`。這是網頁轉址留下的「數字|去處」。公開例子是 `1|infomaniak.com`。1 和 4 不各自命名。

這次 20261204 是 2,208，亂碼留下 118,943。20261201 是 357，亂碼留下 14,350。

### 主機標籤

2026-12-10（Asia/Taipei）。只看兩批 `未知/亂碼`。先做 `family_of`，去掉首尾空白和一層雙引號。

整筆正好是 16 個小寫英數，主機在 `n.midk.net` 底下，而且值等於主機名最左邊那一節的前 16 碼，`final_label` 是 `主機名/主機標籤`。這是發放 `n.midk.net` 主機名時一起寫上的標籤，TXT 抄最左邊的前 16 碼。

值不是最左邊前 16 碼的留在原地。不在 `n.midk.net` 底下的，以及 `mailruverify` 加四個數字，也留在原地。

這次 20261204 是 38,640，亂碼留下 80,303。20261201 是 0，亂碼留下 14,350。

### 32byte權杖

2026-12-10（Asia/Taipei）。只看兩批 `未知/亂碼`。先做 `family_of`，去掉首尾空白和一層雙引號。前綴或字面對不上的才看。

整筆長度正好 43，把 `-` 和 `_` 當 base64 的字，`+` 和 `/` 也照 base64 解，尾端補一個 `=` 能解成 32 byte，`final_label` 是 `權杖/32byte權杖`。這是沒有補等號的 base64url，解出來是 32 byte。同一個權杖會被抄到很多主機。

解不開的留在原地。

這次 20261204 是 19,084，亂碼留下 61,219。20261201 是 2,089，亂碼留下 12,261。

### fandom

2026-12-11（Asia/Taipei）。只看兩批 `未知/亂碼`。先做 `family_of`，去掉首尾空白和一層雙引號。

整筆正好是 `677718B980` 這 10 個十六進位字，`final_label` 是 `fandom/fandom`。這筆出現在 Fandom wiki 名的共用 TXT 清單裡。不把它寫成驗證。

別的 TXT 不收。

這次 20261204 是 1,740，亂碼留下 59,471。20261201 是 87，亂碼留下 12,174。

### wildcard-placeholder

2026-12-11（Asia/Taipei）。只看兩批 `未知/亂碼`。先做 `family_of`，去掉首尾空白和一層雙引號。

整筆正好是 `wildcard-placeholder`，`final_label` 是 `wildcard-placeholder/wildcard-placeholder`。這是整筆固定字。主機多半是 Atlassian 雲端站名，同一主機上還有一筆 Atlassian 的 SPF。不把它寫成驗證，也不另給用途。

別的寫法不收。句子裡的 placeholder、`ssl=wildcard`、主機名裡帶 wildcard 的，都留在原地。

這次 20261204 是 3,661，亂碼留下 55,810。20261201 是 572，亂碼留下 11,602。

### SendGrid

2026-12-11（Asia/Taipei）。只看兩批 `未知/亂碼`。先做 `family_of`，去掉首尾空白和一層雙引號。

整筆正好是 `i52uk89q4nfe1mpgqv5qsmsj3j.`，結尾的點留著，`final_label` 是 `SendGrid/SendGrid`。這是 SendGrid 自己公開 TXT 裡的這串固定字。不把它寫成驗證，也不命名文件沒寫的用途。

少掉結尾點的、其他大小寫、旁邊的 SPF、`google-site-verification`、`mailru-verification`、小寫英數長度 26，都不收。

這次 20261204 是 1,104，亂碼留下 54,706。20261201 是 92，亂碼留下 11,510。

### 網域狀態字

2026-12-11（Asia/Taipei）。只看兩批 `未知/亂碼`。先做 `family_of`，去掉首尾空白和一層雙引號。

整筆正好是這 8 個之一，大小寫不計：`serverHold`、`clientHold`、`pendingDelete`、`RedemptionPeriod`、`inactive`、`Parked`、`active`、`OK`。`final_label` 是 `網域狀態字/網域狀態字`。

前後有別的字、中間有空白、或這 8 個以外的狀態字，都不收。旁邊的句子也不收。

這次 20261204 是 999，亂碼留下 53,707。20261201 是 283，亂碼留下 11,227。


### 句子裡看得懂的句子

2026-12-15（Asia/Taipei）。只看兩批 `未知/句子`、`未知/十六進位`、`未知/8碼十六進位`、`未知/看不出用途`。先做 `family_of`，去掉首尾空白和一層雙引號。字與字之間的 `" "` 先換成一個空白。

看得懂、而且不是指令的句子，`final_label` 是 `句子/自然語言`。十六進位只把整段偶數長度的十六進位解成 ASCII，每個字元都要可印；解出來仍要通過下面同一套句子規則。解不出文字的純十六進位不改標。對不上的列留在原地。私鑰標記的不收。

整句對上才收，大小寫不計：

- `this domain is expired at hostinger!`
- `this domain is suspended by hostinger!`
- `this domain is under verification hold by hostinger!`
- `managed domain, please visit` 再接一個 http 或 https 網址
- `listed by`、一個名稱、`see`、再接一個網址
- 以 `list shut down` 或 `list shutdown` 開頭
- `domain has expired (non-renewal)`
- 以 `this domain name has been disabled due to` 開頭
- 以 `this domain is expired` 開頭，而且有 `please contact` 或 `to renew`
- 句中有 `query refused`，而且有 `see` 或 `for more information`
- 以 `this domain`、`this domain name`、`this sitename` 或 `this site` 開頭，並且有 is、has、was、does、will、been、owned、hosted、send、sends、banned、suspended、reserved、disabled、property、uses 其中一個
- 以 `blocked` 開頭，或句中有 `is blocked`、`has reputation`、`has good reputation`、`has bad reputation`、`has mailspike reputation`，或以 `spamrats ip addresses see` 開頭
- 以 `your dns configuration needs immediate attention` 開頭
- `this is not the … you are looking for`
- 句中有 digicert，並且有 please send、verification 或 order
- 以 `visit www.ibm.com` 開頭
- `see` 一個網址，接著 `for information`
- 以 `abuse reports should be directed` 開頭
- `all abuse issues to … please`
- 整句 `affiliate marketing has a new hero!`
- 以 `these dns configurations may be readily employed` 開頭
- 以 `all we ever see of stars` 開頭
- 以 `every person has a right to` 開頭
- `domain suspended by … please renew`
- 十二個詞以內、而且是 `… is hosted by …`
- 以 `if you are seeing this record` 開頭
- 以 `please visit`、`please send`、`please contact`、`please renew`、`please add` 或 `please remove` 開頭，而且至少五個詞

沒有對上上面整句、但仍然是一句話的，要同時滿足：至少八個詞、至少三個虛詞（the、a、of、to、and、for、this、that、your、our、is、are、was、were、has、have、been、in、on、with、not）、有 is、are、was、were、has、have、been 其中一個、有句號問號或驚嘆號、字母佔全句至少七成、沒有一個詞超過 12 個字母、沒有 `|` 或 `=`。

直條紀錄、權杖、`Security code:`、`GlobalSign -` 這種不是句子的不收。

這次從 `未知/句子` 搬進 `句子/自然語言`：20261204 是 30,452，句子留下 123,382。20261201 是 2,463，句子留下 2,260。十六進位、8 碼十六進位、看不出用途都是 0。

### PowerShell

同一天、同一批資料夾，同一套 `family_of`。`final_label` 是 `句子/powershell`。

要看得到 PowerShell 語法才收：`powershell` 或 `pwsh`、`-encodedcommand`、`Invoke-Expression`、`Invoke-WebRequest`、`DownloadString`（中間可以插反引號），或是 `$名稱=` 後面同一句裡有 `if (`。單獨一個 `$` 不算。已經收進自然語言的不重複收。

這次 20261204 是 1，20261201 是 0。十六進位、8 碼十六進位、看不出用途都是 0。沒有對上 bash、cmd、python 或其他殼層的語法，所以沒有開那些系項。


### 第二輪：較短的句子

2026-12-15（Asia/Taipei）。只重掃還沒搬走的 `未知/句子`、`未知/十六進位`、`未知/8碼十六進位`、`未知/看不出用途`。已經在 `句子/自然語言` 或 `句子/powershell` 的不重做。

`看不出用途` 先看等號右邊。右邊是一句話就收進 `句子/自然語言`，不必滿八個詞。至少四個詞、其中兩個是 the、a、of、to、and、for、from、this、that、your、our、is、are、was、in、on、with、not、my、we、you、it，或者整段以 `hello world` 開頭。`failover`、`y;`、`~;`、SPF 片段、分號標籤不收。

這次 20261204 是 7，看不出用途留下 10,452。20261201 是 1，留下 3,074。

指令再找 shebang，以及獨立成詞的 `bash`、`sh -c`、`cmd /c`、`cmd.exe`、`powershell`、`pwsh`、`python`、`perl`、`curl`、`wget`、`Invoke-`。嵌在別的字裡的不收。四個資料夾這次都是 0，沒有新開 bash、cmd、python。

十六進位除了可印 ASCII，也用 UTF-16LE 解。解出來要是句子或指令才收。這次 UTF-16LE 解出的是沒有空白的字元碎片，不是句子，搬走 0。8 碼十六進位也是 0。


### 十六進位裡實際夾著的雜訊

2026-12-15（Asia/Taipei）。`\][p;'[/.` 只是例子，不拿來當字表。只看兩批 `未知/句子`、`句子/` 底下已經標好的系項、`未知/十六進位`、`未知/8碼十六進位`。先做 `family_of`。

一列要同時是：十六進位字至少 16 個、佔全句至少七成，而且其餘字元沒有 a–f 以外的字母。實際出現的其餘字元是空白、`"`、`@`、`-`、`\`、`(`、`)`、`.`、`/`、`;`。先拿掉這些字，剩下的偶數長度才解成位元組。ASCII 與 UTF-16LE 都看。解出來是一句話才進 `句子/自然語言`，是指令才進對應的 `句子/系項`。解不出句子或指令的，移回 `未知/十六進位`。

已經標好的句子系項裡，這種列是 0。`未知/十六進位` 和 `未知/8碼十六進位` 清完引號之後沒有這些雜訊。

這次從 `未知/句子` 移回 `未知/十六進位`：20261204 是 16，20261201 是 2。清完之後沒有一筆變成句子或指令。其中一筆解出來是一段 JSON，不是句子，也留在十六進位。
