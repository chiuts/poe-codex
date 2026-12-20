# [1.0] Fubgun 冰霜射擊銳眼 (Ice Shot Deadeye) 拓荒＋終局完整中文攻略

> [!NOTE]
> - **攻略作者**：Fubgun（Verified）
> - **適用版本／聯盟**：`1.0 瓦爾克拉斯的征服者 (Conquerors of Wraeclast)`
> - **職業／昇華**：遊俠 (Ranger) → 銳眼 (Deadeye)
> - **最後更新**：拓荒篇 2026/12/11 ｜ 終局篇 2026/12/20（含最新 Uber Endgame 配置）
> - **原文出處**：
>   - 拓荒篇：[Mobalytics — Ice Shot Deadeye Leveling Guide](https://mobalytics.gg/poe-2/builds/ice-shot-deadeye-leveling-guide)
>   - 終局篇：[Mobalytics — Fubgun Ice Shot Deadeye](https://mobalytics.gg/poe-2/builds/ice-shot-deadeye)
> - **拓荒物品過濾器**：[Fubgun Leveling Loot Filter](https://www.pathofexile.com/item-filter/orPBmkto)（點選追蹤後進遊戲即可在過濾器清單看到）
> - **教學影片**：[拓荒影片](https://www.youtube.com/watch?v=1etGRaQGGjM) ｜ [終局全攻略影片](https://www.youtube.com/watch?v=q9KwGyBDjUc)
> - **名詞規範**：全文採用台灣繁體中文與《流亡黯道 2》官方／PoE2DB 專有名詞，並於核心技能、輔助寶石、裝備基底、預兆與天賦大點旁保留英文原名，方便遊戲內與交易市集檢索。

---

# 第一篇：劇情戰役拓荒攻略 (Leveling Guide — 等級 1–60+)

## 一、拓荒總覽與商人正則表達式 (Overview & Vendor Regex)

這是我的 **冰霜射擊銳眼 (Ice Shot Deadeye)** 拓荒攻略，通關劇情戰役後請直接銜接本文第二篇的 **終局攻略**。

雖然這是一套 **冰霜射擊 (Ice Shot)** 拓荒流派，但可惜要到 **14 級** 才會解鎖冰霜射擊，因此前期必須先用 **閃電箭矢 (Lightning Arrow)** 搭配 **雷霆之杖 / 引雷針 (Lightning Rod)** 起手。

### 商人快速篩選正則表達式 (Vendor Regex)
將下列字串複製貼上至城鎮商人搜尋欄，即可高亮顯示值得購買的拓荒裝備（註：適用於英文介面客戶端）：

* **第 1 章 (Act 1)**：
```text
"!Mace|Staff|Spear|Cross|Plate|Cuira|Robe|Raime|Vest|Mantl|Raise|Parry" "s: (am|ri|be|bow)|movem|[edgl] to.att|[3-9]\d% to.*Bow Skill|[2-4]\d% to.*res|[5-9]\d to.*life|to.*(int|str)"
```

* **第 2 章以上 (Act 2+)**：
```text
"!Mace|Staff|Spear|Cross|Plate|Cuira|Greathe|Mitts|Greav|Robe|Raime|Circle|Tiara|Vest|Mantl|Crown|Cuffs|Raise|Parry" "s: (am|ri|be|bow)|movem|to.*(int|str)|[edgl] to.att|[3-9]\d% to.*Bow Skill|[2-4]\d% to.*res|[5-9]\d to.*life"
```

---

## 二、拓荒 6 階段技能與裝備配置

### 階段 1：等級 1–14／第 1 章 (`1-14/act 1`)
* **輔助寶石屬性需求**：力量 10 • 敏捷 5 • 智慧 10 ｜ **精魂預算**：30

#### 技能連線
1. **閃電箭矢 (Lightning Arrow)** — 啟發 (Innervate)、元素武裝 I (Elemental Armament I)
2. **雷霆之杖 / 引雷針 (Lightning Rod)** — 集中效應 (Concentrated Area)、元素武裝 I (Elemental Armament I)
3. **寒霜爆 (Frost Bomb)** — *(無輔助)*
4. **閃電之捷 (Herald of Thunder)** *(精魂 30)* — 集中效應 (Concentrated Area)
5. **電極箭矢 (Electrocuting Arrow)** — *(無輔助)*

* **輔助寶石優先序**：元素武裝 I → 集中效應 → 第 2 顆元素武裝 I → 第 2 顆集中效應 → 啟發

#### 技能與推進要點
* **前期流暢頭目擊殺順序**：`吞噬者 (Devourer，泥沼陋居)` → `貝拉 (Beira，清林)` → `阿蕾妮 (Areagne，葛雷林小屋內)` → `鏽蝕之王 (Rust King，赤紅谷)`。
* 老手可跳過吞噬者，但他會多給一顆輔助寶石（前期相當於約 20% 更多傷害），非極限速通建議順手擊殺；**阿蕾妮 (Areagne) 絕對不可跳過**，她必掉一顆輔助寶石。
* 擊殺吞噬者後拿 **啟發 (Innervate)**，擊殺阿蕾妮後拿 **元素武裝 I (Elemental Armament I)**。
* **前期輔助拿取順序**：`啟發` → `元素武裝 I` → `集中效應` → `第 2 顆元素武裝 I`。
* **前期打王換寶石技巧**：輔助寶石不足（或力量不夠裝兩顆）時，打王務必把閃電箭矢上的 **元素武裝 I** 手動拔去給 **雷霆之杖**，傷害差非常多。
* **拿技順序**：先拿 **雷霆之杖**，再拿 **寒霜爆**（清林傳點旁小營地寶箱必掉 1 級技能寶石）。寒霜爆有智慧就升到 3 級，能一路用到第 2 章中段。
* **選用技能 — 猛撲 (Pounce)**：有多餘寶石可拿來位移趕路（副手武器組裝低等 **魔符 (Talisman)** 即可），想省按鍵可略過。
* **重要提醒**：24 級附近會進行技能切換，請預留未切割寶石，**切技能前勿用光 6 級或 7 級未切割寶石**。

#### 裝備基底與第 1 章要點
* **推薦基底**：守衛弓 (Warden Bow)、闊頭箭袋 (Broadhead Quiver)、浮雕長靴 (Embossed Boots)、毛氈帽 (Felt Cap)、鍛鐵戒指 (Iron Ring) ×2、海玉護身符 (Lapis Amulet)、皮革背心 (Leather Vest)、束縛護腕 (Bound Bracers)、生皮腰帶 (Rawhide Belt)、藍玉護符 (Sapphire Charm)；選用副手：變形魔符 (Changeling Talisman)。
* **傷害核心**：第 1 章全力堆**攻擊附加點傷**（元素或物理皆可）。**11 級換上守衛弓**，挑最高 DPS 的直接用，**別砸通貨**（留著工匠石、崇高、富豪、點金給 16 級的 6 詞 2 洞反曲弓）。
* **打鏽蝕之王前**：記得在赤紅谷換上 **短弓 (Shortbow)** 並升到 5 級，弓與箭袋隨手用蛻變／增幅點滿。
* **每 1–2 級逛商人**：專找**附加點傷手套**與**跑速鞋**。

---

### 階段 2：等級 15–21／第 2 章 (`15-21/act 2`)
* **輔助寶石屬性需求**：力量 15 • 敏捷 5 • 智慧 25 ｜ **精魂預算**：30

#### 技能連線
1. **冰霜射擊 (Ice Shot)** — 霜咬 I (Ice Bite I)、元素武裝 I (Elemental Armament I)
2. **狙擊 (Snipe)** — 集中效應 (Concentrated Area)、元素武裝 I (Elemental Armament I)、機會之窗 I (Window of Opportunity I)
3. **寒霜爆 (Frost Bomb)** — *(無輔助；3 級生效至 25 級怪、4 級至 29 級、5 級至 32 級，涵蓋整個第 2 章，之後因智慧不足捨棄)*
4. **冰霜之捷 (Herald of Ice)** *(精魂 30)* — 擴大範圍 I (Magnified Area I)、元素武裝 I (Elemental Armament I)
5. **彈幕 (Barrage)** — *(無輔助)*
6. **凍結齊射 (Freezing Salvo)** — 集中效應 (Concentrated Area)、冰凍 (Freeze)

* **輔助寶石優先序**：元素武裝 I → 集中效應 → 元素武裝 I → 機會之窗 I → 擴大範圍 I → 元素武裝 I → 集中效應 → 霜咬 I → 冰凍

#### 裝備與劇情三大換弓節點
* **推薦基底**：**反曲弓 (Recurve Bow)**、闊頭箭袋、浮雕長靴、鍛鐵戒指 ×2、海玉護身符、束縛護腕、生皮腰帶、毛氈帽、皮革背心、**解凍護符 (Thawing Charm)**。
* **16 級全力鍛造反曲弓**：這把弓要一路撐到 33 級！多拿白底用蛻變／增幅賭高階前綴，出了再上富豪（或精髓）＋連點 3 顆崇高石塞滿 6 詞。
* **劇情三大核心換弓節點（按住 `Alt` 確認物品等級 ilvl）**：
  1. **16 級**：**反曲弓 (Recurve Bow)**
  2. **ilvl 33**（解鎖 T6 點傷）：**雙弦弓 (Dualstring Bow)** 或 **教徒之弓 (Cultist Bow)**
  3. **ilvl 46**（解鎖 T5 點傷）：**砲火弓 (Artillery Bow)**
* **符文策略**：劇情期符文稀缺，防具留給能穿很久的裝插**抗性／生命符文**；武器符文留給三大換弓節點插**鍛鐵符文 (Iron Rune)** 或元素傷符文。

---

### 階段 3：等級 22–30 (`lvl 22-30`)
* **輔助寶石屬性需求**：力量 20 • 敏捷 10 • 智慧 25 ｜ **精魂預算**：30

#### 技能連線
1. **冰霜射擊 (Ice Shot)** — 霜咬 I、元素武裝 I
2. **狙擊 (Snipe)** — 集中效應、機會之窗 I、元素武裝 II
3. **凍結印記 (Freezing Mark)** — 延長持續時間 I (Prolonged Duration I)
4. **冰霜之捷 (Herald of Ice)** *(精魂 30)* — 集中效應、元素武裝 I
5. **彈幕 (Barrage)** — 冷卻回復 I (Cooldown Recovery I)
6. **凍結齊射 (Freezing Salvo)** — 冰凍、集中效應
7. **寒霜爆 (Frost Bomb)** — *(若嫌按鍵太多，轉狙擊後可直接拆掉)*

* **低階工匠寶珠 (Lesser Jeweller's Orb) 優先順序**：`狙擊` → `冰霜射擊` → `凍結印記` → `冰霜之捷`
* **品質優先順序**：`凍結印記` → `冰霜之捷` → `狙擊`
* **隨時保持「狙擊」為最高等級**。若不習慣抓完美時機，可將 **機會之窗 I** 暫換為 **元素集中 (Elemental Focus)**。
* **裝備調整**：雙戒改用 **紅玉戒指 (Ruby Ring)** ＋ **黃玉戒指 (Topaz Ring)** 補抗性，其餘同階段 2。

---

### 階段 4：等級 31–41 (`lvl 31-41`)
* **輔助寶石屬性需求**：力量 25 • 敏捷 15 • 智慧 40 ｜ **精魂預算**：60

#### 技能連線
1. **冰霜射擊 (Ice Shot)** *(武器組 1)* — 快速攻擊 II (Rapid Attacks II)、元素武裝 II、霜咬 I
2. **狙擊 (Snipe)** *(武器組 1)* — 集中效應、機會之窗 I *(或沙漏 Hourglass／元素集中)*、元素武裝 II
3. **凍結印記 (Freezing Mark)** *(武器組 2)* — 延長持續時間 I、永恆印記 (Eternal Mark)
4. **冰霜之捷 (Herald of Ice)** *(精魂 30)* — 擴大範圍 I、元素武裝 II、元素集中 (Elemental Focus)
5. **彈幕 (Barrage)** *(武器組 1)* — 冷卻回復 I
6. **冰鏃箭矢 (Ice-Tipped Arrows)** *(武器組 1)* — 擴大範圍 I、元素武裝 II
7. **凍結齊射 (Freezing Salvo)** *(武器組 1)* — 冰凍、集中效應
8. **戰鬥狂怒 (Combat Frenzy)** *(精魂 30)* — *(無輔助)*

#### 裝備與 33 級換弓
* **核心更新基底**：**教徒之弓 (Cultist Bow)**（或雙弦弓）、**海盜背心 (Corsair Vest)**、**編織帽 (Woven Cap)**、**黃玉戒指**、**藍玉戒指**、**解凍護符**。
* 務必在 **ilvl 33** 全力做一把好弓（別硬等到 39 級狂熱者之弓，第 3 章沒好弓很難打）；記得**留至少 1 顆鍛鐵符文**給 46 級砲火弓。

---

### 階段 5 & 6：等級 42–59 (`lvl 42-59`) 與 60 級以上 (`lvl 60+`)
* **輔助寶石屬性需求**：力量 40 • 敏捷 40 • 智慧 40 ｜ **精魂預算**：90

#### 技能連線
1. **冰霜射擊 (Ice Shot)** *(武器組 1)* — 快速攻擊 II、元素武裝 II、霜咬 II、分岔 (Fork)
2. **狙擊 (Snipe)** *(武器組 1)* — 集中效應、機會之窗 I、元素武裝 II、元素集中
3. **凍結印記 (Freezing Mark)** *(武器組 2)* — 蓄電印記 (Charged Mark)、延長持續時間 II、永恆印記
4. **冰霜之捷 (Herald of Ice)** *(精魂 30)* — 擴大範圍 I、元素武裝 II、元素集中
5. **彈幕 (Barrage)** *(武器組 1)* — 冷卻回復 I、快速施法 II (Rapid Casting II)
6. **冰鏃箭矢 (Ice-Tipped Arrows)** *(武器組 1)* — 短暫引信 I (Short Fuse I)、元素武裝 II、擴大範圍 I
7. **戰鬥狂怒 (Combat Frenzy)** *(精魂 30)* — 充能滿盈 I (Charge Profusion I)
8. **風舞者 (Wind Dancer)** *(精魂 30)* — 擊退 (Knockback)
9. **龍捲射擊 (Tornado Shot)** *(武器組 1)* — 延長持續時間 II、過剩 II (Overabundance II)、快速攻擊 II

#### 關鍵升級與 46 級換弓
* **高階工匠寶珠 (Greater Jeweller's Orb)**：第 1 顆給 **狙擊**；若劇情期掉到第 2 顆，給 **冰霜射擊** 插 **分岔 (Fork)**。
* **第 1 顆 5 級輔助寶石**：必換 **蓄電印記 (Charged Mark)** 連在 **凍結印記** 上，對頭目穩定掛感電。
* **龍捲射擊 (Tornado Shot)**：解鎖後務必常駐蓋在頭目身上，為冰霜射擊提供大量額外增傷；打王前預先放在出生點。
* **46 級終極拓荒弓**：換上 **砲火弓 (Artillery Bow)** 與 **上弦箭袋 (Primed Quiver)**。砲火弓基礎物傷極高，**高 `% 物理傷害` 詞綴幾乎勝過所有組合**。

---

## 三、拓荒裝備詞綴、藥劑與實戰操作速查

### 藥劑與詞綴優先度
* **藥劑升級等級**：10、16、23、30、40、50、60 級一到立刻向商人買新階。
  * **生命藥劑**：首選 **「部分回復量立即生效」**。
  * **魔力藥劑**：提高回復量 或 **「每秒獲得充能」**。
* **弓**：`% 提高物理傷害`（最強） ＞ `火／冰／電點傷`（高 `%phys` 時物理點傷最佳） ＞ `攻速` ＞ `+所有投射物技能等級`。（拓荒期忽略暴擊詞綴）
* **箭袋**：直接比面板 DPS（看 `+1 投射物等級`、`攻擊元素點傷`、`攻速`、`弓類傷害`）。
* **鞋子**：**移動速度絕對剛需**！寧可全程穿跑速藍鞋也不換沒跑速的黃鞋。
* **手套／戒指**：`攻擊元素／物理點傷` ＞ `攻速（僅手套）` ＞ `生命` ＞ `抗性`。（偷取對元素傷幾乎無效）
* **頭盔／胸甲／腰帶**：`高生命` ＞ `抗性` ＞ `力量（僅腰帶）` ＞ `高閃避底材（30–40 級後單件給 30–40% 閃避率的胸甲很香）`。
* **項鍊**：劇情極稀少，看 `屬性` ＞ `生命` ＞ `抗性` ＞ `精魂`。
* **抗性與賣裝**：劇情不強求 75% 滿抗，但留好各單抗戒指打單屬性王時切換；有品質武器分解換磨刀石，**所有黃裝直接賣店存金幣到第 3、4 章賭博**。

### 實戰操作手法 (How it Plays)
* **前期（閃電箭矢時期）**：清圖射 **閃電箭矢**；打王插 3–4 根 **雷霆之杖** ＋ 每 8 秒補 **寒霜爆 (-20% 抗)** ＋ 開 **冰鏃箭矢** ＋ **彈幕** 接 **閃電箭矢** 連鎖引爆。
* **轉型後（冰霜射擊＋狙擊）**：
  * **清圖**：**冰霜射擊** 主攻，大群怪／稀有怪補 **冰鏃箭矢** 與 **凍結印記**。
  * **打王**：頭目出生前放 **龍捲射擊** ＋ 開 **冰鏃箭矢** → 掛 **凍結印記** → 射 **冰霜射擊**（或補 **凍結齊射**）直到**冰凍頭目** → 冰凍瞬間開 **彈幕 (Barrage)** 接 **完美時機狙擊 (Snipe)**（彈幕會完整複製完美狙擊，裝備好直接一箭秒王！）。
* **作者補充 (Fubgun)**：*「第 1 章弓系確實偏弱，但只要解鎖 **冰霜射擊**，這套流派就會立刻起飛橫掃全場。」*

---

## 四、劇情戰役永久獎勵選擇 (Quest Rewards — 拓荒與終局共用)

| 區域／任務 | 推薦永久獎勵 |
| :--- | :--- |
| **泰坦山谷 — 徽章 (Valley of the Titans — Medallion)** | `護符充能獲得提高 30%` / `+1 護符欄位` |
| **劇毒墓穴 — 毒液藥劑 (The Venom Crypts — Venom Draught)** | `暈眩門檻提高 25%` |
| **瓦卡帕努島 — 巨白之靈 (Whakapanu Island — Great White One)** | `全域護甲、閃避與能量護盾提高 +30%` |
| **亡者大廳 — 塔赫亞試煉 (Halls of the Dead — Tawhoa's Test)** | `+5 敏捷` |
| **廢棄監獄 — 正義女神 (Abandoned Prison — Goddess of Justice)** | `藥劑生命回復提高 30%` |
| **亡者大廳 — 塔薩里奧試煉 (Halls of the Dead — Tasalio's Test)** | `+5% 冰冷抗性` |
| **亡者大廳 — 納馬乎試煉 (Halls of the Dead — Ngamahu's Test)** | `+5% 火焰抗性` |
| **亡者大廳 — 部落藥劑 (Halls of the Dead — Tribal Medicine)** | `全域護甲、閃避與能量護盾提高 +30%` |

---

# 第二篇：終局完整攻略 (Endgame Guide — 1.0 瓦爾克拉斯的征服者)

## 一、終局總覽與昇華順序

這是我的 **冰霜射擊銳眼 (Ice Shot Deadeye)** 終局攻略。流派擁有極致的清圖速度與 **狙擊 (Snipe)** 秒王能力，裝備成型後能一箭秒殺所有頭目；到極大後期裝備夠頂時，甚至可以拿掉狙擊，變成純一鍵刷圖＋打王流派，堪稱目前最強弓系流派。

### 銳眼 (Deadeye) 完整 4 階昇華順序
1. **投射物近距專精 / 零點射擊 (Projectile Proximity Specialisation / Point Blank)**
2. **無限彈藥 (Endless Munitions)**
3. **集風 (Gathering Winds)**
4. **幻影銳眼 (Mirage Deadeye)**

### 武器組切換 (Weapon Swap) 設定（31 級起一路沿用至終局）
* **武器組 1 (Weapon Set 1)**：所有主力輸出技能。
* **武器組 2 (Weapon Set 2)**：僅放 **凍結印記 (Freezing Mark)**，將武器組 2 天賦點全部投資在天賦樹下方的印記強化節點。
* *（1.0 機制備註：切換至武器組 2 施放凍結印記時，**幻影銳眼** 與 **幻影射手** 會暫時停用，但只要切回武器組 1 施放任意攻擊技能就會立即自動重新啟用。）*

---

## 二、終局 4 階段配置 (Endgame Variants)

### 終局階段 1：拓圖初期 (`Early`)
> **定位**：剛進異界地圖／初期開荒配置，純 SSF 或極少量交易即可取得，採**無暴擊＋純血量／閃避**架構。

* **輔助寶石屬性需求**：力量 45 • 敏捷 75 • 智慧 50 ｜ **精魂預算**：120

#### 技能連線（依優先度排列，未滿 6 連由最後一顆開始拔）
1. **冰霜射擊 (Ice Shot)** *(武器組 1)* — 元素武裝 II (Elemental Armament II)、霜咬 II (Ice Bite II)、快速攻擊 II (Rapid Attacks II)、分岔 (Fork)
2. **狙擊 (Snipe)** *(武器組 1)* — 元素武裝 II、集中效應 (Concentrated Area)、元素集中 (Elemental Focus)、機會之窗 II (Window of Opportunity II)、近戰搏鬥 II (Close Combat II)
3. **龍捲射擊 (Tornado Shot)** *(武器組 1)* — 延長持續時間 II、過剩 II (Overabundance II)、耐久 (Durability)
4. **冰鏃箭矢 (Ice-Tipped Arrows)** *(武器組 1)* — 擴大範圍 II (Magnified Area II)、元素武裝 II、短暫引信 I (Short Fuse I)、遠射 II (Longshot II)
5. **凍結印記 (Freezing Mark)** *(武器組 2)* — 虹吸印記 II (Mark of Siphoning II)、蓄電印記 (Charged Mark)、永恆印記 (Eternal Mark)、延長持續時間 II
6. **彈幕 (Barrage)** *(武器組 1)* — 冷卻回復 II (Cooldown Recovery II)、永續充能 (Perpetual Charge)、快速施法 II (Rapid Casting II)
7. **冰霜之捷 (Herald of Ice)** *(精魂 30)* — 擴大範圍 II、元素武裝 II、遠射 II、冰冷協調 (Cold Attunement)
8. **戰鬥狂怒 (Combat Frenzy)** *(精魂 30)* — 充能滿盈 II (Charge Profusion II)
9. **幻影射手 (Mirage Archer)** *(精魂 60)* — 冰霜射擊、元素武裝 II、深思熟慮 (Deliberation)、快速攻擊 II
10. **幻影銳眼 (Mirage Deadeye)** *(昇華技能)* — 冰霜射擊、元素武裝 II、深思熟慮、快速攻擊 II

#### 關鍵備註與裝備
* **6 連優先序**：`狙擊` → `冰霜射擊` → `冰霜之捷` → `凍結印記`
* **品質優先序**：`凍結印記` → `冰霜之捷` → `狙擊` → `冰霜射擊`
* **重要**：**不要使用「元素武裝 III (Elemental Armament III)」**，只用 II 級即可！
* **精魂不足替代方案**：可拔掉精魂 60 的 **幻影射手 (Mirage Archer)**，改開 **風舞者 (Wind Dancer)**（連 **致盲 II (Blind II)** ＋ **擊退 (Knockback)**）。
* **初期刷圖／打王操作**：刷圖維持 20 秒的 **凍結印記** 增益＋狂射冰霜射擊即可，**狙擊** 只拿來打地圖頭目。打王前先放 **龍捲射擊** ＋ **冰鏃箭矢** → 冰霜射擊凍住 → 確認地上仍有龍捲射擊後開 **彈幕** 接 **狙擊**。
* **推薦裝備基底**：**毀滅者之弓 (Obliterator Bow)**、**速射箭袋 (Volant Quiver)**、三相戒指 (Prismatic Ring) ×2、星辰護身符 (Stellar Amulet)、海盜外套 (Corsair Coat)、宏偉護腕 (Grand Bracers)、沙漠帽 (Desert Cap)、生皮腰帶 (Rawhide Belt)、騎兵長靴 (Cavalry Boots)。
* **藥劑與護符**：瞬回生命藥劑、高回魔力藥劑、**解凍護符 (Thawing Charm)**、**白銀護符 (Silver Charm)**、**滅火護符 (Dousing Charm)**。
* **天賦（75 級盤）**：60–65 級進圖後慢慢補齊，缺生存先點閃避／偏斜節點，否則全點傷害；若箭袋有投射物速度，務必點出 **羽毛箭羽 (Feathered Fletching)**。

---

### 終局階段 2：無暴擊中期 (`non-crit Midgame`)
> **定位**：可擊殺所有任務版巔峰頭目 (Pinnacle Bosses)，依然適合 SSF 或低交易成本，維持**無暴擊＋純血量／閃避**。

* **輔助寶石屬性需求**：力量 45 • 敏捷 85 • 智慧 60 ｜ **精魂預算**：120

#### 技能升級變更（與 Early 相比）
* **冰霜射擊**：新增第 5 輔助 **冰冷協調 (Cold Attunement)**。*(打巔峰頭目不需要 **分岔 (Fork)**，強烈建議換成 **冰凍 (Freeze)**！)*
* **龍捲射擊**：新增第 4 輔助 **致盲 II (Blind II)**。
* **冰霜之捷**：新增第 5 輔助 **元素集中 (Elemental Focus)**。
* **幻影銳眼**：新增第 5 輔助 **冷卻回復 II (Cooldown Recovery II)**。
* **6 連優先序**：`狙擊` → `冰霜射擊` → `冰霜之捷`。
* **藥劑升級**：魔力藥劑升級為傳奇藥劑 **拉維安加之泉 (Lavianga's Spirits)**。
* **天賦（90 級盤）**：**敏捷達 161 後，剩餘屬性小點改點力量撐血量**；箭袋有投射物速度務必點 **羽毛箭羽 (Feathered Fletching)**。

#### 魔力續航解決方案 (Mana Issues)
> **必備提醒**：務必在天賦樹插一顆帶有 **「擊殺回復 2% 魔力」** 的藍寶石珠寶！
1. 使用一般「提高回復量」的魔力藥劑並記得按，搭配 2% 擊殺回魔珠寶即可輕鬆續航。
2. 花 3 點天賦點出 **節能施法 (Conservative Casting)**。
3. 拔掉 **風舞者**，改開 **魔力痕跡 (Mana Remnants)**（連 **和諧痕跡 II (Harmonic Remnants II)**、**痕跡效力 III (Remnant Potency III)**、**卡塔爾的復甦 (Khatal's Rejuvenation)**；用卡塔爾需搭配 **達拉的渴望 (Dialla's Desire)** 或點 1 點捷光環保留）。

---

### 終局階段 3：無暴擊混盾轉型 (`non-crit Hybrid swap`)
> **定位**：從純血閃轉型為 **閃避＋能量護盾混血防禦 (EV/ES Hybrid)**，能讓你的**最大承傷上限 (Max Hit) 直接翻倍以上**！*(也可以先轉暴擊再轉混盾，但暴擊裝通常貴得多。)*

* **輔助寶石屬性需求**：力量 45 • 敏捷 90 • 智慧 60 ｜ **精魂預算**：120

#### 技能變更（與 Midgame 相比）
* **幽魂之舞 (Ghost Dance)** *(精魂 30，取代戰鬥狂怒)* — **冷卻回復 II (Cooldown Recovery II)**。**注意：幽魂之舞必須拉到 20% 品質！**
* **幻影射手 (Mirage Archer)**：新增第 5 輔助 **冷卻回復 II**。
* **技能格取捨**：此時技能格很緊，若你有 **150 精魂**，可拔掉 **冰鏃箭矢** 來補開 **風舞者**（防禦）或 **戰鬥狂怒**（1 顆狂怒球約給狙擊 20% 更多傷害，且打巔峰王最多只會拿到 1 顆，裝備夠好後可省掉）；若不喜歡 **幻影射手** 也可拔掉換上述光環。

#### 混盾轉型裝備要點
* **核心防具更換**：
  * **頭盔**：換成你能買到**最高能量護盾的純 ES 頭**，例如 **先祖寶冠 (Ancestral Tiara)**（配合天賦 **欺詐面具 Subterfuge Mask**，且頭盔通常需補智慧）。
  * **胸甲**：維持極高閃避的 **海盜外套 (Corsair Coat)**，這是讓 **幽魂之舞** 高效回盾的唯一來源！
  * **鞋子**：換成高素質的 **閃避／護盾混血鞋**，例如 **刃紋鞋 (Bladed Shoes)**。
* **護符升級**：傳奇解凍護符 **萌芽希望 (Nascent Hope)**、傳奇白銀護符 **斧落之時 (The Fall of the Axe)**、**滅火護符 (Dousing Charm)**。
* **天賦（95 級盤）**：等級不足時先略過部分混盾節點；161 敏後轉點力量撐血。

---

### 終局階段 4：終極畢業版 (`Uber Endgame` — 2026/12/20 更新)
> **定位**：冰霜射擊銳眼的高造價頂配版本（`activeVariantId,3`），大幅強化輸出、護符與三色珠寶擊中減益體系。

* **輔助寶石屬性需求**：力量 45 • 敏捷 100 • 智慧 60 ｜ **精魂預算**：150

#### 技能連線
1. **冰霜射擊 (Ice Shot)** *(武器組 1)* — 元素武裝 II (Elemental Armament II)、霜咬 II (Ice Bite II)、快速攻擊 II (Rapid Attacks II)、分岔 (Fork)、重型投射物 II (Heavy Projectiles II) *(可選用海里的拉弓 Hyrri's Draw)*
2. **狙擊 (Snipe)** *(武器組 1)* — 元素武裝 II、集中效應 (Concentrated Area)、元素集中 (Elemental Focus)、機會之窗 II (Window of Opportunity II)、重型投射物 II
3. **熾炎漩渦 (Blazing Vortex)** *(武器組 2，由傳奇武器「希望之焰 The Flame of Hope」賦予，取代龍捲射擊)* — 多重射擊 II (Multishot II)、冷卻回復 II (Cooldown Recovery II)、耐久 II (Durability II)、集中效應、快速攻擊 II
4. **彈幕 (Barrage)** *(武器組 1)* — 冷卻回復 II、永續充能 (Perpetual Charge)、快速施法 II (Rapid Casting II)
5. **凍結印記 (Freezing Mark)** *(武器組 2)* — 啟發 (Innervate)、蓄電印記 (Charged Mark)、永恆印記 (Eternal Mark)、延長持續時間 II
6. **寒霜爆 (Frost Bomb)** *(武器組 2)* — 強效曝曬 (Potent Exposure)、延長持續時間 II、擴大範圍 II (Magnified Area II)、效率 II (Efficiency II)
7. **冰霜之捷 (Herald of Ice)** *(精魂 30)* — 擴大範圍 II、元素武裝 II、遠射 II (Longshot II)、冰冷協調 (Cold Attunement)、元素集中
8. **風舞者 (Wind Dancer)** *(精魂 30，需 145+ 精魂)* — 擊退 (Knockback) *(註：1.0 已移除 Blind／Blind II 輔助寶石)*
9. **幽魂之舞 (Ghost Dance)** *(精魂 30，需 20% 品質／可配達拉的渴望)* — 冷卻回復 II
10. **幻影射手 (Mirage Archer)** *(精魂 60)* — 冰霜射擊、元素武裝 II、深思熟慮 (Deliberation)、快速攻擊 II、冷卻回復 II
11. **幻影銳眼 (Mirage Deadeye)** *(昇華技能)* — 冰霜射擊、元素武裝 II、快速攻擊 II、深思熟慮、冷卻回復 II

* **武器組分配**：**寒霜爆** 與 **凍結印記**（及希望之焰附帶的 **熾炎漩渦**）放 **武器組 2**，其餘輸出技能全放 **武器組 1**。

#### 核心畢業裝備與三色珠寶致盲機制
* **主手（武器組 1）**：**狂戰者之弓 (Warmonger Bow)**（插 1 顆 `Countess Seske's Rune of Archery`）
* **副手（武器組 1）**：**速射箭袋 (Volant Quiver)**（或 `Cadiro's Gambit`，或 5 洞 `Runeseeker's Call` 插 1×`Saqawal's Rune of the Sky` ＋ 4×`Perfect Storm Rune` 並點天賦 `Arcane Archery`）
* **主手（武器組 2）**：**希望之焰 (The Flame of Hope)**（取代龍捲射擊）
* **胸甲**：**實用主義 (Pragmatism)**（大幅強化護符）
* **頭盔**：**先祖寶冠 (Ancestral Tiara)**（450–500+ 純能量護盾，搭配天賦 **欺詐面具 Subterfuge Mask**）
* **腰帶**：**獵首 (Headhunter)**（或高血／力量／抗性黃腰帶）
* **鞋子**：**絲克瑪涼鞋 (Sekhema Sandals)**（35% 跑速、高 ES、稀有度／抗性）
* **手套**：**宏偉護腕 (Grand Bracers)**（冰／電點傷、攻速、可選 `+2 投射物`）
* **項鍊**：**星辰護身符 (Stellar Amulet)**（`+投射物等級`、**至少 45 精魂**，塗油 **澤洛克的恩賜 Zarokh's Gift**）
* **護符組合**：解凍護符 (Thawing Charm)、斧落之時 (The Fall of the Axe)、成年禮 (Rite of Passage)、滅火護符 (Dousing Charm)、白銀護符 (Silver Charm)、萌芽希望 (Nascent Hope)（可選 `Valako's Roar` 補狂怒球）
* **傳奇珠寶**：**水井之心 (Heart of the Well)**（額外冰／電傷，可兼顧 2% 擊殺回魔）、**蒼白君王之求 (Pale Sovereign's Demand)**（中等狂戰親和拿 33 盛怒）。
* **核心致盲／曝曬／虛弱來源 — 三色稀有珠寶＋「增幅液態憂鬱 (Potent Liquid Melancholy)」**：
  * 由於 1.0 已移除 `Blind`／`Blind II` 輔助寶石，本配置透過在天賦樹中**同時鑲嵌 1 顆藍寶石 (Sapphire)、1 顆紅寶石 (Ruby)、1 顆綠寶石 (Emerald)**，並對這三顆稀有珠寶使用通貨 **增幅液態憂鬱 (Potent Liquid Melancholy)**（隨機移除 1 詞並新增必出工藝後綴）：
    * **綠寶石 (Emerald) 後綴**：場上同時有紅、藍寶石 → **擊中時致盲敵人 (Blind on hit)**
    * **藍寶石 (Sapphire) 後綴**：場上同時有紅、綠寶石 → **擊中時施加元素曝曬 (Exposure on hit)**
    * **紅寶石 (Ruby) 後綴**：場上同時有綠、藍寶石 → **擊中時使敵人虛弱 (Debilitate on hit)**
  * *註：三色各 1 顆上增幅液態憂鬱即可，其餘珠寶不需重複使用；詞綴優先選攻擊／元素傷、暴傷、最大 ES（僅藍寶石）、攻速（僅綠寶石），並於藍寶石或水井之心補 2% 擊殺回魔。*

---

## 三、終局裝備詞綴、符文、珠寶與塗油總表

* **基本門檻**：火／冰／電抗性必滿 **75%**；混沌抗性非強制滿抗，建議目標 **30%–50%**。通常需在裝備補 1–2 條屬性（腰帶解力量，戒指或項鍊解智慧）。
* **弓**：買／做你負擔得起的最高元素／物理 DPS 弓，**毀滅者之弓 (Obliterator Bow)** 基礎傷害極高且負面詞綴幾乎無感，為首選基底；武器插 **高階鍛鐵符文 (Greater Iron Rune)** 增傷最高。
* **箭袋**：挑高點傷、弓傷、投射物速度＋攻速（盡量湊齊 3–4 條有效輸出詞）。
* **項鍊**：首選 **`+投射物技能等級`**（轉暴擊後補暴率／暴傷），可補屬性與抗性。**項鍊務必至少有 30 精魂**，才能開齊所有精魂技能！
* **頭盔**：初期穿高血／閃避／抗性；轉混盾後換純高 ES 頭搭配天賦 **欺詐面具 (Subterfuge Mask)**。
* **胸甲**：極高閃避胸甲（搭配天賦 **野獸之皮 Beastial Skin** 收益極大），插 **高階鍛鐵符文 (Greater Iron Rune)**。
* **鞋子**：最高跑速為第一優先，其次高生命與抗性。
* **腰帶**：前期找高血／力量／抗性，最終目標 **獵首 (Headhunter)**。
* **物品稀有度 (Rarity)**：若想高效打寶，建議在不犧牲傷害與生存的前提下盡量撐到 **100%** 以上。
* **珠寶 (Jewels)**：
  * 必備 1 顆 **「擊殺回復 2% 魔力」藍寶石珠寶**（打王魔力靠凍結印記連 **虹吸印記 II ＋ 永恆印記** 解決）。
  * 一般珠寶找：攻擊傷害、元素傷害、移動速度、箭袋效果加成、投射物傷害、攻速、暴率／暴傷。
  * 終極傳奇珠寶：**水井之心 (Heart of the Well)**（雙「獲得額外元素傷害」詞綴）與 **力抗黑暗 (Against the Darkness)**（雙「獲得額外元素傷害」詞綴）。
* **項鍊塗油 (Anoint)**：**鋸齒刀鋒 (Serrated Edges)**（便宜又實用的輸出塗油，轉暴擊後更強；*註：1.0 社群回報該天賦點可能已調整或移除，請以遊戲內塗油清單為準*）。

---

## 四、終局 7 大部位工藝鍛造指南 (Crafting Guide)

### 1. 無暴擊終局弓（ilvl 75+）
* **最佳基底**：**毀滅者之弓 (Obliterator Bow)** 或 **狂戰者之弓 (Warmonger Bow)**。
* **起手**：購買或用蛻變／增幅洗出**高階 `% 物理傷害`**（越高級越好，記得先增幅滿 2 詞）。
1. 使用 **高階磨蝕精髓 (Greater Essence of Abrasion)** → 保底賦予 **T3 物理點傷**。
2. 使用 **左旋死靈術之兆 (Omen of Sinistral Necromancy)** ＋ **顎骨 (Jawbone)** 揭露一條前綴（視市價決定是否搭配 **深淵迴響之兆 Omen of Abyssal Echoes**）→ 目標揭露**高階元素點傷（冰冷點傷最佳）**。
3. 最後看基底好壞與通貨物價，使用 **高階／完美崇高石** 搭配 **大喜悅之兆 (Omen of Greater Exaltation)** 補滿最後 2 條詞綴。

### 2. 暴擊終局弓（ilvl 75+）
* **起手**：同上，準備高階 `% 物理傷害` 的 **毀滅者之弓** 或 **狂戰者之弓**（已增幅）。
1. 使用 **高階尋覓精髓 (Greater Essence of Seeking)** → 保底賦予 **T3 暴擊率**。
2. 使用 **左旋死靈術之兆 (Omen of Sinistral Necromancy)** ＋ **顎骨 (Jawbone)** 揭露一條前綴（可搭 **深淵迴響之兆**，聯盟初期遠古顎骨也很便宜）→ 目標揭露**高階物理點傷**（高階元素點傷亦可）。
3. 使用 **高階／完美崇高石** ＋ **大喜悅之兆 (Omen of Greater Exaltation)** 補滿最後 2 詞。

### 3. 箭袋（ilvl 75+）— 平價法
1. 用完美（或高階）蛻變／增幅洗出 2 條好詞（前綴：點傷或弓傷；後綴：`+1`、暴擊或攻速）。
2. 用完美富豪石賭第 3 條好詞（出後綴最理想）。
3. 若富豪歪掉，可用高階混沌石賭替換掉爛詞（2/3 機率會毀掉）。
4. 使用 **右旋死靈術之兆 (Omen of Dextral Necromancy)** ＋ **顎骨 (Jawbone)**；若原本已是 3 條神詞務必搭配 **深淵迴響之兆**。
5. 若後綴出神詞，使用 **完美崇高石 ＋ 雙倍崇高預兆 (Double Exalt Omen)** 收尾。

### 4. 箭袋（ilvl 75+）— 高階法
* 若洗出後綴 `+2 等級／暴擊` ＋ 前綴 `T1 點傷`：先對後綴上顎骨，然後賭 **1/3 破裂 (Fracture)**（歪了就改走上面的平價法）。
* 若成功**破裂點傷**：用崇高補 1 條前綴，接著用 **狂亂精髓 (Essence of Hysteria)** ＋ **左旋結晶之兆 (Omen of Sinistral Crystallisation)** 達成 **100% 必出前綴弓類傷害**。
* 最後一條前綴直接砸完美崇高祈禱別出命中；若已湊齊 5 條神詞，最後一條後綴用 **深淵迴響之兆 ＋ 光明之兆 (Omen of Light)** 反覆重洗直到出暴擊或攻速。

### 5. `+3 投射物` 終局項鍊（ilvl 80；ilvl 82 可出 T1 抗性）
> 大致為確定性鍛造但造價高昂，只需 1 個破裂基底。
1. 自己破裂或直接買一條 **破裂 `+3 投射物技能等級`** 項鍊。
2. 用剝離石 (Annul) 剝到只剩 2 詞（破裂詞＋1 隨機詞）。
3. 混沌石洗到出 **T1 或 T2 精魂 (Spirit)**。
4. 用 **右旋喜悅之兆 (Omen of Dextral Exaltation)** ＋ 1 顆崇高石補 1 條後綴。
5. 使用 **右旋結晶之兆 (Omen of Dextral Crystallisation)** ＋ **強化精髓 (Essence of Enhancement)**。
6. 用想要的元素催化劑（**托沃 Tul、索伏 Xoph 或艾許 Esh**）將項鍊打到 **20% 品質**。
7. 使用 **完美崇高石** ＋ **右旋喜悅之兆** ＋ **催化喜悅之兆 (Omen of Catalysing Exaltation)** → 極高機率出對應抗性。
8. 若出了抗性就重複步驟 7（可沿用同一催化劑，仍有機會出全抗）；若沒出抗性或好詞（暴擊／稀有度），則需用剝離石或 **鎖骨 (Collarbone) ＋ 右旋死靈術之兆 ＋ 光明之兆** 移除重來。
9. 最後用 **鎖骨 ＋ 深淵迴響之兆 ＋ 光明之兆** 反覆揭露直到出理想的最後一條前綴。

### 6. 高能量護盾頭盔（ilvl 78+）
* **平價穩健法**：
  1. 買或用完美蛻變／增幅洗出 **T1 `+能量護盾`**。
  2. 使用 **高階強化精髓 (Greater Essence of Enhancement)**。
  3. 使用 **左旋死靈術之兆** ＋ **保存的肋骨 (Preserved Rib)**。
  4. 揭露並選擇任意 **複合 `% 能量護盾`**。
  5. 若複合 `%ES` 為 T1，用 **完美崇高 ＋ 大喜悅之兆** 補後綴；否則用 **高階崇高** 收尾即可。
  6. 若前後綴極品，先打好插槽後用 **瓦爾灌注器 (Vaal Infusers)** 收尾（有機會汙染但不會毀裝）。
* **平價賭三 T1 前綴法**：
  1. 洗出 **T1 `%ES` 或 `+ES`**；若帶好後綴（抗性／暴擊／稀有度）就上抗性或稀有度精髓。
  2. **左旋死靈術之兆 ＋ 保存的肋骨**，接著 **高階崇高 ＋ 大喜悅之兆**。
  3. 目標揭露 T3/T2/T1 複合前綴，可搭 **深淵迴響之兆** 賭高階。
  4. 前綴高階一樣以 **瓦爾灌注器** 收尾。

### 7. 高階翠綠珠寶 (Emerald Jewels — 高造價)
1. 買或破裂 **「攻擊暴擊傷害加成」**（目標 20%）。
2. 混沌石洗出 **「提高暴擊率」**。
3. 湊滿 4 詞珠寶後，使用 **強效輕蔑之液 (Potent Liquid Contempt)**（若洗掉暴擊後綴就回到步驟 2）。
4. 使用 **保存的頭骨 (Preserved Cranium)** 搭配 **深淵迴響之兆 ＋ 光明之兆**，直到揭露出 **攻擊速度**。
5. 用 **左旋剝離之兆 (Omen of Sinistral Annulment)** 剝掉前綴（若沒剝中 `+1 後綴` 詞綴就需重複一次）。
6. 移除 `+1 後綴` 詞後，崇高石補到 5 詞。
7. 混沌石洗出 1 條好前綴（投射物傷、元素傷、對稀有怪傷害、攻擊傷害）。
8. 最後使用 **強效兇猛之液 (Potent Liquid of Ferocity)** 賭 50/50 收尾；若洗掉好前綴就回到步驟 7。

---

## 五、1.0 正式版實戰社群備註

* 截至 2026/12/20，Fubgun 的 1.0 終局盤已擴充為 `Early`、`Midgame`、`Hybrid swap`、`Uber Endgame` 四套配置。
* 1.0 版本中 **幻影射手 (Mirage Archer)** 的保留效率已調整為 20%（原為 40%），且 `Blind`／`Blind II` 輔助寶石已從遊戲中移除，終局改由三色珠寶＋**增幅液態憂鬱 (Potent Liquid Melancholy)** 取得擊中致盲。
