[index.html](https://github.com/user-attachments/files/36358509/index.html)
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>《一拳超人 第三季》視覺圖</title>
    <style>
        body { font-family: -apple-system, BlinkMacSystemFont, "Microsoft JhengHei", sans-serif; background-color: #0f172a; display: flex; justify-content: center; align-items: center; min-height: 100vh; margin: 16px 0; }
        .music-btn { position: fixed; top: 16px; right: 16px; background-color: rgba(30, 41, 59, 0.85); color: #facc15; border: 1px solid #475569; padding: 8px 14px; border-radius: 50px; font-size: 13px; font-weight: bold; cursor: pointer; z-index: 99; backdrop-filter: blur(4px); transition: all 0.2s; }
        .music-btn:hover { background-color: #334155; transform: scale(1.05); }
        .card { background-color: #1e293b; color: white; width: 94%; max-width: 500px; border-radius: 18px; box-shadow: 0 25px 50px rgba(0,0,0,0.6); overflow: hidden; text-align: center; padding-bottom: 28px; transition: max-width 0.6s ease; }
        .card.dual-mode { max-width: 820px; }
        .card.gacha-shake { animation: cardImpact 0.55s ease-out; }
        @keyframes cardImpact {
            0% { transform: scale(0.98); box-shadow: 0 0 0px rgba(250, 204, 21, 0); }
            30% { transform: scale(1.015); box-shadow: 0 0 45px rgba(250, 204, 21, 0.85); }
            100% { transform: scale(1); box-shadow: 0 25px 50px rgba(0,0,0,0.6); }
        }
        .gallery-row { display: flex; flex-wrap: wrap; background-color: #020617; position: relative; overflow: hidden; }
        .flash-beam { position: absolute; top: 0; left: -120%; width: 80%; height: 100%; background: linear-gradient(110deg, transparent 20%, rgba(255, 255, 255, 0.85) 50%, rgba(250, 204, 21, 0.6) 60%, transparent 80%); z-index: 10; pointer-events: none; }
        .flash-beam.active { animation: sweepFlash 0.65s ease-out forwards; }
        @keyframes sweepFlash { 0% { left: -120%; } 100% { left: 160%; } }
        .photo-window { flex: 1 1 360px; height: 680px; overflow: hidden; position: relative; transition: height 0.7s ease; }
        .photo-window.zoom-mode { height: 380px; border-right: 1px solid #334155; }
        .photo-window img { width: 100%; height: auto; display: block; transform-origin: 0% 0%; transition: transform 0.85s cubic-bezier(0.25, 1, 0.5, 1); transform: scale(1) translate(0%, 0%); }
        .solo-window { display: none; flex: 1 1 360px; height: 380px; overflow: hidden; position: relative; background-color: #0f172a; justify-content: center; align-items: center; }
        .solo-window.active { display: flex; }
        .solo-window img { width: 100%; height: 100%; object-fit: contain; display: block; transition: opacity 0.35s ease; }
        h1 { color: #facc15; font-size: 25px; margin: 24px 0 12px; padding: 0 16px; }
        p { color: #cbd5e1; font-size: 15.5px; padding: 0 28px; line-height: 1.75; text-align: justify; min-height: 95px; margin: 0 0 18px; }
        .btn-group { display: flex; justify-content: center; gap: 12px; margin-top: 8px; padding: 0 16px; }
        .btn { padding: 14px 24px; background-color: royalblue; color: white; border: none; border-radius: 50px; font-size: 16px; font-weight: bold; cursor: pointer; transition: all 0.25s; box-shadow: 0 4px 15px rgba(65, 105, 225, 0.4); }
        .btn:hover { background-color: #1d4ed8; transform: scale(1.05); }
        .btn-secondary { background-color: #334155; box-shadow: none; }
        .btn-secondary:hover { background-color: #475569; }
        @media (max-width: 600px) {
            .photo-window { height: 500px; }
            .photo-window.zoom-mode { height: 280px; border-right: none; border-bottom: 1px solid #334155; }
            .solo-window { height: 300px; }
            h1 { font-size: 22px; }
            p { font-size: 15px; padding: 0 22px; }
            .btn { padding: 13px 18px; font-size: 15px; }
        }
    </style>
</head>
<body>
    <audio id="bgMusic" src="bgm.m4a" loop></audio>
    <button class="music-btn" id="musicToggle" onclick="toggleMusic()">🔇 音樂：關</button>
    <div class="card" id="mainCard">
        <div class="gallery-row">
            <div class="flash-beam" id="flashBeam"></div>
            <div class="photo-window" id="photoWindow">
                <img id="heroPoster" src="opm.jpg" alt="一拳超人第三季視覺圖">
            </div>
            <div class="solo-window" id="soloWindow">
                <img id="heroSolo" src="1.jpg" alt="英雄個人獨照">
            </div>
        </div>
        <h1 id="heroTitle">《一拳超人 第三季》視覺圖</h1>
        <p id="heroDesc">集結英雄協會最頂尖的 S 級王牌、人氣偶像英雄與傳說中的最強男人埼玉老師！點擊下方右側的「隨機抽一位角色」藍色按鈕，伴隨抽卡閃光特效，左側視覺圖將自動推拉聚焦到該角色位置，右側同步揭曉他的專屬檔案照！</p>
        <div class="btn-group">
            <button class="btn btn-secondary" onclick="resetFullView()">⟲ 看完整海報</button>
            <button class="btn" onclick="randomHero()">🎲 隨機抽一位角色</button>
        </div>
    </div>
    <script>
                const scenes = [
            {
                title: "《一拳超人 第三季》視覺圖",
                desc: "《一拳超人》第三季正式拉開「英雄協會」與「怪人協會」全面開戰的序幕！本視覺圖集結了英雄協會最頂尖的 S 級王牌戰力、人氣與實力兼備的偶像英雄，以及傳說中無論面對何種災害都能一拳解決的趣味強者埼玉老師。隨著怪人協會不斷派出龍級幹部襲擊人類城市，每位英雄都將迎來前所未有的極限考驗與信念碰撞。\n\n點擊下方右側的「隨機抽一位角色」藍色按鈕，伴隨抽卡金光特效，左側視覺圖將自動推拉聚焦到該角色站位，右側同步揭曉他的專屬檔案照與深度百科介紹（一輪 14 位英雄絕不重複）！",
                transform: "scale(1) translate(0%, 0%)",
                soloFile: "",
                isFull: true
            },
            {
                title: "閃光弗萊士（S級第13位）",
                desc: "出身於神秘且殘酷的暗殺組織「忍者村」第44期「終結之期」的頂尖高速劍士，也是英雄協會中速度最快的王牌戰力之一。他在忍者村嚴酷的訓練中刻意隱藏真實實力，最終以壓倒性實力親手肅清整個村莊並走向光明成為英雄。他總是披著一襲純白披風、佩戴長髮與高跟戰靴，手持愛刀「瞬殺丸」，憑藉超越人類動態視力極限的恐怖移動速度，能在眨眼間使出「閃光斬」、「流影腳」與「閃光拳」解決成群怪人。\n\n在怪人協會篇中，他獨自潛入地下迷宮，以一敵二同時迎戰兩名龍級忍者怪人「疾風溫德」與「業火弗雷姆」，在高速對決中展現出冷靜精準的戰術判斷並將兩人一舉斬殺。雖然性格高傲自負、常認為其他英雄動作太慢而難以配合，但內心極度重視英雄的職責與榮譽，在見識到埼玉深不可測的體能後，對埼玉產生了強烈的競爭意識與收徒執念。",
                transform: "scale(2.3) translate(-50%, 0%)",
                soloFile: "1",
                isFull: false
            },
            {
                title: "戰慄的龍卷（S級第2位）",
                desc: "擁有標誌性綠色捲髮、碧綠雙眸與嬌小少女身軀的超能力者，是英雄協會公認的「最終王牌」與最強戰力象徵。自幼因天生具備毀滅級念動力而被研究機構長期囚禁實驗，直到被 S 級第 1 位「爆破」救出並告誡「不要期待別人來救你」，從此養成凡事獨自承擔、不輕易依賴他人的孤傲性格。她的超能力規模達到天災等級，僅憑意念就能輕鬆掀翻整座地下基地、扭曲空間防禦罩，甚至能從外太空牽引巨型隕石轟擊敵人。\n\n在與怪人協會參謀「賽克斯」及神明力量融合體的死鬥中，龍卷在保護其他 S 級英雄撤離的前提下，展現了震撼全場的壓倒性力量，最終耗盡體力仍堅守戰線。雖然平時脾氣暴躁、說話毒舌，對妹妹「地獄的吹雪」有著近乎偏執的過度保護欲，但內心深處比任何人都渴望守護無辜市民與親人，是真正扛起英雄協會半邊天的絕對支柱。",
                transform: "scale(2.2) translate(-25%, -4%)",
                soloFile: "2",
                isFull: false
            },
            {
                title: "超合金黑光（S級第11位）",
                desc: "透過日復一日從不間斷的極限重量訓練，將原本瘦弱自卑的身體鍛鍊成閃耀黑亮光澤的鋼鐵肌肉巨漢，擁有全英雄協會首屈一指的物理防禦力與純粹怪力。他的肉體強度已經超越常規生物極限，許多鬼級甚至龍級怪人的猛烈斬擊與衝擊波打在他身上都如同抓癢般毫髮無傷，絕招「超合金火箭炮」僅憑單純的肌肉衝撞就能將強敵轟成碎片，在近身肉搏戰中幾乎立於不敗之地。\n\n然而，這位看似無堅不摧的鋼鐵戰士，內心深處卻隱藏著渴望「只贏不輸、享受絕對勝利安全感」的脆弱一面。在怪人協會地下基地與不斷進化突破極限的「餓狼」交手時，黑光首次體會到攻擊無效與對手的恐怖壓迫感，導致心理防線一度崩潰陷入自我懷疑。但在同伴的鼓勵下，他最終重新振作並理解到真正英雄即使面對恐懼也要挺身而出的意義。",
                transform: "scale(2.3) translate(-58%, -3%)",
                soloFile: "3",
                isFull: false
            },
            {
                title: "性感囚犯（S級第17位）",
                desc: "雖然排名位於 S 級最末席，卻擁有足以正面擊潰鬼級怪人的驚人肉體力量與極高戰鬥韌性。他因為無法克制對美男子的狂熱愛意而主動待在「臭蓋監獄」服刑，但只要城市發生重大怪人災害，他便會毫不猶豫徒手撞破厚重鋼鐵牢牆趕赴戰場。他自稱是「愛的戰士」，戰鬥時會爆衣變身為充滿愛情能量的「天使形態」，以「天使衝刺」與連續重拳痛擊對手。\n\n在怪人協會一役中，性感囚犯在地下迷宮裡不斷遭遇強敵並領悟出「振動天使」、「剛毛裝甲」等全新肉體進化招式，甚至能像游泳般在堅硬岩層中自由穿梭。雖然他的言行舉止與獨特美學常讓身邊的男英雄與怪人冷汗直流、避之唯恐不及，但他對同僚充滿無私關懷，無論戰況多麼絕望都始終保持樂觀熱血，是團隊中不可或缺的氣氛製造者與可靠前鋒。",
                transform: "scale(2.2) translate(-52%, -13%)",
                soloFile: "4",
                isFull: false
            },
            {
                title: "帥哥假面甜心（A級第1位）",
                desc: "兼具頂級偶像歌手、人氣演員與時尚模特兒身分的藍髮美男子，在一般民眾之間擁有無可匹敵的超高人氣與社會影響力，同時也是英雄協會的形象代言人。他明明具備遠超許多 S 級英雄的恐怖戰鬥力與超速再生能力，卻刻意長年停留在 A 級第 1 位不肯晉升，目的就是為了當守門員，嚴格把關不讓實力與品格不足的人輕易踏入神聖的 S 級領域。\n\n在華麗優雅的偶像外表之下，假面甜心對「正義」有著近乎冷酷偏執的潔癖，面對邪惡怪人時從不手下留情，常以手刀瞬間將敵人斬首，絕技「雙重生命」讓他即便遭受重創也能迅速接回斷肢。他心中始終崇拜著絕對完美的英雄形象，也因此對展現出壓倒性純粹力量的埼玉抱有高度關注與複雜敬意，是一位背負著黑暗秘密仍執著守護完美正義的孤高戰士。",
                transform: "scale(2.3) translate(-58%, -19%)",
                soloFile: "5",
                isFull: false
            },
            {
                title: "地獄的吹雪（B級第1位）",
                desc: "S 級第 2 位「戰慄的龍卷」的親妹妹，擁有修長黑髮、成熟冷豔的氣質與出眾身材，長年盤據 B 級第 1 位並率領著龐大的英雄派系「吹雪組」。從小活在天才姊姊的巨大陰影與過度保護之下，吹雪一度因為自卑而選擇停留在 B 級建立自己的勢力王國，甚至曾試圖用人數優勢拉攏或打壓新人，直到遇見完全無視等級規則的埼玉，才徹底顛覆了她的價值觀。\n\n雖然超能力絕對輸出不及姊姊，但吹雪將念動力精細化與技巧發揮到極致，開發出「地獄嵐」以及能夠治療同伴傷勢、強化肉體的輔助型超能力。在怪人協會大戰中，她不再逃避而是正面迎戰強大的龍級怪人「波奇」與「賽克斯」，甚至在姊姊龍卷重傷力竭時挺身而出保護她，正式擺脫過去的自卑心結，蛻變成真正值得信賴的領袖與英雄。",
                transform: "scale(2.2) translate(-25%, -23%)",
                soloFile: "6",
                isFull: false
            },
            {
                title: "King（S級第7位）",
                desc: "左眼有著三道霸氣傷疤、面容冷峻嚴肅，被全人類與怪人敬畏為「地表最強男人」的傳奇 S 級英雄。世人深信他擁有無數毀天滅地的秘密武器與絕招「煉獄無雙爆熱波動炮」，然而他的真實身分其實只是一個毫無超能力、連普通小怪都打不過的超級電玩宅男。過去他曾五次陰錯陽差出現在埼玉順手秒殺災害怪人的現場，因為全身沾滿怪人血跡且一臉冷靜，被英雄協會誤認成是他的功勞並直接破格受封為 S 級。\n\n每當陷入極度緊張恐懼時，King 狂跳不止的心跳聲會發出「咚咚咚」的巨響，被敵人誤判為蓄力進攻的恐怖殺氣「帝王引擎」。儘管沒有戰鬥力，但 King 擁有極強的心理素質與機智應變能力，在怪人協會最終決戰時，他孤身一人站在多名龍級幹部面前憑藉氣場與話術成功拖延關鍵時間，為重傷的英雄們爭取到寶貴生機，更是埼玉私下最要好的電玩戰友。",
                transform: "scale(2.2) translate(-52%, -26%)",
                soloFile: "7",
                isFull: false
            },
            {
                title: "殭屍俠（S級第8位）",
                desc: "身穿灰色長風衣、神情冷靜沉著的偵探型英雄，真實身分是反派科學家「進化之家」基諾斯博士製造出來的第 66 號不死實驗體。他並沒有像其他 S 級英雄那樣毀天滅地的單發破壞力，但他擁有全作品最逆天的「無限超速再生能力」，無論心臟被貫穿、頭顱受創或身體被炸得支離破碎，只要沒有化為灰燼，都能在短短幾分鐘內完全復原並重新站起來。\n\n為了彌補自身攻擊力不足，殭屍俠熟練掌握大口徑特製手槍、戰斧與日本刀，甚至能承受槍枝強大後座力造成的骨折並在瞬間自癒繼續射擊。在怪人協會基地中，他遭遇了能夠無限復活的吸血鬼與實力恐怖的龍級幹部「流浪帝」，憑藉著驚人毅力與不死消耗戰策略，硬是將強敵拖入絕境並成功制伏，展現出宛如鋼鐵般永不屈服的偵探執念。",
                transform: "scale(2.3) translate(-20%, -36%)",
                soloFile: "8",
                isFull: false
            },
            {
                title: "豬神（S級第10位）",
                desc: "體型極度龐大圓潤、無論何時何地都手拿零食大口咀嚼的沉默英雄。他平時幾乎不開口說話，看似行動緩慢笨重，但真正戰鬥時會展現出驚人的爆發速度與宛如無底洞般的恐怖吞噬能力。他擁有強韌無比的消化器官與強酸胃液，無論是劇毒怪人、龐大蛇類還是全副武裝的敵人，都能直接一口吞進肚子裡並在短時間內安全消化殆盡。\n\n在怪人協會地下迷宮作戰時，豬神不僅輕鬆吞噬了鬼級怪人「大食官」，更在同僚陷入劇毒與包圍危機時，不顧自身安危用龐大身軀當作盾牌保護原子武士的弟子們並將傷患吞入口中安全帶離戰場。在殘酷的大戰結束後，他甚至獨自重返廢墟清理殘留的危險怪人「天然水」，是一位外表奇特卻擁有比任何人都溫柔善良內心的真正英雄。",
                transform: "scale(2.3) translate(-2%, -44%)",
                soloFile: "9",
                isFull: false
            },
            {
                title: "原子武士（S級第4位）",
                desc: "身穿傳統武士和服、頭綁武士髮髻、嘴裡總是叼著一根牙籤的豪邁劍術大宗師，同時也是「劍聖會」的核心成員與三位 A 級上位劍士（居合庵、丘舞太刀、武士鑽頭）的師父。他憑藉出神入化的拔刀術登頂 S 級第 4 位，成名絕技「原子斬」能在短短一秒內揮出超過百次肉眼無法辨識的高速斬擊，將眼前一切堅硬物體與怪人瞬間切割成細微粉末。\n\n性格重情重義且極具武士尊嚴的他，起初因為埼玉只是 B 級英雄而拒絕握手，但在親眼目睹波羅斯飛船墜毀與見識到不凡實力後，將埼玉視為值得認可的潛力強者。在怪人協會一役中，即使遭遇克制斬擊的「黑色精子」陷入苦戰，他依然冷靜開發出「集中原子斬」，並在獲得傳說名刀「日輪刀」後斬斷強敵，展現出不斷突破極限的劍道宗師風範。",
                transform: "scale(2.3) translate(-12%, -48%)",
                soloFile: "10",
                isFull: false
            },
            {
                title: "埼玉老師（禿頭披風俠）",
                desc: "本作靈魂主角，原本只是個求職處處碰壁的普通失業上班族，在偶然救下一個下巴裂開的小男孩後重燃兒時夢想，展開了為期三年的地獄式基礎鍛鍊——「每天伏地挺身 100 下、仰臥起坐 100 下、深蹲 100 下外加長跑 10 公里」，無論嚴寒酷暑從未間斷，最終以代價掉光所有頭髮為代價，徹底打破人類生物限制器，獲得了無敵的絕對力量。\n\n無論面對號稱宇宙霸主的「波羅斯」、還是毀滅級的「怪人王大蛇」，埼玉都只需要一記普通拳就能輕鬆解決。由於戰鬥結束得太快且不擅長搶功勞，他長期被英雄協會低估等級，平時穿著黃色連身緊身服、白色披風與紅色橡膠手套，生活重心全都放在計算超市特賣會折扣與吃火鍋上，用最平凡淡然的態度詮釋著「興趣使然的英雄」真諦。",
                transform: "scale(2.0) translate(-46%, -36%)",
                soloFile: "11",
                isFull: false
            },
            {
                title: "魔鬼改造人：傑諾斯（S級第14位）",
                desc: "年僅十九歲卻背負著沉重復仇宿命的帥氣機械青年。四年前他的故鄉遭到一名神秘暴走改造人徹底毀滅，倖存下來的他懇求正義科學家「庫賽諾博士」將自己改造成戰鬥機器人。在親眼目睹埼玉一拳秒殺蚊女後，傑諾斯被這份壓倒性力量深深震撼，從此死心塌地拜埼玉為師，甚至搬進埼玉家中包辦所有打掃煮飯家務，隨時拿著筆記本認真記錄師父每一句隨口說出的生活瑣事。\n\n在博士不斷升級改裝下，傑諾斯搭載了高火力「焚燒砲」、高速推進器與雷龍核心，每次戰鬥都抱著捨身拼命的覺悟全力以赴，在怪人協會決戰中甚至能與融合後的龍級強敵正面對轟十秒鐘以保護龍卷。雖然常因太過大意而在戰鬥中缺手斷腳，但他那份絕對忠誠、嫉惡如仇且永遠為師父著想的熱血之心，讓他成為全作人氣最高的王道夥伴。",
                transform: "scale(2.2) translate(-24%, -46%)",
                soloFile: "12",
                isFull: false
            },
            {
                title: "銀色獠牙：邦古（S級第3位）",
                desc: "武術流派「流水岩碎拳」的一代宗師，也是英雄協會中德高望重的元老級 S 級第 3 位強者。平時他看起來像個彎腰駝背、性格和藹可親的白髮老爺爺，但一旦進入戰鬥狀態脫去上衣，全身精實如雕刻般的肌肉與宗師氣場便會瞬間爆發。他擅長以柔克剛、借力使力，能用雙手流暢地撥開對手排山倒海的猛烈攻擊並將雙倍衝擊反彈回去，在面對多位龍級怪人幹部時也能游刃有餘地周旋。\n\n邦古是極少數從一開始就看穿埼玉深不可測實力的智者，常主動邀請埼玉與傑諾斯到道場切磋。在怪人協會篇中，面對誤入歧途、四處狩獵英雄的昔日首席大弟子「餓狼」，邦古懷著身為師父的愧疚與責任感親自走上戰場，用自己一生的武術與拳頭試圖喚醒迷失的弟子，展現出令人動容的師徒情誼與武者風骨。",
                transform: "scale(2.2) translate(-10%, -62%)",
                soloFile: "13",
                isFull: false
            },
            {
                title: "童帝（S級第5位）",
                desc: "年僅十歲卻擁有超越常人智慧的天才少年英雄，不僅在體能測試中擁有遠超普通成年人的身體素質，更是英雄協會作戰指揮中心最不可或缺的核心智囊。過去曾是「金屬騎士」波佛依博士的助手，後來獨立成為 S 級第 5 位英雄。他總是背著一個看起來像小學生書包的高科技武器庫，裡面藏有蜘蛛機械腿、透明防護罩、雷射傘、冷凍機以及能變形合體的巨大戰鬥機器人「無畏巨人」。\n\n在怪人協會地下突襲戰中，童帝擔任前線作戰總指揮並獨自潛入深處營救人質，與不斷復活進化的龍級怪人「鳳凰男」展開一場驚心動魄的智力與科技死鬥，最終在能量耗盡前夕冷靜利用對手的弱點反敗為勝。在戰場上他比任何大人都更沉著冷靜、顧全大局，私底下卻依然保有喜歡吃棒棒糖的純真少年一面。",
                transform: "scale(2.3) translate(0%, -73%)",
                soloFile: "14",
                isFull: false
            }
        ];

        let currentIndex = 0;
        let isMusicPlaying = false;
        let remainingPool = [];

        function toggleMusic() {
            const music = document.getElementById("bgMusic");
            const btn = document.getElementById("musicToggle");
            if (music.paused) {
                music.play();
                isMusicPlaying = true;
                btn.innerText = "🔊 音樂：開";
            } else {
                music.pause();
                isMusicPlaying = false;
                btn.innerText = "🔇 音樂：關";
            }
        }

        function triggerGachaEffect() {
            const card = document.getElementById("mainCard");
            const beam = document.getElementById("flashBeam");
            card.classList.remove("gacha-shake");
            beam.classList.remove("active");
            void card.offsetWidth;
            card.classList.add("gacha-shake");
            beam.classList.add("active");
        }

        function loadHeroImage(baseName) {
            if (!baseName) return;
            const soloImg = document.getElementById("heroSolo");
            soloImg.style.opacity = "0.2";
            soloImg.src = baseName + ".jpg";
            soloImg.onerror = function() {
                if (this.src.endsWith(".jpg")) this.src = baseName + ".png";
                else if (this.src.endsWith(".png")) this.src = baseName + ".webp";
            };
            soloImg.onload = function() { soloImg.style.opacity = "1"; };
        }

        function applyScene(index) {
            currentIndex = index;
            const scene = scenes[currentIndex];
            const card = document.getElementById("mainCard");
            const photoWin = document.getElementById("photoWindow");
            const soloWin = document.getElementById("soloWindow");

            if (scene.isFull) {
                card.classList.remove("dual-mode");
                photoWin.classList.remove("zoom-mode");
                soloWin.classList.remove("active");
            } else {
                card.classList.add("dual-mode");
                photoWin.classList.add("zoom-mode");
                soloWin.classList.add("active");
                loadHeroImage(scene.soloFile);
                triggerGachaEffect();
            }

            document.getElementById("heroPoster").style.transform = scene.transform;
            document.getElementById("heroTitle").innerText = scene.title;
            document.getElementById("heroDesc").innerText = scene.desc;
        }

        function randomHero() {
            const music = document.getElementById("bgMusic");
            if (music && music.paused && !isMusicPlaying) {
                music.play().then(() => {
                    isMusicPlaying = true;
                    document.getElementById("musicToggle").innerText = "🔊 音樂：開";
                }).catch(() => {});
            }

            if (remainingPool.length === 0) {
                for (let i = 1; i < scenes.length; i++) {
                    remainingPool.push(i);
                }
            }

            let pickPos;
            let chosenIndex;
            do {
                pickPos = Math.floor(Math.random() * remainingPool.length);
                chosenIndex = remainingPool[pickPos];
            } while (chosenIndex === currentIndex && remainingPool.length > 1);

            remainingPool.splice(pickPos, 1);
            applyScene(chosenIndex);
        }

        function resetFullView() { applyScene(0); }
    </script>
</body>
</html>
