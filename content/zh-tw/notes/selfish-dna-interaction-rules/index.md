---
title: "從「自私 DNA」到作用規則的演化"
date: 2026-11-16
lastmod: 2026-12-07
draft: false
tags: ["Evolutionary Biology", "Gene Regulation", "Noncoding DNA", "Dynamical Systems"]
summary: "從非編碼 DNA 與果蠅影子增強子出發，探討調控網路如何維持功能穩定、導引遺傳變異的表現方向，以及生物如何改變後續的環境與選擇條件，並以共同模型連接三個尺度的演化可達性。"
math: true
doi: "10.5281/zenodo.24914785"
concept_doi: "10.5281/zenodo.24914784"
zenodo: "https://zenodo.org/records/24914785"
license: "CC BY 4.0"
license_url: "https://creativecommons.org/licenses/by/4.0/"
---

## 非編碼基因組、生命功能與演化可能性的跨尺度研究

**作者：** Chih-Ming Wang  
**稿件性質：** 理論研究文章（未經同儕審查）  
**配套文章：** 《演化改寫的，是生命的可能性》

## 摘要

生命功能如何由遺傳材料、分子之間的作用及環境條件共同形成？本文從非編碼 DNA 和果蠅影子增強子的研究出發，探討三種相互關聯的作用：調控網路如何維持功能的穩定，如何改變遺傳變異的表現方向，以及生物活動如何改變後續的環境與選擇條件。透過基因型、細胞動態、表現型與族群更新的共同模型，本文將這些作用連接到三個尺度的演化可達性，並提出可用干預、時間序列及跨代觀測檢驗的研究問題。正文以生物案例和基本數學關係展開，附錄提供模型、推導與實驗設計。

**關鍵詞：** 非編碼 DNA；基因調控；動態穩健性；表現型映射；遺傳變異；生態—演化回饋；可達性。

## 先說結論

果蠅幼蟲身上的細毛，是一個很好的研究起點。有些基因直接影響細毛形成，有些調控序列則在發育受到干擾時幫助維持正常結果。這個看似微小的差異，讓我們有機會重新理解生命功能是如何形成的。

本文希望說清楚四個相互連接的觀點：

1. 功能取決於基底元件，也取決於使這些元件能夠共同作用的條件。
2. 某些作用不容易從平常的表現型看出，卻可能在波動、回復或環境壓力下顯現。
3. 遺傳變異經過內部作用與調控後，可能在特定表現型方向上被放大或抑制。
4. 生物的活動會改變所處的環境，進一步改變下一代的選擇條件。

這些觀點各有既有研究基礎。本文的嘗試，是用一組彼此銜接的數學關係把它們放在同一個研究架構中，理解生命的作用條件如何被演化逐步改變。

## 1. 從「沒用的 DNA」開始

DNA（deoxyribonucleic acid，去氧核糖核酸）承載可遺傳的序列資訊，但人類基因組中只有約 1–2% 的序列直接編碼蛋白質。其餘部分包括調控區、功能性 RNA（ribonucleic acid，核糖核酸）的相關序列、重複元件，以及長期演化留下的痕跡。

2012 年，「DNA 元件百科全書」（Encyclopedia of DNA Elements，簡稱 ENCODE）計畫報告，人類基因組中很大比例的區域具有可偵測的生化活動，引發了非編碼 DNA 是否普遍具有功能的討論。後續研究指出，分子活動、干預造成的可觀測效應，以及受自然選擇維持的功能，是不同層次的證據。[1][2][3][4]

「自私 DNA」提供了另一個理解方向：一些序列能透過自身的傳播能力增加拷貝，即使它們對宿主沒有益處。人類基因組中的長散在核元件第一型（long interspersed nuclear element-1，LINE-1）、Alu 等重複元件，保存了這些活動的歷史。族群遺傳學也指出，遺傳漂變及輕微有害突變的累積，是理解基因組結構的重要途徑。[5][6][7][8]

因此，我們可以把原來「哪些 DNA 有用」的問題換成一個更具體的問題：**哪些可遺傳的條件，透過哪些作用關係，使生命功能得以形成、維持或改變？**

## 2. 果蠅細毛：從基底到功能

果蠅幼蟲表皮細毛的形成，需要 *shavenbaby*（*svb*）基因及其下游的發育作用網路。增強子（enhancer）是能調節基因轉錄的 DNA 元件；有些增強子具有部分重疊的時空作用，被稱為影子增強子（shadow enhancer）。

2010 年，Frankel 等人移除果蠅基因組中一段包含兩個次級增強子 Z 與 DG2 的區域。適宜溫度下，幼蟲細毛只有輕微缺陷；在偏高或偏低的溫度下，缺陷明顯增加。研究者利用 Z 驅動 *svb* 表達的轉基因構造，使特定受影響區域的細毛數量恢復正常。同年，果蠅 *snail* 基因的研究也顯示影子增強子能在不利條件下維持發育的穩健性。[9][10]

這個例子能幫助我們理解本文後面使用的數學變數：

| 變數 | 在果蠅案例中的意義 |
|---|---|
| \(g\)：遺傳條件 | 增強子的配置、*svb* 及其他相關基因 |
| \(z\)：內部狀態 | 基因表達、染色質及相關分子活動 |
| \(e\)：環境 | 發育時的溫度等條件 |
| \(\phi\)：表現型 | 幼蟲特定區域的細毛數量或分布 |
| \(\tau\)：回復時間 | 內部狀態受擾動後的回復尺度（本文建議量測的指標） |

DNA 經轉錄產生 RNA，部分 RNA 再經翻譯形成蛋白質。蛋白質、功能性 RNA、染色質及其他分子又相互作用，形成細胞內持續運作的調控網路。同一份基因組能在不同細胞中形成不同功能，正是由於分子狀態與有效作用關係有所不同。

我們可以用以下分析順序來理解功能的形成：

> **基底與遺傳條件 → 分子轉換、耦合與調控 → 動態細胞狀態 → 功能展現。**

其中包含許多回饋，並不是一條單向的流水線。令 \(z\) 表示內部狀態，則最基本的數學關係是

\[
\dot z=\mathcal F_g(z,e),\qquad \phi=\Pi(z,g,e).
\]

第一式說明系統如何運作，第二式說明這些作用如何展現為我們觀測的特徵。完整模型還會納入發育歷史與對環境的輸出（附錄 A.1）。

### 2.1 因果錨點與支撐作用

若改變一個基因會使某項特徵明顯改變，我們便找到了該條件下的重要作用點，本文稱之為**因果錨點**。但要讓這個作用在適當時間、位置與環境中實現，往往還需要其他分子與調控關係共同參與，這些就是可能的**支撐作用**。

果蠅的 *svb* 可以作為細毛形成的關鍵作用點，而影子增強子的實驗則讓我們看見支撐作用的條件依賴性。當環境改變，原本較小的表現型效應可能變得顯著。錨點與支撐描述的是特定實驗中的因果角色，而非基因永久不變的身分。這一觀察與全基因模型（omnigenic model）以及因果差異製造的研究有所呼應。[11][12][13]

### 2.2 作用能力、作用條件與輸出展現

為什麼一個元件在某種條件下看似沒有作用，換一個條件卻可能變得重要？張量提供了一種簡單的數學描述方式：將元件、作用條件與輸出方向之間的關係一起表示，而不是只看元件與單一輸出的關係。

假設系統中有兩個元件分量 \(x_1,x_2\)，有兩個可觀測的輸出分量 \(r_1,r_2\)，而 \(h\) 代表某項環境或調控條件。考慮以下示意模型（本節符號只用於這個例子）：

\[
\begin{pmatrix}r_1\\r_2\end{pmatrix}
=\begin{pmatrix}1&wh\\0&1\end{pmatrix}
\begin{pmatrix}x_1\\x_2\end{pmatrix},
\qquad
r_1=x_1+whx_2,\quad r_2=x_2.
\]

其中 \(w\) 表示既有的耦合強度。令 \(w=1\)、\(x_1=2\)、\(x_2=3\)。當 \(h=0\) 時，第一個輸出為 2；當 \(h=1\) 時，它變成 5。兩個元件及耦合強度都沒有改變，改變的只是作用條件。此外，即使在 \(h=0\) 時，\(x_2\) 仍然參與第二個輸出。如果我們只觀察第一個輸出，就會錯過這部分作用。

用張量的語言，可以將這個例子寫成 \(r^i=T^i{}_{jk}x^j q^k\)，其中 \(q=(1,h)\) 表示條件，\(T\) 描述元件與條件的共同作用如何對應到各個輸出分量，重複指標表示求和。**作用結構可以存在，但它在某個輸出方向上的有效作用，仍取決於當下的條件。**

機器學習提供了另一個容易理解的運作示例。在一個已訓練的模型中，權重可以保持不變，但不同輸入會啟動不同的內部作用；某條作用路徑在這次輸入沒有貢獻，在另一次輸入卻可能很重要。訓練還可以改變權重，使原有的作用能力形成新的輸出關係。在上述例子裡，\(h\) 的改變示意條件的改變，\(w\) 的改變則示意作用結構的改變。生物演化透過遺傳變異、選擇及漂變改變跨世代的調控結構；機器學習則以訓練更新模型。兩者在此共同展示的是條件性作用與作用結構的改變。

回到果蠅的例子，影子增強子在不同溫度下具有不同的表現型效應，正讓我們看見研究作用條件的重要性。當某項作用未出現在所觀察的輸出中，值得進一步了解它是否在其他條件、其他輸出方向或動態過程中顯現。下一節將從功能的穩定維持來看這個問題。

## 3. 讓功能得以維持：動態緩衝

假設某個細胞狀態的正常值為 \(x^*\)。受到擾動後，它會逐漸回到正常值。若兩種調控配置具有相同的平衡位置，但回復速度不同，只觀察最後的結果，就無法辨識這個差異。

一個簡單的數學模型是 Ornstein–Uhlenbeck（OU，線性隨機回復）過程：

\[
dx=-a(x-x^*)\,dt+\sqrt{2D}\,dW_t.
\]

其中 \(a>0\) 是回復率，\(D\) 是噪聲強度，\(W_t\) 是標準布朗運動。其長期平均值為 \(x^*\)，回復時間為 \(1/a\)，穩態變異數為 \(D/a\)。在相同噪聲下，若回復率提高四倍，平均值仍然相同，但回復時間與變異數均降為四分之一。

這是理解支撐作用的一個簡單例子：**功能的正常表現與功能的穩定維持，是不同的觀測面向。** 影子增強子的研究顯示，特定調控配置可以降低輸入噪聲對基因表達的影響。[14] 因此，研究這類作用時，除了量測平均表現，也可以觀察波動、回復曲線與異常狀態的轉換。

另一個重要案例是熱休克蛋白 90（heat shock protein 90，Hsp90）。它是幫助其他蛋白質維持適當構形的分子伴護蛋白。當其作用受到擾動時，原本不顯著的遺傳差異可能表現在形態上。[15] 這讓我們進一步看到，內部作用條件也會影響遺傳變異如何顯現。

### 3.1 如何從實驗辨識作用？

我們可以比較單一元件干預的主效應，以及與其他元件或環境共同干預時的交互作用（附錄 A.2）：

|  | 交互作用小 | 交互作用大 |
|---|---|---|
| 主效應大 | 顯著因果錨點 | 錨點兼具條件依賴作用 |
| 主效應小 | 目前未辨識作用 | 候選支撐或調節作用 |

在果蠅案例中，適溫與極端溫度的比較提供了條件性作用的證據。完整的角色辨識還需要指定表現型、比較背景與效應門檻。若只量測均值，改變回復速度或波動的元件可能落在左下格，因此動態量測是辨識支撐作用的重要補充。

## 4. 遺傳變異如何被作用網路導流

遺傳變異進入細胞系統後，必須透過分子作用與調控才會成為可觀測差異。即使新突變在某組指定的遺傳參數座標中沒有方向偏好，最後的表現型變異仍可能集中於特定方向。

在穩定平衡附近，令 \(J\) 描述內部狀態的局部動態關係，\(K\) 描述遺傳參數對這些動態的影響。由平衡條件與鏈式法則可得到：

\[
L=\underbrace{\Pi_g}_{\text{直接效應}}-\underbrace{\Pi_zJ^{-1}K}_{\text{經內部作用傳遞的效應}}.
\]

\(L\) 描述遺傳參數的小變化如何傳遞至表現型。第一項來自有效表現型函數對遺傳參數的直接依賴；第二項則經過細胞狀態的改變而形成。這使我們能進一步描述新突變效應的共變異：

\[
M_\phi\simeq LM_gL^T.
\]

若 \(M_g\) 是新突變在遺傳參數上的共變異，\(M_\phi\) 就是它們在表現型上的效應共變異。例如兩個遺傳方向的突變變異相同，但局部敏感度分別為 0.1 與 5，則表現型變異在兩個方向上可以相差 2500 倍。這是附錄 A.3 的示意模型，不是果蠅實驗的測量結果。

這就像雨落在地形上：即使雨量均勻，地形仍會影響水流方向。本文將這種由內部作用結構改變變異效應分布的現象稱為**變異導流**。它與既有的可演化性和發育偏向研究相連；變異被放大的方向是否有利，則取決於選擇環境。[16][17][18]

對演化而言，還需要區分新突變提供的變異，和族群已存在的可遺傳變異。後者才直接進入短期選擇反應的描述；相應的數學關係見附錄 A.3。[19]

### 4.1 相同結果不一定來自相同的內部作用

式中的 \(J^{-1}K\) 還有另一個重要含義：當 \(S\) 為可逆矩陣時，

\[
(SJ)^{-1}(SK)=J^{-1}K.
\]

例如，把整個向量場乘上一個正數，可以維持原有的平衡位置與穩態敏感度，卻改變回復速度。這正是第 3 節所談的現象。為了辨識形成表現型的作用關係，應結合內部狀態的定向遺傳干預與擾動後的時間序列，而不只比較最終輸出。[20]

## 5. 既有元件如何形成新的作用關係

演化可以利用已存在的分子作用能力，也可以改變作用發生的條件。轉座元件（transposable element，TE）及病毒來源的序列提供了幾個很有意思的例子。

**Syncytin（合胞素）** 源自病毒的包膜蛋白。病毒原有的膜融合能力，在哺乳動物演化中被納入胎盤發育的細胞融合過程。不同哺乳動物支系曾獨立利用相關病毒基因。[21][22]

**Arc（activity-regulated cytoskeleton-associated protein，活動調節型細胞骨架相關蛋白）** 與神經突觸可塑性有關，具有逆轉座元件 Gag（group-specific antigen，群特異性抗原）相關的演化背景。它可以組裝成類衣殼結構，參與 RNA 傳遞。四足動物與果蠅的 Arc 有不同的馴化歷史。[23][24]

**MER41** 是內源性逆轉錄病毒衍生的序列。位於 *AIM2*（absent in melanoma 2）基因附近的元件，可參與干擾素 γ（interferon gamma，IFN-γ）誘導的基因表達。移除該元件會影響研究細胞的 AIM2 誘導及相關發炎體反應，重新表達 AIM2 則可恢復下游 caspase-1 活化。[25]

前兩例呈現既有分子能力如何進入新的功能路徑；第三例呈現調控條件的改變。宿主對轉座元件的抑制及條件性啟用，也是調控網路演化的一部分，例如含 Krüppel-associated box（KRAB）結構域的鋅指蛋白（KRAB zinc-finger protein，KZFP）所參與的調節。[26][27][28][29]

在數學模型中，這些改變可以表現為新的耦合係數或作用模組。要判斷某一序列是否真正進入新的功能網路，則需要結合分子活動、干預結果與演化證據。[30]

## 6. 生物也會改變演化的條件

到目前為止，我們主要討論細胞內部的作用。把觀察範圍擴大，會發現生物活動的結果，也可能成為其他生命活動的條件。

生態位建構（niche construction）研究的正是這種雙向作用。例如三刺魚實驗中，不同來源的成魚改變水體的生態條件，這些改變又影響後續幼魚的生長與存活。[31][32]

人類乳糖酶持續性提供了另一個例子。成年後是否持續表達乳糖酶，受到 *LCT*（lactase，乳糖酶基因）附近 *MCM6*（minichromosome maintenance complex component 6）基因內調控區的變異影響。部分人群發展畜牧與成人飲用乳品的生活方式，使這類變異取得新的適應價值。非洲與歐洲人群也曾經由不同調控變異達到相近的表現型。[33][34]

當族群組成逐漸改變，環境也可能隨之改變。稀有突變型通常先面對主要由既有居民塑造的環境；而如果環境回復緩慢，過去族群活動留下的影響就可能延續到下一代。[35]

我們因此得到另一項重要作用：演化的條件本身具有歷史。個體的表現型可塑性與跨代遺傳適應可在這樣的環境中相互影響。[36][37][38][39]

## 7. 將三種作用放在同一個模型

將前面的緩衝、導流與環境回饋連在一起，可以得到一個由細胞通向族群的閉環。圖 1 表示一代內的作用關係，以及跨世代的更新。

![基因型、細胞動態、環境輸出、繁殖與族群更新的閉環。虛線表示跨世代的族群更新與環境傳遞。](figure-evolutionary-feedback-zh.png)

以 \(g\) 為基因型、\(p_n(g)\) 為第 \(n\) 代的頻率，模型包含四個相互連接的關係：

\[
\begin{aligned}
\dot z_g&=\mathcal F_g(z_g,e),\\
y_g&=\Psi(z_g,g,e),\quad \phi_g=\Pi(z_g,y_g,g,e;\mathcal H_g),\\
\dot e&=\mathcal F_{\rm env}(e,\bar y_n,t;\eta),\\
p_{n+1}&=\mathcal U(p_n,w_n,Q_n).
\end{aligned}
\]

第一行描述細胞狀態的形成；第二行區分可觀測功能 \(\phi_g\) 與對環境的輸出 \(y_g\)，並容許發育歷史 \(\mathcal H_g\)；第三行將族群平均輸出 \(\bar y_n=\sum_g p_n(g)y_g\) 接回共享環境。最後一行透過繁殖貢獻 \(w_n\) 和遺傳傳遞核 \(Q_n\) 更新下一代的基因型頻率。

若環境具有回復時間，上一代留下的環境偏差會以一定速率衰減，而本代生物活動則繼續累積新的影響。附錄 A.1 的式 (7a) 將這兩部分寫成明確的數學關係；附錄 A.4 則提供一個可直接模擬的最小模型。

這個閉環讓我們能在同一個架構下，研究功能如何形成、遺傳差異如何表現，以及這些結果如何改變後續的選擇與遺傳條件。

## 8. 如何檢驗這個研究架構？

我們關心的不只是模型能否重現已知結果，更希望知道它能否預測不同干預、不同環境與不同族群條件下的變化。以下三項聯合預測對應本文的三種主要作用：

| 預測 | 怎麼測 | 什麼結果會使預測失敗 |
|---|---|---|
| P1 動態緩衝 | 匹配均值及噪聲輸入，量測回復時間、波動及異常轉換率 | 預先指定的動態差異沒有出現 |
| P2 變異導流 | 結合時間序列、定向遺傳干預及新突變效應資料，預測變異方向 | 在局部模型適用範圍內，預測與獨立實測系統性不符 |
| P3 環境歷史 | 比較固定環境與具有回饋、記憶的模型對跨代結果的預測 | 指定的回饋或記憶機制無法改善預測 |

例如在果蠅系統，可比較不同增強子配置於不同溫度下的發育結果，再設計時間序列與定向干預，以辨識可能的緩衝及變異傳遞作用。族群與環境的回饋則需要像三刺魚這類具有共享環境的系統進行檢驗。附錄 C 保留六項研究假說與更具體的實驗條件。

**研究範圍。** 本文整合既有生物學證據與動力學、族群遺傳學工具，提出供比較的研究模型；其增量解釋力需要由實驗與樣本外預測判定。自私複製、遺傳漂變與輕微有害序列累積仍是重要競爭解釋。實驗中未見作用，應依指定的條件和檢驗能力解讀；染色質結構改變與基因表達之間也已有正例與負例。[40][41] 這些證據有助於決定哪些作用確實需要納入模型。

## 9. 結語：演化改變的，是下一步的可能

從果蠅細毛到基因調控網路，再到族群與環境，我們可以看見三個相互連接的研究層次：

| 層次 | 可達性所關注的問題 |
|---|---|
| 細胞動態 | 受到擾動後，哪些狀態可以抵達？多久能夠回復？ |
| 調控網路 | 在既有遺傳材料與突變途徑下，哪些新的作用關係能夠形成？ |
| 族群與生態 | 在繁殖、選擇與環境回饋下，哪些遺傳組成與環境條件可能出現？ |

生命功能是基底條件經由多層次作用共同形成的結果。要理解功能，既要辨識重要的作用點，也要理解使這些作用得以實現和維持的關係。模型可以讓這些關係得到精確描述，而動態量測與實驗干預，則讓我們有機會進一步辨識其形成機制。

**演化不只改變已經展現的生命功能，也可能改變功能得以形成的作用關係：哪些擾動被緩衝、哪些變異被放大，以及下一代將面對什麼樣的環境與選擇條件。**

這就是本文所希望建立的研究視角。


## 附錄 A. 數學模型與推導

本附錄保留公式編號，供逐式核對。正文的簡化映射由下列模型得到。

### A.1 分子動態、環境與族群閉環

令 \(g\) 為基因型，\(p_n(g)\) 為第 \(n\) 代頻率；\(x_g\) 為分子狀態、\(c_g\) 為染色質狀態，合記為 \(z_g=(x_g,c_g)\)。共享環境以 \(e\) 表示。分子狀態可用包含線性與非線性共同作用的有效方程描述：

\[
\frac{dx_{g,i}}{dt}=\sigma_i\!\left[b_i(g,c_g,e)+A_{ij}(g,c_g,e)x_{g,j}
+B_{ijk}(g,c_g,e)x_{g,j}x_{g,k}\right]-\gamma_i x_{g,i}.
\tag{1}
\]

其中 \(b_i\) 是基礎驅動，\(A_{ij}\) 表示線性作用，\(B_{ijk}\) 表示二階共同作用，\(\sigma_i\) 是調控響應函數，\(\gamma_i\) 為消耗率。重複指標 \(j,k\) 求和，\(i\) 為自由指標。染色質狀態的演化寫為：

\[
\dot c_{g,\alpha}=\mathcal K_\alpha(c_g,x_g,e;g).
\tag{2}
\]

\(\mathcal K_\alpha\) 表示染色質狀態的動態關係。將兩者合併，就得到正文的向量場 \(\mathcal F_g\)。對環境的輸出與可觀測表現型分別定義為：

\[
\boxed{y_g(t)=\Psi(z_g(t),g,e(t)),\qquad
\phi_g(t)=\Pi(z_g(t),y_g(t),g,e(t);\mathcal H_g(t)).}
\tag{3}
\]

\(\mathcal H_g\) 代表必要的發育或環境歷史。若模型使用歷史依賴，須一併指定歷史的更新方式；環境的變化由族群平均輸出決定：

\[
\dot e=\mathcal F_{\rm env}\!\left(e,\sum_g p_n(g)y_g(t),t;\eta\right),
\tag{4}
\]

\(\eta\) 表示環境耦合參數。個體在一代長度 \(T\) 內的狀態、表現型與環境歷史，共同決定繁殖貢獻：

\[
\boxed{
 w_n(g)=\mathcal W_g\bigl[z_g(0{:}T),\phi_g(0{:}T),e(0{:}T);\omega\bigr]>0.
}
\tag{5}
\]

\(\omega\) 為繁殖泛函的參數。若個體軌跡含隨機初態及噪聲，這裡的 \(w_n(g)\) 定義為給定基因型、族群狀態及已實現共享環境歷史下，對個體繁殖貢獻取條件期望。下一代頻率為：

\[
\boxed{
 p_{n+1}(g')=\frac{\sum_g Q_n(g'\mid g,e,p_n)\,p_n(g)\,w_n(g)}{\sum_g p_n(g)w_n(g)}.
}
\tag{6}
\]

\(Q_n\) 是歸一化的遺傳傳遞核，含指定的突變與傳遞機制。式 (6) 適用於無性生殖或相應的有效核平均場模型；有性生殖的配對、重組和有限族群漂變可另行建模。共享環境與細胞初態依下式傳至下一代：

\[
 e_{n+1}(0)=e_n(T),\qquad z_{g,n+1}(0)\sim\mu_{g,n+1}^{\mathrm{init}}(\cdot\mid e_n(T)).
\tag{7}
\]

\(\mu_{g,n+1}^{\mathrm{init}}\) 表示指定的初態分布。若環境為一維線性回復模型，令 \(\bar y_n(t)=\sum_g p_n(g)y_g(t)\)，一代內固定頻率，且 \(\dot e=\varepsilon(e_{\rm ext}-e)+\eta\bar y_n(t)\)，其中 \(e_{\rm ext}\) 為常數基準、\(\varepsilon>0\) 為回復率。積分得到：

\[
\begin{aligned}
e_{n+1}(0)-e_{\rm ext}
={}&e^{-\varepsilon T}[e_n(0)-e_{\rm ext}]\\
&+\eta\int_0^T e^{-\varepsilon(T-t)}\bar y_n(t)\,dt.
\end{aligned}
\tag{7a}
\]

第一項是跨代保留的環境偏差，第二項是本代輸出的累積影響。環境記憶的時間尺度為 \(1/\varepsilon\)。

### A.2 干預、回復與動態穩健性

令 \(Y\) 表示指定量尺的表現型讀出，WT（wild type）為野生型，\(\Delta R\) 為移除元件 \(R\)，\(E_0,E_1\) 分別為參考與壓力環境。環境交互作用及雙元件干預可寫為：

\[
\mathcal I_{R\times E}
=(Y_{\mathrm{WT},E_1}-Y_{\mathrm{WT},E_0})
-(Y_{\Delta R,E_1}-Y_{\Delta R,E_0}).
\tag{8}
\]

\[
\mathcal I_{AB}=Y_{\Delta A\Delta B}-Y_{\Delta A}-Y_{\Delta B}+Y_{\mathrm{WT}}.
\tag{9}
\]

這兩式量化非加成性；實驗應校準儀器讀出，並保留真實生物動力學造成的非線性。回到內部狀態方程：

\[
\dot z=\mathcal F_g(z,e).
\tag{10}
\]

若元件移除前後可以使用共同狀態空間，定義向量場差：

\[
\delta_R\mathcal F(z,e)
:=\mathcal F_g(z,e)-\mathcal F_{g\setminus R}(z,e).
\tag{11}
\]

在固定環境下的穩定非退化平衡 \(z_g^*\) 附近，\(\xi=z-z_g^*\)，以 Jacobian（狀態變化率對狀態的導數矩陣）描述回復：

\[
 J_g=D_z\mathcal F_g(z_g^*,e),\qquad
 \dot\xi\simeq J_g\xi.
\tag{12}
\]

對足夠小且平滑的向量場干預，由一階展開得到平衡位移與局部動態改變：

\[
 \Delta z^*:=z_{g\setminus R}^*-z_g^*
 \simeq J_g^{-1}\delta_R\mathcal F(z_g^*,e).
\tag{13}
\]

\[
 \Delta J\simeq D_zJ_g[\Delta z^*]-D_z(\delta_R\mathcal F)(z_g^*,e).
\tag{14}
\]

式 (13) 的正號源於式 (11) 將干預後的向量場寫為原向量場減去差值。式 (14) 中 \(D_zJ_g\) 指原向量場 Jacobian 隨狀態的導數。兩式分別描述平衡位置與回復結構的改變。對幅度較大的剔除，使用式 (8)–(9) 的有限差分及實際動態測量。

正常平衡 \(z_N^*\) 的吸引域為：

\[
 \mathcal B_N(g,e)
 =\{z_0:\lim_{t\to\infty}z(t;z_0,g,e)=z_N^*\}.
\tag{15}
\]

若還需描述分子波動，可使用：

\[
 dz=\mathcal F_g(z,e)dt+\Sigma_g(z,e)dW_t.
\tag{16}
\]

其中 \(W_t\) 是布朗運動，\(\Sigma_g\) 表示噪聲耦合。正文 OU 例子的穩態均值、變異數及回復時間分別為 \(x^*,D/a,1/a\)，可作為區分均值與動態的最小示例。吸引域、回復率及轉換率需要分別量測；染色質空間結構與狀態空間的吸引域也屬於不同的研究對象。

### A.3 遺傳效應、變異導流與選擇

在族群層次，Price 方程把跨世代表現型改變分解為選擇及傳遞兩項：[42]

\[
 \boxed{
 \Delta\bar\phi
 =\frac{\operatorname{Cov}(w,\phi)}{\bar w}
 +\frac{\mathbb E[w\Delta\phi]}{\bar w}.
 }
 \tag{17}
\]

\(w\) 為繁殖貢獻，\(\Delta\phi\) 為親代至其後代的平均性狀變化，\(\bar w=\mathbb E[w]\)。在短期選擇及加性遺傳近似下，Lande 方程給出：[19]

\[
\boxed{
\Delta\overline{\boldsymbol\phi}\simeq\mathbf G_\phi\boldsymbol\beta.
}
\tag{18}
\]

\(\mathbf G_\phi\) 是現存加性遺傳共變異矩陣，\(\boldsymbol\beta\) 是選擇梯度。可演化性的方向指標與選擇反應方向為：[17]

\[
 \mathsf{Ev}(\hat b)=\hat b^T\mathbf G_\phi\hat b,
 \qquad
 \cos\theta=\frac{\boldsymbol\beta^T\mathbf G_\phi\boldsymbol\beta}{\|\boldsymbol\beta\|\,\|\mathbf G_\phi\boldsymbol\beta\|}.
 \tag{19}
\]

\(\hat b\) 是指定的單位方向，\(\theta\) 是選擇梯度與反應向量的夾角（兩向量非零時）。

為了將族群性狀變異接回細胞內部，以下將 \(g\) 理解為基因型附近可連續變化的遺傳參數。固定環境及指定歷史，在平滑、穩定非退化的平衡 \(\mathcal F(z^*(g),g,e)=0\) 處，令 \(J=D_z\mathcal F\)、\(K=D_g\mathcal F\)。對平衡條件微分得 \(J D_gz^*+K=0\)，所以：

\[
\boxed{
\frac{\partial z^*}{\partial g}=-J^{-1}K.
}
\tag{20}
\]

將式 (3) 中 \(y=\Psi(z,g,e)\) 代入表現型函數，得到有效映射 \(\Pi(z,g,e)\)，由鏈式法則得：

\[
\boxed{
 L:=\frac{\partial\phi}{\partial g}=\Pi_g-\Pi_zJ^{-1}K.
}
\tag{21}
\]

小遺傳擾動 \(\delta g\) 的表現型效應約為 \(L\delta g\)。因此，新突變效應的共變異為：

\[
 M_\phi\simeq LM_gL^T.
\tag{22}
\]

現存加性遺傳參數的共變異則有另一個映射：

\[
\mathbf G_\phi\simeq L C_g^{(A)}L^T.
\tag{23}
\]

\(M_g\) 描述新突變供給；\(C_g^{(A)}\) 描述現存加性遺傳參數的共變異。式 (22) 和 (23) 對應不同的遺傳資料。在指定座標中，若 \(M_g=I\)，取 \(J=\operatorname{diag}(-10,-0.2)\)、\(K=I\)、\(\Pi_z=I\)、\(\Pi_g=0\)，則 \(L=\operatorname{diag}(0.1,5)\)，\(M_\phi=\operatorname{diag}(0.01,25)\)。兩方向的變異之比為 2500。一般而言，當 \(M_g=\sigma_\mu^2I\)，\(L\) 的左奇異向量及奇異值決定表現型變異的方向與尺度。

若調控元件只在壓力環境下提供小幅選擇優勢 \(s_R\)，且壓力出現比例為 \(\pi_E\)，簡化量級估計為：

\[
 s_{\rm eff}\simeq\pi_Es_R,
 \qquad 2N_e|s_{\rm eff}|\sim 1
 \text{ 為漂變與選擇競爭的量級區域。}
 \tag{24}
\]

\(N_e\) 是有效族群大小；這個估計把條件性作用接回選擇與漂變的競爭。[8]

**如何辨識作用矩陣。** 對任意可逆 \(S\)，\((SJ)^{-1}(SK)=J^{-1}K\)。在具備足夠狀態觀測與獨立擾動方向時，動態資料可約束 \(J\)，定向遺傳干預造成的穩態內部位移可約束 \(B=-J^{-1}K\)，再由 \(K=-JB\) 連結兩者。表現型干預資料用於檢驗 \(L\)。只有 \(M_\phi=LM_gL^T\) 的共變異資料時，通常仍存在多種可能的 \(L\)；因此 P2 採用這些量測的共同約束。[20]

**局部臨界示例。** 若 \(\dot x=\mu+\alpha g-x^2\)，在 \(g=0,\mu>0\) 的穩定分支上，\(x^*=\sqrt\mu\)，回復時間 \(\tau=1/(2\sqrt\mu)\)，且 \(\partial x^*/\partial g=\alpha\tau\)。這表示接近鞍結分岔時，回復變慢可能伴隨敏感度上升。此局部結果要求 \(|\alpha\,\delta g|\ll\mu\)。[43]

### A.4 可直接模擬的閉合測試台

取兩個基因型 \(g\in\{0,1\}\)，內部狀態為 \(u_g\)，共享環境為 \(e\)，用下式連接細胞動態、環境回饋及繁殖：

\[
\boxed{
\begin{aligned}
\dot u_g &= \lambda_g u_g(1-u_g^2)+\kappa_g e,\quad \lambda_g>0,\\
y_g &= u_g,\\
\dot e&=\varepsilon(e_{\rm ext}-e)+\eta\sum_g p_n(g)y_g,\\
w_n(g)&=\exp\!\left\{\frac1T\int_0^T
\bigl[r_0-q(u_g-u_{\rm opt}(e))^2-\chi_g\bigr]dt\right\}.
\end{aligned}}
\tag{25}
\]

\(\lambda_g>0\) 為內部動態速率，\(\kappa_g\) 為環境敏感度，\(r_0\) 為基礎繁殖參數，\(q\ge0\) 為偏離適宜狀態 \(u_{\rm opt}(e)\) 的成本係數，\(\chi_g\) 為表現成本。選定初態、參數及傳遞核後，接上式 (6)–(7) 即可模擬。固定環境時，三個平衡點存在的條件為：

\[
 |\kappa_g e|<\frac{2\lambda_g}{3\sqrt3}.
 \tag{26}
\]

例如 \(e=0\) 時，\(u_g=\pm1\) 為穩定點，其回復率為 \(2\lambda_g\)；固定非零環境下，穩定點的位置也可能隨 \(\lambda_g\) 改變。局部有效回復率為 \(\lambda_g(3(u_g^*)^2-1)\)。這提供了簡單的穩定性測試台；完整環境耦合系統的穩定性須由整體方程判定。

## 附錄 B. 名詞小辭典

| 名詞 | 本文中的意義 |
|---|---|
| 非編碼 DNA | 不直接編碼蛋白質的 DNA 序列 |
| 增強子／影子增強子 | 調節基因轉錄的元件；後者具有部分重疊的調控作用 |
| 染色質 | DNA 與相關蛋白質構成的物理組織及其狀態 |
| 轉座元件 | 能移動或增殖、或保留這類活動歷史的基因組序列 |
| 因果錨點 | 指定干預與讀出下具有顯著、可重複效應的作用點 |
| 支撐作用 | 影響其他作用的形成、調節或穩定維持的關係 |
| 表現型 | 可觀察或量測的生命特徵 |
| 吸引域 | 在指定動態下會趨近同一吸引狀態的初態集合 |
| 臨界減速 | 接近某些穩定性轉變時，回復時間增加的現象 |
| 變異導流 | 內部作用使遺傳變異的表現型效應具有方向與尺度差異 |
| 生態位建構 | 生物活動改變自己或其他生物所處的環境 |
| 可演化性 | 產生可遺傳變異及沿特定方向回應選擇的能力 |
| 可達性 | 指定狀態、作用規則及限制下可以抵達的狀態及時間尺度 |

## 附錄 C. 實驗設計與研究假說

六項假說保留原有編號。實驗應預先指定讀出量尺、基因型背景、環境、效應門檻、樣本功效及競爭模型，並以未參與模型估計的資料檢查預測。

| 假說 | 主要預測 | 主要失敗條件 |
|---|---|---|
| **H1 條件性調控** | 在基線近似相同時，元件干預仍會改變壓力下的誘導曲線或閾值，且救援朝 WT 恢復 | 在充分功效與正確量尺下無交互作用或救援 |
| **H2 影子增強子緩衝** | 輸出均值匹配、噪聲輸入受控時，雙增強子配置降低輸出變異或失敗率 | 指定條件下沒有預測的緩衝差異 |
| **H3 共享環境回饋** | 族群頻率改變環境軌跡與入侵優勢，閉合模型改善樣本外跨代預測 | 加入回饋後不能改善預測或方向錯誤 |
| **H4 動態維持作用** | 移除候選元件使回復時間增加或異常轉換率上升，即使均值相近 | 預先指定的動態差異未出現 |
| **H5 TE 複合模組** | 在指定複雜度及成本區域，TE 途徑縮短新功能首次出現時間 | 匹配有害負荷與插入偏好後沒有優勢 |
| **H6 可塑性條件效應** | 尖銳門檻、適中成本下可加速遺傳適應；其他預定區域可能減速 | 預先劃定的快／慢方向不符 |

H5 需要另行比較轉座元件與點突變路徑的插入偏好、有害負荷、複雜度及抑制成本；H6 的可塑性加速或遮蔽效應已有研究基礎。[44][45][46] 正文 P1–P3 是優先檢驗的三條研究方向，分別連接 H2/H4、遺傳效應映射及 H3。若一項動態效應在預先指定的條件下未能重現，就應縮限相應的模型主張。

本研究使用既有的生物學案例及數學工具建立整合模型，尚未進行本文所提的聯合實驗。相關的理論基礎與發表後的實驗檢驗，是評估其解釋力的依據。

## 參考文獻

- **[1]** ENCODE Project Consortium. (2012). *An integrated encyclopedia of DNA elements in the human genome*. **Nature**, 489, 57–74. https://doi.org/10.1038/nature11247
- **[2]** Graur, D., et al. (2013). *On the immortality of television sets: “Function” in the human genome according to the evolution-free gospel of ENCODE*. **Genome Biology and Evolution**, 5, 578–590. https://doi.org/10.1093/gbe/evt028
- **[3]** Doolittle, W. F. (2013). *Is junk DNA bunk? A critique of ENCODE*. **PNAS**, 110, 5294–5300. https://doi.org/10.1073/pnas.1221376110
- **[4]** Kellis, M., et al. (2014). *Defining functional DNA elements in the human genome*. **PNAS**, 111, 6131–6138. https://doi.org/10.1073/pnas.1318948111
- **[5]** Orgel, L. E., & Crick, F. H. C. (1980). *Selfish DNA: the ultimate parasite*. **Nature**, 284, 604–607. https://doi.org/10.1038/284604a0
- **[6]** Doolittle, W. F., & Sapienza, C. (1980). *Selfish genes, the phenotype paradigm and genome evolution*. **Nature**, 284, 601–603. https://doi.org/10.1038/284601a0
- **[7]** Deininger, P. L., & Batzer, M. A. (2002). *Mammalian retroelements*. **Genome Research**, 12, 1455–1465. https://doi.org/10.1101/gr.282402
- **[8]** Lynch, M. (2007). *The Origins of Genome Architecture*. **Sinauer Associates**. （突變危害／漂變的基因組架構解釋；亦可見 Lynch 2007 的相關基因組演化研究。）
- **[9]** Frankel, N., et al. (2010). *Phenotypic robustness conferred by apparently redundant transcriptional enhancers*. **Nature**, 466, 490–493. https://doi.org/10.1038/nature09158
- **[10]** Perry, M. W., Boettiger, A. N., Bothma, J. P., & Levine, M. (2010). *Shadow enhancers foster robustness of Drosophila gastrulation*. **Current Biology**, 20, 1562–1567. https://doi.org/10.1016/j.cub.2010.07.043
- **[11]** Boyle, E. A., Li, Y. I., & Pritchard, J. K. (2017). *An expanded view of complex traits: from polygenic to omnigenic*. **Cell**, 169, 1177–1186. https://doi.org/10.1016/j.cell.2017.05.038
- **[12]** Waters, C. K. (2007). *Causes that make a difference*. **The Journal of Philosophy**, 104, 551–579. https://doi.org/10.5840/jphil2007104111
- **[13]** Woodward, J. (2010). *Causation in biology: stability, specificity, and the choice of levels of explanation*. **Biology & Philosophy**, 25, 287–318. https://doi.org/10.1007/s10539-010-9200-z
- **[14]** Waymack, R., Fletcher, A., Enciso, G., & Wunderlich, Z. (2020). *Shadow enhancers can suppress input transcription factor noise through distinct regulatory logic*. **eLife**, 9, e59351. https://doi.org/10.7554/eLife.59351
- **[15]** Rutherford, S. L., & Lindquist, S. (1998). *Hsp90 as a capacitor for morphological evolution*. **Nature**, 396, 336–342. https://doi.org/10.1038/24550
- **[16]** Wagner, G. P., & Altenberg, L. (1996). *Complex adaptations and the evolution of evolvability*. **Evolution**, 50, 967–976. https://doi.org/10.1111/j.1558-5646.1996.tb02339.x
- **[17]** Hansen, T. F., & Houle, D. (2008). *Measuring and comparing evolvability and constraint in multivariate characters*. **Journal of Evolutionary Biology**, 21, 1201–1219. https://doi.org/10.1111/j.1420-9101.2008.01573.x
- **[18]** González-Forero, M. (2024). *A mathematical framework for evo-devo dynamics*. **Theoretical Population Biology**, 155, 24–50. https://doi.org/10.1016/j.tpb.2023.11.003
- **[19]** Lande, R. (1979). *Quantitative genetic analysis of multivariate evolution, applied to brain:body size allometry*. **Evolution**, 33, 402–416. https://doi.org/10.1111/j.1558-5646.1979.tb04694.x
- **[20]** Gross, T., & Blüthgen, N. (2020). *Identifiability and experimental design in perturbation studies*. **Bioinformatics**, 36 (Suppl. 1), i482–i489. https://doi.org/10.1093/bioinformatics/btaa404
- **[21]** Mi, S., et al. (2000). *Syncytin is a captive retroviral envelope protein involved in human placental morphogenesis*. **Nature**, 403, 785–789. https://doi.org/10.1038/35001608
- **[22]** Dupressoir, A., Lavialle, C., & Heidmann, T. (2012). *From ancestral infectious retroviruses to bona fide cellular genes: role of the captured syncytins in placentation*. **Placenta**, 33, 663–671. https://doi.org/10.1016/j.placenta.2012.05.005
- **[23]** Pastuzyn, E. D., et al. (2018). *The neuronal gene Arc encodes a repurposed retrotransposon Gag protein that mediates intercellular RNA transfer*. **Cell**, 172, 275–288.e18. https://doi.org/10.1016/j.cell.2017.12.024
- **[24]** Ashley, J., et al. (2018). *Retrovirus-like Gag protein Arc1 binds RNA and traffics across synaptic boutons*. **Cell**, 172, 262–274.e11. https://doi.org/10.1016/j.cell.2017.12.022
- **[25]** Chuong, E. B., Elde, N. C., & Feschotte, C. (2016). *Regulatory evolution of innate immunity through co-option of endogenous retroviruses*. **Science**, 351, 1083–1087. https://doi.org/10.1126/science.aad5497
- **[26]** Feschotte, C. (2008). *Transposable elements and the evolution of regulatory networks*. **Nature Reviews Genetics**, 9, 397–405. https://doi.org/10.1038/nrg2337
- **[27]** Sundaram, V., et al. (2014). *Widespread contribution of transposable elements to the innovation of gene regulatory networks*. **Genome Research**, 24, 1963–1976. https://doi.org/10.1101/gr.168872.113
- **[28]** Rosspopoff, O., Trono, D., & Feschotte, C. (2025). *Mix-and-match between transposable elements and zinc finger proteins fuels genic and regulatory innovation*. **Current Opinion in Genetics & Development**. https://doi.org/10.1016/j.gde.2025.102414
- **[29]** Otsuka, K., Sakashita, A., Maezawa, S., Schultz, R. M., & Namekawa, S. H. (2025). *KRAB zinc-finger proteins regulate endogenous retroviruses to sculpt germline transcriptomes and genome evolution*. **Genome Research**, 35, 417–431. https://doi.org/10.1101/gr.279924.124
- **[30]** de Souza, F. S. J., Franchini, L. F., & Rubinstein, M. (2013). *Exaptation of transposable elements into novel cis-regulatory elements: is the evidence always strong?* **Molecular Biology and Evolution**, 30, 1239–1251. https://doi.org/10.1093/molbev/mst045
- **[31]** Laland, K., Matthews, B., & Feldman, M. W. (2016). *An introduction to niche construction theory*. **Evolutionary Ecology**, 30, 191–202. https://doi.org/10.1007/s10682-016-9821-z
- **[32]** Matthews, B., Aebischer, T., Sullam, K. E., Lundsgaard-Hansen, B., & Seehausen, O. (2016). *Experimental evidence of an eco-evolutionary feedback during adaptive divergence*. **Current Biology**, 26, 483–489. https://doi.org/10.1016/j.cub.2015.11.070
- **[33]** Enattah, N. S., et al. (2002). *Identification of a variant associated with adult-type hypolactasia*. **Nature Genetics**, 30, 233–237. https://doi.org/10.1038/ng826
- **[34]** Tishkoff, S. A., et al. (2007). *Convergent adaptation of human lactase persistence in Africa and Europe*. **Nature Genetics**, 39, 31–40. https://doi.org/10.1038/ng1946
- **[35]** Brännström, Å., Johansson, J., & von Festenberg, N. (2013). *The Hitchhiker’s Guide to Adaptive Dynamics*. **Games**, 4, 304–328. https://doi.org/10.3390/g4030304
- **[36]** Waddington, C. H. (1953). *Genetic assimilation of an acquired character*. **Evolution**, 7, 118–126. https://doi.org/10.1111/j.1558-5646.1953.tb00070.x
- **[37]** West-Eberhard, M. J. (2005). *Phenotypic accommodation: adaptive innovation due to developmental plasticity*. **J Exp Zool B**, 304B, 610–618. https://doi.org/10.1002/jez.b.21071
- **[38]** Schlichting, C. D., & Wund, M. A. (2014). *Phenotypic plasticity and epigenetic marking: an assessment of evidence for genetic accommodation*. **Evolution**, 68, 656–672. https://doi.org/10.1111/evo.12348
- **[39]** Crispo, E. (2007). *The Baldwin effect and genetic assimilation: revisiting two mechanisms of evolutionary change mediated by phenotypic plasticity*. **Evolution**, 61, 2469–2479. https://pubmed.ncbi.nlm.nih.gov/17714500/
- **[40]** Lupiáñez, D. G., et al. (2015). *Disruptions of topological chromatin domains cause pathogenic rewiring of gene-enhancer interactions*. **Cell**, 161, 1012–1025. https://doi.org/10.1016/j.cell.2015.04.004
- **[41]** Ghavi-Helm, Y., et al. (2019). *Highly rearranged chromosomes reveal uncoupling between genome topology and gene expression*. **Nature Genetics**, 51, 1272–1282. https://doi.org/10.1038/s41588-019-0462-3
- **[42]** Price, G. R. (1970). *Selection and covariance*. **Nature**, 227, 520–521. https://doi.org/10.1038/227520a0
- **[43]** Scheffer, M., et al. (2009). *Early-warning signals for critical transitions*. **Nature**, 461, 53–59. https://doi.org/10.1038/nature08227
- **[44]** Hinton, G. E., & Nowlan, S. J. (1987). *How learning can guide evolution*. **Complex Systems**, 1, 495–502. https://www.complex-systems.com/abstracts/v01_i03_a06/
- **[45]** Ancel, L. W. (2000). *Undermining the Baldwin expediting effect: does phenotypic plasticity accelerate evolution?* **Theoretical Population Biology**, 58, 307–319. https://doi.org/10.1006/tpbi.2000.1484
- **[46]** Paenke, I., Sendhoff, B., & Kawecki, T. J. (2007). *Influence of plasticity and learning on evolution under directional selection*. **The American Naturalist**, 170, E47–E58. https://doi.org/10.1086/518952
