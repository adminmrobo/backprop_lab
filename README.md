**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 역전파 연구실 (backprop_lab)

신경망이 **어떻게 스스로 고쳐지는지**를 초보자도 따라올 수 있게 보여 주는 해설 저장소입니다.
읽는 순서: 텐서 연구실(`what_is_tensor`) → 활성화 함수(`neuron_reaction`) → **역전파 연구실**

사이트: https://adminmrobo.github.io/backprop_lab/

## 언어

이 시리즈는 한국어 원본과 외국어판 6개로 볼 수 있다.

- 고르는 방법: 화면 최상단 메뉴의 🌐 언어 선택 상자나 오른쪽 아래 🌐 배너에서 고른다. 고른 언어는 브라우저에 기억된다.
- 자동 전환: 한국어 페이지에 처음 들어오면, 브라우저 언어가 지원 언어일 때 그 언어판으로 옮겨 간다. 번역판 주소로 들어오면 그대로 연다.
- 주소 끝에 `?lang=en`처럼 붙이면 그 언어로 바로 연다.
- 언어판 파일은 `이름.언어코드.html` 꼴이다.

<!-- i18n:langtable -->
| 언어 | 파일 이름 | 바로 보기 |
|---|---|---|
| 한국어 | `index.html` | [바로 보기](https://adminmrobo.github.io/backprop_lab/index.html) |
| English | `index.en.html` | [바로 보기](https://adminmrobo.github.io/backprop_lab/index.en.html) |
| 中文 | `index.zh.html` | [바로 보기](https://adminmrobo.github.io/backprop_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [바로 보기](https://adminmrobo.github.io/backprop_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [바로 보기](https://adminmrobo.github.io/backprop_lab/index.uz.html) |
| Русский | `index.ru.html` | [바로 보기](https://adminmrobo.github.io/backprop_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [바로 보기](https://adminmrobo.github.io/backprop_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 지금 있는 것

| 편 | 내용 |
|---|---|
| 실험 노트 00 · `index.html` | 2012년 워싱턴 DC 자전거 대여 366일을 기온 하나로 예측하는 신경망(1-4-4-1, 손잡이 33개)으로, **손잡이 하나씩 · 무작위 · 역전파** 세 학습 방법을 같은 조건에서 비교 |
| 해설편 | 연구실 식구가 진행하는 해설 페이지 (준비 중) |

## 실험에서 확인한 것

- 원본 영상(Datasciencebrain, "Backpropagation, explained simply")의 숫자는 이 데이터와 일치합니다. 30 °C 하루 = 2012-06-23, 실제 7,458대.
- 역전파로 구한 기울기와 하나씩 돌려 구한 기울기는 33개 모두 같습니다. 역전파는 같은 답을 싸게 냅니다.
- 400번 학습: 평균 오차 5,638 → 944대. 역전파는 계산 약 800번, 하나씩 방법은 13,600번.
- 손잡이가 적으면 무작위도 통하지만, 손잡이가 늘수록 역전파만 남습니다(`experiments/scaling.json`).

## 직접 돌려 보기

```bash
pip install numpy
python3 experiments/run_experiment.py experiments/day.csv experiments/results.json
python3 experiments/scaling.py experiments/day.csv
python3 experiments/build_page.py      # results.json·scaling.json → index.html
```

## 출처

- 데이터: Fanaee-T, H. & Gama, J. (2013). Event labeling combining ensemble detectors and background knowledge. *Progress in Artificial Intelligence*, 2, 113–127. UCI Machine Learning Repository, Bike Sharing Dataset (CC BY 4.0). `experiments/day.csv`는 원본 그대로입니다.
- 착안: Datasciencebrain (@datasciencebrain), "Backpropagation, explained simply" (2026).
- 역전파: Rumelhart, Hinton & Williams (1986). Learning representations by back-propagating errors. *Nature*, 323, 533–536.

글 · 안상선 ((주)M-Robo 대표)

---

<a id="en"></a>

# Backprop Lab (backprop_lab)

A companion repository that shows, in a way beginners can follow, **how a neural network corrects itself**.
Suggested order: Tensor Lab (`what_is_tensor`) → Activation Functions (`neuron_reaction`) → **Backprop Lab**

Site: https://adminmrobo.github.io/backprop_lab/index.en.html

## Languages

This series is available in the original Korean and six translations.

- To choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language's version. Opening a translation URL directly keeps you there.
- Append `?lang=en` (or another code) to the URL to open that language directly.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/backprop_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/backprop_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/backprop_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/backprop_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/backprop_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/backprop_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/backprop_lab/index.vi.html) |
<!-- /i18n:langtable -->

## What is available now

| parts | Content |
|---|---|
| Lab Notes 00 · `index.html` | A neural network (1-4-4-1, 33 knobs) that predicts 2012 Washington DC bike-share ridership from temperature across 366 days, comparing **turning one knob at a time · random search · backpropagation** under the same conditions |
| Explanatory edition | An explanatory page led by the lab team (in preparation) |

## What the experiment confirmed

- The numbers in the original video (Datasciencebrain, "Backpropagation, explained simply") match this data. The 30 °C day = 2012-06-23, actual 7,458 bikes.
- The gradients from backpropagation and from turning knobs one at a time match for all 33 knobs. Backpropagation gives the same answer, cheaper.
- After 400 rounds of training: average error 5,638 → 944 bikes. Backpropagation used about 800 computations; the one-at-a-time method used 13,600.
- With few knobs, random search works too; as the knobs grow, only backpropagation remains (`experiments/scaling.json`).

## Run it yourself

```bash
pip install numpy
python3 experiments/run_experiment.py experiments/day.csv experiments/results.json
python3 experiments/scaling.py experiments/day.csv
python3 experiments/build_page.py      # results.json·scaling.json → index.html
```

## Sources

- Data: Fanaee-T, H. & Gama, J. (2013). Event labeling combining ensemble detectors and background knowledge. *Progress in Artificial Intelligence*, 2, 113–127. UCI Machine Learning Repository, Bike Sharing Dataset (CC BY 4.0). `experiments/day.csv` is the original file, unchanged.
- Inspiration: Datasciencebrain (@datasciencebrain), "Backpropagation, explained simply" (2026).
- Backpropagation: Rumelhart, Hinton & Williams (1986). Learning representations by back-propagating errors. *Nature*, 323, 533–536.

By Ahn Sangsun (CEO, M-Robo Inc.)

---

<a id="zh"></a>

# 反向传播研究室 (backprop_lab)

这是一个讲解神经网络**如何自我修正**的仓库，初学者也能跟得上。
阅读顺序：张量研究室（`what_is_tensor`）→ 激活函数（`neuron_reaction`）→ **反向传播研究室**

网站：https://adminmrobo.github.io/backprop_lab/index.zh.html

## 语言

本系列提供韩语原版与 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言是受支持的语言，会跳转到对应语言版本。直接通过译文地址进入则保持原样打开。
- 在地址末尾加上 `?lang=en` 之类即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/backprop_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/backprop_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/backprop_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/backprop_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/backprop_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/backprop_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/backprop_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 现有内容

| 篇 | 内容 |
|---|---|
| 实验笔记 00 · `index.html` | 用 2012 年华盛顿特区共享单车租用的 366 天数据，以气温为唯一输入预测用车量的神经网络（1-4-4-1，33 个旋钮），在相同条件下比较 **逐个旋钮调整 · 随机调整 · 反向传播** 三种学习方法 |
| 讲解篇 | 由研究室成员主讲的讲解页面（筹备中） |

## 实验中确认的事项

- 原视频（Datasciencebrain，“Backpropagation, explained simply”）中的数字与这份数据一致。30 °C的一天 = 2012-06-23，实际7,458辆。
- 反向传播算出的梯度与逐个转动旋钮算出的梯度，33 个全部一致。反向传播以更低成本给出相同答案。
- 训练400次：平均误差 5,638 → 944辆。反向传播约计算800次，逐个调整的方法需要13,600次。
- 旋钮少时随机调整也能奏效，但旋钮增多后只剩反向传播有效（`experiments/scaling.json`）。

## 亲自运行

```bash
pip install numpy
python3 experiments/run_experiment.py experiments/day.csv experiments/results.json
python3 experiments/scaling.py experiments/day.csv
python3 experiments/build_page.py      # results.json·scaling.json → index.html
```

## 出处

- 数据：Fanaee-T, H. & Gama, J. (2013). Event labeling combining ensemble detectors and background knowledge. *Progress in Artificial Intelligence*, 2, 113–127. UCI Machine Learning Repository, Bike Sharing Dataset (CC BY 4.0). `experiments/day.csv` 为原始文件。
- 灵感来源：Datasciencebrain (@datasciencebrain)，《Backpropagation, explained simply》(2026)。
- 反向传播：Rumelhart, Hinton & Williams (1986). Learning representations by back-propagating errors. *Nature*, 323, 533–536.

作者 · 安相善（M-Robo 公司 CEO）

---

<a id="ja"></a>

# バックプロパゲーション研究室（backprop_lab）

ニューラルネットワークが**どうやって自分で直っていくのか**を、初心者でもついてこられるように見せる解説リポジトリです。
読む順番：テンソル研究室（`what_is_tensor`）→ 活性化関数（`neuron_reaction`）→ **バックプロパゲーション研究室**

サイト：https://adminmrobo.github.io/backprop_lab/index.ja.html

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに最初に入ったとき、ブラウザの言語が対応言語なら、その言語版へ移動します。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に`?lang=en`のように付ければ、その言語ですぐ開きます。
- 言語版のファイルは`名前.言語コード.html`の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/backprop_lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/backprop_lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/backprop_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/backprop_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/backprop_lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/backprop_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/backprop_lab/index.vi.html) |
<!-- /i18n:langtable -->

## いま公開しているもの

| 編 | 内容 |
|---|---|
| 実験ノート 00 · `index.html` | 2012年ワシントンDCのシェアサイクル366日を気温ひとつで予測するニューラルネットワーク（1-4-4-1、つまみ33個）で、**つまみを一つずつ・ランダム・誤差逆伝播法**の三つの学習法を同じ条件で比較 |
| 解説編 | 研究室のメンバーが進める解説ページ（準備中） |

## 実験で確かめたこと

- 元の動画（Datasciencebrain、「Backpropagation, explained simply」）の数字はこのデータと一致します。30 °Cの一日 = 2012-06-23、実際は7,458台。
- 誤差逆伝播法で求めた傾きと、一つずつ回して求めた傾きは33個すべて同じです。誤差逆伝播法は同じ答えを安く出します。
- 400回学習：平均誤差 5,638 → 944台。誤差逆伝播法は計算約800回、一つずつの方法は13,600回。
- つまみが少なければランダムも通用しますが、つまみが増えるほど誤差逆伝播法だけが残ります（`experiments/scaling.json`）。

## 自分で回してみる

```bash
pip install numpy
python3 experiments/run_experiment.py experiments/day.csv experiments/results.json
python3 experiments/scaling.py experiments/day.csv
python3 experiments/build_page.py      # results.json·scaling.json → index.html
```

## 出典

- データ：Fanaee-T, H. & Gama, J. (2013). Event labeling combining ensemble detectors and background knowledge. *Progress in Artificial Intelligence*, 2, 113–127. UCI Machine Learning Repository, Bike Sharing Dataset (CC BY 4.0). `experiments/day.csv`は原本のままです。
- 着想：Datasciencebrain (@datasciencebrain)、「Backpropagation, explained simply」(2026)。
- 誤差逆伝播法：Rumelhart, Hinton & Williams (1986). Learning representations by back-propagating errors. *Nature*, 323, 533–536.

執筆・Ahn Sangsun（株式会社M-Robo 代表）

---

<a id="uz"></a>

# Teskari tarqalish laboratoriyasi (backprop_lab)

Neyron tarmoq **o‘zini qanday tuzatishini** boshlovchilar ham tushunadigan qilib ko‘rsatadigan izohli ombor.
O‘qish tartibi: tensor laboratoriyasi (`what_is_tensor`) → faollashtirish funksiyasi (`neuron_reaction`) → **teskari tarqalish laboratoriyasi**

Sayt: https://adminmrobo.github.io/backprop_lab/index.uz.html

## Til

Bu seriya koreys asl nusxasi va 6 ta tarjima bilan o‘qiladi.

- Tanlash: sahifa tepasidagi 🌐 til tanlash ro‘yxati yoki pastki o‘ngdagi 🌐 banner orqali tanlanadi. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreyscha sahifaga birinchi marta kirilganda, brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, o‘sha tildagi sahifaga o‘tiladi. Tarjima manzili orqali kirilsa, o‘zi ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shilsa, o‘sha tilda darhol ochiladi.
- Tarjima fayllari `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ko‘rish |
|---|---|---|
| 한국어 | `index.html` | [Ko‘rish](https://adminmrobo.github.io/backprop_lab/index.html) |
| English | `index.en.html` | [Ko‘rish](https://adminmrobo.github.io/backprop_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ko‘rish](https://adminmrobo.github.io/backprop_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ko‘rish](https://adminmrobo.github.io/backprop_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ko‘rish](https://adminmrobo.github.io/backprop_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ko‘rish](https://adminmrobo.github.io/backprop_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ko‘rish](https://adminmrobo.github.io/backprop_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Hozirgi mavjud

| qism | Mazmun |
|---|---|
| Tajriba daftari 00 · `index.html` | 2012-yil Vashington DC velosiped ijarasining 366 kunini harorat bilan bashorat qiladigan neyron tarmoq (1-4-4-1, 33 ta dastak): **dastaklarni bittalab · tasodifiy · teskari tarqalish** uchta usulni bir xil sharoitda solishtirish |
| Izohli qism | Laboratoriya a’zolari olib boradigan izohli sahifa (tayyorlanmoqda) |

## Tajribada tasdiqlanganlar

- Asl video (Datasciencebrain, "Backpropagation, explained simply") raqamlari bu maʼlumot bilan mos. 30 °C kuni = 2012-06-23, haqiqatda 7,458 ta.
- Teskari tarqalish bilan topilgan gradiyent va bittalab topilgan gradiyent 33 tasida ham bir xil. Teskari tarqalish bir xil javobni arzonroq beradi.
- 400 marta oʻrganish: oʻrtacha xato 5,638 → 944 ta. Teskari tarqalish taxminan 800 marta hisoblash, bir-bir usul 13,600 marta.
- Dastaklar kam bo‘lsa tasodifiy usul ham ishlaydi, lekin dastaklar ko‘paysa faqat teskari tarqalish qoladi (`experiments/scaling.json`).

## O‘zingiz sinab ko‘ring

```bash
pip install numpy
python3 experiments/run_experiment.py experiments/day.csv experiments/results.json
python3 experiments/scaling.py experiments/day.csv
python3 experiments/build_page.py      # results.json·scaling.json → index.html
```

## Manba

- Ma’lumot: Fanaee-T, H. & Gama, J. (2013). Event labeling combining ensemble detectors and background knowledge. *Progress in Artificial Intelligence*, 2, 113–127. UCI Machine Learning Repository, Bike Sharing Dataset (CC BY 4.0). `experiments/day.csv` asl nusxadek.
- Ilhom: Datasciencebrain (@datasciencebrain), "Backpropagation, explained simply" (2026).
- Teskari tarqalish: Rumelhart, Hinton & Williams (1986). Learning representations by back-propagating errors. *Nature*, 323, 533–536.

Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari)

---

<a id="ru"></a>

# Лаборатория обратного распространения (backprop_lab)

Учебный репозиторий, который показывает, **как нейросеть сама себя исправляет**, понятно даже новичку.
Порядок чтения: лаборатория тензоров (`what_is_tensor`) → функции активации (`neuron_reaction`) → **лаборатория обратного распространения**

Сайт: https://adminmrobo.github.io/backprop_lab/index.ru.html

## Язык

Этот цикл доступен на корейском (исходный текст) и ещё на 6 языках.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или в баннере 🌐 справа внизу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом заходе на корейскую страницу, если язык браузера поддерживается, вас перенаправляет на версию на этом языке. Если вы открыли адрес перевода, страница открывается как есть.
- Добавьте к адресу `?lang=en` (или другой код), чтобы сразу открыть нужный язык.
- Файл языковой версии имеет вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/backprop_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/backprop_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/backprop_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/backprop_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/backprop_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/backprop_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/backprop_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Что уже есть

| Выпуск | Содержание |
|---|---|
| Лабораторный журнал 00 · `index.html` | Нейросеть (1-4-4-1, 33 ручки), которая по одной температуре предсказывает прокат велосипедов в Вашингтоне за 366 дней 2012 года. Три способа обучения — **по одной ручке · случайно · обратное распространение** — сравниваются в одинаковых условиях |
| Разбор | Страница разбора от сотрудников лаборатории (готовится) |

## Что подтвердил эксперимент

- Цифры в исходном видео (Datasciencebrain, «Backpropagation, explained simply») совпадают с этими данными. День 30 °C = 2012-06-23, фактически 7 458 велосипедов.
- Градиенты, посчитанные обратным распространением и перебором ручек по одной, совпали у всех 33 ручек. Обратное распространение даёт тот же ответ дешевле.
- После 400 обучений: средняя ошибка с 5 638 до 944 велосипедов. Обратное распространение — около 800 вычислений, метод «по одной ручке» — 13 600.
- Когда ручек мало, случайный поиск тоже работает, но с ростом их числа остаётся только обратное распространение (`experiments/scaling.json`).

## Попробовать самому

```bash
pip install numpy
python3 experiments/run_experiment.py experiments/day.csv experiments/results.json
python3 experiments/scaling.py experiments/day.csv
python3 experiments/build_page.py      # results.json·scaling.json → index.html
```

## Источник

- Данные: Fanaee-T, H. & Gama, J. (2013). Event labeling combining ensemble detectors and background knowledge. *Progress in Artificial Intelligence*, 2, 113–127. UCI Machine Learning Repository, Bike Sharing Dataset (CC BY 4.0). Файл `experiments/day.csv` — оригинал без изменений.
- Идея: Datasciencebrain (@datasciencebrain), «Backpropagation, explained simply» (2026).
- Обратное распространение: Rumelhart, Hinton & Williams (1986). Learning representations by back-propagating errors. *Nature*, 323, 533–536.

Автор: Ан Сансун (генеральный директор M-Robo)

---

<a id="vi"></a>

# Phòng nghiên cứu Lan truyền ngược (backprop_lab)

Kho giải thích trực quan cho thấy **mạng nơ-ron tự sửa mình như thế nào**, dễ theo cho người mới.
Thứ tự đọc: Phòng nghiên cứu Tensor (`what_is_tensor`) → Hàm kích hoạt (`neuron_reaction`) → **Phòng nghiên cứu Lan truyền ngược**

Trang web: https://adminmrobo.github.io/backprop_lab/index.vi.html

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch.

- Cách chọn: dùng hộp 🌐 chọn ngôn ngữ trên thanh menu đầu trang, hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/backprop_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/backprop_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/backprop_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/backprop_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/backprop_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/backprop_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/backprop_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Hiện có

| bài | Nội dung |
|---|---|
| Ghi chép thí nghiệm 00 · `index.html` | Mạng nơ-ron (1-4-4-1, 33 núm) dự đoán 366 ngày thuê xe đạp năm 2012 ở Washington DC chỉ từ nhiệt độ, so sánh ba cách học **từng núm · ngẫu nhiên · lan truyền ngược** trong cùng điều kiện |
| Phần giải thích | Trang giải thích do các thành viên phòng nghiên cứu phụ trách (đang chuẩn bị) |

## Những gì đã kiểm chứng qua thí nghiệm

- Các con số trong video gốc (Datasciencebrain, "Backpropagation, explained simply") khớp với dữ liệu này. Một ngày 30 °C = 2012-06-23, thực tế 7.458 xe.
- Độ dốc tính bằng lan truyền ngược và độ dốc tính bằng cách xoay từng núm giống nhau ở cả 33 núm. Lan truyền ngược cho đáp án giống với chi phí thấp hơn.
- Học 400 lần: sai số trung bình từ 5.638 → 944. Lan truyền ngược cần khoảng 800 phép tính, phương pháp từng núm một cần 13.600.
- Ít núm thì ngẫu nhiên cũng dùng được, nhưng khi núm tăng chỉ còn lan truyền ngược (`experiments/scaling.json`).

## Tự chạy thử

```bash
pip install numpy
python3 experiments/run_experiment.py experiments/day.csv experiments/results.json
python3 experiments/scaling.py experiments/day.csv
python3 experiments/build_page.py      # results.json·scaling.json → index.html
```

## Nguồn

- Dữ liệu: Fanaee-T, H. & Gama, J. (2013). Event labeling combining ensemble detectors and background knowledge. *Progress in Artificial Intelligence*, 2, 113–127. UCI Machine Learning Repository, Bike Sharing Dataset (CC BY 4.0). `experiments/day.csv` giữ nguyên bản gốc.
- Lấy cảm hứng: Datasciencebrain (@datasciencebrain), "Backpropagation, explained simply" (2026).
- Lan truyền ngược: Rumelhart, Hinton & Williams (1986). Learning representations by back-propagating errors. *Nature*, 323, 533–536.

Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo)

---

<a id="en"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Backprop Lab (backprop_lab)

A companion repository that shows, in a way beginners can follow, **how a neural network corrects itself**.
Suggested order: Tensor Lab (`what_is_tensor`) → Activation Functions (`neuron_reaction`) → **Backprop Lab**

Site: https://adminmrobo.github.io/backprop_lab/index.en.html

## Languages

This series is available in the original Korean and six translations.

- To choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language's version. Opening a translation URL directly keeps you there.
- Append `?lang=en` (or another code) to the URL to open that language directly.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/backprop_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/backprop_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/backprop_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/backprop_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/backprop_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/backprop_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/backprop_lab/index.vi.html) |
<!-- /i18n:langtable -->

## What is available now

| parts | Content |
|---|---|
| Lab Notes 00 · `index.html` | A neural network (1-4-4-1, 33 knobs) that predicts 2012 Washington DC bike-share ridership from temperature across 366 days, comparing **turning one knob at a time · random search · backpropagation** under the same conditions |
| Explanatory edition | An explanatory page led by the lab team (in preparation) |

## What the experiment confirmed

- The numbers in the original video (Datasciencebrain, "Backpropagation, explained simply") match this data. The 30 °C day = 2012-06-23, actual 7,458 bikes.
- The gradients from backpropagation and from turning knobs one at a time match for all 33 knobs. Backpropagation gives the same answer, cheaper.
- After 400 rounds of training: average error 5,638 → 944 bikes. Backpropagation used about 800 computations; the one-at-a-time method used 13,600.
- With few knobs, random search works too; as the knobs grow, only backpropagation remains (`experiments/scaling.json`).

## Run it yourself

```bash
pip install numpy
python3 experiments/run_experiment.py experiments/day.csv experiments/results.json
python3 experiments/scaling.py experiments/day.csv
python3 experiments/build_page.py      # results.json·scaling.json → index.html
```

## Sources

- Data: Fanaee-T, H. & Gama, J. (2013). Event labeling combining ensemble detectors and background knowledge. *Progress in Artificial Intelligence*, 2, 113–127. UCI Machine Learning Repository, Bike Sharing Dataset (CC BY 4.0). `experiments/day.csv` is the original file, unchanged.
- Inspiration: Datasciencebrain (@datasciencebrain), "Backpropagation, explained simply" (2026).
- Backpropagation: Rumelhart, Hinton & Williams (1986). Learning representations by back-propagating errors. *Nature*, 323, 533–536.

By Ahn Sangsun (CEO, M-Robo Inc.)

---

<a id="en"></a>

# Backprop Lab (backprop_lab)

A companion repository that shows, in a way beginners can follow, **how a neural network corrects itself**.
Suggested order: Tensor Lab (`what_is_tensor`) → Activation Functions (`neuron_reaction`) → **Backprop Lab**

Site: https://adminmrobo.github.io/backprop_lab/index.en.html

## Languages

This series is available in the original Korean and six translations.

- To choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language's version. Opening a translation URL directly keeps you there.
- Append `?lang=en` (or another code) to the URL to open that language directly.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/backprop_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/backprop_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/backprop_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/backprop_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/backprop_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/backprop_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/backprop_lab/index.vi.html) |
<!-- /i18n:langtable -->

## What is available now

| parts | Content |
|---|---|
| Lab Notes 00 · `index.html` | A neural network (1-4-4-1, 33 knobs) that predicts 2012 Washington DC bike-share ridership from temperature across 366 days, comparing **turning one knob at a time · random search · backpropagation** under the same conditions |
| Explanatory edition | An explanatory page led by the lab team (in preparation) |

## What the experiment confirmed

- The numbers in the original video (Datasciencebrain, "Backpropagation, explained simply") match this data. The 30 °C day = 2012-06-23, actual 7,458 bikes.
- The gradients from backpropagation and from turning knobs one at a time match for all 33 knobs. Backpropagation gives the same answer, cheaper.
- After 400 rounds of training: average error 5,638 → 944 bikes. Backpropagation used about 800 computations; the one-at-a-time method used 13,600.
- With few knobs, random search works too; as the knobs grow, only backpropagation remains (`experiments/scaling.json`).

## Run it yourself

```bash
pip install numpy
python3 experiments/run_experiment.py experiments/day.csv experiments/results.json
python3 experiments/scaling.py experiments/day.csv
python3 experiments/build_page.py      # results.json·scaling.json → index.html
```

## Sources

- Data: Fanaee-T, H. & Gama, J. (2013). Event labeling combining ensemble detectors and background knowledge. *Progress in Artificial Intelligence*, 2, 113–127. UCI Machine Learning Repository, Bike Sharing Dataset (CC BY 4.0). `experiments/day.csv` is the original file, unchanged.
- Inspiration: Datasciencebrain (@datasciencebrain), "Backpropagation, explained simply" (2026).
- Backpropagation: Rumelhart, Hinton & Williams (1986). Learning representations by back-propagating errors. *Nature*, 323, 533–536.

By Ahn Sangsun (CEO, M-Robo Inc.)

---

<a id="zh"></a>

# 反向传播研究室 (backprop_lab)

这是一个讲解神经网络**如何自我修正**的仓库，初学者也能跟得上。
阅读顺序：张量研究室（`what_is_tensor`）→ 激活函数（`neuron_reaction`）→ **反向传播研究室**

网站：https://adminmrobo.github.io/backprop_lab/index.zh.html

## 语言

本系列提供韩语原版与 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言是受支持的语言，会跳转到对应语言版本。直接通过译文地址进入则保持原样打开。
- 在地址末尾加上 `?lang=en` 之类即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/backprop_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/backprop_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/backprop_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/backprop_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/backprop_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/backprop_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/backprop_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 现有内容

| 篇 | 内容 |
|---|---|
| 实验笔记 00 · `index.html` | 用 2012 年华盛顿特区共享单车租用的 366 天数据，以气温为唯一输入预测用车量的神经网络（1-4-4-1，33 个旋钮），在相同条件下比较 **逐个旋钮调整 · 随机调整 · 反向传播** 三种学习方法 |
| 讲解篇 | 由研究室成员主讲的讲解页面（筹备中） |

## 实验中确认的事项

- 原视频（Datasciencebrain，“Backpropagation, explained simply”）中的数字与这份数据一致。30 °C的一天 = 2012-06-23，实际7,458辆。
- 反向传播算出的梯度与逐个转动旋钮算出的梯度，33 个全部一致。反向传播以更低成本给出相同答案。
- 训练400次：平均误差 5,638 → 944辆。反向传播约计算800次，逐个调整的方法需要13,600次。
- 旋钮少时随机调整也能奏效，但旋钮增多后只剩反向传播有效（`experiments/scaling.json`）。

## 亲自运行

```bash
pip install numpy
python3 experiments/run_experiment.py experiments/day.csv experiments/results.json
python3 experiments/scaling.py experiments/day.csv
python3 experiments/build_page.py      # results.json·scaling.json → index.html
```

## 出处

- 数据：Fanaee-T, H. & Gama, J. (2013). Event labeling combining ensemble detectors and background knowledge. *Progress in Artificial Intelligence*, 2, 113–127. UCI Machine Learning Repository, Bike Sharing Dataset (CC BY 4.0). `experiments/day.csv` 为原始文件。
- 灵感来源：Datasciencebrain (@datasciencebrain)，《Backpropagation, explained simply》(2026)。
- 反向传播：Rumelhart, Hinton & Williams (1986). Learning representations by back-propagating errors. *Nature*, 323, 533–536.

作者 · 安相善（M-Robo 公司 CEO）

---

<a id="ja"></a>

# バックプロパゲーション研究室（backprop_lab）

ニューラルネットワークが**どうやって自分で直っていくのか**を、初心者でもついてこられるように見せる解説リポジトリです。
読む順番：テンソル研究室（`what_is_tensor`）→ 活性化関数（`neuron_reaction`）→ **バックプロパゲーション研究室**

サイト：https://adminmrobo.github.io/backprop_lab/index.ja.html

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに最初に入ったとき、ブラウザの言語が対応言語なら、その言語版へ移動します。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に`?lang=en`のように付ければ、その言語ですぐ開きます。
- 言語版のファイルは`名前.言語コード.html`の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/backprop_lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/backprop_lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/backprop_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/backprop_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/backprop_lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/backprop_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/backprop_lab/index.vi.html) |
<!-- /i18n:langtable -->

## いま公開しているもの

| 編 | 内容 |
|---|---|
| 実験ノート 00 · `index.html` | 2012年ワシントンDCのシェアサイクル366日を気温ひとつで予測するニューラルネットワーク（1-4-4-1、つまみ33個）で、**つまみを一つずつ・ランダム・誤差逆伝播法**の三つの学習法を同じ条件で比較 |
| 解説編 | 研究室のメンバーが進める解説ページ（準備中） |

## 実験で確かめたこと

- 元の動画（Datasciencebrain、「Backpropagation, explained simply」）の数字はこのデータと一致します。30 °Cの一日 = 2012-06-23、実際は7,458台。
- 誤差逆伝播法で求めた傾きと、一つずつ回して求めた傾きは33個すべて同じです。誤差逆伝播法は同じ答えを安く出します。
- 400回学習：平均誤差 5,638 → 944台。誤差逆伝播法は計算約800回、一つずつの方法は13,600回。
- つまみが少なければランダムも通用しますが、つまみが増えるほど誤差逆伝播法だけが残ります（`experiments/scaling.json`）。

## 自分で回してみる

```bash
pip install numpy
python3 experiments/run_experiment.py experiments/day.csv experiments/results.json
python3 experiments/scaling.py experiments/day.csv
python3 experiments/build_page.py      # results.json·scaling.json → index.html
```

## 出典

- データ：Fanaee-T, H. & Gama, J. (2013). Event labeling combining ensemble detectors and background knowledge. *Progress in Artificial Intelligence*, 2, 113–127. UCI Machine Learning Repository, Bike Sharing Dataset (CC BY 4.0). `experiments/day.csv`は原本のままです。
- 着想：Datasciencebrain (@datasciencebrain)、「Backpropagation, explained simply」(2026)。
- 誤差逆伝播法：Rumelhart, Hinton & Williams (1986). Learning representations by back-propagating errors. *Nature*, 323, 533–536.

執筆・Ahn Sangsun（株式会社M-Robo 代表）

---

<a id="uz"></a>

# Teskari tarqalish laboratoriyasi (backprop_lab)

Neyron tarmoq **o‘zini qanday tuzatishini** boshlovchilar ham tushunadigan qilib ko‘rsatadigan izohli ombor.
O‘qish tartibi: tensor laboratoriyasi (`what_is_tensor`) → faollashtirish funksiyasi (`neuron_reaction`) → **teskari tarqalish laboratoriyasi**

Sayt: https://adminmrobo.github.io/backprop_lab/index.uz.html

## Til

Bu seriya koreys asl nusxasi va 6 ta tarjima bilan o‘qiladi.

- Tanlash: sahifa tepasidagi 🌐 til tanlash ro‘yxati yoki pastki o‘ngdagi 🌐 banner orqali tanlanadi. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreyscha sahifaga birinchi marta kirilganda, brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, o‘sha tildagi sahifaga o‘tiladi. Tarjima manzili orqali kirilsa, o‘zi ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shilsa, o‘sha tilda darhol ochiladi.
- Tarjima fayllari `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ko‘rish |
|---|---|---|
| 한국어 | `index.html` | [Ko‘rish](https://adminmrobo.github.io/backprop_lab/index.html) |
| English | `index.en.html` | [Ko‘rish](https://adminmrobo.github.io/backprop_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ko‘rish](https://adminmrobo.github.io/backprop_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ko‘rish](https://adminmrobo.github.io/backprop_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ko‘rish](https://adminmrobo.github.io/backprop_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ko‘rish](https://adminmrobo.github.io/backprop_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ko‘rish](https://adminmrobo.github.io/backprop_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Hozirgi mavjud

| qism | Mazmun |
|---|---|
| Tajriba daftari 00 · `index.html` | 2012-yil Vashington DC velosiped ijarasining 366 kunini harorat bilan bashorat qiladigan neyron tarmoq (1-4-4-1, 33 ta dastak): **dastaklarni bittalab · tasodifiy · teskari tarqalish** uchta usulni bir xil sharoitda solishtirish |
| Izohli qism | Laboratoriya a’zolari olib boradigan izohli sahifa (tayyorlanmoqda) |

## Tajribada tasdiqlanganlar

- Asl video (Datasciencebrain, "Backpropagation, explained simply") raqamlari bu maʼlumot bilan mos. 30 °C kuni = 2012-06-23, haqiqatda 7,458 ta.
- Teskari tarqalish bilan topilgan gradiyent va bittalab topilgan gradiyent 33 tasida ham bir xil. Teskari tarqalish bir xil javobni arzonroq beradi.
- 400 marta oʻrganish: oʻrtacha xato 5,638 → 944 ta. Teskari tarqalish taxminan 800 marta hisoblash, bir-bir usul 13,600 marta.
- Dastaklar kam bo‘lsa tasodifiy usul ham ishlaydi, lekin dastaklar ko‘paysa faqat teskari tarqalish qoladi (`experiments/scaling.json`).

## O‘zingiz sinab ko‘ring

```bash
pip install numpy
python3 experiments/run_experiment.py experiments/day.csv experiments/results.json
python3 experiments/scaling.py experiments/day.csv
python3 experiments/build_page.py      # results.json·scaling.json → index.html
```

## Manba

- Ma’lumot: Fanaee-T, H. & Gama, J. (2013). Event labeling combining ensemble detectors and background knowledge. *Progress in Artificial Intelligence*, 2, 113–127. UCI Machine Learning Repository, Bike Sharing Dataset (CC BY 4.0). `experiments/day.csv` asl nusxadek.
- Ilhom: Datasciencebrain (@datasciencebrain), "Backpropagation, explained simply" (2026).
- Teskari tarqalish: Rumelhart, Hinton & Williams (1986). Learning representations by back-propagating errors. *Nature*, 323, 533–536.

Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari)

---

<a id="ru"></a>

# Лаборатория обратного распространения (backprop_lab)

Учебный репозиторий, который показывает, **как нейросеть сама себя исправляет**, понятно даже новичку.
Порядок чтения: лаборатория тензоров (`what_is_tensor`) → функции активации (`neuron_reaction`) → **лаборатория обратного распространения**

Сайт: https://adminmrobo.github.io/backprop_lab/index.ru.html

## Язык

Этот цикл доступен на корейском (исходный текст) и ещё на 6 языках.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или в баннере 🌐 справа внизу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом заходе на корейскую страницу, если язык браузера поддерживается, вас перенаправляет на версию на этом языке. Если вы открыли адрес перевода, страница открывается как есть.
- Добавьте к адресу `?lang=en` (или другой код), чтобы сразу открыть нужный язык.
- Файл языковой версии имеет вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/backprop_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/backprop_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/backprop_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/backprop_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/backprop_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/backprop_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/backprop_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Что уже есть

| Выпуск | Содержание |
|---|---|
| Лабораторный журнал 00 · `index.html` | Нейросеть (1-4-4-1, 33 ручки), которая по одной температуре предсказывает прокат велосипедов в Вашингтоне за 366 дней 2012 года. Три способа обучения — **по одной ручке · случайно · обратное распространение** — сравниваются в одинаковых условиях |
| Разбор | Страница разбора от сотрудников лаборатории (готовится) |

## Что подтвердил эксперимент

- Цифры в исходном видео (Datasciencebrain, «Backpropagation, explained simply») совпадают с этими данными. День 30 °C = 2012-06-23, фактически 7 458 велосипедов.
- Градиенты, посчитанные обратным распространением и перебором ручек по одной, совпали у всех 33 ручек. Обратное распространение даёт тот же ответ дешевле.
- После 400 обучений: средняя ошибка с 5 638 до 944 велосипедов. Обратное распространение — около 800 вычислений, метод «по одной ручке» — 13 600.
- Когда ручек мало, случайный поиск тоже работает, но с ростом их числа остаётся только обратное распространение (`experiments/scaling.json`).

## Попробовать самому

```bash
pip install numpy
python3 experiments/run_experiment.py experiments/day.csv experiments/results.json
python3 experiments/scaling.py experiments/day.csv
python3 experiments/build_page.py      # results.json·scaling.json → index.html
```

## Источник

- Данные: Fanaee-T, H. & Gama, J. (2013). Event labeling combining ensemble detectors and background knowledge. *Progress in Artificial Intelligence*, 2, 113–127. UCI Machine Learning Repository, Bike Sharing Dataset (CC BY 4.0). Файл `experiments/day.csv` — оригинал без изменений.
- Идея: Datasciencebrain (@datasciencebrain), «Backpropagation, explained simply» (2026).
- Обратное распространение: Rumelhart, Hinton & Williams (1986). Learning representations by back-propagating errors. *Nature*, 323, 533–536.

Автор: Ан Сансун (генеральный директор M-Robo)

---

<a id="vi"></a>

# Phòng nghiên cứu Lan truyền ngược (backprop_lab)

Kho giải thích trực quan cho thấy **mạng nơ-ron tự sửa mình như thế nào**, dễ theo cho người mới.
Thứ tự đọc: Phòng nghiên cứu Tensor (`what_is_tensor`) → Hàm kích hoạt (`neuron_reaction`) → **Phòng nghiên cứu Lan truyền ngược**

Trang web: https://adminmrobo.github.io/backprop_lab/index.vi.html

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch.

- Cách chọn: dùng hộp 🌐 chọn ngôn ngữ trên thanh menu đầu trang, hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/backprop_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/backprop_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/backprop_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/backprop_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/backprop_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/backprop_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/backprop_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Hiện có

| bài | Nội dung |
|---|---|
| Ghi chép thí nghiệm 00 · `index.html` | Mạng nơ-ron (1-4-4-1, 33 núm) dự đoán 366 ngày thuê xe đạp năm 2012 ở Washington DC chỉ từ nhiệt độ, so sánh ba cách học **từng núm · ngẫu nhiên · lan truyền ngược** trong cùng điều kiện |
| Phần giải thích | Trang giải thích do các thành viên phòng nghiên cứu phụ trách (đang chuẩn bị) |

## Những gì đã kiểm chứng qua thí nghiệm

- Các con số trong video gốc (Datasciencebrain, "Backpropagation, explained simply") khớp với dữ liệu này. Một ngày 30 °C = 2012-06-23, thực tế 7.458 xe.
- Độ dốc tính bằng lan truyền ngược và độ dốc tính bằng cách xoay từng núm giống nhau ở cả 33 núm. Lan truyền ngược cho đáp án giống với chi phí thấp hơn.
- Học 400 lần: sai số trung bình từ 5.638 → 944. Lan truyền ngược cần khoảng 800 phép tính, phương pháp từng núm một cần 13.600.
- Ít núm thì ngẫu nhiên cũng dùng được, nhưng khi núm tăng chỉ còn lan truyền ngược (`experiments/scaling.json`).

## Tự chạy thử

```bash
pip install numpy
python3 experiments/run_experiment.py experiments/day.csv experiments/results.json
python3 experiments/scaling.py experiments/day.csv
python3 experiments/build_page.py      # results.json·scaling.json → index.html
```

## Nguồn

- Dữ liệu: Fanaee-T, H. & Gama, J. (2013). Event labeling combining ensemble detectors and background knowledge. *Progress in Artificial Intelligence*, 2, 113–127. UCI Machine Learning Repository, Bike Sharing Dataset (CC BY 4.0). `experiments/day.csv` giữ nguyên bản gốc.
- Lấy cảm hứng: Datasciencebrain (@datasciencebrain), "Backpropagation, explained simply" (2026).
- Lan truyền ngược: Rumelhart, Hinton & Williams (1986). Learning representations by back-propagating errors. *Nature*, 323, 533–536.

Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo)

---

<a id="zh"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 反向传播研究室 (backprop_lab)

这是一个讲解神经网络**如何自我修正**的仓库，初学者也能跟得上。
阅读顺序：张量研究室（`what_is_tensor`）→ 激活函数（`neuron_reaction`）→ **反向传播研究室**

网站：https://adminmrobo.github.io/backprop_lab/index.zh.html

## 语言

本系列提供韩语原版与 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言是受支持的语言，会跳转到对应语言版本。直接通过译文地址进入则保持原样打开。
- 在地址末尾加上 `?lang=en` 之类即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/backprop_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/backprop_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/backprop_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/backprop_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/backprop_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/backprop_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/backprop_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 现有内容

| 篇 | 内容 |
|---|---|
| 实验笔记 00 · `index.html` | 用 2012 年华盛顿特区共享单车租用的 366 天数据，以气温为唯一输入预测用车量的神经网络（1-4-4-1，33 个旋钮），在相同条件下比较 **逐个旋钮调整 · 随机调整 · 反向传播** 三种学习方法 |
| 讲解篇 | 由研究室成员主讲的讲解页面（筹备中） |

## 实验中确认的事项

- 原视频（Datasciencebrain，“Backpropagation, explained simply”）中的数字与这份数据一致。30 °C的一天 = 2012-06-23，实际7,458辆。
- 反向传播算出的梯度与逐个转动旋钮算出的梯度，33 个全部一致。反向传播以更低成本给出相同答案。
- 训练400次：平均误差 5,638 → 944辆。反向传播约计算800次，逐个调整的方法需要13,600次。
- 旋钮少时随机调整也能奏效，但旋钮增多后只剩反向传播有效（`experiments/scaling.json`）。

## 亲自运行

```bash
pip install numpy
python3 experiments/run_experiment.py experiments/day.csv experiments/results.json
python3 experiments/scaling.py experiments/day.csv
python3 experiments/build_page.py      # results.json·scaling.json → index.html
```

## 出处

- 数据：Fanaee-T, H. & Gama, J. (2013). Event labeling combining ensemble detectors and background knowledge. *Progress in Artificial Intelligence*, 2, 113–127. UCI Machine Learning Repository, Bike Sharing Dataset (CC BY 4.0). `experiments/day.csv` 为原始文件。
- 灵感来源：Datasciencebrain (@datasciencebrain)，《Backpropagation, explained simply》(2026)。
- 反向传播：Rumelhart, Hinton & Williams (1986). Learning representations by back-propagating errors. *Nature*, 323, 533–536.

作者 · 安相善（M-Robo 公司 CEO）

---

<a id="en"></a>

# Backprop Lab (backprop_lab)

A companion repository that shows, in a way beginners can follow, **how a neural network corrects itself**.
Suggested order: Tensor Lab (`what_is_tensor`) → Activation Functions (`neuron_reaction`) → **Backprop Lab**

Site: https://adminmrobo.github.io/backprop_lab/index.en.html

## Languages

This series is available in the original Korean and six translations.

- To choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language's version. Opening a translation URL directly keeps you there.
- Append `?lang=en` (or another code) to the URL to open that language directly.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/backprop_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/backprop_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/backprop_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/backprop_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/backprop_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/backprop_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/backprop_lab/index.vi.html) |
<!-- /i18n:langtable -->

## What is available now

| parts | Content |
|---|---|
| Lab Notes 00 · `index.html` | A neural network (1-4-4-1, 33 knobs) that predicts 2012 Washington DC bike-share ridership from temperature across 366 days, comparing **turning one knob at a time · random search · backpropagation** under the same conditions |
| Explanatory edition | An explanatory page led by the lab team (in preparation) |

## What the experiment confirmed

- The numbers in the original video (Datasciencebrain, "Backpropagation, explained simply") match this data. The 30 °C day = 2012-06-23, actual 7,458 bikes.
- The gradients from backpropagation and from turning knobs one at a time match for all 33 knobs. Backpropagation gives the same answer, cheaper.
- After 400 rounds of training: average error 5,638 → 944 bikes. Backpropagation used about 800 computations; the one-at-a-time method used 13,600.
- With few knobs, random search works too; as the knobs grow, only backpropagation remains (`experiments/scaling.json`).

## Run it yourself

```bash
pip install numpy
python3 experiments/run_experiment.py experiments/day.csv experiments/results.json
python3 experiments/scaling.py experiments/day.csv
python3 experiments/build_page.py      # results.json·scaling.json → index.html
```

## Sources

- Data: Fanaee-T, H. & Gama, J. (2013). Event labeling combining ensemble detectors and background knowledge. *Progress in Artificial Intelligence*, 2, 113–127. UCI Machine Learning Repository, Bike Sharing Dataset (CC BY 4.0). `experiments/day.csv` is the original file, unchanged.
- Inspiration: Datasciencebrain (@datasciencebrain), "Backpropagation, explained simply" (2026).
- Backpropagation: Rumelhart, Hinton & Williams (1986). Learning representations by back-propagating errors. *Nature*, 323, 533–536.

By Ahn Sangsun (CEO, M-Robo Inc.)

---

<a id="zh"></a>

# 反向传播研究室 (backprop_lab)

这是一个讲解神经网络**如何自我修正**的仓库，初学者也能跟得上。
阅读顺序：张量研究室（`what_is_tensor`）→ 激活函数（`neuron_reaction`）→ **反向传播研究室**

网站：https://adminmrobo.github.io/backprop_lab/index.zh.html

## 语言

本系列提供韩语原版与 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言是受支持的语言，会跳转到对应语言版本。直接通过译文地址进入则保持原样打开。
- 在地址末尾加上 `?lang=en` 之类即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/backprop_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/backprop_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/backprop_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/backprop_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/backprop_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/backprop_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/backprop_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 现有内容

| 篇 | 内容 |
|---|---|
| 实验笔记 00 · `index.html` | 用 2012 年华盛顿特区共享单车租用的 366 天数据，以气温为唯一输入预测用车量的神经网络（1-4-4-1，33 个旋钮），在相同条件下比较 **逐个旋钮调整 · 随机调整 · 反向传播** 三种学习方法 |
| 讲解篇 | 由研究室成员主讲的讲解页面（筹备中） |

## 实验中确认的事项

- 原视频（Datasciencebrain，“Backpropagation, explained simply”）中的数字与这份数据一致。30 °C的一天 = 2012-06-23，实际7,458辆。
- 反向传播算出的梯度与逐个转动旋钮算出的梯度，33 个全部一致。反向传播以更低成本给出相同答案。
- 训练400次：平均误差 5,638 → 944辆。反向传播约计算800次，逐个调整的方法需要13,600次。
- 旋钮少时随机调整也能奏效，但旋钮增多后只剩反向传播有效（`experiments/scaling.json`）。

## 亲自运行

```bash
pip install numpy
python3 experiments/run_experiment.py experiments/day.csv experiments/results.json
python3 experiments/scaling.py experiments/day.csv
python3 experiments/build_page.py      # results.json·scaling.json → index.html
```

## 出处

- 数据：Fanaee-T, H. & Gama, J. (2013). Event labeling combining ensemble detectors and background knowledge. *Progress in Artificial Intelligence*, 2, 113–127. UCI Machine Learning Repository, Bike Sharing Dataset (CC BY 4.0). `experiments/day.csv` 为原始文件。
- 灵感来源：Datasciencebrain (@datasciencebrain)，《Backpropagation, explained simply》(2026)。
- 反向传播：Rumelhart, Hinton & Williams (1986). Learning representations by back-propagating errors. *Nature*, 323, 533–536.

作者 · 安相善（M-Robo 公司 CEO）

---

<a id="ja"></a>

# バックプロパゲーション研究室（backprop_lab）

ニューラルネットワークが**どうやって自分で直っていくのか**を、初心者でもついてこられるように見せる解説リポジトリです。
読む順番：テンソル研究室（`what_is_tensor`）→ 活性化関数（`neuron_reaction`）→ **バックプロパゲーション研究室**

サイト：https://adminmrobo.github.io/backprop_lab/index.ja.html

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに最初に入ったとき、ブラウザの言語が対応言語なら、その言語版へ移動します。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に`?lang=en`のように付ければ、その言語ですぐ開きます。
- 言語版のファイルは`名前.言語コード.html`の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/backprop_lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/backprop_lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/backprop_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/backprop_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/backprop_lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/backprop_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/backprop_lab/index.vi.html) |
<!-- /i18n:langtable -->

## いま公開しているもの

| 編 | 内容 |
|---|---|
| 実験ノート 00 · `index.html` | 2012年ワシントンDCのシェアサイクル366日を気温ひとつで予測するニューラルネットワーク（1-4-4-1、つまみ33個）で、**つまみを一つずつ・ランダム・誤差逆伝播法**の三つの学習法を同じ条件で比較 |
| 解説編 | 研究室のメンバーが進める解説ページ（準備中） |

## 実験で確かめたこと

- 元の動画（Datasciencebrain、「Backpropagation, explained simply」）の数字はこのデータと一致します。30 °Cの一日 = 2012-06-23、実際は7,458台。
- 誤差逆伝播法で求めた傾きと、一つずつ回して求めた傾きは33個すべて同じです。誤差逆伝播法は同じ答えを安く出します。
- 400回学習：平均誤差 5,638 → 944台。誤差逆伝播法は計算約800回、一つずつの方法は13,600回。
- つまみが少なければランダムも通用しますが、つまみが増えるほど誤差逆伝播法だけが残ります（`experiments/scaling.json`）。

## 自分で回してみる

```bash
pip install numpy
python3 experiments/run_experiment.py experiments/day.csv experiments/results.json
python3 experiments/scaling.py experiments/day.csv
python3 experiments/build_page.py      # results.json·scaling.json → index.html
```

## 出典

- データ：Fanaee-T, H. & Gama, J. (2013). Event labeling combining ensemble detectors and background knowledge. *Progress in Artificial Intelligence*, 2, 113–127. UCI Machine Learning Repository, Bike Sharing Dataset (CC BY 4.0). `experiments/day.csv`は原本のままです。
- 着想：Datasciencebrain (@datasciencebrain)、「Backpropagation, explained simply」(2026)。
- 誤差逆伝播法：Rumelhart, Hinton & Williams (1986). Learning representations by back-propagating errors. *Nature*, 323, 533–536.

執筆・Ahn Sangsun（株式会社M-Robo 代表）

---

<a id="uz"></a>

# Teskari tarqalish laboratoriyasi (backprop_lab)

Neyron tarmoq **o‘zini qanday tuzatishini** boshlovchilar ham tushunadigan qilib ko‘rsatadigan izohli ombor.
O‘qish tartibi: tensor laboratoriyasi (`what_is_tensor`) → faollashtirish funksiyasi (`neuron_reaction`) → **teskari tarqalish laboratoriyasi**

Sayt: https://adminmrobo.github.io/backprop_lab/index.uz.html

## Til

Bu seriya koreys asl nusxasi va 6 ta tarjima bilan o‘qiladi.

- Tanlash: sahifa tepasidagi 🌐 til tanlash ro‘yxati yoki pastki o‘ngdagi 🌐 banner orqali tanlanadi. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreyscha sahifaga birinchi marta kirilganda, brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, o‘sha tildagi sahifaga o‘tiladi. Tarjima manzili orqali kirilsa, o‘zi ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shilsa, o‘sha tilda darhol ochiladi.
- Tarjima fayllari `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ko‘rish |
|---|---|---|
| 한국어 | `index.html` | [Ko‘rish](https://adminmrobo.github.io/backprop_lab/index.html) |
| English | `index.en.html` | [Ko‘rish](https://adminmrobo.github.io/backprop_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ko‘rish](https://adminmrobo.github.io/backprop_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ko‘rish](https://adminmrobo.github.io/backprop_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ko‘rish](https://adminmrobo.github.io/backprop_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ko‘rish](https://adminmrobo.github.io/backprop_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ko‘rish](https://adminmrobo.github.io/backprop_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Hozirgi mavjud

| qism | Mazmun |
|---|---|
| Tajriba daftari 00 · `index.html` | 2012-yil Vashington DC velosiped ijarasining 366 kunini harorat bilan bashorat qiladigan neyron tarmoq (1-4-4-1, 33 ta dastak): **dastaklarni bittalab · tasodifiy · teskari tarqalish** uchta usulni bir xil sharoitda solishtirish |
| Izohli qism | Laboratoriya a’zolari olib boradigan izohli sahifa (tayyorlanmoqda) |

## Tajribada tasdiqlanganlar

- Asl video (Datasciencebrain, "Backpropagation, explained simply") raqamlari bu maʼlumot bilan mos. 30 °C kuni = 2012-06-23, haqiqatda 7,458 ta.
- Teskari tarqalish bilan topilgan gradiyent va bittalab topilgan gradiyent 33 tasida ham bir xil. Teskari tarqalish bir xil javobni arzonroq beradi.
- 400 marta oʻrganish: oʻrtacha xato 5,638 → 944 ta. Teskari tarqalish taxminan 800 marta hisoblash, bir-bir usul 13,600 marta.
- Dastaklar kam bo‘lsa tasodifiy usul ham ishlaydi, lekin dastaklar ko‘paysa faqat teskari tarqalish qoladi (`experiments/scaling.json`).

## O‘zingiz sinab ko‘ring

```bash
pip install numpy
python3 experiments/run_experiment.py experiments/day.csv experiments/results.json
python3 experiments/scaling.py experiments/day.csv
python3 experiments/build_page.py      # results.json·scaling.json → index.html
```

## Manba

- Ma’lumot: Fanaee-T, H. & Gama, J. (2013). Event labeling combining ensemble detectors and background knowledge. *Progress in Artificial Intelligence*, 2, 113–127. UCI Machine Learning Repository, Bike Sharing Dataset (CC BY 4.0). `experiments/day.csv` asl nusxadek.
- Ilhom: Datasciencebrain (@datasciencebrain), "Backpropagation, explained simply" (2026).
- Teskari tarqalish: Rumelhart, Hinton & Williams (1986). Learning representations by back-propagating errors. *Nature*, 323, 533–536.

Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari)

---

<a id="ru"></a>

# Лаборатория обратного распространения (backprop_lab)

Учебный репозиторий, который показывает, **как нейросеть сама себя исправляет**, понятно даже новичку.
Порядок чтения: лаборатория тензоров (`what_is_tensor`) → функции активации (`neuron_reaction`) → **лаборатория обратного распространения**

Сайт: https://adminmrobo.github.io/backprop_lab/index.ru.html

## Язык

Этот цикл доступен на корейском (исходный текст) и ещё на 6 языках.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или в баннере 🌐 справа внизу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом заходе на корейскую страницу, если язык браузера поддерживается, вас перенаправляет на версию на этом языке. Если вы открыли адрес перевода, страница открывается как есть.
- Добавьте к адресу `?lang=en` (или другой код), чтобы сразу открыть нужный язык.
- Файл языковой версии имеет вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/backprop_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/backprop_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/backprop_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/backprop_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/backprop_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/backprop_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/backprop_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Что уже есть

| Выпуск | Содержание |
|---|---|
| Лабораторный журнал 00 · `index.html` | Нейросеть (1-4-4-1, 33 ручки), которая по одной температуре предсказывает прокат велосипедов в Вашингтоне за 366 дней 2012 года. Три способа обучения — **по одной ручке · случайно · обратное распространение** — сравниваются в одинаковых условиях |
| Разбор | Страница разбора от сотрудников лаборатории (готовится) |

## Что подтвердил эксперимент

- Цифры в исходном видео (Datasciencebrain, «Backpropagation, explained simply») совпадают с этими данными. День 30 °C = 2012-06-23, фактически 7 458 велосипедов.
- Градиенты, посчитанные обратным распространением и перебором ручек по одной, совпали у всех 33 ручек. Обратное распространение даёт тот же ответ дешевле.
- После 400 обучений: средняя ошибка с 5 638 до 944 велосипедов. Обратное распространение — около 800 вычислений, метод «по одной ручке» — 13 600.
- Когда ручек мало, случайный поиск тоже работает, но с ростом их числа остаётся только обратное распространение (`experiments/scaling.json`).

## Попробовать самому

```bash
pip install numpy
python3 experiments/run_experiment.py experiments/day.csv experiments/results.json
python3 experiments/scaling.py experiments/day.csv
python3 experiments/build_page.py      # results.json·scaling.json → index.html
```

## Источник

- Данные: Fanaee-T, H. & Gama, J. (2013). Event labeling combining ensemble detectors and background knowledge. *Progress in Artificial Intelligence*, 2, 113–127. UCI Machine Learning Repository, Bike Sharing Dataset (CC BY 4.0). Файл `experiments/day.csv` — оригинал без изменений.
- Идея: Datasciencebrain (@datasciencebrain), «Backpropagation, explained simply» (2026).
- Обратное распространение: Rumelhart, Hinton & Williams (1986). Learning representations by back-propagating errors. *Nature*, 323, 533–536.

Автор: Ан Сансун (генеральный директор M-Robo)

---

<a id="vi"></a>

# Phòng nghiên cứu Lan truyền ngược (backprop_lab)

Kho giải thích trực quan cho thấy **mạng nơ-ron tự sửa mình như thế nào**, dễ theo cho người mới.
Thứ tự đọc: Phòng nghiên cứu Tensor (`what_is_tensor`) → Hàm kích hoạt (`neuron_reaction`) → **Phòng nghiên cứu Lan truyền ngược**

Trang web: https://adminmrobo.github.io/backprop_lab/index.vi.html

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch.

- Cách chọn: dùng hộp 🌐 chọn ngôn ngữ trên thanh menu đầu trang, hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/backprop_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/backprop_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/backprop_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/backprop_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/backprop_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/backprop_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/backprop_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Hiện có

| bài | Nội dung |
|---|---|
| Ghi chép thí nghiệm 00 · `index.html` | Mạng nơ-ron (1-4-4-1, 33 núm) dự đoán 366 ngày thuê xe đạp năm 2012 ở Washington DC chỉ từ nhiệt độ, so sánh ba cách học **từng núm · ngẫu nhiên · lan truyền ngược** trong cùng điều kiện |
| Phần giải thích | Trang giải thích do các thành viên phòng nghiên cứu phụ trách (đang chuẩn bị) |

## Những gì đã kiểm chứng qua thí nghiệm

- Các con số trong video gốc (Datasciencebrain, "Backpropagation, explained simply") khớp với dữ liệu này. Một ngày 30 °C = 2012-06-23, thực tế 7.458 xe.
- Độ dốc tính bằng lan truyền ngược và độ dốc tính bằng cách xoay từng núm giống nhau ở cả 33 núm. Lan truyền ngược cho đáp án giống với chi phí thấp hơn.
- Học 400 lần: sai số trung bình từ 5.638 → 944. Lan truyền ngược cần khoảng 800 phép tính, phương pháp từng núm một cần 13.600.
- Ít núm thì ngẫu nhiên cũng dùng được, nhưng khi núm tăng chỉ còn lan truyền ngược (`experiments/scaling.json`).

## Tự chạy thử

```bash
pip install numpy
python3 experiments/run_experiment.py experiments/day.csv experiments/results.json
python3 experiments/scaling.py experiments/day.csv
python3 experiments/build_page.py      # results.json·scaling.json → index.html
```

## Nguồn

- Dữ liệu: Fanaee-T, H. & Gama, J. (2013). Event labeling combining ensemble detectors and background knowledge. *Progress in Artificial Intelligence*, 2, 113–127. UCI Machine Learning Repository, Bike Sharing Dataset (CC BY 4.0). `experiments/day.csv` giữ nguyên bản gốc.
- Lấy cảm hứng: Datasciencebrain (@datasciencebrain), "Backpropagation, explained simply" (2026).
- Lan truyền ngược: Rumelhart, Hinton & Williams (1986). Learning representations by back-propagating errors. *Nature*, 323, 533–536.

Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo)

---

<a id="ja"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# バックプロパゲーション研究室（backprop_lab）

ニューラルネットワークが**どうやって自分で直っていくのか**を、初心者でもついてこられるように見せる解説リポジトリです。
読む順番：テンソル研究室（`what_is_tensor`）→ 活性化関数（`neuron_reaction`）→ **バックプロパゲーション研究室**

サイト：https://adminmrobo.github.io/backprop_lab/index.ja.html

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに最初に入ったとき、ブラウザの言語が対応言語なら、その言語版へ移動します。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に`?lang=en`のように付ければ、その言語ですぐ開きます。
- 言語版のファイルは`名前.言語コード.html`の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/backprop_lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/backprop_lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/backprop_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/backprop_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/backprop_lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/backprop_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/backprop_lab/index.vi.html) |
<!-- /i18n:langtable -->

## いま公開しているもの

| 編 | 内容 |
|---|---|
| 実験ノート 00 · `index.html` | 2012年ワシントンDCのシェアサイクル366日を気温ひとつで予測するニューラルネットワーク（1-4-4-1、つまみ33個）で、**つまみを一つずつ・ランダム・誤差逆伝播法**の三つの学習法を同じ条件で比較 |
| 解説編 | 研究室のメンバーが進める解説ページ（準備中） |

## 実験で確かめたこと

- 元の動画（Datasciencebrain、「Backpropagation, explained simply」）の数字はこのデータと一致します。30 °Cの一日 = 2012-06-23、実際は7,458台。
- 誤差逆伝播法で求めた傾きと、一つずつ回して求めた傾きは33個すべて同じです。誤差逆伝播法は同じ答えを安く出します。
- 400回学習：平均誤差 5,638 → 944台。誤差逆伝播法は計算約800回、一つずつの方法は13,600回。
- つまみが少なければランダムも通用しますが、つまみが増えるほど誤差逆伝播法だけが残ります（`experiments/scaling.json`）。

## 自分で回してみる

```bash
pip install numpy
python3 experiments/run_experiment.py experiments/day.csv experiments/results.json
python3 experiments/scaling.py experiments/day.csv
python3 experiments/build_page.py      # results.json·scaling.json → index.html
```

## 出典

- データ：Fanaee-T, H. & Gama, J. (2013). Event labeling combining ensemble detectors and background knowledge. *Progress in Artificial Intelligence*, 2, 113–127. UCI Machine Learning Repository, Bike Sharing Dataset (CC BY 4.0). `experiments/day.csv`は原本のままです。
- 着想：Datasciencebrain (@datasciencebrain)、「Backpropagation, explained simply」(2026)。
- 誤差逆伝播法：Rumelhart, Hinton & Williams (1986). Learning representations by back-propagating errors. *Nature*, 323, 533–536.

執筆・Ahn Sangsun（株式会社M-Robo 代表）

---

<a id="en"></a>

# Backprop Lab (backprop_lab)

A companion repository that shows, in a way beginners can follow, **how a neural network corrects itself**.
Suggested order: Tensor Lab (`what_is_tensor`) → Activation Functions (`neuron_reaction`) → **Backprop Lab**

Site: https://adminmrobo.github.io/backprop_lab/index.en.html

## Languages

This series is available in the original Korean and six translations.

- To choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language's version. Opening a translation URL directly keeps you there.
- Append `?lang=en` (or another code) to the URL to open that language directly.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/backprop_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/backprop_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/backprop_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/backprop_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/backprop_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/backprop_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/backprop_lab/index.vi.html) |
<!-- /i18n:langtable -->

## What is available now

| parts | Content |
|---|---|
| Lab Notes 00 · `index.html` | A neural network (1-4-4-1, 33 knobs) that predicts 2012 Washington DC bike-share ridership from temperature across 366 days, comparing **turning one knob at a time · random search · backpropagation** under the same conditions |
| Explanatory edition | An explanatory page led by the lab team (in preparation) |

## What the experiment confirmed

- The numbers in the original video (Datasciencebrain, "Backpropagation, explained simply") match this data. The 30 °C day = 2012-06-23, actual 7,458 bikes.
- The gradients from backpropagation and from turning knobs one at a time match for all 33 knobs. Backpropagation gives the same answer, cheaper.
- After 400 rounds of training: average error 5,638 → 944 bikes. Backpropagation used about 800 computations; the one-at-a-time method used 13,600.
- With few knobs, random search works too; as the knobs grow, only backpropagation remains (`experiments/scaling.json`).

## Run it yourself

```bash
pip install numpy
python3 experiments/run_experiment.py experiments/day.csv experiments/results.json
python3 experiments/scaling.py experiments/day.csv
python3 experiments/build_page.py      # results.json·scaling.json → index.html
```

## Sources

- Data: Fanaee-T, H. & Gama, J. (2013). Event labeling combining ensemble detectors and background knowledge. *Progress in Artificial Intelligence*, 2, 113–127. UCI Machine Learning Repository, Bike Sharing Dataset (CC BY 4.0). `experiments/day.csv` is the original file, unchanged.
- Inspiration: Datasciencebrain (@datasciencebrain), "Backpropagation, explained simply" (2026).
- Backpropagation: Rumelhart, Hinton & Williams (1986). Learning representations by back-propagating errors. *Nature*, 323, 533–536.

By Ahn Sangsun (CEO, M-Robo Inc.)

---

<a id="zh"></a>

# 反向传播研究室 (backprop_lab)

这是一个讲解神经网络**如何自我修正**的仓库，初学者也能跟得上。
阅读顺序：张量研究室（`what_is_tensor`）→ 激活函数（`neuron_reaction`）→ **反向传播研究室**

网站：https://adminmrobo.github.io/backprop_lab/index.zh.html

## 语言

本系列提供韩语原版与 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言是受支持的语言，会跳转到对应语言版本。直接通过译文地址进入则保持原样打开。
- 在地址末尾加上 `?lang=en` 之类即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/backprop_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/backprop_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/backprop_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/backprop_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/backprop_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/backprop_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/backprop_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 现有内容

| 篇 | 内容 |
|---|---|
| 实验笔记 00 · `index.html` | 用 2012 年华盛顿特区共享单车租用的 366 天数据，以气温为唯一输入预测用车量的神经网络（1-4-4-1，33 个旋钮），在相同条件下比较 **逐个旋钮调整 · 随机调整 · 反向传播** 三种学习方法 |
| 讲解篇 | 由研究室成员主讲的讲解页面（筹备中） |

## 实验中确认的事项

- 原视频（Datasciencebrain，“Backpropagation, explained simply”）中的数字与这份数据一致。30 °C的一天 = 2012-06-23，实际7,458辆。
- 反向传播算出的梯度与逐个转动旋钮算出的梯度，33 个全部一致。反向传播以更低成本给出相同答案。
- 训练400次：平均误差 5,638 → 944辆。反向传播约计算800次，逐个调整的方法需要13,600次。
- 旋钮少时随机调整也能奏效，但旋钮增多后只剩反向传播有效（`experiments/scaling.json`）。

## 亲自运行

```bash
pip install numpy
python3 experiments/run_experiment.py experiments/day.csv experiments/results.json
python3 experiments/scaling.py experiments/day.csv
python3 experiments/build_page.py      # results.json·scaling.json → index.html
```

## 出处

- 数据：Fanaee-T, H. & Gama, J. (2013). Event labeling combining ensemble detectors and background knowledge. *Progress in Artificial Intelligence*, 2, 113–127. UCI Machine Learning Repository, Bike Sharing Dataset (CC BY 4.0). `experiments/day.csv` 为原始文件。
- 灵感来源：Datasciencebrain (@datasciencebrain)，《Backpropagation, explained simply》(2026)。
- 反向传播：Rumelhart, Hinton & Williams (1986). Learning representations by back-propagating errors. *Nature*, 323, 533–536.

作者 · 安相善（M-Robo 公司 CEO）

---

<a id="ja"></a>

# バックプロパゲーション研究室（backprop_lab）

ニューラルネットワークが**どうやって自分で直っていくのか**を、初心者でもついてこられるように見せる解説リポジトリです。
読む順番：テンソル研究室（`what_is_tensor`）→ 活性化関数（`neuron_reaction`）→ **バックプロパゲーション研究室**

サイト：https://adminmrobo.github.io/backprop_lab/index.ja.html

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに最初に入ったとき、ブラウザの言語が対応言語なら、その言語版へ移動します。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に`?lang=en`のように付ければ、その言語ですぐ開きます。
- 言語版のファイルは`名前.言語コード.html`の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/backprop_lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/backprop_lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/backprop_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/backprop_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/backprop_lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/backprop_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/backprop_lab/index.vi.html) |
<!-- /i18n:langtable -->

## いま公開しているもの

| 編 | 内容 |
|---|---|
| 実験ノート 00 · `index.html` | 2012年ワシントンDCのシェアサイクル366日を気温ひとつで予測するニューラルネットワーク（1-4-4-1、つまみ33個）で、**つまみを一つずつ・ランダム・誤差逆伝播法**の三つの学習法を同じ条件で比較 |
| 解説編 | 研究室のメンバーが進める解説ページ（準備中） |

## 実験で確かめたこと

- 元の動画（Datasciencebrain、「Backpropagation, explained simply」）の数字はこのデータと一致します。30 °Cの一日 = 2012-06-23、実際は7,458台。
- 誤差逆伝播法で求めた傾きと、一つずつ回して求めた傾きは33個すべて同じです。誤差逆伝播法は同じ答えを安く出します。
- 400回学習：平均誤差 5,638 → 944台。誤差逆伝播法は計算約800回、一つずつの方法は13,600回。
- つまみが少なければランダムも通用しますが、つまみが増えるほど誤差逆伝播法だけが残ります（`experiments/scaling.json`）。

## 自分で回してみる

```bash
pip install numpy
python3 experiments/run_experiment.py experiments/day.csv experiments/results.json
python3 experiments/scaling.py experiments/day.csv
python3 experiments/build_page.py      # results.json·scaling.json → index.html
```

## 出典

- データ：Fanaee-T, H. & Gama, J. (2013). Event labeling combining ensemble detectors and background knowledge. *Progress in Artificial Intelligence*, 2, 113–127. UCI Machine Learning Repository, Bike Sharing Dataset (CC BY 4.0). `experiments/day.csv`は原本のままです。
- 着想：Datasciencebrain (@datasciencebrain)、「Backpropagation, explained simply」(2026)。
- 誤差逆伝播法：Rumelhart, Hinton & Williams (1986). Learning representations by back-propagating errors. *Nature*, 323, 533–536.

執筆・Ahn Sangsun（株式会社M-Robo 代表）

---

<a id="uz"></a>

# Teskari tarqalish laboratoriyasi (backprop_lab)

Neyron tarmoq **o‘zini qanday tuzatishini** boshlovchilar ham tushunadigan qilib ko‘rsatadigan izohli ombor.
O‘qish tartibi: tensor laboratoriyasi (`what_is_tensor`) → faollashtirish funksiyasi (`neuron_reaction`) → **teskari tarqalish laboratoriyasi**

Sayt: https://adminmrobo.github.io/backprop_lab/index.uz.html

## Til

Bu seriya koreys asl nusxasi va 6 ta tarjima bilan o‘qiladi.

- Tanlash: sahifa tepasidagi 🌐 til tanlash ro‘yxati yoki pastki o‘ngdagi 🌐 banner orqali tanlanadi. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreyscha sahifaga birinchi marta kirilganda, brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, o‘sha tildagi sahifaga o‘tiladi. Tarjima manzili orqali kirilsa, o‘zi ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shilsa, o‘sha tilda darhol ochiladi.
- Tarjima fayllari `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ko‘rish |
|---|---|---|
| 한국어 | `index.html` | [Ko‘rish](https://adminmrobo.github.io/backprop_lab/index.html) |
| English | `index.en.html` | [Ko‘rish](https://adminmrobo.github.io/backprop_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ko‘rish](https://adminmrobo.github.io/backprop_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ko‘rish](https://adminmrobo.github.io/backprop_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ko‘rish](https://adminmrobo.github.io/backprop_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ko‘rish](https://adminmrobo.github.io/backprop_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ko‘rish](https://adminmrobo.github.io/backprop_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Hozirgi mavjud

| qism | Mazmun |
|---|---|
| Tajriba daftari 00 · `index.html` | 2012-yil Vashington DC velosiped ijarasining 366 kunini harorat bilan bashorat qiladigan neyron tarmoq (1-4-4-1, 33 ta dastak): **dastaklarni bittalab · tasodifiy · teskari tarqalish** uchta usulni bir xil sharoitda solishtirish |
| Izohli qism | Laboratoriya a’zolari olib boradigan izohli sahifa (tayyorlanmoqda) |

## Tajribada tasdiqlanganlar

- Asl video (Datasciencebrain, "Backpropagation, explained simply") raqamlari bu maʼlumot bilan mos. 30 °C kuni = 2012-06-23, haqiqatda 7,458 ta.
- Teskari tarqalish bilan topilgan gradiyent va bittalab topilgan gradiyent 33 tasida ham bir xil. Teskari tarqalish bir xil javobni arzonroq beradi.
- 400 marta oʻrganish: oʻrtacha xato 5,638 → 944 ta. Teskari tarqalish taxminan 800 marta hisoblash, bir-bir usul 13,600 marta.
- Dastaklar kam bo‘lsa tasodifiy usul ham ishlaydi, lekin dastaklar ko‘paysa faqat teskari tarqalish qoladi (`experiments/scaling.json`).

## O‘zingiz sinab ko‘ring

```bash
pip install numpy
python3 experiments/run_experiment.py experiments/day.csv experiments/results.json
python3 experiments/scaling.py experiments/day.csv
python3 experiments/build_page.py      # results.json·scaling.json → index.html
```

## Manba

- Ma’lumot: Fanaee-T, H. & Gama, J. (2013). Event labeling combining ensemble detectors and background knowledge. *Progress in Artificial Intelligence*, 2, 113–127. UCI Machine Learning Repository, Bike Sharing Dataset (CC BY 4.0). `experiments/day.csv` asl nusxadek.
- Ilhom: Datasciencebrain (@datasciencebrain), "Backpropagation, explained simply" (2026).
- Teskari tarqalish: Rumelhart, Hinton & Williams (1986). Learning representations by back-propagating errors. *Nature*, 323, 533–536.

Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari)

---

<a id="ru"></a>

# Лаборатория обратного распространения (backprop_lab)

Учебный репозиторий, который показывает, **как нейросеть сама себя исправляет**, понятно даже новичку.
Порядок чтения: лаборатория тензоров (`what_is_tensor`) → функции активации (`neuron_reaction`) → **лаборатория обратного распространения**

Сайт: https://adminmrobo.github.io/backprop_lab/index.ru.html

## Язык

Этот цикл доступен на корейском (исходный текст) и ещё на 6 языках.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или в баннере 🌐 справа внизу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом заходе на корейскую страницу, если язык браузера поддерживается, вас перенаправляет на версию на этом языке. Если вы открыли адрес перевода, страница открывается как есть.
- Добавьте к адресу `?lang=en` (или другой код), чтобы сразу открыть нужный язык.
- Файл языковой версии имеет вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/backprop_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/backprop_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/backprop_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/backprop_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/backprop_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/backprop_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/backprop_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Что уже есть

| Выпуск | Содержание |
|---|---|
| Лабораторный журнал 00 · `index.html` | Нейросеть (1-4-4-1, 33 ручки), которая по одной температуре предсказывает прокат велосипедов в Вашингтоне за 366 дней 2012 года. Три способа обучения — **по одной ручке · случайно · обратное распространение** — сравниваются в одинаковых условиях |
| Разбор | Страница разбора от сотрудников лаборатории (готовится) |

## Что подтвердил эксперимент

- Цифры в исходном видео (Datasciencebrain, «Backpropagation, explained simply») совпадают с этими данными. День 30 °C = 2012-06-23, фактически 7 458 велосипедов.
- Градиенты, посчитанные обратным распространением и перебором ручек по одной, совпали у всех 33 ручек. Обратное распространение даёт тот же ответ дешевле.
- После 400 обучений: средняя ошибка с 5 638 до 944 велосипедов. Обратное распространение — около 800 вычислений, метод «по одной ручке» — 13 600.
- Когда ручек мало, случайный поиск тоже работает, но с ростом их числа остаётся только обратное распространение (`experiments/scaling.json`).

## Попробовать самому

```bash
pip install numpy
python3 experiments/run_experiment.py experiments/day.csv experiments/results.json
python3 experiments/scaling.py experiments/day.csv
python3 experiments/build_page.py      # results.json·scaling.json → index.html
```

## Источник

- Данные: Fanaee-T, H. & Gama, J. (2013). Event labeling combining ensemble detectors and background knowledge. *Progress in Artificial Intelligence*, 2, 113–127. UCI Machine Learning Repository, Bike Sharing Dataset (CC BY 4.0). Файл `experiments/day.csv` — оригинал без изменений.
- Идея: Datasciencebrain (@datasciencebrain), «Backpropagation, explained simply» (2026).
- Обратное распространение: Rumelhart, Hinton & Williams (1986). Learning representations by back-propagating errors. *Nature*, 323, 533–536.

Автор: Ан Сансун (генеральный директор M-Robo)

---

<a id="vi"></a>

# Phòng nghiên cứu Lan truyền ngược (backprop_lab)

Kho giải thích trực quan cho thấy **mạng nơ-ron tự sửa mình như thế nào**, dễ theo cho người mới.
Thứ tự đọc: Phòng nghiên cứu Tensor (`what_is_tensor`) → Hàm kích hoạt (`neuron_reaction`) → **Phòng nghiên cứu Lan truyền ngược**

Trang web: https://adminmrobo.github.io/backprop_lab/index.vi.html

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch.

- Cách chọn: dùng hộp 🌐 chọn ngôn ngữ trên thanh menu đầu trang, hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/backprop_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/backprop_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/backprop_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/backprop_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/backprop_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/backprop_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/backprop_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Hiện có

| bài | Nội dung |
|---|---|
| Ghi chép thí nghiệm 00 · `index.html` | Mạng nơ-ron (1-4-4-1, 33 núm) dự đoán 366 ngày thuê xe đạp năm 2012 ở Washington DC chỉ từ nhiệt độ, so sánh ba cách học **từng núm · ngẫu nhiên · lan truyền ngược** trong cùng điều kiện |
| Phần giải thích | Trang giải thích do các thành viên phòng nghiên cứu phụ trách (đang chuẩn bị) |

## Những gì đã kiểm chứng qua thí nghiệm

- Các con số trong video gốc (Datasciencebrain, "Backpropagation, explained simply") khớp với dữ liệu này. Một ngày 30 °C = 2012-06-23, thực tế 7.458 xe.
- Độ dốc tính bằng lan truyền ngược và độ dốc tính bằng cách xoay từng núm giống nhau ở cả 33 núm. Lan truyền ngược cho đáp án giống với chi phí thấp hơn.
- Học 400 lần: sai số trung bình từ 5.638 → 944. Lan truyền ngược cần khoảng 800 phép tính, phương pháp từng núm một cần 13.600.
- Ít núm thì ngẫu nhiên cũng dùng được, nhưng khi núm tăng chỉ còn lan truyền ngược (`experiments/scaling.json`).

## Tự chạy thử

```bash
pip install numpy
python3 experiments/run_experiment.py experiments/day.csv experiments/results.json
python3 experiments/scaling.py experiments/day.csv
python3 experiments/build_page.py      # results.json·scaling.json → index.html
```

## Nguồn

- Dữ liệu: Fanaee-T, H. & Gama, J. (2013). Event labeling combining ensemble detectors and background knowledge. *Progress in Artificial Intelligence*, 2, 113–127. UCI Machine Learning Repository, Bike Sharing Dataset (CC BY 4.0). `experiments/day.csv` giữ nguyên bản gốc.
- Lấy cảm hứng: Datasciencebrain (@datasciencebrain), "Backpropagation, explained simply" (2026).
- Lan truyền ngược: Rumelhart, Hinton & Williams (1986). Learning representations by back-propagating errors. *Nature*, 323, 533–536.

Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo)

---

<a id="uz"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Teskari tarqalish laboratoriyasi (backprop_lab)

Neyron tarmoq **o‘zini qanday tuzatishini** boshlovchilar ham tushunadigan qilib ko‘rsatadigan izohli ombor.
O‘qish tartibi: tensor laboratoriyasi (`what_is_tensor`) → faollashtirish funksiyasi (`neuron_reaction`) → **teskari tarqalish laboratoriyasi**

Sayt: https://adminmrobo.github.io/backprop_lab/index.uz.html

## Til

Bu seriya koreys asl nusxasi va 6 ta tarjima bilan o‘qiladi.

- Tanlash: sahifa tepasidagi 🌐 til tanlash ro‘yxati yoki pastki o‘ngdagi 🌐 banner orqali tanlanadi. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreyscha sahifaga birinchi marta kirilganda, brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, o‘sha tildagi sahifaga o‘tiladi. Tarjima manzili orqali kirilsa, o‘zi ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shilsa, o‘sha tilda darhol ochiladi.
- Tarjima fayllari `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ko‘rish |
|---|---|---|
| 한국어 | `index.html` | [Ko‘rish](https://adminmrobo.github.io/backprop_lab/index.html) |
| English | `index.en.html` | [Ko‘rish](https://adminmrobo.github.io/backprop_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ko‘rish](https://adminmrobo.github.io/backprop_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ko‘rish](https://adminmrobo.github.io/backprop_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ko‘rish](https://adminmrobo.github.io/backprop_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ko‘rish](https://adminmrobo.github.io/backprop_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ko‘rish](https://adminmrobo.github.io/backprop_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Hozirgi mavjud

| qism | Mazmun |
|---|---|
| Tajriba daftari 00 · `index.html` | 2012-yil Vashington DC velosiped ijarasining 366 kunini harorat bilan bashorat qiladigan neyron tarmoq (1-4-4-1, 33 ta dastak): **dastaklarni bittalab · tasodifiy · teskari tarqalish** uchta usulni bir xil sharoitda solishtirish |
| Izohli qism | Laboratoriya a’zolari olib boradigan izohli sahifa (tayyorlanmoqda) |

## Tajribada tasdiqlanganlar

- Asl video (Datasciencebrain, "Backpropagation, explained simply") raqamlari bu maʼlumot bilan mos. 30 °C kuni = 2012-06-23, haqiqatda 7,458 ta.
- Teskari tarqalish bilan topilgan gradiyent va bittalab topilgan gradiyent 33 tasida ham bir xil. Teskari tarqalish bir xil javobni arzonroq beradi.
- 400 marta oʻrganish: oʻrtacha xato 5,638 → 944 ta. Teskari tarqalish taxminan 800 marta hisoblash, bir-bir usul 13,600 marta.
- Dastaklar kam bo‘lsa tasodifiy usul ham ishlaydi, lekin dastaklar ko‘paysa faqat teskari tarqalish qoladi (`experiments/scaling.json`).

## O‘zingiz sinab ko‘ring

```bash
pip install numpy
python3 experiments/run_experiment.py experiments/day.csv experiments/results.json
python3 experiments/scaling.py experiments/day.csv
python3 experiments/build_page.py      # results.json·scaling.json → index.html
```

## Manba

- Ma’lumot: Fanaee-T, H. & Gama, J. (2013). Event labeling combining ensemble detectors and background knowledge. *Progress in Artificial Intelligence*, 2, 113–127. UCI Machine Learning Repository, Bike Sharing Dataset (CC BY 4.0). `experiments/day.csv` asl nusxadek.
- Ilhom: Datasciencebrain (@datasciencebrain), "Backpropagation, explained simply" (2026).
- Teskari tarqalish: Rumelhart, Hinton & Williams (1986). Learning representations by back-propagating errors. *Nature*, 323, 533–536.

Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari)

---

<a id="en"></a>

# Backprop Lab (backprop_lab)

A companion repository that shows, in a way beginners can follow, **how a neural network corrects itself**.
Suggested order: Tensor Lab (`what_is_tensor`) → Activation Functions (`neuron_reaction`) → **Backprop Lab**

Site: https://adminmrobo.github.io/backprop_lab/index.en.html

## Languages

This series is available in the original Korean and six translations.

- To choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language's version. Opening a translation URL directly keeps you there.
- Append `?lang=en` (or another code) to the URL to open that language directly.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/backprop_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/backprop_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/backprop_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/backprop_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/backprop_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/backprop_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/backprop_lab/index.vi.html) |
<!-- /i18n:langtable -->

## What is available now

| parts | Content |
|---|---|
| Lab Notes 00 · `index.html` | A neural network (1-4-4-1, 33 knobs) that predicts 2012 Washington DC bike-share ridership from temperature across 366 days, comparing **turning one knob at a time · random search · backpropagation** under the same conditions |
| Explanatory edition | An explanatory page led by the lab team (in preparation) |

## What the experiment confirmed

- The numbers in the original video (Datasciencebrain, "Backpropagation, explained simply") match this data. The 30 °C day = 2012-06-23, actual 7,458 bikes.
- The gradients from backpropagation and from turning knobs one at a time match for all 33 knobs. Backpropagation gives the same answer, cheaper.
- After 400 rounds of training: average error 5,638 → 944 bikes. Backpropagation used about 800 computations; the one-at-a-time method used 13,600.
- With few knobs, random search works too; as the knobs grow, only backpropagation remains (`experiments/scaling.json`).

## Run it yourself

```bash
pip install numpy
python3 experiments/run_experiment.py experiments/day.csv experiments/results.json
python3 experiments/scaling.py experiments/day.csv
python3 experiments/build_page.py      # results.json·scaling.json → index.html
```

## Sources

- Data: Fanaee-T, H. & Gama, J. (2013). Event labeling combining ensemble detectors and background knowledge. *Progress in Artificial Intelligence*, 2, 113–127. UCI Machine Learning Repository, Bike Sharing Dataset (CC BY 4.0). `experiments/day.csv` is the original file, unchanged.
- Inspiration: Datasciencebrain (@datasciencebrain), "Backpropagation, explained simply" (2026).
- Backpropagation: Rumelhart, Hinton & Williams (1986). Learning representations by back-propagating errors. *Nature*, 323, 533–536.

By Ahn Sangsun (CEO, M-Robo Inc.)

---

<a id="zh"></a>

# 反向传播研究室 (backprop_lab)

这是一个讲解神经网络**如何自我修正**的仓库，初学者也能跟得上。
阅读顺序：张量研究室（`what_is_tensor`）→ 激活函数（`neuron_reaction`）→ **反向传播研究室**

网站：https://adminmrobo.github.io/backprop_lab/index.zh.html

## 语言

本系列提供韩语原版与 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言是受支持的语言，会跳转到对应语言版本。直接通过译文地址进入则保持原样打开。
- 在地址末尾加上 `?lang=en` 之类即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/backprop_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/backprop_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/backprop_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/backprop_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/backprop_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/backprop_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/backprop_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 现有内容

| 篇 | 内容 |
|---|---|
| 实验笔记 00 · `index.html` | 用 2012 年华盛顿特区共享单车租用的 366 天数据，以气温为唯一输入预测用车量的神经网络（1-4-4-1，33 个旋钮），在相同条件下比较 **逐个旋钮调整 · 随机调整 · 反向传播** 三种学习方法 |
| 讲解篇 | 由研究室成员主讲的讲解页面（筹备中） |

## 实验中确认的事项

- 原视频（Datasciencebrain，“Backpropagation, explained simply”）中的数字与这份数据一致。30 °C的一天 = 2012-06-23，实际7,458辆。
- 反向传播算出的梯度与逐个转动旋钮算出的梯度，33 个全部一致。反向传播以更低成本给出相同答案。
- 训练400次：平均误差 5,638 → 944辆。反向传播约计算800次，逐个调整的方法需要13,600次。
- 旋钮少时随机调整也能奏效，但旋钮增多后只剩反向传播有效（`experiments/scaling.json`）。

## 亲自运行

```bash
pip install numpy
python3 experiments/run_experiment.py experiments/day.csv experiments/results.json
python3 experiments/scaling.py experiments/day.csv
python3 experiments/build_page.py      # results.json·scaling.json → index.html
```

## 出处

- 数据：Fanaee-T, H. & Gama, J. (2013). Event labeling combining ensemble detectors and background knowledge. *Progress in Artificial Intelligence*, 2, 113–127. UCI Machine Learning Repository, Bike Sharing Dataset (CC BY 4.0). `experiments/day.csv` 为原始文件。
- 灵感来源：Datasciencebrain (@datasciencebrain)，《Backpropagation, explained simply》(2026)。
- 反向传播：Rumelhart, Hinton & Williams (1986). Learning representations by back-propagating errors. *Nature*, 323, 533–536.

作者 · 安相善（M-Robo 公司 CEO）

---

<a id="ja"></a>

# バックプロパゲーション研究室（backprop_lab）

ニューラルネットワークが**どうやって自分で直っていくのか**を、初心者でもついてこられるように見せる解説リポジトリです。
読む順番：テンソル研究室（`what_is_tensor`）→ 活性化関数（`neuron_reaction`）→ **バックプロパゲーション研究室**

サイト：https://adminmrobo.github.io/backprop_lab/index.ja.html

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに最初に入ったとき、ブラウザの言語が対応言語なら、その言語版へ移動します。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に`?lang=en`のように付ければ、その言語ですぐ開きます。
- 言語版のファイルは`名前.言語コード.html`の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/backprop_lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/backprop_lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/backprop_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/backprop_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/backprop_lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/backprop_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/backprop_lab/index.vi.html) |
<!-- /i18n:langtable -->

## いま公開しているもの

| 編 | 内容 |
|---|---|
| 実験ノート 00 · `index.html` | 2012年ワシントンDCのシェアサイクル366日を気温ひとつで予測するニューラルネットワーク（1-4-4-1、つまみ33個）で、**つまみを一つずつ・ランダム・誤差逆伝播法**の三つの学習法を同じ条件で比較 |
| 解説編 | 研究室のメンバーが進める解説ページ（準備中） |

## 実験で確かめたこと

- 元の動画（Datasciencebrain、「Backpropagation, explained simply」）の数字はこのデータと一致します。30 °Cの一日 = 2012-06-23、実際は7,458台。
- 誤差逆伝播法で求めた傾きと、一つずつ回して求めた傾きは33個すべて同じです。誤差逆伝播法は同じ答えを安く出します。
- 400回学習：平均誤差 5,638 → 944台。誤差逆伝播法は計算約800回、一つずつの方法は13,600回。
- つまみが少なければランダムも通用しますが、つまみが増えるほど誤差逆伝播法だけが残ります（`experiments/scaling.json`）。

## 自分で回してみる

```bash
pip install numpy
python3 experiments/run_experiment.py experiments/day.csv experiments/results.json
python3 experiments/scaling.py experiments/day.csv
python3 experiments/build_page.py      # results.json·scaling.json → index.html
```

## 出典

- データ：Fanaee-T, H. & Gama, J. (2013). Event labeling combining ensemble detectors and background knowledge. *Progress in Artificial Intelligence*, 2, 113–127. UCI Machine Learning Repository, Bike Sharing Dataset (CC BY 4.0). `experiments/day.csv`は原本のままです。
- 着想：Datasciencebrain (@datasciencebrain)、「Backpropagation, explained simply」(2026)。
- 誤差逆伝播法：Rumelhart, Hinton & Williams (1986). Learning representations by back-propagating errors. *Nature*, 323, 533–536.

執筆・Ahn Sangsun（株式会社M-Robo 代表）

---

<a id="uz"></a>

# Teskari tarqalish laboratoriyasi (backprop_lab)

Neyron tarmoq **o‘zini qanday tuzatishini** boshlovchilar ham tushunadigan qilib ko‘rsatadigan izohli ombor.
O‘qish tartibi: tensor laboratoriyasi (`what_is_tensor`) → faollashtirish funksiyasi (`neuron_reaction`) → **teskari tarqalish laboratoriyasi**

Sayt: https://adminmrobo.github.io/backprop_lab/index.uz.html

## Til

Bu seriya koreys asl nusxasi va 6 ta tarjima bilan o‘qiladi.

- Tanlash: sahifa tepasidagi 🌐 til tanlash ro‘yxati yoki pastki o‘ngdagi 🌐 banner orqali tanlanadi. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreyscha sahifaga birinchi marta kirilganda, brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, o‘sha tildagi sahifaga o‘tiladi. Tarjima manzili orqali kirilsa, o‘zi ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shilsa, o‘sha tilda darhol ochiladi.
- Tarjima fayllari `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ko‘rish |
|---|---|---|
| 한국어 | `index.html` | [Ko‘rish](https://adminmrobo.github.io/backprop_lab/index.html) |
| English | `index.en.html` | [Ko‘rish](https://adminmrobo.github.io/backprop_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ko‘rish](https://adminmrobo.github.io/backprop_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ko‘rish](https://adminmrobo.github.io/backprop_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ko‘rish](https://adminmrobo.github.io/backprop_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ko‘rish](https://adminmrobo.github.io/backprop_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ko‘rish](https://adminmrobo.github.io/backprop_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Hozirgi mavjud

| qism | Mazmun |
|---|---|
| Tajriba daftari 00 · `index.html` | 2012-yil Vashington DC velosiped ijarasining 366 kunini harorat bilan bashorat qiladigan neyron tarmoq (1-4-4-1, 33 ta dastak): **dastaklarni bittalab · tasodifiy · teskari tarqalish** uchta usulni bir xil sharoitda solishtirish |
| Izohli qism | Laboratoriya a’zolari olib boradigan izohli sahifa (tayyorlanmoqda) |

## Tajribada tasdiqlanganlar

- Asl video (Datasciencebrain, "Backpropagation, explained simply") raqamlari bu maʼlumot bilan mos. 30 °C kuni = 2012-06-23, haqiqatda 7,458 ta.
- Teskari tarqalish bilan topilgan gradiyent va bittalab topilgan gradiyent 33 tasida ham bir xil. Teskari tarqalish bir xil javobni arzonroq beradi.
- 400 marta oʻrganish: oʻrtacha xato 5,638 → 944 ta. Teskari tarqalish taxminan 800 marta hisoblash, bir-bir usul 13,600 marta.
- Dastaklar kam bo‘lsa tasodifiy usul ham ishlaydi, lekin dastaklar ko‘paysa faqat teskari tarqalish qoladi (`experiments/scaling.json`).

## O‘zingiz sinab ko‘ring

```bash
pip install numpy
python3 experiments/run_experiment.py experiments/day.csv experiments/results.json
python3 experiments/scaling.py experiments/day.csv
python3 experiments/build_page.py      # results.json·scaling.json → index.html
```

## Manba

- Ma’lumot: Fanaee-T, H. & Gama, J. (2013). Event labeling combining ensemble detectors and background knowledge. *Progress in Artificial Intelligence*, 2, 113–127. UCI Machine Learning Repository, Bike Sharing Dataset (CC BY 4.0). `experiments/day.csv` asl nusxadek.
- Ilhom: Datasciencebrain (@datasciencebrain), "Backpropagation, explained simply" (2026).
- Teskari tarqalish: Rumelhart, Hinton & Williams (1986). Learning representations by back-propagating errors. *Nature*, 323, 533–536.

Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari)

---

<a id="ru"></a>

# Лаборатория обратного распространения (backprop_lab)

Учебный репозиторий, который показывает, **как нейросеть сама себя исправляет**, понятно даже новичку.
Порядок чтения: лаборатория тензоров (`what_is_tensor`) → функции активации (`neuron_reaction`) → **лаборатория обратного распространения**

Сайт: https://adminmrobo.github.io/backprop_lab/index.ru.html

## Язык

Этот цикл доступен на корейском (исходный текст) и ещё на 6 языках.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или в баннере 🌐 справа внизу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом заходе на корейскую страницу, если язык браузера поддерживается, вас перенаправляет на версию на этом языке. Если вы открыли адрес перевода, страница открывается как есть.
- Добавьте к адресу `?lang=en` (или другой код), чтобы сразу открыть нужный язык.
- Файл языковой версии имеет вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/backprop_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/backprop_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/backprop_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/backprop_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/backprop_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/backprop_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/backprop_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Что уже есть

| Выпуск | Содержание |
|---|---|
| Лабораторный журнал 00 · `index.html` | Нейросеть (1-4-4-1, 33 ручки), которая по одной температуре предсказывает прокат велосипедов в Вашингтоне за 366 дней 2012 года. Три способа обучения — **по одной ручке · случайно · обратное распространение** — сравниваются в одинаковых условиях |
| Разбор | Страница разбора от сотрудников лаборатории (готовится) |

## Что подтвердил эксперимент

- Цифры в исходном видео (Datasciencebrain, «Backpropagation, explained simply») совпадают с этими данными. День 30 °C = 2012-06-23, фактически 7 458 велосипедов.
- Градиенты, посчитанные обратным распространением и перебором ручек по одной, совпали у всех 33 ручек. Обратное распространение даёт тот же ответ дешевле.
- После 400 обучений: средняя ошибка с 5 638 до 944 велосипедов. Обратное распространение — около 800 вычислений, метод «по одной ручке» — 13 600.
- Когда ручек мало, случайный поиск тоже работает, но с ростом их числа остаётся только обратное распространение (`experiments/scaling.json`).

## Попробовать самому

```bash
pip install numpy
python3 experiments/run_experiment.py experiments/day.csv experiments/results.json
python3 experiments/scaling.py experiments/day.csv
python3 experiments/build_page.py      # results.json·scaling.json → index.html
```

## Источник

- Данные: Fanaee-T, H. & Gama, J. (2013). Event labeling combining ensemble detectors and background knowledge. *Progress in Artificial Intelligence*, 2, 113–127. UCI Machine Learning Repository, Bike Sharing Dataset (CC BY 4.0). Файл `experiments/day.csv` — оригинал без изменений.
- Идея: Datasciencebrain (@datasciencebrain), «Backpropagation, explained simply» (2026).
- Обратное распространение: Rumelhart, Hinton & Williams (1986). Learning representations by back-propagating errors. *Nature*, 323, 533–536.

Автор: Ан Сансун (генеральный директор M-Robo)

---

<a id="vi"></a>

# Phòng nghiên cứu Lan truyền ngược (backprop_lab)

Kho giải thích trực quan cho thấy **mạng nơ-ron tự sửa mình như thế nào**, dễ theo cho người mới.
Thứ tự đọc: Phòng nghiên cứu Tensor (`what_is_tensor`) → Hàm kích hoạt (`neuron_reaction`) → **Phòng nghiên cứu Lan truyền ngược**

Trang web: https://adminmrobo.github.io/backprop_lab/index.vi.html

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch.

- Cách chọn: dùng hộp 🌐 chọn ngôn ngữ trên thanh menu đầu trang, hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/backprop_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/backprop_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/backprop_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/backprop_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/backprop_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/backprop_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/backprop_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Hiện có

| bài | Nội dung |
|---|---|
| Ghi chép thí nghiệm 00 · `index.html` | Mạng nơ-ron (1-4-4-1, 33 núm) dự đoán 366 ngày thuê xe đạp năm 2012 ở Washington DC chỉ từ nhiệt độ, so sánh ba cách học **từng núm · ngẫu nhiên · lan truyền ngược** trong cùng điều kiện |
| Phần giải thích | Trang giải thích do các thành viên phòng nghiên cứu phụ trách (đang chuẩn bị) |

## Những gì đã kiểm chứng qua thí nghiệm

- Các con số trong video gốc (Datasciencebrain, "Backpropagation, explained simply") khớp với dữ liệu này. Một ngày 30 °C = 2012-06-23, thực tế 7.458 xe.
- Độ dốc tính bằng lan truyền ngược và độ dốc tính bằng cách xoay từng núm giống nhau ở cả 33 núm. Lan truyền ngược cho đáp án giống với chi phí thấp hơn.
- Học 400 lần: sai số trung bình từ 5.638 → 944. Lan truyền ngược cần khoảng 800 phép tính, phương pháp từng núm một cần 13.600.
- Ít núm thì ngẫu nhiên cũng dùng được, nhưng khi núm tăng chỉ còn lan truyền ngược (`experiments/scaling.json`).

## Tự chạy thử

```bash
pip install numpy
python3 experiments/run_experiment.py experiments/day.csv experiments/results.json
python3 experiments/scaling.py experiments/day.csv
python3 experiments/build_page.py      # results.json·scaling.json → index.html
```

## Nguồn

- Dữ liệu: Fanaee-T, H. & Gama, J. (2013). Event labeling combining ensemble detectors and background knowledge. *Progress in Artificial Intelligence*, 2, 113–127. UCI Machine Learning Repository, Bike Sharing Dataset (CC BY 4.0). `experiments/day.csv` giữ nguyên bản gốc.
- Lấy cảm hứng: Datasciencebrain (@datasciencebrain), "Backpropagation, explained simply" (2026).
- Lan truyền ngược: Rumelhart, Hinton & Williams (1986). Learning representations by back-propagating errors. *Nature*, 323, 533–536.

Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo)

---

<a id="ru"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Лаборатория обратного распространения (backprop_lab)

Учебный репозиторий, который показывает, **как нейросеть сама себя исправляет**, понятно даже новичку.
Порядок чтения: лаборатория тензоров (`what_is_tensor`) → функции активации (`neuron_reaction`) → **лаборатория обратного распространения**

Сайт: https://adminmrobo.github.io/backprop_lab/index.ru.html

## Язык

Этот цикл доступен на корейском (исходный текст) и ещё на 6 языках.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или в баннере 🌐 справа внизу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом заходе на корейскую страницу, если язык браузера поддерживается, вас перенаправляет на версию на этом языке. Если вы открыли адрес перевода, страница открывается как есть.
- Добавьте к адресу `?lang=en` (или другой код), чтобы сразу открыть нужный язык.
- Файл языковой версии имеет вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/backprop_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/backprop_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/backprop_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/backprop_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/backprop_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/backprop_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/backprop_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Что уже есть

| Выпуск | Содержание |
|---|---|
| Лабораторный журнал 00 · `index.html` | Нейросеть (1-4-4-1, 33 ручки), которая по одной температуре предсказывает прокат велосипедов в Вашингтоне за 366 дней 2012 года. Три способа обучения — **по одной ручке · случайно · обратное распространение** — сравниваются в одинаковых условиях |
| Разбор | Страница разбора от сотрудников лаборатории (готовится) |

## Что подтвердил эксперимент

- Цифры в исходном видео (Datasciencebrain, «Backpropagation, explained simply») совпадают с этими данными. День 30 °C = 2012-06-23, фактически 7 458 велосипедов.
- Градиенты, посчитанные обратным распространением и перебором ручек по одной, совпали у всех 33 ручек. Обратное распространение даёт тот же ответ дешевле.
- После 400 обучений: средняя ошибка с 5 638 до 944 велосипедов. Обратное распространение — около 800 вычислений, метод «по одной ручке» — 13 600.
- Когда ручек мало, случайный поиск тоже работает, но с ростом их числа остаётся только обратное распространение (`experiments/scaling.json`).

## Попробовать самому

```bash
pip install numpy
python3 experiments/run_experiment.py experiments/day.csv experiments/results.json
python3 experiments/scaling.py experiments/day.csv
python3 experiments/build_page.py      # results.json·scaling.json → index.html
```

## Источник

- Данные: Fanaee-T, H. & Gama, J. (2013). Event labeling combining ensemble detectors and background knowledge. *Progress in Artificial Intelligence*, 2, 113–127. UCI Machine Learning Repository, Bike Sharing Dataset (CC BY 4.0). Файл `experiments/day.csv` — оригинал без изменений.
- Идея: Datasciencebrain (@datasciencebrain), «Backpropagation, explained simply» (2026).
- Обратное распространение: Rumelhart, Hinton & Williams (1986). Learning representations by back-propagating errors. *Nature*, 323, 533–536.

Автор: Ан Сансун (генеральный директор M-Robo)

---

<a id="en"></a>

# Backprop Lab (backprop_lab)

A companion repository that shows, in a way beginners can follow, **how a neural network corrects itself**.
Suggested order: Tensor Lab (`what_is_tensor`) → Activation Functions (`neuron_reaction`) → **Backprop Lab**

Site: https://adminmrobo.github.io/backprop_lab/index.en.html

## Languages

This series is available in the original Korean and six translations.

- To choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language's version. Opening a translation URL directly keeps you there.
- Append `?lang=en` (or another code) to the URL to open that language directly.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/backprop_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/backprop_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/backprop_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/backprop_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/backprop_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/backprop_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/backprop_lab/index.vi.html) |
<!-- /i18n:langtable -->

## What is available now

| parts | Content |
|---|---|
| Lab Notes 00 · `index.html` | A neural network (1-4-4-1, 33 knobs) that predicts 2012 Washington DC bike-share ridership from temperature across 366 days, comparing **turning one knob at a time · random search · backpropagation** under the same conditions |
| Explanatory edition | An explanatory page led by the lab team (in preparation) |

## What the experiment confirmed

- The numbers in the original video (Datasciencebrain, "Backpropagation, explained simply") match this data. The 30 °C day = 2012-06-23, actual 7,458 bikes.
- The gradients from backpropagation and from turning knobs one at a time match for all 33 knobs. Backpropagation gives the same answer, cheaper.
- After 400 rounds of training: average error 5,638 → 944 bikes. Backpropagation used about 800 computations; the one-at-a-time method used 13,600.
- With few knobs, random search works too; as the knobs grow, only backpropagation remains (`experiments/scaling.json`).

## Run it yourself

```bash
pip install numpy
python3 experiments/run_experiment.py experiments/day.csv experiments/results.json
python3 experiments/scaling.py experiments/day.csv
python3 experiments/build_page.py      # results.json·scaling.json → index.html
```

## Sources

- Data: Fanaee-T, H. & Gama, J. (2013). Event labeling combining ensemble detectors and background knowledge. *Progress in Artificial Intelligence*, 2, 113–127. UCI Machine Learning Repository, Bike Sharing Dataset (CC BY 4.0). `experiments/day.csv` is the original file, unchanged.
- Inspiration: Datasciencebrain (@datasciencebrain), "Backpropagation, explained simply" (2026).
- Backpropagation: Rumelhart, Hinton & Williams (1986). Learning representations by back-propagating errors. *Nature*, 323, 533–536.

By Ahn Sangsun (CEO, M-Robo Inc.)

---

<a id="zh"></a>

# 反向传播研究室 (backprop_lab)

这是一个讲解神经网络**如何自我修正**的仓库，初学者也能跟得上。
阅读顺序：张量研究室（`what_is_tensor`）→ 激活函数（`neuron_reaction`）→ **反向传播研究室**

网站：https://adminmrobo.github.io/backprop_lab/index.zh.html

## 语言

本系列提供韩语原版与 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言是受支持的语言，会跳转到对应语言版本。直接通过译文地址进入则保持原样打开。
- 在地址末尾加上 `?lang=en` 之类即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/backprop_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/backprop_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/backprop_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/backprop_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/backprop_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/backprop_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/backprop_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 现有内容

| 篇 | 内容 |
|---|---|
| 实验笔记 00 · `index.html` | 用 2012 年华盛顿特区共享单车租用的 366 天数据，以气温为唯一输入预测用车量的神经网络（1-4-4-1，33 个旋钮），在相同条件下比较 **逐个旋钮调整 · 随机调整 · 反向传播** 三种学习方法 |
| 讲解篇 | 由研究室成员主讲的讲解页面（筹备中） |

## 实验中确认的事项

- 原视频（Datasciencebrain，“Backpropagation, explained simply”）中的数字与这份数据一致。30 °C的一天 = 2012-06-23，实际7,458辆。
- 反向传播算出的梯度与逐个转动旋钮算出的梯度，33 个全部一致。反向传播以更低成本给出相同答案。
- 训练400次：平均误差 5,638 → 944辆。反向传播约计算800次，逐个调整的方法需要13,600次。
- 旋钮少时随机调整也能奏效，但旋钮增多后只剩反向传播有效（`experiments/scaling.json`）。

## 亲自运行

```bash
pip install numpy
python3 experiments/run_experiment.py experiments/day.csv experiments/results.json
python3 experiments/scaling.py experiments/day.csv
python3 experiments/build_page.py      # results.json·scaling.json → index.html
```

## 出处

- 数据：Fanaee-T, H. & Gama, J. (2013). Event labeling combining ensemble detectors and background knowledge. *Progress in Artificial Intelligence*, 2, 113–127. UCI Machine Learning Repository, Bike Sharing Dataset (CC BY 4.0). `experiments/day.csv` 为原始文件。
- 灵感来源：Datasciencebrain (@datasciencebrain)，《Backpropagation, explained simply》(2026)。
- 反向传播：Rumelhart, Hinton & Williams (1986). Learning representations by back-propagating errors. *Nature*, 323, 533–536.

作者 · 安相善（M-Robo 公司 CEO）

---

<a id="ja"></a>

# バックプロパゲーション研究室（backprop_lab）

ニューラルネットワークが**どうやって自分で直っていくのか**を、初心者でもついてこられるように見せる解説リポジトリです。
読む順番：テンソル研究室（`what_is_tensor`）→ 活性化関数（`neuron_reaction`）→ **バックプロパゲーション研究室**

サイト：https://adminmrobo.github.io/backprop_lab/index.ja.html

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに最初に入ったとき、ブラウザの言語が対応言語なら、その言語版へ移動します。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に`?lang=en`のように付ければ、その言語ですぐ開きます。
- 言語版のファイルは`名前.言語コード.html`の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/backprop_lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/backprop_lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/backprop_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/backprop_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/backprop_lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/backprop_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/backprop_lab/index.vi.html) |
<!-- /i18n:langtable -->

## いま公開しているもの

| 編 | 内容 |
|---|---|
| 実験ノート 00 · `index.html` | 2012年ワシントンDCのシェアサイクル366日を気温ひとつで予測するニューラルネットワーク（1-4-4-1、つまみ33個）で、**つまみを一つずつ・ランダム・誤差逆伝播法**の三つの学習法を同じ条件で比較 |
| 解説編 | 研究室のメンバーが進める解説ページ（準備中） |

## 実験で確かめたこと

- 元の動画（Datasciencebrain、「Backpropagation, explained simply」）の数字はこのデータと一致します。30 °Cの一日 = 2012-06-23、実際は7,458台。
- 誤差逆伝播法で求めた傾きと、一つずつ回して求めた傾きは33個すべて同じです。誤差逆伝播法は同じ答えを安く出します。
- 400回学習：平均誤差 5,638 → 944台。誤差逆伝播法は計算約800回、一つずつの方法は13,600回。
- つまみが少なければランダムも通用しますが、つまみが増えるほど誤差逆伝播法だけが残ります（`experiments/scaling.json`）。

## 自分で回してみる

```bash
pip install numpy
python3 experiments/run_experiment.py experiments/day.csv experiments/results.json
python3 experiments/scaling.py experiments/day.csv
python3 experiments/build_page.py      # results.json·scaling.json → index.html
```

## 出典

- データ：Fanaee-T, H. & Gama, J. (2013). Event labeling combining ensemble detectors and background knowledge. *Progress in Artificial Intelligence*, 2, 113–127. UCI Machine Learning Repository, Bike Sharing Dataset (CC BY 4.0). `experiments/day.csv`は原本のままです。
- 着想：Datasciencebrain (@datasciencebrain)、「Backpropagation, explained simply」(2026)。
- 誤差逆伝播法：Rumelhart, Hinton & Williams (1986). Learning representations by back-propagating errors. *Nature*, 323, 533–536.

執筆・Ahn Sangsun（株式会社M-Robo 代表）

---

<a id="uz"></a>

# Teskari tarqalish laboratoriyasi (backprop_lab)

Neyron tarmoq **o‘zini qanday tuzatishini** boshlovchilar ham tushunadigan qilib ko‘rsatadigan izohli ombor.
O‘qish tartibi: tensor laboratoriyasi (`what_is_tensor`) → faollashtirish funksiyasi (`neuron_reaction`) → **teskari tarqalish laboratoriyasi**

Sayt: https://adminmrobo.github.io/backprop_lab/index.uz.html

## Til

Bu seriya koreys asl nusxasi va 6 ta tarjima bilan o‘qiladi.

- Tanlash: sahifa tepasidagi 🌐 til tanlash ro‘yxati yoki pastki o‘ngdagi 🌐 banner orqali tanlanadi. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreyscha sahifaga birinchi marta kirilganda, brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, o‘sha tildagi sahifaga o‘tiladi. Tarjima manzili orqali kirilsa, o‘zi ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shilsa, o‘sha tilda darhol ochiladi.
- Tarjima fayllari `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ko‘rish |
|---|---|---|
| 한국어 | `index.html` | [Ko‘rish](https://adminmrobo.github.io/backprop_lab/index.html) |
| English | `index.en.html` | [Ko‘rish](https://adminmrobo.github.io/backprop_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ko‘rish](https://adminmrobo.github.io/backprop_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ko‘rish](https://adminmrobo.github.io/backprop_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ko‘rish](https://adminmrobo.github.io/backprop_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ko‘rish](https://adminmrobo.github.io/backprop_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ko‘rish](https://adminmrobo.github.io/backprop_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Hozirgi mavjud

| qism | Mazmun |
|---|---|
| Tajriba daftari 00 · `index.html` | 2012-yil Vashington DC velosiped ijarasining 366 kunini harorat bilan bashorat qiladigan neyron tarmoq (1-4-4-1, 33 ta dastak): **dastaklarni bittalab · tasodifiy · teskari tarqalish** uchta usulni bir xil sharoitda solishtirish |
| Izohli qism | Laboratoriya a’zolari olib boradigan izohli sahifa (tayyorlanmoqda) |

## Tajribada tasdiqlanganlar

- Asl video (Datasciencebrain, "Backpropagation, explained simply") raqamlari bu maʼlumot bilan mos. 30 °C kuni = 2012-06-23, haqiqatda 7,458 ta.
- Teskari tarqalish bilan topilgan gradiyent va bittalab topilgan gradiyent 33 tasida ham bir xil. Teskari tarqalish bir xil javobni arzonroq beradi.
- 400 marta oʻrganish: oʻrtacha xato 5,638 → 944 ta. Teskari tarqalish taxminan 800 marta hisoblash, bir-bir usul 13,600 marta.
- Dastaklar kam bo‘lsa tasodifiy usul ham ishlaydi, lekin dastaklar ko‘paysa faqat teskari tarqalish qoladi (`experiments/scaling.json`).

## O‘zingiz sinab ko‘ring

```bash
pip install numpy
python3 experiments/run_experiment.py experiments/day.csv experiments/results.json
python3 experiments/scaling.py experiments/day.csv
python3 experiments/build_page.py      # results.json·scaling.json → index.html
```

## Manba

- Ma’lumot: Fanaee-T, H. & Gama, J. (2013). Event labeling combining ensemble detectors and background knowledge. *Progress in Artificial Intelligence*, 2, 113–127. UCI Machine Learning Repository, Bike Sharing Dataset (CC BY 4.0). `experiments/day.csv` asl nusxadek.
- Ilhom: Datasciencebrain (@datasciencebrain), "Backpropagation, explained simply" (2026).
- Teskari tarqalish: Rumelhart, Hinton & Williams (1986). Learning representations by back-propagating errors. *Nature*, 323, 533–536.

Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari)

---

<a id="ru"></a>

# Лаборатория обратного распространения (backprop_lab)

Учебный репозиторий, который показывает, **как нейросеть сама себя исправляет**, понятно даже новичку.
Порядок чтения: лаборатория тензоров (`what_is_tensor`) → функции активации (`neuron_reaction`) → **лаборатория обратного распространения**

Сайт: https://adminmrobo.github.io/backprop_lab/index.ru.html

## Язык

Этот цикл доступен на корейском (исходный текст) и ещё на 6 языках.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или в баннере 🌐 справа внизу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом заходе на корейскую страницу, если язык браузера поддерживается, вас перенаправляет на версию на этом языке. Если вы открыли адрес перевода, страница открывается как есть.
- Добавьте к адресу `?lang=en` (или другой код), чтобы сразу открыть нужный язык.
- Файл языковой версии имеет вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/backprop_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/backprop_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/backprop_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/backprop_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/backprop_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/backprop_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/backprop_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Что уже есть

| Выпуск | Содержание |
|---|---|
| Лабораторный журнал 00 · `index.html` | Нейросеть (1-4-4-1, 33 ручки), которая по одной температуре предсказывает прокат велосипедов в Вашингтоне за 366 дней 2012 года. Три способа обучения — **по одной ручке · случайно · обратное распространение** — сравниваются в одинаковых условиях |
| Разбор | Страница разбора от сотрудников лаборатории (готовится) |

## Что подтвердил эксперимент

- Цифры в исходном видео (Datasciencebrain, «Backpropagation, explained simply») совпадают с этими данными. День 30 °C = 2012-06-23, фактически 7 458 велосипедов.
- Градиенты, посчитанные обратным распространением и перебором ручек по одной, совпали у всех 33 ручек. Обратное распространение даёт тот же ответ дешевле.
- После 400 обучений: средняя ошибка с 5 638 до 944 велосипедов. Обратное распространение — около 800 вычислений, метод «по одной ручке» — 13 600.
- Когда ручек мало, случайный поиск тоже работает, но с ростом их числа остаётся только обратное распространение (`experiments/scaling.json`).

## Попробовать самому

```bash
pip install numpy
python3 experiments/run_experiment.py experiments/day.csv experiments/results.json
python3 experiments/scaling.py experiments/day.csv
python3 experiments/build_page.py      # results.json·scaling.json → index.html
```

## Источник

- Данные: Fanaee-T, H. & Gama, J. (2013). Event labeling combining ensemble detectors and background knowledge. *Progress in Artificial Intelligence*, 2, 113–127. UCI Machine Learning Repository, Bike Sharing Dataset (CC BY 4.0). Файл `experiments/day.csv` — оригинал без изменений.
- Идея: Datasciencebrain (@datasciencebrain), «Backpropagation, explained simply» (2026).
- Обратное распространение: Rumelhart, Hinton & Williams (1986). Learning representations by back-propagating errors. *Nature*, 323, 533–536.

Автор: Ан Сансун (генеральный директор M-Robo)

---

<a id="vi"></a>

# Phòng nghiên cứu Lan truyền ngược (backprop_lab)

Kho giải thích trực quan cho thấy **mạng nơ-ron tự sửa mình như thế nào**, dễ theo cho người mới.
Thứ tự đọc: Phòng nghiên cứu Tensor (`what_is_tensor`) → Hàm kích hoạt (`neuron_reaction`) → **Phòng nghiên cứu Lan truyền ngược**

Trang web: https://adminmrobo.github.io/backprop_lab/index.vi.html

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch.

- Cách chọn: dùng hộp 🌐 chọn ngôn ngữ trên thanh menu đầu trang, hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/backprop_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/backprop_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/backprop_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/backprop_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/backprop_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/backprop_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/backprop_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Hiện có

| bài | Nội dung |
|---|---|
| Ghi chép thí nghiệm 00 · `index.html` | Mạng nơ-ron (1-4-4-1, 33 núm) dự đoán 366 ngày thuê xe đạp năm 2012 ở Washington DC chỉ từ nhiệt độ, so sánh ba cách học **từng núm · ngẫu nhiên · lan truyền ngược** trong cùng điều kiện |
| Phần giải thích | Trang giải thích do các thành viên phòng nghiên cứu phụ trách (đang chuẩn bị) |

## Những gì đã kiểm chứng qua thí nghiệm

- Các con số trong video gốc (Datasciencebrain, "Backpropagation, explained simply") khớp với dữ liệu này. Một ngày 30 °C = 2012-06-23, thực tế 7.458 xe.
- Độ dốc tính bằng lan truyền ngược và độ dốc tính bằng cách xoay từng núm giống nhau ở cả 33 núm. Lan truyền ngược cho đáp án giống với chi phí thấp hơn.
- Học 400 lần: sai số trung bình từ 5.638 → 944. Lan truyền ngược cần khoảng 800 phép tính, phương pháp từng núm một cần 13.600.
- Ít núm thì ngẫu nhiên cũng dùng được, nhưng khi núm tăng chỉ còn lan truyền ngược (`experiments/scaling.json`).

## Tự chạy thử

```bash
pip install numpy
python3 experiments/run_experiment.py experiments/day.csv experiments/results.json
python3 experiments/scaling.py experiments/day.csv
python3 experiments/build_page.py      # results.json·scaling.json → index.html
```

## Nguồn

- Dữ liệu: Fanaee-T, H. & Gama, J. (2013). Event labeling combining ensemble detectors and background knowledge. *Progress in Artificial Intelligence*, 2, 113–127. UCI Machine Learning Repository, Bike Sharing Dataset (CC BY 4.0). `experiments/day.csv` giữ nguyên bản gốc.
- Lấy cảm hứng: Datasciencebrain (@datasciencebrain), "Backpropagation, explained simply" (2026).
- Lan truyền ngược: Rumelhart, Hinton & Williams (1986). Learning representations by back-propagating errors. *Nature*, 323, 533–536.

Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo)

---

<a id="vi"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Phòng nghiên cứu Lan truyền ngược (backprop_lab)

Kho giải thích trực quan cho thấy **mạng nơ-ron tự sửa mình như thế nào**, dễ theo cho người mới.
Thứ tự đọc: Phòng nghiên cứu Tensor (`what_is_tensor`) → Hàm kích hoạt (`neuron_reaction`) → **Phòng nghiên cứu Lan truyền ngược**

Trang web: https://adminmrobo.github.io/backprop_lab/index.vi.html

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch.

- Cách chọn: dùng hộp 🌐 chọn ngôn ngữ trên thanh menu đầu trang, hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/backprop_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/backprop_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/backprop_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/backprop_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/backprop_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/backprop_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/backprop_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Hiện có

| bài | Nội dung |
|---|---|
| Ghi chép thí nghiệm 00 · `index.html` | Mạng nơ-ron (1-4-4-1, 33 núm) dự đoán 366 ngày thuê xe đạp năm 2012 ở Washington DC chỉ từ nhiệt độ, so sánh ba cách học **từng núm · ngẫu nhiên · lan truyền ngược** trong cùng điều kiện |
| Phần giải thích | Trang giải thích do các thành viên phòng nghiên cứu phụ trách (đang chuẩn bị) |

## Những gì đã kiểm chứng qua thí nghiệm

- Các con số trong video gốc (Datasciencebrain, "Backpropagation, explained simply") khớp với dữ liệu này. Một ngày 30 °C = 2012-06-23, thực tế 7.458 xe.
- Độ dốc tính bằng lan truyền ngược và độ dốc tính bằng cách xoay từng núm giống nhau ở cả 33 núm. Lan truyền ngược cho đáp án giống với chi phí thấp hơn.
- Học 400 lần: sai số trung bình từ 5.638 → 944. Lan truyền ngược cần khoảng 800 phép tính, phương pháp từng núm một cần 13.600.
- Ít núm thì ngẫu nhiên cũng dùng được, nhưng khi núm tăng chỉ còn lan truyền ngược (`experiments/scaling.json`).

## Tự chạy thử

```bash
pip install numpy
python3 experiments/run_experiment.py experiments/day.csv experiments/results.json
python3 experiments/scaling.py experiments/day.csv
python3 experiments/build_page.py      # results.json·scaling.json → index.html
```

## Nguồn

- Dữ liệu: Fanaee-T, H. & Gama, J. (2013). Event labeling combining ensemble detectors and background knowledge. *Progress in Artificial Intelligence*, 2, 113–127. UCI Machine Learning Repository, Bike Sharing Dataset (CC BY 4.0). `experiments/day.csv` giữ nguyên bản gốc.
- Lấy cảm hứng: Datasciencebrain (@datasciencebrain), "Backpropagation, explained simply" (2026).
- Lan truyền ngược: Rumelhart, Hinton & Williams (1986). Learning representations by back-propagating errors. *Nature*, 323, 533–536.

Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo)

---

<a id="en"></a>

# Backprop Lab (backprop_lab)

A companion repository that shows, in a way beginners can follow, **how a neural network corrects itself**.
Suggested order: Tensor Lab (`what_is_tensor`) → Activation Functions (`neuron_reaction`) → **Backprop Lab**

Site: https://adminmrobo.github.io/backprop_lab/index.en.html

## Languages

This series is available in the original Korean and six translations.

- To choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language's version. Opening a translation URL directly keeps you there.
- Append `?lang=en` (or another code) to the URL to open that language directly.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/backprop_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/backprop_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/backprop_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/backprop_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/backprop_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/backprop_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/backprop_lab/index.vi.html) |
<!-- /i18n:langtable -->

## What is available now

| parts | Content |
|---|---|
| Lab Notes 00 · `index.html` | A neural network (1-4-4-1, 33 knobs) that predicts 2012 Washington DC bike-share ridership from temperature across 366 days, comparing **turning one knob at a time · random search · backpropagation** under the same conditions |
| Explanatory edition | An explanatory page led by the lab team (in preparation) |

## What the experiment confirmed

- The numbers in the original video (Datasciencebrain, "Backpropagation, explained simply") match this data. The 30 °C day = 2012-06-23, actual 7,458 bikes.
- The gradients from backpropagation and from turning knobs one at a time match for all 33 knobs. Backpropagation gives the same answer, cheaper.
- After 400 rounds of training: average error 5,638 → 944 bikes. Backpropagation used about 800 computations; the one-at-a-time method used 13,600.
- With few knobs, random search works too; as the knobs grow, only backpropagation remains (`experiments/scaling.json`).

## Run it yourself

```bash
pip install numpy
python3 experiments/run_experiment.py experiments/day.csv experiments/results.json
python3 experiments/scaling.py experiments/day.csv
python3 experiments/build_page.py      # results.json·scaling.json → index.html
```

## Sources

- Data: Fanaee-T, H. & Gama, J. (2013). Event labeling combining ensemble detectors and background knowledge. *Progress in Artificial Intelligence*, 2, 113–127. UCI Machine Learning Repository, Bike Sharing Dataset (CC BY 4.0). `experiments/day.csv` is the original file, unchanged.
- Inspiration: Datasciencebrain (@datasciencebrain), "Backpropagation, explained simply" (2026).
- Backpropagation: Rumelhart, Hinton & Williams (1986). Learning representations by back-propagating errors. *Nature*, 323, 533–536.

By Ahn Sangsun (CEO, M-Robo Inc.)

---

<a id="zh"></a>

# 反向传播研究室 (backprop_lab)

这是一个讲解神经网络**如何自我修正**的仓库，初学者也能跟得上。
阅读顺序：张量研究室（`what_is_tensor`）→ 激活函数（`neuron_reaction`）→ **反向传播研究室**

网站：https://adminmrobo.github.io/backprop_lab/index.zh.html

## 语言

本系列提供韩语原版与 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言是受支持的语言，会跳转到对应语言版本。直接通过译文地址进入则保持原样打开。
- 在地址末尾加上 `?lang=en` 之类即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/backprop_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/backprop_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/backprop_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/backprop_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/backprop_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/backprop_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/backprop_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 现有内容

| 篇 | 内容 |
|---|---|
| 实验笔记 00 · `index.html` | 用 2012 年华盛顿特区共享单车租用的 366 天数据，以气温为唯一输入预测用车量的神经网络（1-4-4-1，33 个旋钮），在相同条件下比较 **逐个旋钮调整 · 随机调整 · 反向传播** 三种学习方法 |
| 讲解篇 | 由研究室成员主讲的讲解页面（筹备中） |

## 实验中确认的事项

- 原视频（Datasciencebrain，“Backpropagation, explained simply”）中的数字与这份数据一致。30 °C的一天 = 2012-06-23，实际7,458辆。
- 反向传播算出的梯度与逐个转动旋钮算出的梯度，33 个全部一致。反向传播以更低成本给出相同答案。
- 训练400次：平均误差 5,638 → 944辆。反向传播约计算800次，逐个调整的方法需要13,600次。
- 旋钮少时随机调整也能奏效，但旋钮增多后只剩反向传播有效（`experiments/scaling.json`）。

## 亲自运行

```bash
pip install numpy
python3 experiments/run_experiment.py experiments/day.csv experiments/results.json
python3 experiments/scaling.py experiments/day.csv
python3 experiments/build_page.py      # results.json·scaling.json → index.html
```

## 出处

- 数据：Fanaee-T, H. & Gama, J. (2013). Event labeling combining ensemble detectors and background knowledge. *Progress in Artificial Intelligence*, 2, 113–127. UCI Machine Learning Repository, Bike Sharing Dataset (CC BY 4.0). `experiments/day.csv` 为原始文件。
- 灵感来源：Datasciencebrain (@datasciencebrain)，《Backpropagation, explained simply》(2026)。
- 反向传播：Rumelhart, Hinton & Williams (1986). Learning representations by back-propagating errors. *Nature*, 323, 533–536.

作者 · 安相善（M-Robo 公司 CEO）

---

<a id="ja"></a>

# バックプロパゲーション研究室（backprop_lab）

ニューラルネットワークが**どうやって自分で直っていくのか**を、初心者でもついてこられるように見せる解説リポジトリです。
読む順番：テンソル研究室（`what_is_tensor`）→ 活性化関数（`neuron_reaction`）→ **バックプロパゲーション研究室**

サイト：https://adminmrobo.github.io/backprop_lab/index.ja.html

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに最初に入ったとき、ブラウザの言語が対応言語なら、その言語版へ移動します。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に`?lang=en`のように付ければ、その言語ですぐ開きます。
- 言語版のファイルは`名前.言語コード.html`の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/backprop_lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/backprop_lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/backprop_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/backprop_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/backprop_lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/backprop_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/backprop_lab/index.vi.html) |
<!-- /i18n:langtable -->

## いま公開しているもの

| 編 | 内容 |
|---|---|
| 実験ノート 00 · `index.html` | 2012年ワシントンDCのシェアサイクル366日を気温ひとつで予測するニューラルネットワーク（1-4-4-1、つまみ33個）で、**つまみを一つずつ・ランダム・誤差逆伝播法**の三つの学習法を同じ条件で比較 |
| 解説編 | 研究室のメンバーが進める解説ページ（準備中） |

## 実験で確かめたこと

- 元の動画（Datasciencebrain、「Backpropagation, explained simply」）の数字はこのデータと一致します。30 °Cの一日 = 2012-06-23、実際は7,458台。
- 誤差逆伝播法で求めた傾きと、一つずつ回して求めた傾きは33個すべて同じです。誤差逆伝播法は同じ答えを安く出します。
- 400回学習：平均誤差 5,638 → 944台。誤差逆伝播法は計算約800回、一つずつの方法は13,600回。
- つまみが少なければランダムも通用しますが、つまみが増えるほど誤差逆伝播法だけが残ります（`experiments/scaling.json`）。

## 自分で回してみる

```bash
pip install numpy
python3 experiments/run_experiment.py experiments/day.csv experiments/results.json
python3 experiments/scaling.py experiments/day.csv
python3 experiments/build_page.py      # results.json·scaling.json → index.html
```

## 出典

- データ：Fanaee-T, H. & Gama, J. (2013). Event labeling combining ensemble detectors and background knowledge. *Progress in Artificial Intelligence*, 2, 113–127. UCI Machine Learning Repository, Bike Sharing Dataset (CC BY 4.0). `experiments/day.csv`は原本のままです。
- 着想：Datasciencebrain (@datasciencebrain)、「Backpropagation, explained simply」(2026)。
- 誤差逆伝播法：Rumelhart, Hinton & Williams (1986). Learning representations by back-propagating errors. *Nature*, 323, 533–536.

執筆・Ahn Sangsun（株式会社M-Robo 代表）

---

<a id="uz"></a>

# Teskari tarqalish laboratoriyasi (backprop_lab)

Neyron tarmoq **o‘zini qanday tuzatishini** boshlovchilar ham tushunadigan qilib ko‘rsatadigan izohli ombor.
O‘qish tartibi: tensor laboratoriyasi (`what_is_tensor`) → faollashtirish funksiyasi (`neuron_reaction`) → **teskari tarqalish laboratoriyasi**

Sayt: https://adminmrobo.github.io/backprop_lab/index.uz.html

## Til

Bu seriya koreys asl nusxasi va 6 ta tarjima bilan o‘qiladi.

- Tanlash: sahifa tepasidagi 🌐 til tanlash ro‘yxati yoki pastki o‘ngdagi 🌐 banner orqali tanlanadi. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreyscha sahifaga birinchi marta kirilganda, brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, o‘sha tildagi sahifaga o‘tiladi. Tarjima manzili orqali kirilsa, o‘zi ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shilsa, o‘sha tilda darhol ochiladi.
- Tarjima fayllari `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ko‘rish |
|---|---|---|
| 한국어 | `index.html` | [Ko‘rish](https://adminmrobo.github.io/backprop_lab/index.html) |
| English | `index.en.html` | [Ko‘rish](https://adminmrobo.github.io/backprop_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ko‘rish](https://adminmrobo.github.io/backprop_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ko‘rish](https://adminmrobo.github.io/backprop_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ko‘rish](https://adminmrobo.github.io/backprop_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ko‘rish](https://adminmrobo.github.io/backprop_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ko‘rish](https://adminmrobo.github.io/backprop_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Hozirgi mavjud

| qism | Mazmun |
|---|---|
| Tajriba daftari 00 · `index.html` | 2012-yil Vashington DC velosiped ijarasining 366 kunini harorat bilan bashorat qiladigan neyron tarmoq (1-4-4-1, 33 ta dastak): **dastaklarni bittalab · tasodifiy · teskari tarqalish** uchta usulni bir xil sharoitda solishtirish |
| Izohli qism | Laboratoriya a’zolari olib boradigan izohli sahifa (tayyorlanmoqda) |

## Tajribada tasdiqlanganlar

- Asl video (Datasciencebrain, "Backpropagation, explained simply") raqamlari bu maʼlumot bilan mos. 30 °C kuni = 2012-06-23, haqiqatda 7,458 ta.
- Teskari tarqalish bilan topilgan gradiyent va bittalab topilgan gradiyent 33 tasida ham bir xil. Teskari tarqalish bir xil javobni arzonroq beradi.
- 400 marta oʻrganish: oʻrtacha xato 5,638 → 944 ta. Teskari tarqalish taxminan 800 marta hisoblash, bir-bir usul 13,600 marta.
- Dastaklar kam bo‘lsa tasodifiy usul ham ishlaydi, lekin dastaklar ko‘paysa faqat teskari tarqalish qoladi (`experiments/scaling.json`).

## O‘zingiz sinab ko‘ring

```bash
pip install numpy
python3 experiments/run_experiment.py experiments/day.csv experiments/results.json
python3 experiments/scaling.py experiments/day.csv
python3 experiments/build_page.py      # results.json·scaling.json → index.html
```

## Manba

- Ma’lumot: Fanaee-T, H. & Gama, J. (2013). Event labeling combining ensemble detectors and background knowledge. *Progress in Artificial Intelligence*, 2, 113–127. UCI Machine Learning Repository, Bike Sharing Dataset (CC BY 4.0). `experiments/day.csv` asl nusxadek.
- Ilhom: Datasciencebrain (@datasciencebrain), "Backpropagation, explained simply" (2026).
- Teskari tarqalish: Rumelhart, Hinton & Williams (1986). Learning representations by back-propagating errors. *Nature*, 323, 533–536.

Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari)

---

<a id="ru"></a>

# Лаборатория обратного распространения (backprop_lab)

Учебный репозиторий, который показывает, **как нейросеть сама себя исправляет**, понятно даже новичку.
Порядок чтения: лаборатория тензоров (`what_is_tensor`) → функции активации (`neuron_reaction`) → **лаборатория обратного распространения**

Сайт: https://adminmrobo.github.io/backprop_lab/index.ru.html

## Язык

Этот цикл доступен на корейском (исходный текст) и ещё на 6 языках.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или в баннере 🌐 справа внизу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом заходе на корейскую страницу, если язык браузера поддерживается, вас перенаправляет на версию на этом языке. Если вы открыли адрес перевода, страница открывается как есть.
- Добавьте к адресу `?lang=en` (или другой код), чтобы сразу открыть нужный язык.
- Файл языковой версии имеет вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/backprop_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/backprop_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/backprop_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/backprop_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/backprop_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/backprop_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/backprop_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Что уже есть

| Выпуск | Содержание |
|---|---|
| Лабораторный журнал 00 · `index.html` | Нейросеть (1-4-4-1, 33 ручки), которая по одной температуре предсказывает прокат велосипедов в Вашингтоне за 366 дней 2012 года. Три способа обучения — **по одной ручке · случайно · обратное распространение** — сравниваются в одинаковых условиях |
| Разбор | Страница разбора от сотрудников лаборатории (готовится) |

## Что подтвердил эксперимент

- Цифры в исходном видео (Datasciencebrain, «Backpropagation, explained simply») совпадают с этими данными. День 30 °C = 2012-06-23, фактически 7 458 велосипедов.
- Градиенты, посчитанные обратным распространением и перебором ручек по одной, совпали у всех 33 ручек. Обратное распространение даёт тот же ответ дешевле.
- После 400 обучений: средняя ошибка с 5 638 до 944 велосипедов. Обратное распространение — около 800 вычислений, метод «по одной ручке» — 13 600.
- Когда ручек мало, случайный поиск тоже работает, но с ростом их числа остаётся только обратное распространение (`experiments/scaling.json`).

## Попробовать самому

```bash
pip install numpy
python3 experiments/run_experiment.py experiments/day.csv experiments/results.json
python3 experiments/scaling.py experiments/day.csv
python3 experiments/build_page.py      # results.json·scaling.json → index.html
```

## Источник

- Данные: Fanaee-T, H. & Gama, J. (2013). Event labeling combining ensemble detectors and background knowledge. *Progress in Artificial Intelligence*, 2, 113–127. UCI Machine Learning Repository, Bike Sharing Dataset (CC BY 4.0). Файл `experiments/day.csv` — оригинал без изменений.
- Идея: Datasciencebrain (@datasciencebrain), «Backpropagation, explained simply» (2026).
- Обратное распространение: Rumelhart, Hinton & Williams (1986). Learning representations by back-propagating errors. *Nature*, 323, 533–536.

Автор: Ан Сансун (генеральный директор M-Robo)

---

<a id="vi"></a>

# Phòng nghiên cứu Lan truyền ngược (backprop_lab)

Kho giải thích trực quan cho thấy **mạng nơ-ron tự sửa mình như thế nào**, dễ theo cho người mới.
Thứ tự đọc: Phòng nghiên cứu Tensor (`what_is_tensor`) → Hàm kích hoạt (`neuron_reaction`) → **Phòng nghiên cứu Lan truyền ngược**

Trang web: https://adminmrobo.github.io/backprop_lab/index.vi.html

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch.

- Cách chọn: dùng hộp 🌐 chọn ngôn ngữ trên thanh menu đầu trang, hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/backprop_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/backprop_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/backprop_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/backprop_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/backprop_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/backprop_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/backprop_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Hiện có

| bài | Nội dung |
|---|---|
| Ghi chép thí nghiệm 00 · `index.html` | Mạng nơ-ron (1-4-4-1, 33 núm) dự đoán 366 ngày thuê xe đạp năm 2012 ở Washington DC chỉ từ nhiệt độ, so sánh ba cách học **từng núm · ngẫu nhiên · lan truyền ngược** trong cùng điều kiện |
| Phần giải thích | Trang giải thích do các thành viên phòng nghiên cứu phụ trách (đang chuẩn bị) |

## Những gì đã kiểm chứng qua thí nghiệm

- Các con số trong video gốc (Datasciencebrain, "Backpropagation, explained simply") khớp với dữ liệu này. Một ngày 30 °C = 2012-06-23, thực tế 7.458 xe.
- Độ dốc tính bằng lan truyền ngược và độ dốc tính bằng cách xoay từng núm giống nhau ở cả 33 núm. Lan truyền ngược cho đáp án giống với chi phí thấp hơn.
- Học 400 lần: sai số trung bình từ 5.638 → 944. Lan truyền ngược cần khoảng 800 phép tính, phương pháp từng núm một cần 13.600.
- Ít núm thì ngẫu nhiên cũng dùng được, nhưng khi núm tăng chỉ còn lan truyền ngược (`experiments/scaling.json`).

## Tự chạy thử

```bash
pip install numpy
python3 experiments/run_experiment.py experiments/day.csv experiments/results.json
python3 experiments/scaling.py experiments/day.csv
python3 experiments/build_page.py      # results.json·scaling.json → index.html
```

## Nguồn

- Dữ liệu: Fanaee-T, H. & Gama, J. (2013). Event labeling combining ensemble detectors and background knowledge. *Progress in Artificial Intelligence*, 2, 113–127. UCI Machine Learning Repository, Bike Sharing Dataset (CC BY 4.0). `experiments/day.csv` giữ nguyên bản gốc.
- Lấy cảm hứng: Datasciencebrain (@datasciencebrain), "Backpropagation, explained simply" (2026).
- Lan truyền ngược: Rumelhart, Hinton & Williams (1986). Learning representations by back-propagating errors. *Nature*, 323, 533–536.

Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo)
