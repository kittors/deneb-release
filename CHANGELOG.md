# Deneb Changelog / 更新记录

## 0.2.70

### 中文
- Deneb 换了新标志：蓝色方块里一颗圆润的星星。程序坞、任务栏、菜单栏和应用里都换了，缩到很小也清楚。
- 界面上的图标整套重画，更圆润，更好认。设备和局域网的图标没有变。
- 默认头像换成十二只小动物，弹窗里的小图也一起换了。用默认头像的人会看到头像变了，自己上传的照片不受影响。

### English
- Deneb has a new logo: a round star in a blue tile. It’s in the Dock, the taskbar, the menu bar and throughout the app, and stays clear even when it’s very small.
- Every icon in the app has been redrawn to be rounder and easier to recognize. Device and network icons stay the same.
- The default profile pictures are now twelve little animals, and the small pictures in dialogs match. If you use a default picture, you’ll see it change; photos you uploaded stay as they are.

### 日本語
- Deneb のロゴが新しくなりました。青いタイルに丸みのある星です。Dock、タスクバー、メニューバー、アプリの中もすべて変わり、小さく表示してもはっきり見えます。
- アプリのアイコンをすべて描き直し、丸みがあって見分けやすくなりました。デバイスとローカルネットワークのアイコンは変わりません。
- 標準のプロフィール画像が 12 匹の動物になり、ダイアログの小さな絵も合わせて変わりました。標準の画像を使っている場合は新しい絵に変わります。自分でアップロードした写真はそのままです。

## 0.2.69

### 中文
- 「我的设备」里能看到谁正在远程控制哪台电脑；鼠标放上去，看得到他能不能操作、用的哪台设备、连了多久。两台电脑都要更新到这一版。
- 有人想控制你的电脑时，屏幕角上出来一扇小窗，写着是谁、还剩多少时间，可以只让他看、不让他操作。主窗口关着、别的应用全屏时也看得到；没人回答或对方取消，它会自己收起来。
- 弹窗换了新样子：没有边线，最多两个按钮，话前面配小图。「终端和文件」换成两张大卡片，整张都能点。
- 远程控制时打中文，用的是你这台电脑的输入法，拼音和候选框就在对方的光标旁边，和平时打字一样；对方开着哪种输入法都不影响。两台电脑都要更新到这一版。
- 修复：在 Mac 上全屏控制另一台电脑时，旁边偶尔多出一个空桌面。
- 修复：在 Mac 上远程控制时改变窗口大小，Deneb 偶尔会自己退出。
- 控制 Windows 电脑时，画面也会适应你的窗口：进全屏、拉完窗口以后，对方换到形状最合适的分辨率，上下不再有黑边。有人在用那台电脑时不动它，断开后恢复原样。
- 只控制一个应用时，关掉它会自动回到对方的整个桌面，不用断开重连。
- 两台电脑不在同一个网络时，远程控制更跟手，画面更流畅；网络变慢时，停顿也更少。Mac 用无线网络时，远控期间隔空投送可能暂停，结束后恢复。
- 修改服务时，端口不变、只换协议也能保存；同时用 TCP 和 UDP 的服务，复制的地址不再多出一个端口。删除服务要再点一下才会删，删完仍可撤销。

### English
- My devices now shows who is controlling each computer. Point at the name to see whether they can use the mouse and keyboard, which device they’re on, and for how long. Both computers need this version.
- When someone asks to control your computer, a small window appears in the corner of the screen with their name and the time left. You can let them watch without controlling. You’ll see it even when the main window is closed or another app is full screen, and it goes away by itself if no one answers or they cancel.
- Dialogs have a new look: no outlines, two buttons at most, and small pictures beside the words. Terminal and files is now two large cards you can click anywhere.
- Typing with an input method while controlling another computer now works the way it does on your own: what you’re typing and the list of candidates appear right at the other computer’s text cursor. The input method turned on over there no longer gets in the way. Both computers need this version.
- Fixed: on a Mac, controlling another computer in full screen could sometimes add an empty desktop beside it.
- Fixed: on a Mac, resizing the window during remote control could sometimes make Deneb quit.
- Controlling a Windows PC now fits your window, too: when you go full screen or finish resizing, the PC switches to the resolution closest in shape, so there are no more black bars above and below. It stays as it is while someone is using that PC, and goes back when you disconnect.
- When you control a single app and close it, you go back to the full desktop automatically, without reconnecting.
- Remote control between different networks follows your hand more closely and looks smoother, and it stutters less when the connection slows down. On a Mac using Wi-Fi, AirDrop may pause while you’re in remote control and comes back afterwards.
- You can now change a service’s protocol and keep its port, and the address of a service on both TCP and UDP no longer repeats the port when you copy it. Deleting a service takes a second click, and you can still undo it.

### 日本語
- 「自分のデバイス」で、どのパソコンを誰がリモート操作しているかが分かるようになりました。名前にポインタを合わせると、操作できるかどうか、使っているデバイス、接続時間が表示されます。両方のパソコンをこのバージョンに更新してください。
- 誰かがあなたのパソコンを操作しようとすると、画面の隅に小さなウインドウが開き、相手の名前と残り時間が表示されます。見るだけを許可することもできます。メインウインドウを閉じていても、ほかのアプリが全画面でも表示され、応答がないときや相手が取り消したときは自動で閉じます。
- ダイアログの見た目を新しくしました。枠線をなくし、ボタンは 2 つまでにして、説明に小さな絵を添えています。「ターミナルとファイル」は、どこでもクリックできる 2 枚の大きなカードになりました。
- リモート操作中の文字入力が、いつもと同じ感覚になりました。手元のパソコンの入力ソースで変換でき、入力中の文字と候補が相手の画面のカーソル位置に表示されます。相手側の入力ソースには影響されません。両方のパソコンをこのバージョンに更新してください。
- 修正：Mac で別のパソコンを全画面で操作しているとき、隣に空のデスクトップが増えることがある問題を修正しました。
- 修正：Mac でリモート操作中にウインドウのサイズを変えると、Deneb が突然終了することがある問題を修正しました。
- Windows PC を操作するときも、画面がウインドウに合うようになりました。全画面にしたりサイズを変え終えたりすると、相手の PC が形の最も近い解像度に切り替わり、上下の黒い帯がなくなります。相手の PC を誰かが使っている間は変えず、切断すると元に戻ります。
- アプリを 1 つだけ操作しているとき、そのアプリを閉じると、つなぎ直さずに自動でデスクトップ全体に戻ります。
- 別々のネットワークにある 2 台の間でも、リモート操作が手の動きにより近くついてきて、映像もなめらかになりました。回線が遅くなったときも、カクつきが減りました。Wi-Fi の Mac では、操作中に AirDrop が一時停止することがありますが、終わると元に戻ります。
- サービスのポートを変えずにプロトコルだけを変更しても、保存できるようになりました。TCP と UDP の両方を使うサービスのアドレスをコピーしたとき、ポートが二重になることもなくなりました。サービスの削除は、もう一度クリックすると実行され、あとから取り消せます。

## 0.2.66

### 中文
- 没有桌面的 Linux 服务器，可以直接在 Deneb 里开终端、管理文件：在设备卡片上点“终端”或“文件”，用服务器自己的账号登录。拖进来就是上传，拖出去就是下载，服务器上不用再装别的东西。
- 远程控制的窗口重新做过：上面一条简洁的顶栏，下面全是对方的画面，拉动窗口时一直铺满；打字、点击和拖动更跟手，两边可以直接拖文件。
- 服务器上的文件多了三种看法：图标、分栏、画廊，列表里的文件夹也能就地展开。图片和视频直接看到内容，只读看得见的那几个，网慢时不读。每个文件夹记住上次用的看法。
- 点一下播放按钮，视频和声音就在原地放；双击在标签页里看图片、视频、声音和文字，不用先下载。
- 从空白处拖出一个框，碰到的文件都选中；右键菜单可以复制名称、相对路径和绝对路径。
- 远程控制多了“隐私模式”：打开后对方的屏幕变黑，那边的键盘鼠标不起作用，自己这边照常。坐在电脑前的人按住 Esc 3 秒可以收回。控制别人的设备时，要对方先允许。
- 每台设备各自记住上次远控时的清晰度、帧率、声音、仅观看、分辨率和隐私模式。
- Windows 上的远控窗口进出全屏不再闪、不再拉伸；Deneb 的窗口被别的窗口盖住时，几乎不占处理器。
- 断开远控以后，被控 Mac 上的窗口都回到原来的位置。
- 更安全：两台设备用过抗量子的加密以后，不会再退回旧的加密；你的账号多了一台设备时会提醒你。

### English
- Open a terminal and manage files on Linux servers without a desktop, right in Deneb: choose Terminal or Files on the device’s card and sign in with the server’s own account. Drag files in to upload them or out to download them; nothing else needs to be installed on the server.
- The remote control window is redesigned: a slim title bar on top and nothing but the other computer below, always filling the window as you resize it. Typing, clicking and dragging follow your hand more closely, and files can be dragged between the two computers.
- Three more ways to look at files on a server: icons, columns and gallery. Folders in the list open in place, too. Pictures and videos show what’s in them; only the ones on screen are read, and none on a slow connection. Each folder remembers the view you used last.
- Press Play on a video or a sound and it plays right there. Double-click to view pictures, videos, sounds and text in a tab, without downloading them first.
- Drag a box from an empty spot to select every file it touches, and copy a name, a relative path or a full path from the right-click menu.
- Remote control has a privacy mode: the other screen goes black and its keyboard and mouse stop working, while everything stays the same for you. Someone at the computer can take it back by holding Esc for 3 seconds. On someone else’s device, they have to allow it first.
- Each device remembers the quality, frame rate, sound, view-only, resolution and privacy mode you used last.
- On Windows, the remote control window goes in and out of full screen without flashing or stretching, and Deneb uses almost no processor time while another window covers it.
- After you disconnect, the windows on a Mac you controlled go back to where they were.
- Safer: once two devices have used post-quantum encryption, they never go back to the older kind. You’re also told when your account gets a new device.

### 日本語
- デスクトップのない Linux サーバーのターミナルとファイルを、Deneb の中でそのまま使えます：デバイスカードで「ターミナル」か「ファイル」を選び、サーバーのアカウントでログインします。ドラッグして入れるとアップロード、外へ出すとダウンロードになり、サーバーに何かを追加でインストールする必要はありません。
- リモート操作のウインドウを作り直しました：上に細いバー、その下はすべて相手の画面で、大きさを変えても常にいっぱいに表示されます。文字入力、クリック、ドラッグがより手になじみ、2 台の間でファイルを直接ドラッグできます。
- サーバー上のファイルの表示方法に、アイコン、カラム、ギャラリーの3つが加わりました。リストのフォルダもその場で開けます。画像や動画は中身が見えます。読み込むのは画面に見えているものだけで、回線が遅いときは読み込みません。フォルダごとに前回の表示方法を覚えます。
- 再生ボタンを押すと、動画や音声をその場で再生します。ダブルクリックすると、画像、動画、音声、テキストをダウンロードせずにタブで表示します。
- 何もないところからドラッグして枠で囲むと、触れたファイルをまとめて選択できます。右クリックメニューから、名前、相対パス、絶対パスをコピーできます。
- リモート操作に「プライバシーモード」が加わりました。相手の画面は黒くなり、相手側のキーボードとマウスは使えなくなりますが、自分の側はいつもどおりです。パソコンの前の人は、Escを3秒間長押しすると取り戻せます。ほかの人のデバイスでは、先に相手の許可が必要です。
- デバイスごとに、前回の画質、フレームレート、音声、閲覧のみ、解像度、プライバシーモードを覚えます。
- Windowsのリモート操作ウインドウで、フルスクリーンの切り替え時にちらついたり伸びたりしなくなりました。ほかのウインドウに隠れている間は、プロセッサをほとんど使いません。
- リモート操作を終えると、操作していたMacのウインドウが元の位置に戻ります。
- より安全に：耐量子暗号を一度使ったデバイス同士は、以前の暗号に戻りません。アカウントに新しいデバイスが追加されたときにもお知らせします。

## 0.2.63

### 中文
- 修复远控 Windows 电脑时，文件从画面里拖不出来；没拖成就在画面外松手的，文件也不会再被挪到别处。
- 修复有两块显卡的 Windows 电脑上，远控窗口有时一片白。
- 修复服务器上的文件拖不到电脑上：以前只有从列表往右直接拖出窗口才行，现在从哪一边出去都可以，拖到盖在上面的窗口里也可以。
- 修复在服务器的文件列表里改名、新建时，键盘打不进字母和数字。
- 服务器的文件窗口更可靠：改名时按快捷键不会动到选中的文件；快捷方式没传成时会说明原因；问重名时不闪、不会卡住；对话框里按回车就是那个主按钮；等得久了看得出在忙。
- Windows 和 Linux 的远控窗口，顶栏上多了一个“全屏”按钮，进去以后同一个位置是“退出全屏”。
- 远控 Mac 更稳：正拖着文件时断线，那台 Mac 的访达不会再收不了拖放，鼠标也不会一直按着；120 赫兹的屏幕忙一下以后，画面不再一直只显示一半的帧。

### English
- Fixed files not dragging out of the picture while controlling a Windows PC. Letting go outside the picture before the drag is ready no longer moves the file on that PC.
- Fixed the remote control window sometimes staying white on Windows PCs with two graphics cards.
- Fixed files on a server not dragging out to your computer. Only dragging right, straight out of the window, used to work; now any side does, and so does dropping on a window in front.
- Fixed letters and numbers not going in from the keyboard while renaming or creating something in the server’s file list.
- The server files window is more reliable: keyboard shortcuts pressed while renaming no longer act on the selected file, links that can’t be downloaded say why, asking about a name that is taken no longer flickers or gets stuck, Return chooses the main button in dialogs, and long waits show that work is going on.
- On Windows and Linux, the remote control window has a Full Screen button in its toolbar. In full screen, the same button exits it.
- Remote control of a Mac is steadier: losing the connection while dragging a file no longer stops Finder on that Mac from accepting drops or leaves the mouse button held down, and a 120 Hz screen no longer keeps showing only half of the frames after a busy moment.

### 日本語
- Windowsパソコンのリモート操作中に、画面の中のファイルを外へドラッグできなかった問題を修正しました。画面の外で放しても、相手のファイルが移動することはなくなりました。
- グラフィックカードが2枚あるWindowsパソコンで、リモート操作のウインドウが真っ白になることがある問題を修正しました。
- サーバーのファイルをパソコンへドラッグできない問題を修正しました。これまでは右へまっすぐウインドウの外に出したときだけ使えましたが、どの方向からでも、手前に重なったウインドウにもドロップできます。
- サーバーのファイル一覧で名前の変更や新規作成をするとき、キーボードから文字や数字を入力できない問題を修正しました。
- サーバーのファイルウインドウがより確実になりました：名前の変更中にキーボードショートカットを押しても、選択中のファイルに影響しません。転送できないリンクは理由を表示します。同名の確認でちらついたり止まったりしません。ダイアログでは Return キーで主なボタンが選ばれ、時間がかかるときは処理中とわかります。
- Windows と Linux のリモート操作ウインドウのツールバーに「フルスクリーン」ボタンを追加しました。フルスクリーン中は同じ場所のボタンで終了できます。
- Mac のリモート操作がより安定しました：ファイルのドラッグ中に接続が切れても、相手の Mac の Finder がドロップを受け付けなくなったり、マウスボタンが押されたままになったりしません。120 Hz の画面で、負荷がかかった後に半分のフレームしか表示されなくなる問題も修正しました。

## 0.2.62

### 中文
- 没有桌面的 Linux 服务器，可以直接在 Deneb 里开终端、管理文件：在设备卡片或设备详情里点“终端”或“文件”，用服务器自己的账号登录，服务器上不用再装别的东西。
- 终端支持复制粘贴、查找和放大缩小；一次粘贴好几行时先给你看一眼，会删除文件的命令单独标出来；断线后自动重连，回到原来的文件夹。
- 服务器上的文件可以排序、改名、新建，也有右键菜单；从电脑拖进来就是上传，拖到桌面或文件夹里就是下载，断线后接着传；删除的先放进服务器的回收站，能放回原处。
- Mac 上远程控制更顺：修复画面用着用着突然变成每秒四十几帧、有时三十几帧，之后一直回不来的问题。

### English
- Open a terminal and manage files on Linux servers without a desktop, right in Deneb: choose Terminal or Files on the device’s card or in its details, and sign in with the server’s own account. Nothing else needs to be installed on the server.
- The terminal has copy and paste, find and zoom. Pasting several lines shows them to you first and points out commands that delete files. If the connection drops, it reconnects by itself and returns to the same folder.
- Files on the server can be sorted, renamed and created, with a right-click menu. Drag files in to upload them, or out to your desktop or a folder to download them; transfers pick up where they left off after a dropped connection. Deleted files go to the server’s trash first and can be put back.
- Remote control is smoother on a Mac: fixed the picture suddenly dropping to forty-odd, sometimes thirty-odd, frames a second and staying there.

### 日本語
- デスクトップのない Linux サーバーのターミナルとファイルを、Deneb の中でそのまま使えます：デバイスカードや詳細画面で「ターミナル」か「ファイル」を選び、サーバーのアカウントでログインします。サーバーに何かを追加でインストールする必要はありません。
- ターミナルではコピーと貼り付け、検索、拡大縮小ができます。複数行を貼り付けるときは先に内容を表示し、ファイルを削除するコマンドを知らせます。接続が切れても自動で再接続し、元のフォルダに戻ります。
- サーバー上のファイルは並べ替え、名前の変更、新規作成ができ、右クリックメニューもあります。ドラッグして入れるとアップロード、デスクトップやフォルダへ出すとダウンロードになり、接続が切れても続きから転送します。削除したファイルはまずサーバーのゴミ箱に入り、元に戻せます。
- Mac でのリモート操作がよりなめらかになりました：使っているうちに画面が毎秒 40 数フレーム、ときには 30 数フレームに落ち、そのまま戻らなくなる問題を修正しました。

## 0.2.61

### 中文
- 远控窗口重新做过：和普通窗口一样，上面一条简洁的顶栏，下面全是对方的画面，不再留空。顶栏平时只有名字和几个按钮，网络变差、文件没传成这类事才多说一句；想更清爽，可以在设置里让它自动收起。
- 拉动远控窗口时画面一直铺满：对方是 Mac 时，它的桌面会跟着窗口的大小重新排列，断开后恢复原样；对方是 Windows 时，窗口保持对方屏幕的形状。
- 远程控制更跟手：收到的画面几乎每一帧都显示，打字、点击和停手后再动不再多等，局域网里切换窗口更快。
- 全屏时整块屏幕都是对方的画面，顶栏收起来，鼠标在屏幕最上面停一会儿就出来；进出全屏或重新打开后，窗口还是原来的大小。
- Mac 上收起侧栏后，窗口左上角的三个按钮不再压在面板的边上。
- 被控制的 Mac 上，悬浮条收起后两头是完整的圆角，不再露出一圈缝。
- 修复把对方的窗口拖到画面外会断开拖动、从对方 Mac 的访达拖文件到本机拖不成的问题；没拖成时会说明原因。

### English
- The remote window is redesigned: like any other window, it has a slim title bar on top and nothing but the other computer below, with no empty margins. The bar shows just the name and a few buttons, and adds a word only when something is up, such as a poor network or a file that was not copied. You can have it hide itself in Settings.
- The picture always fills the window as you resize it: a Mac on the other end rearranges its desktop to the size of your window and goes back when you disconnect; with Windows, the window keeps the shape of that screen.
- Remote control follows your hand more closely: nearly every frame that arrives is shown, typing, clicking and moving again after a pause no longer wait, and switching windows is faster on a local network.
- In full screen the other computer fills the whole display and the title bar steps aside: rest the pointer at the very top and it comes back. The window keeps its size after full screen or when you open it again.
- On a Mac, the three buttons in the corner of the window no longer sit on the edge of the panel when the sidebar is collapsed.
- On a Mac being controlled, the floating bar has fully rounded ends when it tucks away, with no gap around it.
- Fixed drags breaking off when you pull a remote window past the edge of the picture, and files from Finder on the other Mac not reaching this computer. If a file cannot be copied, Deneb now says why.

### 日本語
- リモート操作のウィンドウを作り直しました：ふつうのウィンドウと同じように、上に細いバー、その下はすべて相手の画面で、余白はありません。バーに出るのは名前といくつかのボタンだけで、回線が不安定なときやファイルをコピーできなかったときだけひとこと表示します。設定で自動的に隠すこともできます。
- ウィンドウの大きさを変えても、画面は常にいっぱいに表示されます：相手が Mac のときは、デスクトップがウィンドウの大きさに合わせて並び直し、切断すると元に戻ります。相手が Windows のときは、ウィンドウが相手の画面の形を保ちます。
- リモート操作がより手になじむようになりました：届いた画面をほぼすべて表示し、文字入力やクリック、手を止めたあとの操作で待たされず、ローカルネットワークではウィンドウの切り替えも速くなりました。
- 全画面表示では画面いっぱいに相手の画面が映り、バーは隠れます。ポインターを画面のいちばん上でしばらく止めると、バーが出てきます。全画面を終えたあとや開き直したあとも、ウィンドウの大きさは変わりません。
- Mac でサイドバーを閉じたとき、ウィンドウ左上の 3 つのボタンがパネルの縁に重ならなくなりました。
- 操作されている Mac で、小さくたたまれたフローティングバーの両端がきれいな丸になり、まわりにすき間が出なくなりました。
- 相手のウィンドウを画面の外までドラッグすると途切れる問題と、相手の Mac の Finder からこのコンピューターへファイルをドラッグできない問題を修正しました。コピーできなかったときは理由を表示します。

## 0.2.57

### 中文
- 远程控制更跟手：画面按 60 帧显示不再丢帧，滚轮和触控板滚动是连续的，网络丢包后不再连着卡几秒，传文件的速度也不再被压低。
- 鼠标光标和对方电脑一致：文字、调整大小、拖动、等待等形状都对得上，屏幕缩放时大小也对。
- 可以只控制对方的一个应用：先列出对方的应用再选，菜单和对话框会一起显示；对方正在用电脑时会写明，不抢对方的操作。
- 连接、断线和断开都在同一个窗口里平滑过渡：断线时画面留在原处变淡，连回来接着用。
- 界面整体改版：设备卡、我的设备、设置和各个弹窗重新排版，设备和局域网很多时自动收拢。
- 修复一种两台设备都在线却一直连不上的情况，以及服务改名、改转发地址后没有保存的问题。
- 修复直连断开后一直走中转、重启也恢复不了的情况：Deneb 会自动换一个网络端口，重新直连。必须走中转时，优先用你自己的中转节点。

### English
- Remote control follows your hand more closely: the picture shows all 60 frames, wheel and trackpad scrolling is continuous, lost packets no longer freeze it for seconds, and file transfers are no longer held back.
- The mouse pointer matches the other computer: text, resize, drag, busy and other shapes are all correct, and so is their size when the display is scaled.
- You can control just one app: pick from a list of the other computer's apps, with its menus and dialogs shown along with it. If someone is using that computer, Deneb says so and does not take over.
- Connecting, dropping out and disconnecting now happen smoothly in one window: if the link drops, the picture stays in place, dimmed, until you are back.
- A new look throughout: device cards, My devices, settings and dialogs have a new layout, and large numbers of devices and networks are gathered up automatically.
- Fixed a case where two devices were both online but never connected, and services not saving a new name or forwarding address.
- Fixed direct connections that dropped and never came back, even after a restart: Deneb now moves to a new network port and connects directly again. When a relay is needed, your own relay comes first.

### 日本語
- リモート操作がより手になじむようになりました：60 フレームをすべて表示し、ホイールとトラックパッドのスクロールが途切れず、パケットロスのあとに数秒止まることもなくなりました。ファイル転送の速度も抑えられなくなりました。
- マウスポインターが相手のコンピューターと一致します：文字、サイズ変更、ドラッグ、待機などの形が正しく表示され、画面の拡大縮小時も大きさが合います。
- 相手のアプリを 1 つだけ操作できます：アプリの一覧から選び、メニューやダイアログも一緒に表示されます。相手がコンピューターを使っているときはその旨を表示し、操作を奪いません。
- 接続、切断、再接続が 1 つのウィンドウの中でなめらかに切り替わります：接続が切れると画面はその場で薄くなり、復帰するとそのまま続けられます。
- 画面デザインを全体的に見直しました：デバイスカード、マイデバイス、設定、ダイアログの配置を改め、デバイスやネットワークが多いときは自動でまとめます。
- 両方のデバイスがオンラインなのに接続できないことがある問題と、サービスの名前や転送先の変更が保存されない問題を修正しました。
- 直接接続が切れたあと中継のままになり、再起動しても戻らない問題を修正しました。Deneb が自動で別のネットワークポートに切り替え、直接接続に戻します。中継が必要なときは、自分の中継ノードを優先して使います。

## 0.2.54

### 中文
- 修复 Mac 上打开远程控制时 Deneb 整个卡死、只能强制退出的问题。0.2.52 和 0.2.53 受影响，请尽快更新。

### English
- Fixed Deneb freezing on Mac when remote control was opened, so that it had to be force quit. Versions 0.2.52 and 0.2.53 are affected; please update soon.

### 日本語
- Mac でリモート操作を開くと Deneb 全体が固まり、強制終了するしかなくなる問題を修正しました。0.2.52 と 0.2.53 が対象です。早めの更新をおすすめします。

## 0.2.53

### 中文
- 修复窗口最小化后再还原时界面不再更新的问题，表现为一直停在「正在连接 Deneb…」，或点击没有反应。
- 后台引擎启动不了时，点「重试连接」后如果仍然失败，会再次说明原因，并可以导出诊断包，不再一直显示「正在连接 Deneb…」。

### English
- Fixed the window no longer updating after being minimized and restored, which left it on “Connecting to Deneb…” or not responding to clicks.
- If the background engine cannot start and Retry connection fails again, Deneb now says why once more and lets you export diagnostics, instead of staying on “Connecting to Deneb…”.

### 日本語
- ウィンドウを最小化して元に戻したあと、画面が更新されなくなる問題を修正しました。「Deneb に接続しています…」のまま進まない、またはクリックに反応しない状態になっていました。
- バックグラウンドのエンジンを起動できないとき、「再接続」を押しても失敗した場合は、理由をもう一度表示し、診断情報を書き出せるようにしました。接続中の表示のまま止まることはなくなりました。

## 0.2.52

### 中文
- 远程控制在网络不好时更流畅：重写了画面码率、丢包补救和关键画面的发送方式，弱网下看视频、滚动文字的停顿明显减少，停下来后画面会自动变清楚。
- 远程控制连接后更快出现画面，并改进了打开或切换应用窗口时的画面处理，减少变黑的情况；画面准备较慢时会自动重试。
- 单独控制一个应用时，拖动、放大或全屏窗口，画面会跟着调整大小和比例，减少黑边和拉伸。
- 鼠标、键盘优先于画面和文件传送，复制大段内容或传文件时操作不再被拖慢。
- 客户端界面更稳：换页、弹窗、深浅色切换和缩放窗口不再闪烁或跳动，长名字按实际宽度省略，设备详情和删除设备页重新排版。
- 默认头像换成了插画，可以自己更换；网页端也换了新的界面。

### English
- Smoother remote control on poor networks: bitrate control, loss recovery and key-frame delivery were rewritten, so video and scrolling text pause far less on weak connections, and the picture sharpens on its own once it stops moving.
- Remote sessions show a picture sooner, and opening or switching app windows is handled better, so the screen goes black less often. If the picture is slow to start, Deneb retries by itself.
- When you control a single app, the picture follows as you drag, enlarge or full-screen the window, adjusting its size and proportions, with less black border and stretching.
- Mouse and keyboard input now goes ahead of video and file transfers, so copying large content or sending files no longer slows your control.
- A steadier interface: changing pages, opening dialogs, switching between light and dark, and resizing the window no longer flicker or jump. Long names shorten to fit, and the device details and remove-device pages have a new layout.
- Default avatars are now illustrations, and you can still choose your own. The web app has a new design as well.

### 日本語
- 不安定なネットワークでもリモート操作がよりなめらかになりました：ビットレート制御、パケットロスの回復、キーフレームの送信方法を作り直し、動画や文字のスクロールの途切れを大きく減らしました。動きが止まると画面は自動で鮮明になります。
- リモート接続後、画面がより早く表示されるようになり、アプリのウィンドウを開いたり切り替えたりしたときの処理を改善し、画面が黒くなることを減らしました。画面の準備に時間がかかる場合は自動で再試行します。
- アプリを単独で操作しているとき、ウィンドウの移動、拡大、全画面表示に合わせて画面の大きさと比率が変わり、黒い余白や引き伸ばしを減らしました。
- マウスとキーボードの操作を映像やファイル転送より優先し、大きな内容のコピーやファイル送信中も操作が遅くならないようにしました。
- 画面表示がより安定しました：ページの移動、ダイアログ、ライトとダークの切り替え、ウィンドウの拡大縮小でちらつきや飛びが出なくなりました。長い名前は幅に合わせて省略し、デバイスの詳細と削除の画面を見直しました。
- 初期アバターがイラストになりました（自由に変更できます）。Web 版も新しいデザインになりました。

## 0.2.51

### 中文
- 更安心的远程剪贴板同步策略：短文本在非本机热键模式下自动同步，长文本与图片改为在显式粘贴时再发送；切换至「本机热键」期间暂停主动读取与推送，切回后不会误传期间复制的内容；粘贴超出大小上限的图片时会清晰提示改用拖入或文件粘贴，且不再误发粘贴键或导致断连。
- 提升剪贴板图片并发粘贴与传输稳定性：合并短时间内的重复同步请求并按内容与画面联合去重，修复偶发重复发送与失败后误判已同步的问题；支持更大尺寸的剪贴板图片自动压缩传输，并消除发送异常时状态卡住的情况。
- 控制端文件传输提示迁入顶栏：移除右下角遮挡画面的旧卡片，在顶栏以紧凑胶囊汇总当前文件与剪贴板传输状态，窄窗下自动收折为进度环；点击文件胶囊可展开轻量明细列表查看逐项进度、方向并取消或关闭；剪贴板同步耗时较短时不闪现，失败条目会保留原因提示直到手动关闭，同时高频进度刷新不再触发整窗重绘。
- 修复锁屏且息屏时无法唤醒的问题：区分对方屏幕处于息屏与亮屏输密码两种锁屏状态，息屏或合盖时在画面底部显示不遮挡中部的轻提示（支持唤醒时附带「唤醒屏幕」按钮），点击画面或按键即可唤醒；亮屏输密码时保持画面洁净且不再遮挡视频显示或重复触发唤醒。
- 升级远程分辨率匹配与手动选择体验：自动调整优先匹配与当前窗口最接近的画面比例，并补全 macOS 下更多可选缩放分辨率；详情面板新增「分辨率」区块，可在「跟随窗口」「原始」与按比例分组的「更多」列表间切换，单应用模式下仅调整该窗口尺寸而不改动整屏；物理屏首次开启调整前会弹出轻量确认提示，断开、切屏或异常退出后自动恢复原分辨率。

### English
- Safer remote clipboard sharing: short text syncs automatically while longer text and images are sent only when you paste. Switching to Local keys pauses clipboard reading and pushing, and returning never sends items copied in between. Pasting an oversized image now explains that you can drag and drop or paste it as a file instead, without triggering a stray paste or dropping the connection.
- More reliable clipboard image pasting and deduplication: overlapping sync requests are combined and deduplicated by both content and image pixels to prevent duplicate transfers or false success after a failure. Larger clipboard images are compressed automatically during transfer, and errors no longer leave transfer status stuck.
- Compact transfer status in the viewer title bar: replaced the old bottom-right overlay card with compact title bar pills that summarize file and clipboard transfers separately, collapsing to a progress ring in narrow windows. Click the file pill to open a lightweight details popover to check direction and progress, cancel, or dismiss items. Quick clipboard syncs no longer flicker, failed items remain visible with their reason until dismissed, and frequent progress updates no longer redraw the entire window.
- Wake remote screens that sleep while locked: Deneb now distinguishes a locked display that is asleep from one that is awake at the password prompt. When asleep or closed in clamshell mode, a compact bottom banner appears without blocking the center (with a Wake screen button when supported), and clicking or pressing a key wakes the screen. Awake lock screens stay completely unobstructed without redundant wake requests.
- Smarter resolution matching and manual mode selection: automatic sizing now favors modes whose aspect ratio best matches your window and exposes additional scaled resolutions on macOS. Session details add a Resolution section to switch between Fit window, Original, and a More list grouped by aspect ratio; single-app sessions resize only the remote window without altering the whole display. Physical displays prompt once before switching and restore their original resolution automatically when disconnecting, switching displays, or recovering from an unexpected exit.

### 日本語
- リモートクリップボードの同期をより安全に改善：短いテキストは自動で同期し、長いテキストや画像は明示的に貼り付けたときにのみ送信します。「ローカルキー」モード中は読み取りと自動送信を一時停止し、戻した際もその間にコピーした内容は誤送信しません。サイズ上限を超える画像を貼り付けた場合は、ドラッグ＆ドロップやファイルとしての貼り付けを案内し、誤った貼り付け入力や切断を防ぎます。
- クリップボード画像の同時貼り付けと転送の安定性を向上：短時間の重複する同期要求をまとめ、内容と画像のピクセルの両方で重複を判定することで、二重送信や失敗後の誤判定を防ぎます。より大きなクリップボード画像も自動で圧縮して転送し、送信エラー時に状態が止まったままになる問題を解消しました。
- 操作側のファイル転送表示をタイトルバーへ統合：画面右下を覆っていた従来のカードを廃止し、タイトルバーのコンパクトなピルでファイルとクリップボードの転送状況を分けて表示します（狭いウィンドウでは進捗リングに自動で折り畳みます）。ファイルピルをクリックすると軽量な詳細ポップオーバーが開き、方向や進捗の確認、キャンセル・削除ができます。短時間で完了するクリップボード同期はちらつかず、失敗項目は理由とともに手動で閉じるまで残り、頻繁な進捗更新でもウィンドウ全体の再描画は起きません。
- ロック中にスリープした画面を復帰できない問題を修正：ロック画面で画面が消灯している状態と、パスワード入力のため点灯している状態を区別できるようになりました。消灯中やクラムシェル状態では画面中央を遮らない下部バナーを表示し（対応端末では「画面を復帰」ボタン付き）、クリックやキー入力で復帰できます。点灯中のロック画面は遮らず、不要な復帰要求も繰り返しません。
- リモート解像度の自動調整と手動選択を強化：自動調整はウィンドウの縦横比に最も近いモードを優先し、macOS で利用可能なスケーリング解像度をより多く表示できるようになりました。接続詳細パネルに「解像度」セクションを追加し、「自動」「元のまま」、比率別に整理された「その他」リストから切り替えられます（単一アプリ表示時は画面全体ではなく対象ウィンドウのみサイズ変更します）。物理ディスプレイは初回変更時に確認カードを表示し、切断・画面切替・予期しない終了後に元の解像度へ自動で戻します。

## 0.2.50

### 中文
- 支持从被控端直接拖出文件到本地：在远程画面中按住文件拖向窗口边缘即可直接拉取并保存到本机，全程采用只读复制不移动原文件，自动过滤文件夹并防止回拖重复传输；控制端与被控端同步显示实时传输方向、进度及取消按钮。
- 被控端画面自适应窗口大小：调整远控窗口尺寸时画面实时贴合窗口并立即重绘，不再短暂拉扯或黑边滞后，放大窗口后更快恢复清晰度；虚拟屏默认随窗口同步尺寸，物理屏可在连接详情面板按需开启「匹配窗口分辨率」（自动记住偏好，切屏或断开后自动恢复原分辨率）。
- 修复 macOS 与 Windows 双端输入法候选框定位偏移：在远程画面中使用中文等输入法打字时，候选框紧跟当前光标位置，支持多屏及单窗口模式，缩放窗口或连续输入不再跳回角落或抖动，且不触发画面闪烁。
- 提升 Windows 端双向复制粘贴文字的可靠性：改进 Mac 与 Windows 之间跨端复制粘贴的按键处理与系统剪贴板读写，避免快捷键误触发系统开始菜单或遗漏粘贴，同时等待大段文本写入完成后再执行粘贴，减少粘出旧内容或偶发失效的情况。
- 修复 Windows 被控端悬浮控制胶囊显示与裁切异常：胶囊展开动画完整收尾不再半截截断，远距离拖动停靠响应更顺手；当对端账号名称为空时自动回退显示设备名称，并隐藏多余分隔点。
- 修复空间画布中转节点连线断线问题：修正中转节点宽度计算方式，使连线端点准确贴合节点卡片边缘，不再出现悬空或错位间隙。

### English
- Drag files directly out of a remote device: drag a file from the remote screen toward the window edge to copy and save it locally without moving the original. Folders are skipped with a notice, accidental drop-back duplicates are prevented, and both sides display live transfer direction, progress, and a cancel button.
- Adaptive remote screen sizing: resizing the remote desktop window now redraws immediately to fit without lag or brief stretching, and expanding the window sharpens clarity faster. Virtual displays follow the window size automatically, while physical displays offer an optional "Match window resolution" toggle in session details (remembered per preference and restored automatically on display switch or disconnect).
- Improved input method candidate window placement on macOS and Windows: when typing with an input method such as Chinese inside a remote session, the candidate window now stays anchored near the active caret across multi-display and single-window modes, without drifting after resizing or causing screen flicker.
- More reliable two-way text copy and paste on Windows: refined cross-platform shortcut handling and native clipboard access between macOS and Windows to prevent accidentally opening the Start menu or missing paste actions, and ensured large text blocks finish applying before pasting so stale content is not inserted.
- Fixed Windows floating status pill display and clipping: the host status pill now completes its expand animation cleanly without clipping and responds reliably to long drags. When a peer owner name is missing, it falls back to the device name and hides stray separator dots.
- Fixed disconnected relay links on the spatial canvas: corrected relay node width calculation so link endpoints align flush with the card edge without gaps.

### 日本語
- リモート側からローカルへファイルを直接ドラッグして保存できるようになりました：リモート画面上のファイルをウィンドウ端へドラッグするだけで元のファイルを移動せずコピー保存できます。フォルダは案内を表示して除外され、戻しドロップによる重複転送を防ぎ、双方で転送方向・進捗・キャンセルボタンをリアルタイム表示します。
- リモート画面がウィンドウサイズに自動追従するようになりました：ウィンドウの大きさを変えると遅れや一時的な引き伸ばしなく即座に再描画され、拡大時もより早く鮮明になります。仮想ディスプレイは自動でサイズを合わせ、物理ディスプレイは接続詳細パネルの「ウィンドウ解像度に合わせる」スイッチから必要に応じて有効化できます（設定は保存され、画面切替や切断時に元の解像度へ自動復元します）。
- macOS と Windows 双方で入力メソッドの変換候補ウィンドウの位置ずれを修正：リモート操作中に日本語や中国語などを入力する際、マルチディスプレイや単一ウィンドウモードを含め変換候補が現在のカーソル付近へ正確に追従し、ウィンドウサイズ変更後の飛びや画面のちらつきを防ぎます。
- Windows での双方向テキストコピー＆ペーストの安定性を向上：macOS と Windows 間のショートカット処理およびクリップボード読み書きを改善し、スタートメニューの誤起動や貼り付け漏れを防止しました。長文テキストも反映完了を待ってから貼り付けるため、古い内容が入る現象を抑えます。
- Windows の被操作側フローティング状態カプセルの表示と切れを修正：展開アニメーションが最後まで滑らかに完了して途中で切れなくなり、長距離ドラッグの反応も改善しました。接続先の所有者名が空の場合はデバイス名へフォールバックし、不要な区切り点を非表示にします。
- 空間キャンバスの中継ノード接続線が途切れる不具合を修正：中継ノードの幅計算を補正し、接続線の端点がカード枠に隙間なく正確に接するようにしました。

## 0.2.49

### 中文
- 修复 macOS 端应用内自动更新失败的问题：重新打包签名后的 macOS 更新清单现已正确写入新版完整签名并在发布前严格校验，从旧版本（如 0.2.47、0.2.48）可直接通过应用内一键升级，无需手动下载安装包。
- 完善桌面端更新与运行日志记录：应用运行及更新过程中的异常信息将自动写入本地轮转日志文件（超过 4 MB 自动归档），便于在更新失败或网络异常时快速定位原因。

### English
- Fixed in-app auto-update failures on macOS: repacked and re-signed macOS update manifests now include a valid v2 signature verified prior to release, allowing earlier versions (such as 0.2.47 and 0.2.48) to upgrade directly inside the app without downloading the installer manually.
- Added rotating local log files for desktop diagnostics: runtime and update error details are now persisted automatically to a per-user log file (rotating at 4 MB), making update or network issues easy to inspect when launched without a terminal.

### 日本語
- macOS 版のアプリ内自動アップデートが失敗する不具合を修正：再署名・再パッケージ後の macOS 更新マニフェストに新しい署名を正しく出力しリリース前に厳格検証するようになり、旧バージョン（0.2.47 や 0.2.48 など）からインストーラーを手動ダウンロードせずアプリ内で直接アップグレードできるようになりました。
- デスクトップ版のローカルログ記録を追加：アプリ実行時およびアップデート時のエラー詳細をユーザーごとのローテーション対応ログファイル（4 MB 超過で自動アーカイブ）へ保存するようにし、不具合発生時の原因調査を容易にしました。

## 0.2.48

### 中文
- 大幅提升 macOS 与 Windows 远程桌面的流畅度与画面稳定性：优化 Wi-Fi、手机热点及直连通道下的码率调节与编码呈现流程，显著减少拖动窗口与播放视频时的拖影、卡顿与帧率波动。
- 显著降低 macOS 端后台挂机与持续远控时的资源占用：窗口最小化、隐藏或被遮挡时自动暂停无效界面刷新，并收敛空载唤醒频率，消除长时间运行后的高 CPU 占用与内存增长，同时移除多余的网络提示卡片。
- 解决 Windows 双光标与 macOS 光标意外消失问题：准确区分系统自动隐藏与画面内自绘光标，修复在输入框打字后移出鼠标导致光标在画布内消失的情况，保持单一光标清晰跟手。
- 新增复制粘贴传输进度提示并修复悬浮状态胶囊拖动：本地复制图片、大文本或文件并在被控端粘贴时，控制端传输条与被控端悬浮状态胶囊同步显示实时进度并在完成后自动收起；被控端悬浮胶囊在展开与折叠状态下均可直接拖动停靠。
- 修复 macOS 播放 HDR 视频时画面发白的问题：自动识别高动态范围画面并柔和压缩过亮高光，消除天空与亮部过曝，同时保持普通界面与文字的原有亮度。

### English
- Significantly improved remote desktop smoothness and frame stability on macOS and Windows: refined bitrate adaptation, encoding, and presentation over Wi-Fi, mobile hotspots, and direct links to reduce smearing, stutter, and frame-rate drops when dragging windows or watching video.
- Substantially reduced macOS CPU and memory usage while idling in the background or controlling remotely: pauses redundant UI refreshes when windows are minimized, hidden, or occluded, trims idle wakeups to prevent sustained high resource usage, and removes the unnecessary network banner card.
- Fixed Windows double-cursor artifacts and unexpected cursor disappearance on macOS: distinguishes system typing auto-hide from application-drawn cursors so the pointer stays visible after typing and moving away from input fields, keeping a single responsive cursor on screen.
- Added copy-and-paste transfer progress indicators and fixed floating status pill dragging: pasting images, large text, or local files onto a remote device now shows live progress on both the viewer transfer strip and the host status pill (auto-dismissing after completion), and the host pill can be dragged and docked freely when expanded or collapsed.
- Fixed washed-out highlights when playing HDR video on macOS: detects active high-dynamic-range output and gently compresses bright highlights so skies retain detail without clipping to white, while preserving the original brightness of standard UI and text.

### 日本語
- macOS および Windows 向けリモートデスクトップの滑らかさと映像の安定性を大幅に向上：Wi-Fi、モバイルホットスポット、直接接続におけるビットレート調整・エンコード・描画を最適化し、ウィンドウ移動や動画再生時の残像・カクつき・フレームレート低下を抑えました。
- macOS でバックグラウンド待機中や長時間操作時のリソース消費を大幅に低減：ウィンドウの最小化・非表示・背面配置時に不要な画面更新を停止し、待機時の復帰回数を抑えることで高 CPU 使用率とメモリ増加を防ぎ、不要なネットワーク案内カードも削除しました。
- Windows の二重カーソルおよび macOS でカーソルが突然消える不具合を修正：文字入力時の自動非表示とアプリ側で描画されるカーソルを正確に区別し、入力欄からマウスを動かしたあともカーソルが消えず、常に単一カーソルで滑らかに追従するようにしました。
- コピー＆ペースト時の転送進捗表示を追加し、フローティング状態カプセルのドラッグを修正：画像・長文テキスト・ローカルファイルをリモート先へ貼り付ける際、操作側の転送バーと被操作側の状態カプセルの両方にリアルタイムの進捗を表示し完了後に自動で閉じます。また、状態カプセルは展開時・折りたたみ時のどちらでもドラッグして端へ配置できるようになりました。
- macOS で HDR 動画再生時に映像が白飛びする問題を修正：高ダイナミックレンジ表示を自動検出し、強すぎるハイライトを滑らかに圧縮することで空などの白飛びを抑えつつ、通常の画面や文字の明るさを保ちます。

## 0.2.47

### 中文
- 优化全局代理、虚拟网卡与手机热点下的远程连接稳定性：无需手动修改代理设置，即可自动绕过代理优先建立直连，并在网络短暂抖动时保持画面清晰流畅、低延迟不中断。
- 修复远程画面内鼠标光标隐身消失的问题：在 macOS 与 Windows 上远控桌面或单个应用时，打字、切窗或重连后光标保持持续可见，不再意外隐藏。
- 修复远程桌面中文输入法异常：解决 macOS 端候选框漂移到屏幕左上角或卡住不动，以及在单应用模式下的浏览器中输入中文时偶发吞字的问题。

### English
- Improved remote connection stability under system-wide proxies, virtual network interfaces, and mobile hotspots: automatically bypasses the proxy to prefer direct connections without manual proxy tweaks, keeping video crisp, smooth, and low-latency through brief network fluctuations.
- Fixed an issue where the mouse cursor disappeared inside remote desktop sessions: when controlling a desktop or single app on macOS and Windows, the cursor now remains visible after typing, switching windows, or reconnecting instead of hiding unexpectedly.
- Fixed Chinese input method issues during remote desktop sessions: resolved cases where the candidate window jumped to the top-left corner or froze on macOS, as well as dropped Chinese characters when typing in browsers under single-app mode.

### 日本語
- システム全体のプロキシ、仮想ネットワーク、モバイルホットスポット環境でのリモート接続の安定性を向上：プロキシ設定を手動で変更せずに自動で迂回して直接接続を優先し、一時的な回線の揺らぎでも映像を鮮明・滑らかかつ低遅延に保ちます。
- リモート画面内でマウスカーソルが見えなくなる不具合を修正：macOS および Windows でデスクトップや単一アプリを操作中、文字入力・ウィンドウ切替・再接続のあとでもカーソルが意図せず消えず常に表示されるようになりました。
- リモートデスクトップでの中国語入力の不具合を修正：macOS で変換候補ウィンドウが画面左上に飛んだり固まったりする問題と、単一アプリモードのブラウザで中国語を入力した際に文字が欠ける問題を解消しました。

## 0.2.46

### 中文
- 大幅降低远程桌面画面与操作延迟，并提升弱网及中转连接下的流畅度：精简端到端画面传输与缓冲排队链路，在网络波动、丢包或走中转通道时自动平滑调节清晰度与帧率，显著减少卡顿与画面拖滞。
- 提升 macOS 与 Windows 远程桌面的画面与文字清晰度：支持按实际屏幕像素精准对齐呈现，并引入自适应锐化增强，让细小文字、代码和界面边缘更清晰锐利，同时降低持续远控时的内存占用。
- 全面优化远程鼠标、键盘与光标跟随体验：消除拖动窗口、选中文本、滚轮滚动及组合键操作中的偶发断触、卡键与双击错乱，统一单光标丝滑跟手显示，不再出现双重残影光标。
- 优化远程桌面系统声音的清晰度与连续性：消除声音发闷、刺耳爆音与网络抖动引发的短促断音，提升 macOS 与 Windows 跨端采集与播放时的音画同步稳定度。
- 升级网页端与官网使用体验：为网页端「全部局域网」引入与桌面端一致的空间画布视图，消除页面刷新与登录登出时的白屏闪烁，并细化弹窗遮罩、账号菜单、退出确认、语言切换及窄屏排版等微交互细节。

### English
- Significantly reduced remote desktop video and control latency while improving smoothness over weak or relayed connections: streamlined end-to-end delivery and buffering so quality and frame rate adapt smoothly during packet loss, congestion, or relay hops with far less stutter and lag.
- Improved screen and text sharpness in macOS and Windows remote desktop sessions: added crisp pixel-aligned presentation and adaptive detail sharpening so fine text, code, and interface edges stay clear while using less memory during long sessions.
- Refined remote mouse, keyboard, and cursor responsiveness: eliminated intermittent dropped drags, stuck modifier keys, scroll hiccups, and double-click misfires, while unifying pointer rendering into a single responsive cursor without double-cursor artifacts.
- Improved remote desktop audio clarity and continuity: removed harshness, crackling pops, and brief dropouts caused by network jitter, improving audio playback stability across macOS and Windows.
- Upgraded the Web app and website experience: brought the spatial network canvas from desktop to the Web All Networks view, eliminated white flashes during refresh and sign-in/sign-out transitions, and refined modal backdrops, account menus, sign-out confirmation, language switchers, and narrow-screen layouts.

### 日本語
- リモートデスクトップの映像と操作の遅延を大幅に低減し、不安定な回線や中継経由での滑らかさを向上：送受信とバッファ処理を簡素化し、パケット損失や混雑・中継接続時にも画質とフレームレートを滑らかに自動調整して引っかかりや遅れを抑えました。
- macOS および Windows 向けリモートデスクトップの映像と文字の視認性を向上：画面ピクセルに合わせた精細な描画と適応型シャープ処理を取り入れ、小さな文字やコード・UI の輪郭をくっきり表示しつつ長時間の遠隔操作時のメモリ消費も抑えました。
- リモート操作時のマウス・キーボード・カーソル追従を全面改善：ドラッグ途切れ、修飾キーの引っかかり、スクロールやダブルクリックの誤動作を解消し、二重表示のない滑らかで一体感のある単一カーソルへ統一しました。
- リモートデスクトップ音声の明瞭さと連続性を改善：耳障りなノイズや音割れ、通信揺らぎによる細かな音切れを抑え、macOS と Windows 間の音声再生の安定性を高めました。
- Web アプリと公式サイトの操作体験を刷新：デスクトップ版と同等の空間キャンバス表示を Web の「すべて」ビューへ導入し、再読み込みやサインイン・ログアウト時の白画面ちらつきを解消しました。あわせてダイアログ背景、アカウントメニュー、ログアウト確認、言語切替、狭い画面のレイアウトなど細部の操作感も整えました。

## 0.2.45

### 中文
- 全面升级 Web 登录体验并支持 GitHub 账号授权登录：新增全屏沉浸式毛玻璃登录页与晴空雪峰背景，全面复用 Deneb 官方主题配色与聚焦样式，新增邮箱域名拼写纠错与验证码折合信封动效，并修复窄屏邀请页按钮拉伸变形的问题。
- 桌面端与 Web 端统一精简重构用户菜单：顶部展示个人信息，中间提供个人资料与设置入口，下方以单行三图标段控快速切换浅色、深色与跟随系统，底部仅保留单行退出登录；同时清理桌面端多余的本机设备块、退出下拉箭头与双退出项，清空 Web 端窄屏侧边栏冗余堆砌与底部分隔线，并将注销账号等低频危险操作收拢至设置深层。
- 彻底修复弹窗与浮卡点击空白处意外关闭的问题：为桌面客户端全部居中模态弹窗、用户菜单、邀请浮卡与检查器卡片补齐指针隔离，并统一桌面端与 Web 端居中模态弹窗仅由关闭按钮、取消或 Esc 键关闭；同时将 Web 端顶部占宽版本提醒统一改为数秒自动消失的轻量提示。
- 修复 macOS 内核模式下本机无法 ping 或访问自身 Deneb 地址的问题：建立连接后自动将本机主机路由指向回环接口以对齐 Linux 与 Windows 行为，并纳入严格的私网撤销校验与残留路由清理保护。

### English
- Redesigned the Web sign-in experience with GitHub OAuth support: introduced a full-bleed frosted-glass sign-in page on Deneb's native theme tokens with email domain typo suggestions and a folding-envelope code step, and fixed the stretched button layout on narrow invite pages.
- Unified and simplified the user menu across desktop and Web: a compact header, Profile and Settings actions, a single-row three-icon theme switch (light, dark, system), and a single Sign Out row; removed redundant local-device blocks, nested quit dropdowns, duplicate quit actions, extraneous shortcut badges, mobile drawer clutter, and hard dividers while moving destructive account deletion deep into Settings.
- Fixed modal dialogs and floating cards closing unexpectedly when clicking blank space: isolated pointer hit-testing on all centered modals, menus, invite cards, and inspectors on desktop, unified centered modals across desktop and Web to close only via explicit Close/Cancel/Escape actions, and replaced the persistent Web upgrade banner with a unified auto-dismissing toast.
- Fixed macOS kernel mode failing to ping or reach the machine's own Deneb IP address: host traffic to the local Deneb address now routes through the loopback interface to match Linux and Windows, with strict private-range undo validation and stale-route cleanup.

### 日本語
- Web のサインイン画面を刷新し GitHub OAuth ログインに対応：Deneb 公式テーマトークンを用いた全面すりガラスのサインイン画面へ刷新し、メールアドレスの入力ミス補正や封筒アニメーション付き確認コード入力を追加するとともに、狭い画面の招待ページでボタンが引き伸ばされる不具合を修正しました。
- デスクトップ版と Web 版のユーザーメニューを統一・簡素化：アカウント情報、プロフィールと設定、1 行でライト／ダーク／システムを切り替えられる 3 アイコンの外観切替、単一のログアウト項目に整理しました。重複していたこの端末ブロック、終了の折りたたみ矢印、二重の終了項目、余分なショートカット表示、モバイルドロワーの過密な設定領域と区切り線を撤去し、アカウント削除を設定の深い階層へ集約しました。
- ダイアログや浮遊カードの余白クリックで意図せず閉じてしまう不具合を解消：デスクトップ版のすべての中央モーダル、ユーザーメニュー、招待カード、インスペクターのポインター貫通を遮断し、デスクトップ版・Web 版ともに中央モーダルは閉じるボタン・キャンセル・Esc キーのみで閉じるよう統一しました。また、Web 上部の常駐アップデート帯を数秒で自動消去される統一トーストへ置き換えました。
- macOS カーネルモードで自端末の Deneb IP への ping や接続が失敗する不具合を修正：自端末宛てのホスト経路をループバックインターフェースへ切り替えて Linux／Windows と動作を揃え、厳格なプライベート範囲の取り消し検証と残留経路の自動クリーンアップを追加しました。

## 0.2.44

### 中文
- 修复从画布拖入底部托盘时抓握边缘导致图标偏离指针的问题：按下时自动记录真实抓握位置，设备和中转站在向图标折叠过程中平滑收敛到指针正下方，托盘判定区与拖拽下界同步按指针位置对齐，在托盘左右两端与底沿移动全程紧贴跟手，松手也从指针位置无缝起飞落槽。
- 彻底消除画布拖拽的起手卡顿与拖行掉帧：拖拽浮层切换为纯合成层平移并合并单帧重复计算，隐藏原卡片在拖拽期间零重排，同时移除拖拽热路径中每像素触发全界面无关区域刷新的多余重绘。
- 优化靠近托盘的折叠连续性与首帧视觉细节：采用宽稳定的二维距离场消除接近托盘边缘时的突然跳缩，让卡片底壳与文字同步显隐、杜绝无字空壳，并修复托盘提示首次展开时的短暂左侧空洞与蓝色虚线放置槽首帧偏淡的问题。

### English
- Fixed folded icons drifting away from the pointer when dragging devices or relays into the bottom tray from an edge or hardware icon: Deneb now tracks the exact press grab point and converges the collapsing icon directly under the pointer, aligns tray hit-testing and lower drag bounds to the pointer across the full tray width and bottom edge, and launches the landing flight seamlessly from the pointer location.
- Eliminated drag-start hitching and frame drops during canvas drags: drag overlays now move via pure composited transforms with single-pass per-frame evaluation, hidden origin cards skip redundant layout work while dragged, and per-pixel broadcasts to unrelated overlay regions are removed from the drag hot path.
- Refined tray-approach folding continuity and first-frame polish: a width-stable 2D distance field removes sudden fold cliffs at the tray border, card shells and text fade in lockstep without blank frames, and first-frame prompt gaps and faint dashed landing slots are eliminated.

### 日本語
- キャンバスから下部トレイへドラッグする際、カードの端やアイコンを掴むと縮小後にポインターからズレる不具合を修正：押下時の掴み位置を記憶し、端末・中継サーバーともにアイコンへ収束する過程でポインター真下へ滑らかに集約します。トレイの判定領域とドラッグ下限もポインター基準で揃え、トレイ左右端や下端まで追従し、離した際もその位置から違和感なくスロットへ着地します。
- ドラッグ開始時の引っかかりと移動中のフレーム落ちを解消：ドラッグ浮遊レイヤーをレイアウト再計算なしの合成移動と単一評価へ切り替え、隠れた元カードの再計算およびドラッグ中の無関係な領域への毎ピクセル再描画を排除しました。
- トレイ接近時の収束の滑らかさと初動表示を改善：幅変動に左右されない 2D 距離場により境界での急激な段差をなくし、カード枠と文字を同期させて空カードを防ぎ、トレイ案内展開直後の空白や青い破線スロット初動の薄さも解消しました。

## 0.2.43

### 中文
- 修复从画布拖回底部托盘时的层级遮挡与视觉闪烁：拖拽中的设备与中转站始终显示在底部托盘与提示条上方，靠近平滑收拢为图标，进入放置区时图标全程清晰不消失，同时托盘高亮并展开蓝色圆角虚线放置槽、松手平滑飞入落槽，且不再影响画布上其他设备的副标题显示。
- 优化底部托盘的宽窄收敛动效：提示切换与松手落槽期间托盘保持水平严格居中、宽度单调平滑收拢，消除右侧加号裁切、左右白边空洞以及松手反向弹宽回晃等问题。
- 改进从底部托盘拖出设备与中转站的跟手性与收尾可靠性：拖拽过程紧贴指针零滞后跟随，卡片底壳与文字同步自然显现（消除无字白壳），空槽即时收拢且松手不二次弹宽，彻底阻断松手后残留画布悬浮图标或槽位发灰卡死的异常，并修复鼠标离开托盘点击右侧详情按钮时偶发无响应的问题。

### English
- Fixed layering and visual glitches when dragging devices or relays from the canvas back to the bottom tray: the dragged item now always stays above both the tray and bottom toasts, folds smoothly into its icon without fading out over the drop zone, highlights the tray with a rounded blue dashed drop slot, flies smoothly into place on release, and no longer disturbs subtitles on resting canvas cards.
- Refined bottom tray width and centering transitions: the tray stays strictly centered and shrinks monotonically during prompt changes and drop settling, eliminating clipped add buttons, empty side gaps, and reverse-width bounce on release.
- Improved responsiveness and teardown when dragging devices or relays out of the bottom tray: dragged items follow the pointer with zero lag, card shells and labels appear together without flashing a blank card, vacated tray slots collapse cleanly without re-expanding on drop, lingering floating icons and stuck gray slots are eliminated, and clicking detail card buttons right after leaving the tray no longer gets swallowed.

### 日本語
- キャンバスから下部トレイへ端末や中継サーバーを戻す際の重なり順とちらつきを修正：ドラッグ中の項目が常にトレイや下部トーストの前面に表示され、近づくにつれてアイコンへ滑らかに収束します。ドロップ領域でもアイコンが消えず、青い破線の受け入れスロットが開いて離すと滑らかに収まり、キャンバス上の他の端末のサブタイトルにも影響しません。
- 下部トレイの幅変化と中央揃えのアニメーションを改善：案内表示の切替やドロップ収束中も常に中央を保ったまま単調かつ滑らかに収縮し、右端の「+」ボタンの見切れや左右の余白崩れ、離した瞬間の逆膨張と揺れ戻しを解消しました。
- 下部トレイから端末や中継サーバーを引き出す際の追従性と終了処理を強化：ポインターへ遅延なく追従し、カード枠と文字が同時に自然表示されて真っ白な空カードが出なくなりました。空きスロットも即座に閉じてドロップ時の再膨張や浮遊アイコンの残留・スロットのグレー固着を防ぎ、トレイから離れた直後に右側詳細カードのボタンをクリックしても反応が抜けないよう修正しました。

## 0.2.42

### 中文
- 优化邀请朋友加入局域网的完整链路：对方在浏览器点击邀请链接加入后，名下已有单台电脑会自动接入局域网，多台电脑可在邀请页直接选择要接入的设备；新用户随后安装并首次登录客户端时，首台电脑也会自动加入受邀局域网，不再停留在成员已进但设备未入网的状态。
- 改进「邀请朋友」弹窗的复制交互：打开弹窗与点击「重新生成」时不再自动复制或误弹顶部提示，点击「复制网址」后直接在按钮本身切换为带对勾的「已复制」提示（浅色与深色模式均保持高对比度），片刻后自动恢复。
- 修复从托盘拖放中转站后切换局域网时画布残留悬浮图标、拖拽被打断导致切页卡住以及画布缩放下的落点偏差问题，同时修复左侧边栏多个局域网开关粘连不消失与「全部局域网」画布分区持续变灰的显示异常。

### English
- Streamlined joining a network via invite link: when a friend accepts an invitation in a browser, their sole computer joins the network automatically, users with multiple computers can pick which device to add right on the invite card, and first-time users automatically bring their first computer into the invited network upon signing in to the desktop app.
- Refined copying in the Invite Friends dialog: opening the dialog or regenerating a link no longer auto-copies or flashes a top toast; clicking Copy Link shows an inline checkmark "Copied" state directly on the button (with accessible contrast in both light and dark themes) before resetting automatically.
- Fixed a lingering floating relay icon and stuck canvas switching after tray relay drags across networks, corrected tray-to-canvas drop coordinates under canvas zoom, and fixed sticky sidebar pause switches as well as dimmed regions getting stuck in the All Networks view.

### 日本語
- 招待リンクからの参加体験を全面改善：ブラウザで招待を承諾した際、端末が 1 台のユーザーは自動でネットワークへ参加し、複数台所有している場合は招待ページ上で参加させるパソコンを直接選択できるようになりました。新規ユーザーもアプリをインストールして初回サインインすると、最初のパソコンが招待先のネットワークへ自動的に参加します。
- 「友だちを招待」ダイアログのコピー操作を改善：ダイアログを開いた直後やリンク再生成時に自動でコピーされたり上部トーストが出たりしないようにし、「リンクをコピー」をクリックした際にボタン自体がチェックマーク付きの「コピーしました」表示へ切り替わるようにしました（ライト・ダーク双方で視認性を確保）。
- トレイから中継サーバーをドラッグした後に別ネットワークへ切り替えると浮遊アイコンが残ったり画面切替が止まったりする不具合とズーム時のドロップ座標ズレを修正し、サイドバーのスイッチが複数残る問題および「すべて」表示で領域が薄暗いまま固まる不具合も解消しました。

## 0.2.41

### 中文
- 彻底修复 Windows 远程桌面声音毛刺、异响与断续问题：修复 Opus 丢包或乱序时未同步推进采样位置导致的双倍补帧叠音缺陷，放宽乱序等待窗口以消除 Windows 480 帧声卡回调触发的零毫秒误跳包，将 Opus 音频升级为 10ms / 128 kbps 恒定码率高质量编码（自动兼容旧版协议），并延长静音挂起保持至 480ms、取消普通短静音恢复时的编解码器重置及启动误中断。
- 补全 Windows 远程桌面应用识别与全部应用图标：纳入已最小化至任务栏的应用窗口并在单窗远控时自动恢复置前，解包现代应用托管宿主以识别真实子进程并排除挂起空壳，保留跨虚拟桌面及提权窗口并以程序版本信息显示友好名称；同时实现覆盖传统程序、现代应用清单高清素材与窗口类图标的 48×48 透明图标提取与缓存。

### English
- Eliminated Windows remote desktop audio crackling, glitches, and stutter: fixed double PLC insertion caused by not advancing the sample clock after native Opus concealment, extended reorder buffering so 480-frame Windows WASAPI pulls no longer skip out-of-order packets at 0 ms, upgraded Opus audio to 10 ms / 128 kbps CBR general-audio encoding (backward-compatible with legacy peers), extended silence hold to 480 ms, stopped resetting Opus on ordinary silence resumes, and filtered spurious WASAPI startup discontinuity flags.
- Completed Windows remote app discovery and added full app icons: included minimized taskbar windows with automatic restore-and-focus when entering single-app control, unwrapped hosted UWP/MSIX frames to expose real child apps while filtering suspended ghost shells, retained virtual-desktop and elevated windows with friendly PE/manifest display names, and added cached 48x48 transparent PNG icon extraction across Win32, UWP assets, and window/class fallbacks.

### 日本語
- Windows リモートデスクトップの音声ノイズ・途切れ・異音を抜本修正：Opus のパケット損失・順序乱れ時にサンプル位置を進めず二重 PLC が発生する不具合を解消し、Windows の 480 フレーム音声コールバックで 0 ms 即スキップする順序待機閾値を拡張、Opus 音声を 10 ms / 128 kbps 固定ビットレート高音質設定へ刷新（旧版互換維持）しました。さらに無音保持時間を 480 ms へ延長し、通常無音復帰時のコーデックリセットおよび WASAPI 起動時の誤不連続検知を抑止しました。
- Windows のアプリ一覧認識とアプリアイコン表示を全面強化：タスクバーへ最小化されたウィンドウも対象に含め単一アプリ操作時に自動復元・前面表示するよう改善し、UWP/MSIX ホスト枠を展開して実プロセスを抽出（休止ゴースト枠を除外）、他仮想デスクトップや管理者権限ウィンドウも PE／マニフェスト由来の正式名称で保持しました。あわせて Win32・UWP 素材・ウィンドウアイコンを網羅する 48×48 透過 PNG アイコン抽出とキャッシュを実装しました。

## 0.2.40

### 中文
- 修复控制 Windows 时出现双鼠标与原指针不隐藏的问题：统一控制端原生指针与界面光标状态、修复窗口初始化晚到导致原生指针未生效的缺陷，并修正高缩放比例屏幕下的坐标换算与误判。
- 修复拖拽、缩放窗口与选区时鼠标指针形态错乱或闪烁退回箭头的问题：补全 macOS 与 Windows 控制端拖拽全过程的原生光标拦截，修正快速光标通道的指针名称映射与缓存切换竞态，并增强 Windows 标准指针识别。
- 彻底解决长按拖拽窗口松手后仍然粘连不释放的问题：新增跨弹窗/边界释放保底、系统真实按键状态实时自愈、发送队列严格保序以及 Windows 独立释放注入与悬停自动脱钩兜底。
- 显著精简各平台安装包与内置二进制体积：在不影响远控编解码与网络数据面性能的前提下精简非热路径代码编译体积，并为 Windows 安装包启用 32 MB 固实字典跨二进制去重。

### English
- Fixed double cursors and unhidden local pointers when controlling Windows: unified native and UI cursor state, fixed late window-handle attachment so native cursors always activate, and corrected high-DPI coordinate round-trips to stop false ghost cursors.
- Fixed wrong cursor shapes and arrow flicker during drags, window resizing, and text selection: added full press/drag/release cursor overrides on macOS and Windows viewers, fixed fast-cursor kind mapping and cache races, and improved Windows standard cursor matching.
- Eliminated sticky drags after releasing a dragged Windows window: retained releases across overlays and focus edges, added live OS button-state self-healing, serialized pointer queues, and split Windows move/release injection with automatic hover unsticking.
- Reduced installer and binary sizes across platforms without touching hot media or networking paths by trimming redundant cold-package inlining and enabling a 32 MiB solid LZMA dictionary for cross-binary deduplication in the Windows installer.

### 日本語
- Windows 操作時にカーソルが二重表示されたり元のポインタが隠れない不具合を修正：ネイティブカーソルと画面側カーソル状態の統一、ウィンドウ初期化遅延による未適用バグの解消、高 DPI 画面での座標換算のズレを修正しました。
- ドラッグ・ウィンドウリサイズ・テキスト選択時にカーソル形状が崩れたり矢印へ戻る不具合を修正：macOS・Windows 双方でドラッグ全工程のカーソル制御を補完し、高速カーソル経路の種別変換とキャッシュ競合を解消、Windows 標準カーソル認識を強化しました。
- ウィンドウを長押しドラッグして離した後も吸着したまま解除されない不具合を根本解消：オーバーレイや境界越え時の解放保護、OS 実ボタン状態による自動復旧、送信順序の厳格化、および Windows 側の分離注入とホバー時の自動解除を追加しました。
- 映像・音声や通信の高速処理に影響を与えず、非ホットパスのインライン展開を抑制するとともに Windows インストーラーに 32 MiB ソリッド辞書を適用し、配布パッケージ容量を大幅に削減しました。

## 0.2.39

### 中文
- 重构 macOS 远程画面呈递链路为双缓冲零排队低延迟直出，并引入真实上屏耗时观测，消除 WindowServer 隐形多帧排队，将 60Hz/高刷上屏延迟压至单帧周期以内。
- 升级 5G Wi-Fi 与局域网拥塞控制：新增 85 ms 级逐包单向延迟（OWD）上升斜率提前刹车，收敛无线突发控频至 1.25×，放开 4K 降速底线至 4–8 Mbps（保留千兆有线高码率上限），并引入无线运动期 ~80% 码率防堆积与停手 60/135 ms 两段低 QP 清晰补帧，HEVC 4:4:4 严格仅限有线原画模式。
- 远程桌面音频全面升级为跨端低延迟 Opus（~64–128 kbps，较裸 PCM 压缩约 15–30 倍），并实现接收端严格按序解码、原生 Opus PLC 丢包隐藏及与旧版本客户端的自动兼容协商，根治 5G Wi-Fi 音频刺啦声。
- 收紧 macOS 屏幕采集缓冲深度与无线/拖拽期上游发送背压，并将拖拽输入升级为匹配远端刷新率与网络拥塞状态的自适应节流（停手必补发最终坐标），显著提升跟手感。

### English
- Rebuilt macOS Metal presentation around double-buffered zero-queue scanout with real `MTLDrawable.addPresentedHandler:` latency telemetry, eliminating hidden WindowServer multi-frame queuing and capping display presentation to <= 1 VSync.
- Upgraded LAN and 5G Wi-Fi congestion control with ~85 ms packet-group OWD slope early braking, 1.25x wireless burst pacing, an unlocked 4–8 Mbps 4K floor while preserving full Gigabit ceilings, ~80% wireless motion bitrate with 60/135 ms two-stage low-QP text settle frames, and wired-only Original-mode HEVC 4:4:4 gating.
- Switched remote desktop audio from raw PCM to cross-platform low-delay Opus (~64–128 kbps, 15–30x lower bandwidth) with strict sequence-ordered decoding, native Opus PLC, and automatic legacy PCM fallback negotiation to eliminate 5G Wi-Fi audio crackling.
- Tightened macOS ScreenCaptureKit queue depth and wireless/drag upstream backpressure, and replaced fixed 285 Hz drag flooding with refresh-rate and congestion-aware adaptive drag pacing that always flushes the final pointer coordinate.

### 日本語
- macOS の Metal 画面表示をダブルバッファ・ゼロキュー低遅延方式へ刷新し、`MTLDrawable.addPresentedHandler:` による実表示遅延計測を導入して WindowServer の多フレーム滞留を解消、表示遅延を 1 VSync 以内に抑えました。
- 5G Wi-Fi / LAN の輻輳制御を強化：約 85 ms のパケット群 OWD 傾きによる事前ブレーキ、無線バースト制御の 1.25 倍収束、ギガビット上限を維持した 4K 下限 4–8 Mbps 解放、無線移動時の約 80% レート制御と停止後 60/135 ms の 2 段階低 QP 高精細補完、有線＋原画限定の HEVC 4:4:4 制御を実装しました。
- リモートデスクトップ音声をクロスプラットフォーム低遅延 Opus（約 64–128 kbps、帯域 15–30 分の 1）へ刷新し、順序厳守デコード・ネイティブ Opus PLC・旧版との自動互換ネゴシエーションにより 5G Wi-Fi でのノイズを根本解消しました。
- macOS 画面キャプチャのキュー深度と無線・ドラッグ時の上流バックプレッシャを引き締め、ドラッグ入力を接続先リフレッシュレートと回線状況に応じた適応型ペーシング（終了時最終座標の確実送信付き）へ改善しました。

## 0.2.38

### 中文
- 修复 Windows 远程桌面连接后黑屏 0 fps 的硬件编解码事件常量错位问题，并修正点击「仍要尝试」后重复弹出未开启拦截页的交互缺陷。
- 修复控制面与引擎在设备开启远程桌面后的能力位推送延迟，使 Windows 与 macOS 启动或切换远程桌面开关后，对端设备可即时刷新为可连状态。
- 深度治理 5G Wi-Fi 与 macOS AWDL 干扰下的远程操控延迟、周期卡顿与音频刺啦声：解除 Wi-Fi 控频 300 Mbps 死锁并区分队列拥塞与 AWDL 跳频，引入无线安全发送上限记忆、macOS 收发双端 AWDL 短期自动协同租约、抖动期音频时间分集冗余重发与自适应抗抖动缓冲。

### English
- Fixed the Media Foundation async event constant mismatch that caused Windows remote desktop sessions to stall at 0 fps black screen, and fixed clicking "Try anyway" from showing a second "not enabled" gate.
- Fixed delayed peer visibility when a device enables remote desktop by ensuring same-version runtime capability pushes are delivered immediately (with stateless Login cap refresh fallback for older control servers).
- Eliminated 5G Wi-Fi and macOS AWDL lag spikes, periodic freezes, and audio crackling: removed the 300 Mbps pacing lock and separated Wi-Fi bufferbloat from AWDL hops, added learned wireless pacing caps, coordinated dual-side macOS temporary AWDL leases during active LAN sessions, and added time-diverse audio redundancy plus an adaptive jitter cushion.

### 日本語
- Windows リモートデスクトップ接続時に 0 fps の黒画面で停止する Media Foundation 非同期イベント定数のずれを修正し、「そのまま試す」をクリックした際に未有効の警告が二重表示される不具合を解消しました。
- リモートデスクトップ有効化時の状態反映遅延を修正し、同一バージョンのランタイム機能更新を即時配信するとともに、旧制御サーバー向けにも状態同期を補完しました。
- 5G Wi-Fi および macOS AWDL 干渉による操作遅延・周期的なカクつき・音声ノイズを抜本改善：300 Mbps 固定ロックの解除とバッファ膨張・AWDL 跳躍の切り分け、無線向け送信上限学習、LAN セッション中の macOS 双方向 AWDL 短期自動リース協調、ならびにジッタ時の音声時間ダイバーシティ冗長送信と適応型ジッタバッファを追加しました。

## 0.2.37

### 中文
- 彻底重构远程桌面音频全链路，根治开启声音后的刺啦声、断续与重连无声：采用独立低延迟实时音频通路与统一 48kHz 立体声 5ms 音频帧，接入 macOS 与 Windows 原生低延迟播放和抗混叠重采样，修复 Windows 音频格式对齐与多声道削波，并在偶发丢包、时钟漂移、切换输出设备及自动重连时保持波形平滑连续。
- 系统治理局域网与 5G Wi-Fi 下的远程操控延迟与不跟手：将点击、键盘与输入法统一至单通道有序异步路径，根除切路反序卡键、拖拽松手弹回与周期心跳阻塞鼠标发送的问题，并修正 macOS 与 Windows 的滚轮方向力度以及双指缩放方向与尾部滞留。
- 强化远程桌面视频编解码与网络传输自愈能力：消除编码器回退重建风暴、高刷屏超编与大屏回退断连，完善 Windows 硬件编解码事件状态机与断链代次隔离，升级直连大包黑洞快速缩包、双向隧道确认与长时直连代理保活。

### English
- Overhauled the end-to-end remote desktop audio pipeline to eliminate crackling, stuttering, and silence after reconnects: moved audio onto a dedicated low-latency real-time path with uniform 48kHz stereo 5ms packets, native macOS and Windows low-latency playback, band-limited anti-aliased resampling, exact Windows audio format layout alignment, headroom-safe multichannel downmixing, and smooth packet-loss concealment across drift, device switches, and auto-reconnects.
- Reduced remote desktop input latency and sluggishness over LAN and 5G Wi-Fi: unified discrete mouse clicks, keystrokes, and IME commits on a single ordered asynchronous channel to eliminate stuck keys across path changes, drag-release snapback, and ping stalls on the mouse pump, while fixing macOS/Windows scroll direction and linearity plus pinch-to-zoom direction and tail flush.
- Hardened remote desktop video codec and transport recovery: eliminated encoder fallback rebuild storms, high-refresh overshooting, and oversized uncompressed fallback disconnects; upgraded Windows hardware codec event handling and generation-isolated recovery; and added completed-frame PMTU blackhole shrinking, bidirectional tunnel confirmation, and session-scoped local proxy keepalive.

### 日本語
- リモートデスクトップの音声経路を全面刷新し、音声オン時のノイズ・音切れ・再接続後の無音を根治：独立した低遅延リアルタイム音声経路と統一 48kHz ステレオ 5ms パケットへ移行し、macOS・Windows のネイティブ低遅延再生と帯域制限リサンプリングを導入するとともに、Windows 音声形式のレイアウト整合・多チャンネル歪み防止・パケット欠損補間・クロックドリフト補正・出力切替および再接続時の連続再生を実現しました。
- LAN および 5G Wi-Fi 環境での操作遅延と追従性の悪化を抜本改善：クリック・キーボード・IME 入力を単一の順序保証非同期チャネルへ統合して経路切替時のキー張り付き・ドラッグ終了時の戻りを解消し、Ping によるマウス送信詰まりを分離したほか、macOS・Windows 間のスクロール方向と直線性、ピンチズームの方向と末尾反映を修正しました。
- 映像コーデックとネットワーク経路の自己修復を強化：エンコーダー切替時の再構築ループ・高リフレッシュレート画面での過剰エンコード・大容量フォールバック切断を防ぎ、Windows ハードウェア処理のイベント状態管理と世代分離リカバリを強化したうえ、直接経路の MTU ブラックホール検出縮小・双方向トンネル確認・長時間接続時のローカルプロキシ維持を追加しました。

## 0.2.36

### 中文
- 升级桌面框架至 MyGo `v1.0.0-beta.12` 并全面治理内存占用：根治主窗口收起至托盘后长期运行内存持续上涨的问题，回收隐藏期内存页与冗余图像缓存，并收紧桌面端与引擎内存预算，使常驻占用稳定保持在 200 MB 以内。
- 精简应用与内置引擎体积：移除多余渲染与服务依赖、优化构建裁剪配置并重压应用图标与内嵌资源，进一步缩小应用体积与安装包大小。
- 提升远程桌面弱网流畅度与交互稳定性：接入节点间 UDP 中继路径、弱网视频纠错、发送反压及键鼠光标快道，修复断连重连、权限恢复、只读降级与屏幕切换时的卡帧或残留输入问题。
- 优化桌面与网页端交互细节：使远控通知独立更新且不打断工具栏操作，改善移动端设备详情与设置面板的居中展示、键盘切页焦点以及减少动态效果模式下的即时切换体验。

### English
- Upgraded the desktop framework to MyGo `v1.0.0-beta.12` and overhauled memory usage: eliminated steady memory growth while the main window stays hidden in the tray, reclaimed idle pages and stale image caches, and tightened desktop and engine memory budgets so steady-state usage stays well below 200 MB.
- Reduced app and bundled engine size: trimmed unused rendering and server dependencies, tightened release build stripping, and recompressed app icons and embedded assets for a smaller footprint and faster downloads.
- Improved remote desktop responsiveness and reliability over lossy networks: added UDP relay paths, video FEC, send backpressure, and a fast path for cursor and input events, while fixing stalls and stale input across reconnects, permission restores, read-only downgrades, and display switches.
- Refined desktop and web interactions: isolated remote-desktop notifications so they update without interrupting toolbar controls, and improved mobile device-detail and settings pagination, keyboard focus, and instant reduced-motion transitions.

### 日本語
- デスクトップフレームワークを MyGo `v1.0.0-beta.12` へ更新し、メモリ使用量を抜本的に改善：メインウィンドウをトレイへ隠したまま長時間稼働させるとメモリが増え続ける不具合を根治し、待機時のメモリ解放とキャッシュ整理およびデスクトップ・エンジン双方のメモリ上限見直しにより、常駐メモリを 200 MB 以内に安定させました。
- アプリ本体と内蔵エンジンの容量を削減：不要な描画・サーバー依存を取り除き、ビルド最適化とアプリアイコン・内蔵素材の再圧縮により、アプリ容量とインストーラーサイズをさらに小型化しました。
- 弱回線環境でのリモートデスクトップの滑らかさと安定性を強化：ノード間 UDP リレー経路、映像の誤り訂正、送信バックプレッシャー、カーソル・入力の優先経路を導入し、再接続・権限復帰・読み取り専用への切替・画面切替時の詰まりや入力残留を修正しました。
- デスクトップと Web の操作細部を改善：リモート操作通知がツールバー操作を妨げず独立更新されるようにし、モバイル版の詳細・設定パネルの中央表示、キーボードでのタブ切替フォーカス、視覚効果を減らす設定時の即時応答を向上させました。

## 0.2.35

### 中文
- 重塑详情弹窗与全画布组件第 0 帧非线性同步联动及零遮挡避让：统一接入高初速柔和阻尼的物理非线性缓动曲线（290ms 舒展入场、210ms 轻盈退场），打开或收起右侧详情浮卡时，顶栏 `⋯` 弹性旋转 90°、浮卡右上微缩放舒展、相机自适应全景、画布节点与贝塞尔连线水平比例避让、底部设备托盘左移避让以及左下角缩放栏与「整理」按钮均在第 0 帧同频起跑、同帧收敛；补齐世界坐标相机感知避让与高密度星型拓扑环形兜底定位，确保最右侧被选中节点全程 100% 完整可见、零遮挡且无撞墙乱跳。
- 重构侧边栏局域网悬浮开关的自然浮现体验：移除侧边栏迷你开关的 85ms 悬停驻留延迟与流式宽度伸缩抖动，改为右边缘绝对锚定的第 1 帧即时非线性微滑渐显（长名称零位移、未选中行采用克制柔蓝静息态并在指向开关时自然提亮）。

### English
- Unified Frame-0 non-linear choreography and zero-occlusion avoidance across the inspector and canvas: powered by a shared high-initial-velocity non-linear easing curve (290ms enter, 210ms exit), opening or closing the right inspector launches the 90° `⋯` trigger rotation, top-right card bloom, camera auto-fit, FlowCard and Bezier cable proportional avoidance, bottom tray shift, and bottom-left zoom/Tidy controls on the exact same frame; upgraded camera-aware world-space avoidance with ring-placement fallback on dense star topologies so right-edge selected nodes stay 100% visible with zero card overlap or vertical jumping.
- Redesigned natural sidebar hover switches: replaced the delayed 85ms width-expanding sidebar switch with an immediate Frame-1 right-anchored non-linear micro-glide overlay (zero label shift, paired with a calm muted-blue idle track on unselected rows that brightens smoothly on switch hover).

### 日本語
- 右詳細ポップアップと全キャンバス要素の 0 フレーム目非線形同期モーションおよび遮蔽ゼロ退避を刷新：初速が鋭く滑らかに減速する非線形イージング（表示 290ms・退場 210ms）へ統一し、右詳細カードの開閉時に右上 `⋯` の 90° 回転、カードの右上基点展開、カメラ自動フィット、ノードとベジェ接続線の水平比例退避、下部トレイの左シフト、左下のズームバーと「整頓」ボタンが同一フレームで一斉に始動・収束します。カメラ連動ワールド座標退避と高密度トポロジー向けリング配置フォールバックにより、右端の選択ノードもカードに一切隠れず縦飛びゼロで 100% 表示されます。
- サイドバーの自然なホバースイッチへ改善：稼働中 LAN スイッチの 85ms 遅延と幅伸縮による揺れを廃止し、右端絶対配置で 1 フレーム目から即座に非線形スライド表示するオーバーレイへ刷新（ラベル位置ズレ 0px、非選択行は落ち着いた柔らかな青でスイッチホバー時に滑らかに強調）しました。

## 0.2.34

### 中文
- 重塑顶栏 `⋯` 展开联动与画布零脱钩比例避让：打开右侧详情浮卡时顶栏 `⋯` 激活高亮并弹性旋转 90°，浮卡以右上锚点微缩放空间舒展入场；画布节点避让升级为温和水平比例压缩（保留各节点高度与左右错落层次，彻底消除撞墙垂直乱跳），并让节点卡片与贝塞尔连线保持 60fps 零像素差同步滑移。
- 升级侧边栏零截断行内开关、临界阻尼滑块与跨页面无叠印转场：侧栏运行中局域网的迷你开关默认折叠为零流式宽度（完整显示长名称不截断），在 85ms 悬停驻留后平滑滑出、快速扫过零乱闪；选中滑块升级为临界阻尼零过冲弹簧并带跨分组长距滑行透明度呼吸感；收紧切网退场入场时序消除整屏发白叠印、跨模式稳态锚定「这台电脑」，并为顶栏标题/统计/头像栈及跨子页切换补齐纵向微位移淡变与底色平滑混色，同时彻底根治「共享给我」空态下的幽灵空壳托盘与冗余缩放条。
- 焕新「朋友」目录跟随滑块、羽化滚动与联系人隔离权限开关：「朋友」页左侧目录接入单实例保留态弹簧跟随滑块与局部响应式切换（零全窗闪烁重建），右侧详情平滑上浮淡入、自动归顶滚动并在向下滚动时呈现顶部柔和渐变羽化遮罩；按联系人隔离设备与中转权限开关唯一标识，彻底杜绝切换联系人时的开关串位假动画。
- 升级「我的设备」错落入场、平滑信号条与全局统一弹簧触感：「我的设备」卡片网格支持逐卡错落上浮入场（收敛后零静置唤醒）、双层柔和阴影悬停抬升以及 4 格圆角信号柱色彩平滑过渡；同步统一顶栏头像栈、折叠人数胶囊与底部托盘图标的物理弹簧悬停抬升与按压缓冲回弹。
- 修复自有中转访问控制回弹闪烁与即时撤销：在中转卡片中禁止或恢复成员访问时界面即时生效、不再闪回旧状态，刚点禁止后在提示条点「撤销」也能稳定立即恢复，并缩短登录后中转在用列表首次加载等待；同时修复撤销临时访客链接后未及时清理本机临时密钥的问题。

### English
- Upgraded the top-bar `⋯` inspector linkage and zero-lag proportional canvas avoidance: opening the right inspector highlights and rotates the `⋯` trigger 90° with a top-right spatial bloom while gently compressing right-side topology horizontally (preserving Y heights and X stagger without vertical jumping) and keeping FlowCards and Bezier cables in 60fps 0px-lag lockstep.
- Refined sidebar zero-truncation inline switches, critically-damped selection slider, and ghost-free page transitions: unpaused sidebar LAN switches collapse to zero flow width so long network names never truncate, revealing smoothly after an 85ms hover dwell without strobing on fast sweeps; upgraded the sidebar slider to a zero-overshoot spring with subtle mid-flight opacity breathing on long jumps; tightened cross-LAN fade timing to eliminate whitewash overlap while keeping "This computer" anchored steadily across modes, added directional micro-glides and background blending across headers and sub-pages, and eliminated empty tray ghosts and redundant zoom bars on an empty "Shared with me" canvas.
- Added a retained Friends directory slider, top scroll feathering, and per-contact isolated switches: the Friends directory now glides a single retained spring selection plate and switches contacts without full-window rebuilds, pairing smooth detail entrance and scroll-to-top reset with a soft top gradient feather when scrolling; namespaced device and relay permission switches per contact to eliminate cross-contact animation collisions.
- Added staggered "My Devices" card entrances, smooth 4-bar signal transitions, and unified spring haptics: "My Devices" cards now enter with a crisp per-card stagger (zero idle wakeups once settled), richer two-layer hover elevation, and smooth per-bar signal color fades, alongside unified spring hover lift and press cushion across header avatar stacks, overflow pills, and tray tiles.
- Fixed own-relay access-control snapbacks and instant undo: blocking or restoring a member on your relay card now settles immediately without flickering back while usage refreshes, immediate Toast Undo right after blocking works reliably, initial relay usage loads promptly after sign-in, and revoking a temporary guest link now clears its local access key.

### 日本語
- 右上 `⋯` ボタン連動と遅延ゼロの水平比例退避を刷新：右詳細カードの展開時に `⋯` ボタンが 90° 回転して右上基点で弾むように広がり、右側ノードは縦飛びのない穏やかな水平比例圧縮でカードとベジェ接続線が 60fps・0px 誤差で同期移動します。
- サイドバーの省略なし行内スイッチ・臨界減衰スライダー・残像ゼロの画面遷移へ改善：稼働中 LAN の行内ミニスイッチを既定で幅 0px に折りたたみ長いネットワーク名の省略切れを防ぎ、85ms のホバー滞在で滑らかに展開（高速通過時の点滅ゼロ）。選択スライダーはオーバーシュートゼロの臨界減衰バネと長距離移動時の自然な透過呼吸を備え、LAN 切替時の白っぽい二重露光を解消しつつ「このコンピュータ」を安定固定、ヘッダーやサブページ切替に微細な縦スライドと背景色遷移を加え、「共有されたデバイス」空状態での空トレイ残像と不要なズームバーを撤廃しました。
- 「フレンド」一覧の保持型追従スライダー・上部スクロールフェード・連絡先別スイッチ分離を実装：「フレンド」左一覧に単一保持型スプリング追従プレートを導入し全画面再構築なしで連絡先を切り替え、右詳細の滑らかなフェード表示・先頭スクロール復帰・下スクロール時の上部グラデーションぼかしに対応。さらに連絡先ごとに権限スイッチ識別子を分離し切替時の誤アニメーションを根絶しました。
- 「マイデバイス」の時差登場・滑らかな 4 本信号バーと統一スプリング触感：「マイデバイス」カードが心地よい時差アニメーションで登場（収束後の待機負荷ゼロ）し、二層シャドウのホバー浮上と 4 本信号バーの滑らかな色遷移に対応するとともに、上部アバター群・人数カプセル・下部トレイアイコンのバネ浮上と押下反発を統一しました。
- 自社リレーのアクセス制御の巻き戻り・点滅と即時取り消しを修正：リレー詳細カードでメンバーの利用制限や許可を切り替えた際に古い状態へ一瞬戻る現象を解消し、制限直後のトースト「元に戻す」も安定して機能するよう改善しました。あわせてログイン直後の中継利用状況の初回読込を高速化し、一時ゲストリンク失効時にローカル鍵も確実に削除するよう修正しました。

## 0.2.33

### 中文
- 重塑画布设备卡片与中转胶囊保留态微交互及延迟浮标防遮挡：将画布节点升级为零重建保留外壳，补齐悬停柔和上浮、描边与双层阴影抬升、按压弹性微缩及拖拽提拉手感，并与连线阻尼同频联动非焦点节点柔和降暗（收敛后零静置唤醒）；新增二维拓扑防遮挡求解与拖拽移出即时清零，彻底解决延迟胶囊遮挡「这台电脑」或移出空白区后残留卡死的问题。
- 升级右侧详情抽屉与画布悬浮层持久进退场动效：将设备、局域网、中转、成员等详情卡片及审批横幅、分享提示、延迟胶囊与整理按钮提升至持久挂载层，完整呈现 220ms 顺滑滑入、160ms 锁帧不塌陷滑出、跨卡同壳高度平滑伸缩与内容淡入，以及「更多」折叠区与 180° 旋转箭头零重建联动，同时支持退场途中即时重开零陈旧画面。
- 全面恢复全站下拉弹层、折叠面板、设置切页与菜单栏丝滑收展：修复选择器弹层、操作菜单、命令与连接详情折叠区、旋转指示箭头及设置分页切换的出入场过渡，消除菜单栏局域网与共享列表收起瞬间的文字提前掏空与突兀瞬跳。
- 修复全站开关热刷新瞬跳并补齐全局高频控件触感回弹：开关（Switch）在后台快照刷新时完整保留滑块位置、按压拉伸与悬停高亮，不再 0ms 硬跳；同步为左下角缩放微控件（`- 100% +`）、顶栏局域网标题、「我的设备」卡片与远控快捷入口以及「朋友」列表补齐细腻悬停抬升与按压微回弹。

### English
- Upgraded canvas device cards and relay capsules to retained micro-interactions with smart latency-pill avoidance: eliminated inner tree rebuilds on hover and press so nodes spring smoothly into a subtle hover lift with elevated borders and shadows, tactile press cushion, and drag elevation while non-focused nodes dim softly in 60fps lockstep with cable damping (zero idle wakeups once settled); added a 2D obstacle-avoidance solver and post-drag hover cleanup so link latency pills never cover "This computer" or stick on empty canvas space.
- Hoisted the right-hand inspector drawer and canvas floating overlays into persistent motion shells: device, network, relay, and member detail cards—alongside the approval banner, share hint, latency capsule, and Tidy button—now play smooth 220ms slide-in and 160ms non-collapsing slide-out transitions, seamless shell height morphing and 180ms body cross-fades when switching targets, zero-rebuild "More" expansion with 180° chevron rotation, and instant mid-exit reopen responsiveness.
- Restored fluid transitions across popovers, collapsible sections, Settings tabs, and menu-bar panels: revived enter/exit motion on dropdown selectors, action menus, collapsible shell/telemetry blocks, rotating chevrons, and Settings page switches, while preserving content during menu-bar network and sharing collapses without premature hollowing.
- Eliminated 0ms switch snapbacks on live refreshes and unified tactile press feedback app-wide: Switches now retain thumb position, press-stretch, and hover state across background snapshot updates; added calibrated spring press-give and hover elevation to the corner zoom micro-bar (`- 100% +`), LAN header title, "My Devices" cards and remote-desktop chips, and Friends directory rows.

### 日本語
- キャンバスのデバイスカードと中継カプセルの保持型マイクロインタラクションおよび遅延ピル遮蔽回避を実装：ホバーや押下時の内部ツリー再構築を廃止し、滑らかな浮き上がり・枠線と二層シャドウの強調・心地よい押下クッション・ドラッグ持ち上げを実現するとともに、ケーブル減衰と同期して非注目ノードを穏やかに減光（収束後の待機負荷ゼロ）します。さらに 2 次元の重なり回避計算とドラッグ後の確実なホバー解除により、遅延ピルが「このコンピュータ」を覆ったり空白領域で残存したりする不具合を根治しました。
- 右側詳細ドロワーとキャンバス上の各種フローティング要素を永続モーションシェルへ刷新：デバイス・LAN・中継・メンバー詳細カードや承認バナー、共有ヒント、遅延カプセル、整頓ボタンが 220ms の滑らかなスライド表示と最終フレームを保った 160ms の崩れない退場、カード切替時の外枠サイズ連続伸縮と 180ms フェード、「詳細」折りたたみと 180° 矢印回転の再構築ゼロ連動、および退場途中の即時再表示に対応しました。
- アプリ全体のポップオーバー・折りたたみ領域・設定タブ・メニューバー開閉アニメーションを全面復元：ドロップダウンや操作メニュー、コマンド・接続詳細の折りたたみ、回転シェブロン、設定ページ切替の遷移を復活させ、メニューバーの LAN／共有一覧を閉じる際の中身消失や硬い跳ねを解消しました。
- スイッチの更新時 0ms 瞬時跳ねを解消し、主要コントロールの触感フィードバックを統一：バックグラウンド更新時もスイッチの位置・押下伸縮・ホバー状態を維持するよう修正し、左下のズーム微操作バー（`- 100% +`）、上部 LAN タイトル、「マイデバイス」カードとリモート接続ボタン、「フレンド」一覧行に繊細なホバー浮上と押下バネ反応を追加しました。

## 0.2.32

### 中文
- 统一全站 Toast 与居中弹窗动效：修复 Toast 首次显示双层互打、同槽换长文右侧裁切及模态退场提前截断闪现；居中弹窗改为 180ms 无延迟入场与 140ms 柔和减速退场，邀请弹窗加载至就绪全程 0px 高度跳变，关闭退场锁定末帧内容杜绝空壳塌陷。
- 重塑画布悬停连线与端口锚点阻尼：将节点悬停连线粗细、轨道亮度、端口锚点与光脉冲统一改为帧率无关的双路指数阻尼过渡，涵盖直连与中转经停点，彻底消除 1 帧硬跳并在收敛后零空转。
- 升级左侧边栏常驻平滑滑块与全页切网无抽动转场：侧栏激活指示器改为常驻单实例弹簧滑块并支持连续快点保速转向与行色平滑混色；切网全面消除空白断层、信号重建打架与跨模式满屏乱甩，左下角缩放栏全场景 0px 固定不跳，托盘退场零撑宽零尾震。
- 根治静置期侧边栏 1Hz 周期重绘与高频全树刷新：拆出独立侧栏、画布与子页反应作用域，将活跃连接计时收敛为叶节点独立 1Hz 信号并为后台快照增加语义差值去重，静置期侧边栏实现 0 像素抖动。

### English
- Unified toast and centered dialog motion: eliminated first-mount dual-animation jitter, right-edge clipping during same-slot copy expansion, and premature modal-toast exit truncation; centered dialogs now open immediately over 180ms and close with a 140ms ease-out while preserving final-frame content (zero empty-box collapse) and keeping invite sheets at 0px height delta from loading to ready.
- Smoothed canvas hover cables and port anchors: replaced 1-frame snap highlights on link width, track alpha, port beads, and light pulses (including relay stops) with frame-rate-independent dual-channel exponential damping that settles cleanly with zero idle repaints.
- Upgraded sidebar selection slider and jitter-free network switching: replaced ephemeral nav pills with a persistent single-instance spring pill supporting seamless rapid-click retargeting and ink blending; eliminated switch blank gaps, mid-flight signal resets, cross-mode card flinging, bottom-left zoom-bar jumps (0px shift across all views), and tray exit width spikes or tail bounces.
- Eliminated idle 1Hz sidebar repaints and unnecessary full-tree rebuilds: separated sidebar, canvas, and sub-page reactive domains, isolated live connection clocks to leaf-node 1Hz signals, and added semantic snapshot diffing so idle sidebars maintain 0px change.

### 日本語
- トーストと中央ダイアログのモーションを全面統一：初回表示の二重アニメ干渉、同スロット長文切替時の右端切れ、モーダル上トーストの退場途中切断を解消。中央ダイアログは遅延なし 180ms 表示・140ms イーズアウト退場へ統一し、招待モーダルの読込〜完了で高さ変動 0px、退場時も最終フレーム内容を保持して空箱崩れを根治しました。
- キャンバスホバー時のケーブルとポートアンカーを滑らかに改善：線幅・軌道輝度・ポート点・光パルス（中継ノード含む）をフレームレート非依存の 2 系統指数減衰へ移行し、1 フレームの硬い跳ねを解消するとともに収束後の不要な再描画をゼロ化しました。
- サイドバー常駐スライダーと揺れのないネットワーク切替へ刷新：選択ピルを単一常駐スプリング化し高速連打時の滑らかな進路変更と文字色ブレンドに対応。切替時の空白フレーム、信号再生成の競合、全体表示⇄単一網間のカード乱飛、左下ズームバーの位置ズレ（全画面 0px 固定）、トレイ退場時の幅膨張・末尾揺れを一掃しました。
- 待機時のサイドバー 1Hz 周期再描画と全ツリー更新を根治：サイドバー・キャンバス・サブページの反応ドメインを分離し、接続時間タイマーを末端 1Hz 信号へ限定、さらにスナップショットの意味差分による重複抑止を導入して待機時サイドバーのピクセル変動を 0 に抑えました。

## 0.2.31

### 中文
- 彻底根治远程桌面 Wi-Fi 周期抖动放大与高分编码延迟：压缩 AWDL 离信道期间队头等待上限、新增新关键帧 0ms 瞬切与抖动期中小 P 帧动态 RS-FEC 保护，终结 250–550ms 冻屏放大；Apple Silicon 1080p/2K/4K HEVC 编码改用极速通道将单帧编码延迟降低 39%–54%。
- 补齐真实硬件解码遥测与精准 Wi-Fi 信道优化：将 Metal/D3D11 真实解码与呈现耗时回填至连接详情逐段耗时（消除假 0.0ms），并实时展示网络基线与 P95 抖动；macOS 支持零权限识别当前 5 GHz 信道与隔空投送冲突，提供可一键临时暂停隔空投送扫描（断连或退出自动恢复）与本会话忽略选项。
- 彻底修复 macOS 单应用控制点击无反应问题：将 Electron/Chromium 全进程树 Helper 子进程纳入白名单并豁免 Deneb 自身控制浮窗；改用事件标签加只读被动物理输入监听精准区分宿主机物理操作与远端注入；核验窗口权威归属并在进入及点击前自动将超屏或落入 Dock 的窗口规整回可见工作区（退出自动还原）。
- 彻底修复中转服务器详情弹窗及全站同类浮层滚动自动回顶问题：为中转详情、网络卡、连接详情、更新日志及侧栏等全部滚动容器绑定按标识持久化的滚动状态，后台数据刷新时保持零像素回跳，切换卡片时自动回到顶部。

### English
- Eliminated Wi-Fi AWDL freeze amplification and slashed Apple Silicon encode latency: tightened reorder hold ceilings during off-channel hops, added 0ms cutover on arriving IDR keyframes, enabled adaptive RS-FEC for medium P-frames under Wi-Fi jitter, and switched >720p Apple Silicon HEVC to the low-latency speed path, cutting per-frame encode time by 39%–54%.
- Restored truthful hardware decode HUD telemetry and actionable Wi-Fi channel guidance: fed real Metal/D3D11 decode and presentation timings into stage telemetry (eliminating fake 0.0ms readings) alongside P50/P95 network jitter; macOS now detects 5 GHz AirDrop channel conflicts without extra permissions, offering a session-dismissible notice and a one-click temporary AirDrop scan pause with guaranteed auto-restore on disconnect or exit.
- Fixed unresponsive clicks in macOS single-app control: whitelisted full Electron/Chromium helper process trees and exempted Deneb’s own control pill; replaced heuristic host-activity guessing with tagged remote events plus a passive listen-only physical HID monitor; reconciled authoritative window PIDs on macOS 26 and automatically clamped off-screen or Dock-overlapping app windows into the visible work area (restoring them on exit).
- Fixed scroll-to-top snapbacks on relay detail cards and floating panels: attached key-persisted scroll states across relay/network/remote-desktop details, release notes, menus, and sidebars so background refreshes keep scroll position rock-steady while switching cards starts cleanly at the top.

### 日本語
- Wi-Fi の周期的な途切れによるフリーズ増幅と Apple Silicon エンコード遅延を根治：AWDL 離脱チャネル時の先頭待機上限を圧縮し、新規 IDR 到着時の 0ms 即時切替と揺らぎ中の中小 P フレーム動的 RS-FEC 保護を追加。さらに 720p 超の Apple Silicon HEVC を高速経路へ切り替え、1 フレームあたりのエンコード時間を 39%〜54% 短縮しました。
- 実測ハードウェア復号テレメトリと正確な Wi-Fi チャネル案内を追加：Metal／D3D11 の実際の復号・描画時間を区間遅延へ反映して偽の 0.0ms 表示を解消し、ネットワークの P50/P95 揺らぎを可視化。macOS では追加権限なしで 5 GHz と AirDrop チャネル競合を検出し、切断・終了時に自動復元される一時停止切替とセッション内非表示に対応しました。
- macOS 単一アプリ制御でクリックが反応しない不具合を根治：Electron／Chromium の子プロセス群をホワイトリスト化し Deneb 自身の制御ピルを除外。イベントタグと読み取り専用物理入力監視によりホストの実操作と遠隔操作を正確に判別し、macOS 26 のウィンドウ帰属判定を補強するとともに、画面外や Dock に重なるウィンドウを自動で可視領域へ収めて終了時に元へ戻すようにしました。
- 中継サーバー詳細カードや各種ポップオーバーで更新時に先頭へ戻る問題を解消：すべてのスクロール領域へキー別のスクロール状態を永続化し、バックグラウンド更新でも位置を 0 ピクセル維持しつつ、別カード切替時は先頭から表示されるようにしました。

## 0.2.30

### 中文
- 重构远程桌面硬件解码与渲染底座：macOS 淘汰依赖预测未来时间戳的 `AVSampleBufferDisplayLayer` 排队模型，全面切换为 `VTDecompressionSession` 异步硬解直通 `CVMetalTextureCache` 与主线程 `CAMetalLayer` 事件驱动呈现，彻底根治过期丢帧、卡顿与解码参考链错乱；Windows 同步打通 D3D11 零拷贝硬件解码渲染。
- 全面升级 4K 高帧率零拷贝采集编码与 DirectUDP v4 传输层：macOS ScreenCaptureKit 原生 NV12 `IOSurface` 零拷贝直喂 VideoToolbox 并解除 4K/高刷低延迟限速瓶颈，局域网放开 4K 60/120/240fps 与 40–250 Mbps 分层高码率；新增 DirectUDP v4 位图 NACK、0-rx 整帧缺失恢复、纯 Go RS-FEC 与 Wi-Fi AWDL 离信道自适应，在严苛局域网环境下保持极低端到端延迟与零掉帧。
- 上线真实系统光标位图与热点直传：以 125Hz 捕获原生高分 2x RGBA 光标位图与热点坐标，搭配客户端 `cursorID` LRU 缓存实现同形状零像素复用与原生系统光标渲染，完整还原窗口四边/四角缩放、拖拽、文本输入及任意应用自定义光标样式，切换延迟低于 10ms。
- 实现单应用投屏真隔离与异常自愈：双路径整合像素级窗口命中硬闸门、逃逸热键阻断、进程定向键盘投递与 `CGVirtualDisplay` 隔离舱，并补齐单应用启动过渡期零空窗拦截及异常强退后自动复位窗口机制，确保单应用操控绝不误触或劫持宿主机全屏桌面。

### English
- Rebuilt the hardware video decode and presentation stack: replaced macOS `AVSampleBufferDisplayLayer` predictive-PTS queuing with asynchronous `VTDecompressionSession` decoding feeding `CVMetalTextureCache` and main-thread event-driven `CAMetalLayer` presentation, eliminating expired-frame drops, micro-stutters, and stale decode-error recovery locks; aligned Windows with zero-copy D3D11 hardware decode and render.
- Upgraded to 4K high-refresh zero-copy capture/encode and DirectUDP v4 transport: fed macOS ScreenCaptureKit NV12 `IOSurface` frames directly into VideoToolbox without 4K/high-FPS LLRC throttling, unlocked 4K 60/120/240fps and 40–250 Mbps tiered LAN bitrates, and introduced DirectUDP v4 bitmap NACK, whole-frame recovery, pure-Go RS-FEC, and Wi-Fi AWDL off-channel adaptation for ultra-low latency and zero frame drops.
- Shipped native high-DPI cursor bitmap and hotspot streaming: captures real 2x RGBA cursor images and hotspots at 125Hz with client-side `cursorID` LRU caching for zero-pixel reuse and native OS cursor rendering, accurately preserving window edge/corner resize, drag, I-Beam, and custom app cursors with sub-10ms switching latency.
- Delivered true single-app screen sharing isolation with crash recovery: combined pixel-accurate window hit-testing hard gates, escape-shortcut blocking, PID-targeted keyboard delivery, `CGVirtualDisplay` isolation cabins, zero-gap startup transition fencing, and automatic post-crash window restoration so single-app control never leaks clicks or steals host desktop focus.

### 日本語
- リモートデスクトップのハードウェアデコードと描画基盤を刷新：macOS で未来 PTS 予測に依存していた `AVSampleBufferDisplayLayer` を廃止し、非同期 `VTDecompressionSession` から `CVMetalTextureCache` とメインスレッド `CAMetalLayer` のイベント駆動描画へ完全移行することで、期限切れドロップや引っかかり、復号エラー復帰の固着を根治。Windows も D3D11 ゼロコピー描画に対応しました。
- 4K 高フレームレート・ゼロコピー取得エンコードと DirectUDP v4 転送を導入：macOS ScreenCaptureKit の NV12 `IOSurface` を VideoToolbox へ直接供給し 4K／高リフレッシュ時の LLRC 頭打ちを撤廃、LAN 環境で 4K 60/120/240fps と 40–250 Mbps 階層ビットレートを開放。さらにビットマップ NACK・全フレーム欠損復旧・純 Go RS-FEC・Wi-Fi AWDL 離脱チャネル適応により極低遅延かつドロップゼロを実現しました。
- ネイティブ高精細カーソルビットマップとホットスポット直送を実装：125Hz で実寸 2x RGBA カーソル画像とホットスポットを取得し、クライアント側 `cursorID` LRU キャッシュによる同一形状ゼロ転送とネイティブ OS カーソル描画で、ウィンドウ四辺・四隅リサイズやドラッグ、I-Beam、独自カーソルを 10ms 未満で正確に再現します。
- 単一アプリ画面共有の完全分離と異常終了復旧を実現：ピクセル単位のウィンドウ判定ハードゲート、脱出ショートカット遮断、PID 直接キー配送、`CGVirtualDisplay` 隔離キャビン、起動遷移中のゼロ隙間遮断、強制終了後のウィンドウ位置自動復元を統合し、ホストの全画面デスクトップへの誤操作やフォーカス奪取を完全に防ぎます。

## 0.2.29

### 中文
- 彻底根治被控端点击「断开」后无法重连的问题：将被控端悬浮药丸与菜单栏的「断开」彻底解耦为仅断开当前来访会话（保持「允许远程桌面」总开关开启与在线注册，随时可 1 秒内重新连上）；客户端在对方总开关确为关闭时立即提示「对方未开启远程桌面」，不再空等 6 秒超时误报休眠或离线。
- 极限压榨远程桌面直连延迟与显示流畅度：重构 macOS `AVSampleBufferDisplayLayer` 为严格单一 `CMTimebase` 时间基准并禁止混发 `DisplayImmediately` 与未来 PTS，彻底消灭 116ms 冻结顿挫与 39ms 显示队列积压；局域网交互模式严格单帧排队且零 `-12909` 参考帧断链；压榨 VideoToolbox HEVC 为 `MaxFrameDelayCount=0` 零缓冲编码，并稳态化局域网无丢包直连 ABR 消除码率反复震荡。
- 全面加固 DirectUDP 物理直通、系统级 Wi-Fi 高优先级与真实延迟展示：加速局域网 IPv4/IPv6 候选探测与断流快速重探自愈，三平台补齐 Wi-Fi WMM（`SO_NET_SERVICE_TYPE` VO/VI）与 DSCP（EF/AF41）高优先级标记；DirectUDP 激活时顶栏优先展示 50ms 独立 UDP 探测真实 RTT，并在连接详情明确标注「局域网物理直通 (UDP)」「加密直连」或「中转」。
- 将鼠标与手势跟手性压榨到极致：`MouseDown`/`MouseUp` 在 DirectUDP 激活时带 `Seq+PrevSeq` 链走 UDP 快发 + TCP 可靠兜底双发与 128 位 O(1) 滑动幂等去重，彻底消灭抓窗与松手粘滞且 0 丢击、0 卡键；`Scroll` 与 `Zoom` 接入 DirectUDP 快通道并保持惯性滚动量守恒；客户端支持空闲首包 0ms 直发与 250Hz+ 拖拽平滑跟踪。

### English
- Fixed permanent reconnect failures after clicking Disconnect on the host: decoupled host pill and menu-bar Disconnect from disabling Remote Desktop so it cleanly ends active sessions while keeping the host enabled and reachable for sub-second reconnect; clients now surface "Peer has Remote Desktop disabled" immediately instead of waiting for a 6-second sleep/offline timeout.
- Minimized direct-link video latency and eliminated display stalls: refactored macOS `AVSampleBufferDisplayLayer` onto a strict single `CMTimebase` without mixing `DisplayImmediately` and future PTS, eliminating 116ms 7-VSync freezes and 39ms display queuing while keeping zero `-12909` decode errors; tuned VideoToolbox HEVC to `MaxFrameDelayCount=0` and stabilized zero-loss LAN ABR to eliminate bitrate sawtooth.
- Hardened DirectUDP physical bypass, system-level Wi-Fi QoS, and truthful RTT reporting: prioritized LAN dual-stack probes with fast post-stall re-probing, added cross-platform Wi-Fi WMM (`SO_NET_SERVICE_TYPE` VO/VI) and DSCP (EF/AF41) QoS tagging, surfaced dedicated 50ms DirectUDP RTT in the titlebar when active, and clearly labeled the active path (LAN Direct UDP / Encrypted Direct / Relay) in connection details.
- Maximized pointer and gesture responsiveness: dual-sent `MouseDown`/`MouseUp` over DirectUDP and TCP with `Seq+PrevSeq` chaining and O(1) 128-bit idempotent deduplication to eliminate drag/release lag with zero stuck or dropped clicks; routed `Scroll` and `Zoom` over DirectUDP with conserved inertia deltas; enabled 0ms leading-edge first-move dispatch and 250Hz+ drag tracking.

### 日本語
- 被操作側で「切断」を押した後に再接続できなくなる不具合を根治：フローティングピルとメニューバーの「切断」を現在のセッション終了のみに分離し、リモートデスクトップの有効状態とオンライン登録を維持することで 1 秒以内の即時再接続を可能にしました。相手側が実際に無効な場合は 6 秒タイムアウトを待たず即座に明快な案内を表示します。
- 直結時の映像遅延と描画引っかかりを徹底圧縮：macOS の `AVSampleBufferDisplayLayer` を単一 `CMTimebase` 基準へ刷新して `DisplayImmediately` と未来 PTS の混在を排除し、116ms 凍結と 39ms キュー滞留を根治（`-12909` ゼロ）。LAN 対話時のキューを 1 フレーム以下へ抑え、VideoToolbox HEVC の `MaxFrameDelayCount=0` 化と LAN 無損失時の ABR 安定化でビットレート揺れを解消しました。
- DirectUDP 物理直通・OS レベル Wi-Fi 優先制御・実測 RTT 表示を全面強化：LAN デュアルスタック候補の高速探索と切断後の迅速な再探索を実装し、3 プラットフォームへ Wi-Fi WMM（VO/VI）と DSCP（EF/AF41）優先マークを導入。DirectUDP 有効時は 50ms 独立 UDP 計測の真の RTT を優先表示し、接続詳細に実際の経路（LAN 物理直通 UDP / 暗号化直結 / リレー）を明示します。
- マウスとジェスチャーの追従性を極限まで高速化：DirectUDP 有効時の `MouseDown`/`MouseUp` に `Seq+PrevSeq` 連鎖と 128 ビット O(1) 重複排除を伴う UDP＋TCP 二重送信を導入し、クリック欠落やキー固着ゼロのままドラッグ開始・離脱の引っかかりを解消。`Scroll` と `Zoom` も DirectUDP へ統合し、初回移動 0ms 即時送信と 250Hz+ ドラッグ追従に対応しました。

## 0.2.28

### 中文
- 彻底根治「邀请朋友」及全应用所有居中模态弹窗与浮层卡片的跳动与双层遮罩闪烁：将全量 15 个工作区模态与浮层统一重构为持久外挂壳层（含邀请朋友、重命名、添加设备、确认框、头像工坊、机型图标、局域网图标、软件更新、来访远控审批、账户卡片、注销页与收到邀请卡片），消除后台拓扑刷新或弹出提示导致的遮罩重叠骤暗与卡片弹跳，同时保持重命名输入框打字期间不丢焦，并修正模态顶部提示永远浮于遮罩与弹窗之上。
- 彻底打通浏览器 Web 远程桌面 WASM 中转建连链路：支持子协议携票与 CORS 预检防御、对齐宿主机默认中转并新增有序多中转回退、放行活跃浏览器与访客临时节点密钥准入、加固中继精确子协议匹配与单帧上限，同时重做 `/screen/` 报错卡片消除进度条残留并提供自然三语提示。
- 修复 Web 主站头像工坊保存失败并统一全站多语言体验：补齐主站图像策略、将预设 SVG 切换为 base64 数据渲染并增加高熵照片自动降级压缩；彻底清除正式 Web 与 `/screen/` 的演示模式残留，统一主站与远程桌面默认语言优先级与双向实时同步。

### English
- Eliminated modal bounce and double-scrim flicker across "Invite Friends" and all workspace dialogs: hoisted all 15 centered modals and floating sheets into persistent root-mounted shells (invite sheet, rename, add device, confirmation, avatar studio, hardware model picker, LAN icon studio, software update, remote desktop approval, account card, account deletion, and incoming invite card) so background topology updates and toasts never replay enter/exit transitions, kept rename inputs focused while typing, and ensured modal toasts always render above the scrim.
- Fixed browser Web remote desktop WASM relay connectivity end to end: added WebSocket subprotocol ticket support and CORS handling at the edge, aligned browser sessions with the host home relay with ordered multi-relay fallback, admitted active browser/guest ephemeral node keys on standard relays, tightened relay subprotocol matching and frame limits, and redesigned `/screen/` error states with natural trilingual messages.
- Fixed Web Avatar Studio save failures and unified site-wide localization: allowed `blob:` images in main-site CSP, switched preset SVG rendering to base64 data URLs with automatic JPEG fallback for high-entropy photos, removed all demo-mode leftovers from production Web and `/screen/`, and unified language priority and two-way sync across the site.

### 日本語
- 「友達を招待」をはじめとする全モーダルダイアログ・フローティングカードの跳ねと二重マスクちらつきを根治：15 種類のモーダルとポップオーバー（友達招待、名前変更、デバイス追加、確認、アバター工房、機種アイコン、LAN アイコン、ソフトウェア更新、リモート承認、アカウントカード、退会画面、招待受信カード）を永続ルートシェルへ移行し、バックグラウンド更新やトースト表示での再アニメーションを完全に防止。名前変更入力中のフォーカス維持と、トーストが常にマスク最前面に表示される階層順も修正しました。
- ブラウザ Web リモートデスクトップの WASM リレー接続を全面復旧：エッジでのサブプロトコルチケット検証と CORS 応答、ホスト側ホームリレー整列と複数リレー順序フォールバック、標準リレーでのブラウザ／ゲスト一時ノード鍵許可、厳密なサブプロトコル照合とフレーム上限を実装し、`/screen/` のエラー表示も自然な 3 言語表現へ刷新しました。
- Web アバター工房の保存失敗を修正し多言語挙動を統一：メインサイトの画像 CSP とプリセット SVG の base64 描画・高エントロピー写真自動圧縮を改善し、本番 Web および `/screen/` からデモモード残骸を完全撤去、全サイトの言語優先順位と双方向リアルタイム同期を統一しました。

## 0.2.27

### 中文
- 彻底根治远程桌面 88 秒解码冻屏、29 fps 帧率砍半与发糊问题：为 macOS `AVSampleBufferDisplayLayer` 注册异步解码失败通知并在队列溢出或断链时即时 flush、停喂看门狗假活与请求关键帧自愈；为 VSync 帧排程预留硬解余量并强制严格递增 PTS 消除同时间戳覆盖；解除 `vtJITScheduler` 25ms 误砍半闭环；补齐跨公网隧道 UDP 帧连续性校验、实时 RTT 重传与跨网路径识别，并解除 ABR 在无丢包 Wi-Fi 周期抖动下将 14Mbps 健康链路误杀至 `1280×832` 模糊画面的缺陷。
- 彻底消除真实桌面端窗口交互卡顿与锁屏吞键问题：macOS 剪贴板轮询接入 `NSPasteboard.changeCount` 消灭每 300ms 主线程拉取并重复解码图片；将权限轮询移入后台独立信号消除每 1.5s 全应用重排；将 `c.Modifiers()` 移出顶层 `ui.Dynamic`、停止锁屏每 800ms 冗余唤醒毁树并补齐根容器保底键盘路由与统一单 FIFO 异步控制队列；消除 60Hz 空刷透明 Metal 图层与每 3 秒建拆硬件解码器，并补齐被控端 macOS 锁屏 `CapsLock` 与 Secure Input 微节流注入。
- 新增插电待机防休眠与休眠快速反馈：开启「允许远程桌面」且接通外部电源时自动持有系统防休眠保护（允许屏幕照常熄灭护屏，切回电池后自动释放）；拆分 6 秒建连握手超时与 65 秒审批等待，对休眠或离线设备给出清晰三语提示。
- 升级 `mygo` 至 `v1.0.0-beta.9` 并彻底修复权限引导交互：底部可拖拽权限引导条精准对齐系统设置右侧权限列表区，改用纯原生 Finder 5 类粘贴板拖拽桥并消除拖拽起手重建树中断与浮窗遮挡；将「开启远程桌面权限」居中弹窗外壳移出顶层动态树外持久保活，彻底消除背景遮罩闪烁。

### English
- Eliminated 88-second hardware decode freezes, 29 fps frame-rate halving, and blurry downscaling in remote desktop: registered asynchronous decode-failure notifications on macOS `AVSampleBufferDisplayLayer` to flush immediately, stop feeding stale watchdog heartbeats, and recover via keyframes; reserved decode headroom with strictly monotonic PTS scheduling to prevent same-timestamp overwrites; fixed `vtJITScheduler` 25ms backlog halving; added frame-sequence gating, live RTT retransmission, and WAN path classification to tunnel UDP; and stopped ABR from collapsing healthy zero-loss jittery Wi-Fi links down to blurry `1280×832`.
- Eliminated desktop window UI stutter and dropped lock-screen keystrokes: gated macOS clipboard polling behind `NSPasteboard.changeCount` to stop 300ms main-thread PNG reads and re-decoding; moved TCC permission probing to a background signal without full-app `domAll` repaints; decoupled `c.Modifiers()` from the top-level `ui.Dynamic`, stopped redundant 800ms lock-screen wake rebuilds, added fallback root-stage keyboard routing and a single FIFO async control queue; removed idle 60Hz transparent Metal redraws and 3-second decoder churn; and completed macOS `CapsLock` and Secure Input pacing on the host.
- Added AC-power standby keep-awake and clear unreachable feedback: hosts with remote desktop enabled now prevent idle system sleep while on AC power (still allowing the display to turn off and automatically releasing on battery); split 6-second connect handshake timeouts from 65-second approval waits with clear sleep/offline guidance.
- Upgraded `mygo` to `v1.0.0-beta.9` and fixed permission guide interactions: aligned the draggable permission dock strictly beneath the System Settings right-hand permission list pane, replaced broken drag startup with a native 5-type Finder pasteboard drag bridge and mouse-passthrough overlay, and hoisted the centered permission modal shell outside the top-level dynamic tree to eliminate backdrop flicker.

### 日本語
- リモートデスクトップの 88 秒デコード凍結、29 fps 半減、および画面のにじみを根治：macOS の `AVSampleBufferDisplayLayer` に非同期デコード失敗通知を登録し、キュー溢れや参照切れ時に即座にフラッシュしてウォッチドッグ誤維持を止めキーフレーム復旧するよう改善しました。さらに VSync スケジューリングにデコード余裕と厳密単調 PTS を導入して同一 PTS 上書きを防止し、`vtJITScheduler` の 25ms 半減ループを解消。トンネル UDP の連続性検証・実 RTT 再送・WAN 判定を補完し、無損失 Wi-Fi ジッターで健全な回線が `1280×832` へ誤低下する ABR 不具合も修正しました。
- デスクトップウィンドウの操作カクつきとロック画面のキー取りこぼしを解消：macOS クリップボード監視に `NSPasteboard.changeCount` を導入し 300ms ごとのメインスレッド PNG 再読込を廃止。権限確認をバックグラウンド独立シグナルへ移行して 1.5 秒ごとの全画面再描画を撤廃し、`c.Modifiers()` 分離・ロック画面 800ms 冗長再構築の抑止・ルートコンテナのキーボード救済と単一 FIFO 非同期送信キューを実装しました。無駄な 60Hz 透明 Metal 再描画と 3 秒ごとのデコーダ再生成も排除し、macOS ホスト側の `CapsLock` とセキュア入力スロットルを補強しています。
- AC 電源待機時のスリープ防止と到達不可時の明快な案内を追加：「リモートデスクトップを許可」有効かつ AC 給電中は画面消灯を妨げずにシステムスリープのみを抑止し、バッテリー駆動時は自動解放します。また 6 秒の接続ハンドシェイクと 65 秒の承認待機を分離し、スリープやオフライン時の案内を 3 言語で明示しました。
- `mygo` を `v1.0.0-beta.9` へ更新し、権限ガイドの操作不具合を全面修正：下部ドラッグガイドをシステム設定の右側権限リスト幅へ厳密整列させ、ネイティブ 5 種 Finder ペーストボードドラッグとオーバーレイ透過によりドラッグ中断を根治。中央の権限モーダル外枠を動的ツリー外へ移して背景マスクのちらつきを完全に解消しました。

## 0.2.26

### 中文
- 彻底根治远程桌面拖窗卡顿、虚报帧率与动态画质体验：解除拖窗 2 帧队列与 1800ms 恢复节流导致的静默吞帧黑洞，修复拖窗期间误对 P 帧执行硬件解码层 flush 导致解码崩溃以及 `SetWanJitterMode` 同步阻塞主线程；按物理刷新槽位重写去重后的真实视觉呈现帧率与 P95 帧间隔统计；为 HEVC 4:2:0 启用低延迟码控与零重建四态动态画质（拖窗及高速滚动流畅优先，停手约 180ms 自动输出高锐度静态精修帧），同步扩大 TCP 写缓冲并移除跨网 28ms/35ms 帧限速与空载固定 25% FEC。
- 彻底修复切换清晰度或 120/240 fps 立刻掉 `0 fps / 0 Kbps` 永久卡死的问题：修复 macOS `SCStream` 切配置清空缓存后丢弃静止帧、漏算 4:4:4 键、60Hz 屏幕下发无效高刷间隔、ObjC 完成块超时释放风险与兜底截帧被拦截五大根因，并优化 DirectUDP 突发 `ENOBUFS` 自适应微退避、断流重试双向 AEAD 防重放自愈、1024 KiB 大关键帧承载及后台周期性无感重探升级，在 macOS 本地网络受限时于详情面板提供清晰指引。
- 根治 macOS 远程连接锁屏卡顿及首击打不进密码的问题：在 `HelloAck` 握手阶段即时携带初始电源与锁屏状态彻底消除 400ms+ 盲窗，为 `SCStream` 注册真实 `SCStreamDelegate` 实现锁屏停流秒级自愈与截帧兜底，将唤醒显示器从单线程慢队列拆离并增加权限缓存消除敲键 IPC 阻塞，完善合盖锁屏与安全输入态 ASCII 硬件键码退化注入，同时在客户端切入锁屏时放行 `Shift`/`CapsLock` 并立即清空残留输入法组合态。
- 重构控制端与被控端三模式快捷键机制与无冲突瞬切交互：默认保持「远控热键（以被控端为主）」，顶栏热键胶囊点击展开精致三档菜单可选「远控热键」「本机热键」或「智能共存（常规远控且保留本机截图与录屏快捷键）」，并支持全局无冲突快捷键（macOS `⌃⌥K` / Windows `Ctrl+Alt+K`）一键瞬切与顶栏轻提示；同步为 Windows 补齐 `WH_KEYBOARD_LL` 系统级热键联动。

### English
- Eliminated window-dragging stutter, inflated FPS counters, and missing dynamic quality: lifted the 2-frame drag queue and 1800ms recovery-throttle drop blackhole, prevented hardware video layers from flushing decoder reference buffers on P-frames during drags, removed synchronous main-thread blocking from `SetWanJitterMode`, and rewrote FPS reporting to track true VSync-deduplicated presented FPS and P95 frame intervals; enabled `LowLatencyRateControl` for HEVC 4:2:0 with zero-rebuild dynamic quality (fluid during drags and sustained scrolling, crisp idle-refine sharpening ~180ms after motion stops) while eliminating 28ms/35ms pacing bottlenecks and zero-loss 25% FEC overhead.
- Fixed immediate `0 fps / 0 Kbps` video freezes when switching quality tiers or 120/240 fps: fixed macOS `SCStream` dropping idle frames after reconfiguration, missing 4:4:4 config keys, unclamped refresh intervals on 60Hz panels, unsafe ObjC completion-block timeouts, and blocked screenshot fallbacks; hardened DirectUDP against `ENOBUFS` bursts with adaptive micro-backoff, cross-reconnect bidirectional AEAD anti-replay recovery, 1024 KiB keyframe budgets, periodic background re-probing, and clear macOS Local Network permission guidance in connection details.
- Fixed multi-second lock-screen stalls and rejected password keystrokes on macOS remote sessions: delivered `InitialPowerState` inside `HelloAck` to eliminate the 400ms+ blind window, attached a real `SCStreamDelegate` for instant stopped-stream recovery and fallback capture, decoupled display wake from slow app-enumeration queues, cached TCC permission lookups, improved clamshell-lock detection and hardware-keycode ASCII fallback under Secure Input, and kept `Shift`/`CapsLock` active while clearing IME composition immediately on lock.
- Redesigned remote vs. local shortcut handling into a three-mode switcher with conflict-free toggling: defaults cleanly to Remote Keys, adds a titlebar popover to choose Remote Keys, Local Keys, or Smart Hybrid (remote control while keeping local screenshot/recording shortcuts), introduces a conflict-free instant toggle (`⌃⌥K` on macOS / `Ctrl+Alt+K` on Windows) with titlebar toast feedback, and adds a Windows `WH_KEYBOARD_LL` system shortcut hook.

### 日本語
- ウィンドウ移動時のカクつき、フレームレート過大表示、および動的画質を根本改善：ドラッグ時の 2 フレーム上限と 1800ms 復旧スロットルによる連続フレーム破棄、P フレームでのハードウェアデコーダ誤フラッシュ、`SetWanJitterMode` のメインスレッド同期ブロックを解消し、実 VSync 提示ベースの真の FPS と P95 フレーム間隔計測へ刷新しました。さらに HEVC 4:2:0 の低遅延レート制御と再構築ゼロの動的画質（移動・スクロール時は滑らかさ優先、停止約 180ms 後に高精細フレームを自動適用）を導入し、28ms/35ms ペーシング制限と無損失時の固定 25% FEC を撤廃しました。
- 画質プリセットや 120/240 fps 切替直後に `0 fps / 0 Kbps` でフリーズする不具合を根治：macOS `SCStream` の設定更新後アイドルフレーム破棄、4:4:4 設定キー欠落、60Hz 画面への過剰フレーム間隔指定、ObjC 完了ブロックの早期解放リスク、およびフォールバック取得の遮断を修正しました。あわせて DirectUDP の `ENOBUFS` 適応バックオフ、再接続時の双方向 AEAD リプレイ対策復旧、1024 KiB キーフレーム対応、バックグラウンド定期再探索、macOS ローカルネットワーク権限案内を整備しました。
- macOS ロック画面接続時の数秒間の停滞とパスワード入力不能を解消：`HelloAck` に初期電源・ロック状態を含めて 400ms 以上の盲点時間を撤廃し、`SCStreamDelegate` による停止検知・即自癒、ディスプレイ復帰処理の独立非同期化、権限チェックキャッシュ、クラムシェル＋ロック判定およびセキュア入力時の ASCII ハードウェアキーコード注入を実装しました。クライアント側でもロック時に `Shift`/`CapsLock` を維持しつつ IME 未確定文字列を即クリアします。
- 操作側・被操作側のショートカット競合を解決する 3 モード切替と即時トグルを刷新：標準は「リモートキー（操作先優先）」とし、タイトルバーのメニューから「リモートキー」「ローカルキー」「スマート共存（通常操作は操作先へ送りつつローカルのスクリーンショット・画面収録キーを保持）」を選択可能にしました。競合しない即時切替キー（macOS `⌃⌥K` / Windows `Ctrl+Alt+K`）とトースト通知、Windows の `WH_KEYBOARD_LL` システムキーフックにも対応しています。

## 0.2.25

### 中文
- 根治 MyGo 1.0 桌面端后台网络协程并发更新响应式信号导致的远程桌面建连崩溃：为全局 `uiSignals` 与独立窗口 `windowSignal` 引入主线程原子位图合并派发与挂载前安全缓冲机制，并修正后台读取时钟数据竞争，彻底杜绝跨协程重入 UI 栈异常退出。
- 全面优化远程桌面顶栏与详情浮卡交互响应和排版细节：将 4Hz 顶栏遥测、60Hz 远端光标回传与软件帧上传拆分至细粒度信号及原地 `Bitmap.Update`，彻底消除按钮按压期间整树重建导致的首击丢失；修复切回「远控热键」刷新滞后与 5 秒轻提示自动消隐；Windows 端展开详情浮卡时同步隐藏 D3D11 视频子窗并无缝衔接高清关键帧底图，同时对单应用列表增加独立限高滚动，使 7 项连接详情与逐段耗时在默认窗高下完整展现。

### English
- Fixed a MyGo 1.0 crash when background remote desktop transport goroutines concurrently mutated reactive signals during session connect: introduced main-thread atomic bitmask coalescing on `uiSignals`, pre-mount buffering on `windowSignal`, and lock-free wall-clock reads to prevent off-thread UI stack re-entrancy across all desktop platforms.
- Eliminated swallowed first clicks and polished remote desktop titlebar and details card interactions: isolated 4Hz telemetry, 60Hz host cursor echoes, and software frame uploads into fine-grained signals and in-place `Bitmap.Update` so titlebar and details buttons are never rebuilt mid-click; fixed immediate repaint and 5-second auto-dismiss when switching back to Remote Hotkeys; synchronized Windows D3D11 child hiding with seamless keyframe backdrop handoff and added bounded scrolling to the single-app list so all 7 connection telemetry metrics remain comfortably visible.

### 日本語
- MyGo 1.0 デスクトップ版でリモートデスクトップ接続時にバックグラウンド通信ゴルーチンがリアクティブシグナルを同時更新してクラッシュする不具合を根治：`uiSignals` のメインスレッド原子ビットマスク集約ディスパッチ、`windowSignal` のマウント前バッファリング、およびオフスレッド時刻取得のデータ競合解消を実装しました。
- リモートデスクトップのタイトルバーと詳細カードの操作応答・レイアウトを改善：4Hz テレメトリ、60Hz カーソル同期、ソフトウェアフレーム更新を細粒度シグナルとインプレース `Bitmap.Update` に分離し、クリック中のツリー再構築による初回クリック取りこぼしを完全解消しました。さらに「リモートキー」復帰時の即時再描画と 5 秒自動消去、Windows の D3D11 子ウィンドウ同期非表示とシームレスな背景切替、単一アプリ一覧の高さ制限スクロールにより全 7 項目の接続詳細と段階別所要時間を余裕をもって表示します。

## 0.2.24

### 中文
- 全面根治远程桌面交互与稳定性痛点：修复 Windows 端 D3D11 硬件视频子窗拦截鼠标点击的问题并实现鼠标事件精准穿透；新增远控顶栏一键切换「远控热键 / 本地热键」及居中轻提示，随时安全交还本地系统快捷键；根治单应用切窗、长时间静置、屏幕切换与瞬断恢复四大冻屏黑洞；启用 250Hz 直连 UDP 拖窗通道并确保松手收尾拖拽与 `MouseUp` 经可靠信道严格保序（向下兼容旧端），同步补充 Windows UIPI 与 macOS 辅助功能掉权三语提示。
- 落地网络架构 v4 与后量子零信任安全底座：升级底层组网核心并默认启用 X25519 + ML-KEM-768 混合后量子隧道握手；引入纯 UDP Peer Relay 自动选路与双端实时 RTT 延迟矩阵、DERP FastStart 与 TLS 1.3 Session Resumption、UPnP IGD 与生日打洞、IPv6 优先、UDP 批量收发/GSO/GRO 及 DSCP/WMM QoS 标记；落地 Ed25519 信任链锁（Trust Lock）、SFTP 只写投递沙盒、脱控 CBOR 票据与端到端 `perf` 链路诊断能力。
- 将桌面端全面升级至 MyGo 1.0 原生 Retained UI 与分域响应式引擎：零兼容残留完成全站迁移并通过 `mygo vet` 零告警验证；同步修复双栏持久化弹窗层级、邀请卡片弹性滑入动效、托盘测量引擎零泄漏、画布中转胶囊防截断与避让坐标实时同步、服务表格宽窄窗零裁切、主机来访悬浮胶囊防遮挡实底呈现、远控浅色画布衬底、多屏物理计数、仅观看语义徽章及文件传输浮卡防撞避让，全面提升双主题视觉质感。

### English
- Resolved critical remote desktop interaction and stability regressions: fixed the Windows D3D11 hardware video child window swallowing pointer clicks with transparent hit-test passthrough; added a one-click titlebar toggle between Remote Hotkeys and Local Hotkeys with a centered non-intrusive toast; eliminated four freeze scenarios across single-app switching, idle recovery, display changes, and reconnects; enabled a 250Hz direct UDP window-drag path with strict reliable-channel ordering for terminal drag flush before `MouseUp` (backward compatible with older peers), plus trilingual notices when Windows UIPI or macOS Accessibility permissions drop.
- Shipped Network v4 and a post-quantum zero-trust security foundation: upgraded the core networking stack with hybrid X25519 + ML-KEM-768 post-quantum tunnel handshakes enabled by default; added pure-UDP Peer Relay routing with a dual-end live RTT matrix, DERP FastStart and TLS 1.3 Session Resumption, UPnP IGD with birthday hole punching, IPv6 preference, UDP batching/GSO/GRO, and DSCP/WMM QoS marking; introduced Ed25519 Trust Lock, SFTP write-only drop sandboxing, control-independent CBOR tickets, and end-to-end `perf` link diagnostics.
- Upgraded the desktop app cleanly to MyGo 1.0 Retained UI, domain-scoped reactive signals, and native transitions with zero legacy shims and zero `mygo vet` warnings: fixed persistent two-pane modal z-ordering, invite card spring entrance, tray height-measurement lifecycle cleanup, canvas relay capsule truncation and live avoidance sync, zero-clip services table layout across wide and narrow windows, non-overlapping opaque host presence pill, light-mode remote canvas backdrop, physical display counting, high-clarity View Only badge, and automatic transfer-strip avoidance.

### 日本語
- リモートデスクトップの操作性と安定性の課題を全面解消：Windows の D3D11 ハードウェア映像子ウィンドウがマウスクリックを奪う不具合を透過ヒットテストで修正し、タイトルバーに「リモートキー／ローカルキー」ワンクリック切替と中央トーストを追加しました。単一アプリ切替・長時間待機・画面切替・瞬断復帰時の 4 大フリーズを根治し、250Hz 直接 UDP ドラッグと `MouseUp` 直前の終端ドラッグの確実な順序保証（旧端末との後方互換維持）、および Windows UIPI／macOS アクセシビリティ権限喪失時の 3 言語通知を実装しました。
- ネットワーク v4 と耐量子ゼロトラスト基盤を導入：基盤コアを刷新し X25519 + ML-KEM-768 ハイブリッド耐量子トンネルハンドシェイクを標準有効化。純 UDP Peer Relay 自動経路選択と双方向 RTT マトリクス、DERP FastStart と TLS 1.3 Session Resumption、UPnP IGD とバースデーホールパンチング、IPv6 優先、UDP バッチ送受信／GSO／GRO、DSCP／WMM QoS マーキングを実装し、Ed25519 Trust Lock・SFTP 書き込み専用サンドボックス・制御分離 CBOR チケット・`perf` リンク診断を追加しました。
- デスクトップアプリを MyGo 1.0 のネイティブ Retained UI とドメイン分割リアクティブ基盤へ全面移行（互換層ゼロ・`mygo vet` 警告ゼロ）：永続 2 ペインモーダルの重なり順、招待カードのスプリング登場アニメーション、トレイ高さ計測エンジンのリーク解消、中継ノードカプセルの文字欠け防止と回避座標の同期、広／狭幅ウィンドウでのサービステーブル無欠損表示、ホスト通知ピルの非干渉・不透明化、ライトモード背景、物理ディスプレイ数表示、閲覧専用バッジおよび転送カード自動回避を仕上げました。

## 0.2.23

### 中文
- 全面落地远程桌面极致低延迟架构 v3（物理直连 AEAD UDP 旁路 + 对称打洞）：同局域网设备自动在物理网卡间建立 `AES-256-GCM` 端到端加密的直连高速 UDP 通道，绕开本地回环与虚拟网卡代理转发，双向主动打洞免弹窗穿透 Windows 状态防火墙；默认局域网 0% FEC 搭配 1340 字节大载荷、帧尾即时心跳 1-RTT 精准补包、自适应突发整形（零 Wi-Fi 队列溢出）、音频/重传三级抢占、DSCP EF 鼠标移动通道，以及 Link-Alive 虚拟时钟彻底免疫 macOS AWDL 524ms 离信道抖动与误断连。
- 新增 Windows 客户端 D3D11 零拷贝硬件直出呈现与 H.264 零重排 SPS 补丁：Windows 端远程窗口通过共享 `IMFDXGIDeviceManager` 由 Media Foundation 硬件解码器直出 GPU 显存纹理，经 `ID3D11VideoProcessor` 单次硬件色域转换（BT.709 转全范围 sRGB）与 `FitExactRect` 1:1 像素对齐直出至 `FLIP_DISCARD + ALLOW_TEARING` 交换链，彻底绕过 CPU 像素回拷并自动避让浮层弹窗；H.264 编码与解码双端注入 `max_num_reorder_frames=0` 根治 Windows 4 帧解码滞留。
- 深度调优双端硬件编解码与防震荡自适应码控：macOS 端升级 `AVSampleBufferDisplayLayer` 0ms 零蓄水即时呈现、`VideoToolbox` JIT 单槽最新帧覆盖与 0.5 秒滑窗码率上限（不重建编码器），并加入受控 macOS Wi-Fi AWDL 治理与异常启动自愈；Windows 端采用跨会话缓存 D3D11 设备、非阻塞 DXGI 采帧与低延迟硬件预设；引入三因解耦 ABR（独立区分网络、编码与解码瓶颈）及全链路微秒级逐段遥测，支持点击顶栏延迟胶囊直接查看连接详情与逐段耗时。

### English
- Shipped the v3 ultra-low-latency remote desktop architecture with direct physical LAN AEAD UDP bypass and symmetric hole punching: peers on the same LAN establish an end-to-end `AES-256-GCM` encrypted direct UDP path bypassing local loopback and virtual tunnel proxies, traversing Windows stateful firewalls silently with zero prompts; pairs 0% LAN FEC and 1340-byte payloads with immediate end-of-frame Heartbeat 1-RTT selective NACKs, adaptive burst pacing, strict Audio > NACK > Video preemption, DSCP EF UDP mouse moves, and a Link-Alive virtual clock immune to macOS AWDL 524ms channel scans.
- Added Windows zero-copy D3D11 hardware video presentation and H.264 zero-reorder SPS patching: the Windows viewer now decodes directly into GPU VRAM via a shared `IMFDXGIDeviceManager`, converts BT.709 NV12 to full-range sRGB with `FitExactRect` 1:1 pixel alignment through `ID3D11VideoProcessor`, and presents straight to a `FLIP_DISCARD + ALLOW_TEARING` SwapChain with zero CPU readback and automatic popover avoidance; dual-sided `max_num_reorder_frames=0` SPS patching eliminates the 4-frame Windows `MSH264DecoderMFT` stall.
- Tuned dual-platform hardware pipelines and three-cause decoupled ABR: macOS upgrades to 0ms queue-free `AVSampleBufferDisplayLayer` display, `VideoToolbox` JIT single-slot latest-frame submission with 0.5s windowed rate limits (zero encoder teardown), and crash-safe macOS Wi-Fi AWDL governance; Windows adds cached capture D3D11 devices, non-blocking DXGI acquisition, and lowest-latency MFT presets; added three-cause decoupled ABR and microsecond per-stage telemetry accessible by clicking the titlebar latency pill.

### 日本語
- 超低遅延リモートデスクトップ v3 アーキテクチャ（物理 LAN 直接 AEAD UDP バイパス＋双方向ホールパンチング）を全面実装：同一 LAN 端末間でローカルプロキシや仮想 NIC を経由せず `AES-256-GCM` 暗号化の直接 UDP 経路を確立し、Windows ファイアウォールを警告なしで透過。LAN 0% FEC・1340B ペイロード・フレーム末尾即時ハートビートによる 1-RTT 選択的 NACK・適応バーストペーシング・音声＞再送＞映像の 3 段階プリエンプション・DSCP EF マウス移動、および macOS AWDL 524ms 周期ジッターを完全無効化する Link-Alive 仮想クロックを搭載しました。
- Windows クライアントに D3D11 ゼロコピーハードウェア直接描画と H.264 ゼロリオーダー SPS パッチを追加：共有 `IMFDXGIDeviceManager` により Media Foundation ハードウェアデコード出力を VRAM のまま `ID3D11VideoProcessor`（BT.709→フルレンジ sRGB・`FitExactRect` 1:1 画素整列）経由で `FLIP_DISCARD + ALLOW_TEARING` スワップチェーンへ直接出力し、CPU 書き戻しを排除しつつポップオーバー自動回避を実現。さらに送受信双方での `max_num_reorder_frames=0` 注入で Windows の 4 フレームデコード滞留を根治しました。
- 両プラットフォームのハードウェア最適化と 3 要因分離 ABR・マイクロ秒段階計測を導入：macOS は 0ms ゼロバッファ `AVSampleBufferDisplayLayer`、`VideoToolbox` JIT 単一スロット最新フレーム上書きと 0.5 秒窓レート制御、および復旧機能付き AWDL 制御に対応。Windows は D3D11 デバイスキャッシュ・非ブロッキング DXGI 取得・最低遅延 MFT プリセットへ最適化。タイトルバーの遅延ピルクリックで接続詳細と各段階のマイクロ秒内訳を直接確認できます。

## 0.2.22

### 中文
- 修复远程桌面独立 UDP 媒体通道在大体积关键帧（1080p/2K IDR）跨网传输时的首帧延迟与重传风暴问题：接收端重组器不再因更小的后续 P 帧抢跑到达而提前清理在途关键帧，改为仅对已被后续分片越过的真实丢包触发 8ms 选择性 NACK（消除在途尾包误报），并放宽关键帧重组时限；发送端改用按 FEC 组批式发包整形并设定 28ms 单帧上限，避免 Windows 系统默认定时器粒度放大逐包等待耗时。

### English
- Fixed first-frame stalls and NACK storms when transmitting large IDR keyframes over the dedicated UDP remote desktop media channel: the receiver reassembler now preserves in-flight keyframes even when smaller subsequent P-frames finish earlier, restricts fast 8ms selective NACKs strictly to already-passed fragment gaps (eliminating false tail NACKs while shards are still in flight) with a dedicated keyframe assembly window, and the host switches to FEC-group batch pacing capped at 28ms per frame so Windows timer granularity never magnifies per-datagram waits.

### 日本語
- リモートデスクトップの独立 UDP 映像チャネルにおける大容量キーフレーム（1080p/2K IDR）送信時の初回描画遅延と NACK 嵐を修正：受信側リアセンブラで後続の小さい P フレームが先に完了しても受信中キーフレームを破棄しないようにし、8ms 選択的 NACK を後続フラグメント到達済みの実欠損のみに限定して送信中末尾の誤検出を解消しました。送信側も FEC グループ単位のバッチペーシングと 1 フレーム上限 28ms へ改め、Windows のタイマー粒度によるパケット単位の遅延増幅を根絶しました。

## 0.2.21

### 中文
- 重构 macOS 系统设置「隐私与安全性」权限引导条：宽度与系统设置窗口严格对齐并采用上下双行布局，独立通栏呈现 `Deneb.app` 拖拽横条与 30fps 向上拖拽平滑循环微动画（贴顶翻转向下并尊重「减弱动态效果」），同时在完成态与 DMG 移入态优化文案与视觉平衡。
- 原生支持远程控制 macOS 端全部系统级保留快捷键：新增纯 `purego` 事件监听层在远程桌面窗口聚焦时安全截获并透传 `Cmd+Tab`、`Cmd+Shift+Tab`、`Cmd+Space`、`Ctrl+Space`、`Cmd+Option+Space`、`Cmd+Shift+3/4/5`、`Ctrl+方向键` 以及 `Cmd+H/M/W/Q/T/C/V` 等系统快捷键，严格隔离非远程窗口不误拦截，并支持授予辅助功能权限后焦点热升级生效。
- 全面根治远程桌面偶发断连、操作抖动与遥测跳变：大体积剪贴板迁移至独立双向通道 `ChannelClipboard` 并移除致命短写超时，支持网络瞬断静默自动重连与被新会话接管提示；新增视频发送端毫秒级匀速发包整形与被控端三通道异步分发（极速心跳/反馈、高优保序输入含陈旧移动合帧、异步慢操作），收紧 ABR 升降档滞回并修正虚假超高帧率与码率过山车显示。
- 升级远程桌面跨平台新一代硬件媒体引擎：新增独立 UDP 媒体通道（分片、XOR 前向纠错、选择性 NACK 重传及无缝回退 TCP）消除队头阻塞；Apple Silicon 端支持原生硬件 `HEVC 4:4:4` 全色度零拷贝大幅提升彩色文字清晰度；Windows 端打通 DXGI 与 D3D11 VideoProcessor GPU 零拷贝 NV12 管线直通 Media Foundation 硬件编码器，显著降低采集与编码 CPU 占用。

### English
- Redesigned the macOS Privacy & Security permission dock: aligned its width strictly with the System Settings window in a clean two-row layout, placed the draggable `Deneb.app` strip on its own full-width row with a smooth 30fps upward drag hint animation (flipping cleanly when docked on top and respecting Reduce Motion), and balanced the completion and Applications-folder prompt states.
- Added native passthrough for macOS system-reserved shortcuts during remote control: introduced a pure-Go `CGEventTap` listener guarded strictly to focused remote desktop windows to forward `Cmd+Tab`, `Cmd+Shift+Tab`, `Cmd+Space`, `Ctrl+Space`, `Cmd+Option+Space`, `Cmd+Shift+3/4/5`, `Ctrl+Arrow`, and `Cmd+H/M/W/Q/T/C/V` cleanly to the remote Mac, with automatic hot-upgrade on window focus once Accessibility permission is granted.
- Fixed unexpected remote desktop disconnects, input jitter, and telemetry spikes: moved large clipboard payloads off the control channel onto a dedicated bidirectional `ChannelClipboard`, eliminated fatal short write deadlines, added silent auto-reconnect and explicit session-superseded notices, introduced millisecond video TX pacing and 3-lane host control dispatch (inline probes, ordered input with stale mouse-move coalescing, and async slow RPCs), tightened ABR hysteresis, and fixed inflated FPS and erratic bitrate readouts.
- Upgraded the cross-platform remote desktop media engine: added a dedicated UDP video channel with fragmentation, XOR FEC zero-RTT loss recovery, selective NACK, and automatic TCP fallback to eliminate head-of-line blocking; enabled native Apple Silicon hardware `HEVC 4:4:4` zero-copy chroma preservation for razor-sharp colored text; and built a Windows DXGI + D3D11 VideoProcessor GPU zero-copy NV12 pipeline feeding Media Foundation hardware encoders directly from VRAM.

### 日本語
- macOS の「プライバシーとセキュリティ」権限ガイドバーを刷新：幅をシステム設定ウィンドウと厳密に揃え、上下 2 段構成で `Deneb.app` ドラッグ用バーを独立した全幅行として配置し、滑らかな 30fps の上向きドラッグ誘導アニメーション（上端吸着時は下向きに反転、「視差効果を減らす」にも配慮）と完了・移動案内の視認性を整えました。
- macOS リモート操作時のシステム予約ショートカットをネイティブ対応：リモートウィンドウが最前面のときだけ厳密に有効化する純 Go の `CGEventTap` 監視層を追加し、`Cmd+Tab`、`Cmd+Shift+Tab`、`Cmd+Space`、`Ctrl+Space`、`Cmd+Option+Space`、`Cmd+Shift+3/4/5`、`Ctrl+矢印`、`Cmd+H/M/W/Q/T/C/V` 等をそのままリモート側へ透過。アクセシビリティ権限付与後のフォーカス時ホット昇格にも対応しました。
- リモートデスクトップの突発切断・操作ジッター・テレメトリ乱高下を根治：大容量クリップボードを専用の双方向 `ChannelClipboard` へ分離して致命的な短タイムアウトを廃止し、瞬断時の無音自動再接続とセッション引継ぎ通知を実装。映像送信のミリ秒単位ペーシングとホスト制御の 3 レーン非同期振り分け（即時プローブ、マウス移動間引き付き高優先入力、低速 RPC 非同期化）、ABR ヒステリシス強化、偽高 FPS およびビットレート表示の乱高下を修正しました。
- クロスプラットフォーム映像エンジンを次世代ハードウェア基盤へ強化：ヘッドオブラインブロッキングを解消する独立 UDP 映像チャネル（分割送信・XOR FEC ゼロ RTT 復旧・選択的 NACK・TCP 自動フォールバック）を導入。Apple Silicon ではネイティブハードウェア `HEVC 4:4:4` ゼロコピーによりカラー文字の鮮明度を大幅向上し、Windows では DXGI＋D3D11 VideoProcessor による GPU ゼロコピー NV12 パイプラインで Media Foundation ハードウェアエンコーダーへ直結しました。

## 0.2.20

### 中文
- 重构局域网画布布局与相机交互，彻底消除多局域网设备叠压：全部局域网与高密度单局域网在超出 1:1 视口时自动对称扩张虚拟画布并保持分组底框与中央「这台电脑」清晰净空，启动或切换时自动修复历史叠压布局；接入默认自适应全景（Fit-to-View，展开右侧详情卡时自动扣除浮卡宽度并锁定右停靠防翻跳重影）、双指捏合锚点缩放、滚轮平移与 `Cmd/Ctrl + 滚轮` 缩放、空白拖拽平移、`Cmd/Ctrl + =/-/0` 快捷键以及左下角纯实底 `28px` 缩放微控件。
- 精简菜单栏托盘下拉菜单，100% 保留全部功能并回归原生桌面菜单质感：窗口宽度瘦身至 `264px`（外圆角 `12px`、行高 `38px`），头部精简为紧凑两行（状态圆点、本机名与主色总开关；次行在线状态与无边框内联可点击复制 IP 及 `1.5s` 绿勾反馈），局域网行改用轻量图标与克制紧凑开关，底栏改为无边框左对齐「打开 Deneb」与「退出」（支持原地展开双模式退出）并消除引擎未运行时的双分割线与残留 IP。
- 修复远程桌面发起连接处于「等待对方同意…」阶段时，主画布目标设备卡片误显示「已连接 0:00:xx」计时的问题：从底层与客户端快照的裸 TCP `Using` 自动计时中剥离远程桌面端口 `39810`，改为由应用层远程桌面会话真实状态驱动；等待审批期间卡片准确显示等待态蓝点与「等待对方同意…」，仅在对方点击同意建连瞬间从 `0:00:00` 起算计时，拒绝、超时或关闭等待窗立即恢复正常在线态，同时完全保留 SSH/HTTP 等其他服务的连接计时。

### English
- Rebuilt the network canvas layout and unified camera to eliminate multi-network card and region overlaps: dense "All networks" and single-LAN topologies now expand cleanly in virtual world space with strict clearance around every region and "This computer", auto-repairing legacy overlapped saved layouts; added automatic Fit-to-View (reserving right inspector card width and keeping the card anchored on the right without flip ghosts), pointer-anchored pinch zoom, scroll/blank-drag panning, `Cmd/Ctrl + =/-/0` shortcuts, and an opaque `28px` corner zoom micro-bar.
- Streamlined the menu bar tray flyout while keeping 100% of its features: tightened width to `264px` (`12px` corner radius, `38px` rows), simplified the header to two crisp lines with a status dot, master switch, and borderless inline click-to-copy IP (with `1.5s` green check confirmation), replaced loud blue switch walls with restrained compact per-LAN toggles, and moved to a borderless native footer ("Open Deneb" + inline dual-mode "Quit") with clean single-divider offline handling.
- Fixed canvas device cards prematurely displaying "Connected 0:00:xx" while a remote desktop session is still waiting for peer approval: excluded raw TCP port `39810` from automatic transport `Using` timers in both the engine and client snapshot layers, driving remote desktop card status from application-layer approval state instead—showing "Waiting for approval…" until accepted, starting the live clock cleanly at `0:00:00` upon approval, restoring normal online status immediately on decline/close, and leaving non-`39810` services (SSH/HTTP/etc.) untouched.

### 日本語
- ネットワークキャンバスの配置と統合カメラを刷新し、複数ネットワーク時の重なりを解消：全ネットワーク表示および高密度単一 LAN で 1:1 画面を超える際に仮想空間へ衝突ゼロで展開し、過去の重なり保存配置も自動修復。自動全体表示（Fit-to-View：右詳細カード表示時は幅を自動確保し右端固定で反転ゴーストを防止）、ポインタ基準のピンチ拡大縮小、スクロール／空白ドラッグ移動、`Cmd/Ctrl + =/-/0` ショートカット、不透明な左下 `28px` ズーム微操作バーを追加しました。
- メニューバートレイのポップアップを全機能維持のまま極限まで簡素化：幅を `264px`（角丸 `12px`・行高 `38px`）へスリム化し、ステータス点・マスタースイッチ・枠なしインライン IP コピー（`1.5s` 緑チェック表示）の 2 行ヘッダーへ刷新。各 LAN のスイッチを控えめなコンパクト設計に抑え、下部は枠なし左揃え「Deneb を開く」＋インライン 2 択「終了」へ整理し、エンジン停止時の二重区切り線と残留 IP 表示も解消しました。
- リモートデスクトップが「承認を待っています…」の間にキャンバス上の相手デバイスカードが誤って「接続済み 0:00:xx」と計測表示される不具合を修正：エンジンおよびクライアントスナップショットの TCP `Using` 自動計測からポート `39810` を除外し、アプリ層の承認状態に連動させました。承認待ち中は待機ドットと「承認を待っています…」を表示し、相手が承認した瞬間から `0:00:00` で計測開始、拒否・終了時は即座に通常状態へ復帰し、SSH/HTTP 等ほかサービスの計測はそのまま維持します。

## 0.2.19

### 中文
- 修复远程桌面窗口启动时全部 macOS 快捷键失效的致命生命周期缺陷：为远程窗口新增独立于连接重连的关闭通道，避免首次建连轮换连接停止通道时提前终止快捷键发送协程，恢复 `Cmd+C/V/T/W/Q/K/Shift+[/]` 与 `Ctrl+C` 等全量组合键透传；同时在单应用模式下按键前自动确保目标窗口处于前台激活态。
- 根治 macOS 26 (Tahoe) 单应用投屏点击原生多标签页（如终端 Terminal）后画面冻结 `0 fps` 及后续点击跑偏的问题：释放窗口坐标缓存时保留进程与最后位置、`ResolveActiveTabWindow` 对离屏标签回退查询 `kCGWindowListOptionAll`、坐标换算遇离屏窗口自动追踪活跃兄弟标签，并在客户端收到切标签新窗口 ID 时立即刷新硬件显示层。
- 彻底修复从完整桌面切换至单应用模式时误触发永久 `H.264` 降级与右缘 `1.5pt` 黑线瑕疵：硬件层静默丢弃切模式过渡期的在途旧窗口帧且孤立非关键帧报错不再锁死 HEVC，单窗口 `ScreenCaptureKit` 缩放改用四舍五入取最近偶数消除 Pillar/Letterbox 黑边，并为单应用硬件渲染层统一裁切 10pt 对称苹果连续圆角与整点对齐描边。

### English
- Fixed a viewer lifecycle bug that silenced all macOS remote shortcuts after opening a session: bound the hotkey control-send goroutine to a window-scoped close channel instead of the per-attempt stop channel rotated during initial connection, restoring `Cmd+C/V/T/W/Q/K/Shift+[/]` and `Ctrl+C` passthrough, and ensured single-app key injection focuses the streamed target window when inactive.
- Fixed frozen `0 fps` and mis-targeted follow-up clicks after clicking native tabs (e.g. Terminal) on macOS 26 (Tahoe): preserved cached window PID/bounds on TTL expiry, added a `kCGWindowListOptionAll` fallback in `ResolveActiveTabWindow` when `OptionIncludingWindow` returns empty for off-screen tabs, resolved active sibling tabs during pointer coordinate mapping, and flushed the hardware display layer on tab `CGWindowID` handoff.
- Fixed false permanent `H.264` fallback and the `1.5pt` right black border when switching from full desktop to single-app streaming: stale in-flight transition frames are silently discarded before CPU decode, orphan P-frame errors no longer lock out HEVC, `ScreenCaptureKit` scaling now rounds to the nearest even dimension to eliminate black pillarbox edges, and app-mode `AVSampleBufferDisplayLayer` applies symmetric `10pt` continuous corner clipping aligned to integer points.

### 日本語
- リモートデスクトップ起動直後に macOS ショートカット全体が無効化されるライフサイクル不具合を修正：ショートカット送信ゴルーチンを接続再試行用の停止チャネルではなくウィンドウ固有の終了チャネルに紐付け、`Cmd+C/V/T/W/Q/K/Shift+[/]` や `Ctrl+C` の透過を完全復旧しました。単一アプリ共有時のキー入力前に対象ウィンドウを自動で前面化します。
- macOS 26 (Tahoe) で単一アプリ共有中にネイティブタブ（ターミナル等）をクリックすると `0 fps` で停止・後続クリックがずれる問題を根治：座標キャッシュ失効時も PID と直近矩形を保持し、オフスクリーンタブで `OptionIncludingWindow` が空を返す場合に `kCGWindowListOptionAll` へフォールバック、座標変換時もアクティブ兄弟タブへ自動追従し、クライアント側で新 `CGWindowID` 受信時にハードウェア表示レイヤーを即時フラッシュします。
- フルデスクトップから単一アプリ共有へ切り替えた際の誤った永久 `H.264` 降格と右端 `1.5pt` 黒線を修正：切替途中の旧フレームを静かに破棄し非キーフレームのエラーで HEVC をロックしないようにするとともに、`ScreenCaptureKit` の縮小寸法を最近接偶数へ丸めて黒帯を解消し、アプリ共有のハードウェア描画へ対称 `10pt` 連続角丸と整数座標枠線を適用しました。

## 0.2.18

### 中文
- 修复远程桌面交互时的“胶水延迟”与高分辨率糊屏问题：Pacer 改用宿主机时间戳与到达间隔差值识别真实网络抖动，不再把 macOS 正常办公脏帧误判为网络拥塞而蓄起 155–220ms 缓冲；新增拖拽零延迟直出模式与交互态 ≤24ms 上限，VideoToolbox 编码帧延迟上限收紧至 1；ABR 移除 960px/1024px 糊屏档位（弱网最低守 1280px、正常网络直冲 1920/2560px Retina），缩短拥塞恢复锁至 3.5 秒，并支持从 Relay 升级直连后自动解除码率上限。
- 全面升级单应用投屏画质与交互体验：为单应用窗口打通 macOS `ScreenCaptureKit` NV12 零拷贝采集、偶数宽高对齐（彻底消除奇数高度窗口 HEVC 编码失败降级 H.264 问题）以及客户端 `AVSampleBufferDisplayLayer` 硬件零拷贝上屏；宿主机缓存窗口原点并锁定拖拽按下锚点，将单应用拖拽节流提升至 125Hz，彻底消除拖拽卡顿与坐标系正反馈漂移。
- 根治应用投屏下 macOS 原生多标签应用（如终端 Terminal、访达、Safari）点击标签页无反应或窗口变灰停帧的问题：点击前采用线程安全 CoreGraphics 窗口层级检测自动激活并置顶被遮挡窗口，点击或快捷键切换原生 `NSWindowTabGroup` 标签页后自动追踪新激活标签对应的 `CGWindowID` 并无缝热切画面流。

### English
- Eliminated "rubber-band" mouse lag and blurry low-res downscales in remote desktop sessions: the VSync Pacer now distinguishes true network jitter from normal macOS desktop dirty-frame gaps instead of building a 155–220ms jitter reservoir, adds a zero-latency drag mode plus a 24ms interactive ceiling, and tightens VideoToolbox `MaxFrameDelayCount` to 1; ABR removes blurry 960px/1024px tiers (holding a 1280px floor and scaling up to 1920/2560px Retina), cuts post-congestion upscale lock to 3.5s, and lifts relay caps automatically when WireGuard upgrades to direct.
- Upgraded single-app streaming to full hardware zero-copy HEVC and silky dragging: enabled macOS `ScreenCaptureKit` NV12 zero-copy capture with even-dimension alignment (fixing odd-height windows silently falling back from HEVC to H.264) and enabled the client `AVSampleBufferDisplayLayer` hardware pipeline for app mode; cached host window bounds with drag-start anchor locking at 125Hz drag cadence to eliminate IPC stalls and coordinate runaway drift.
- Fixed unresponsive tab clicks and frozen grey windows when app-streaming native macOS tabbed apps (Terminal, Finder, Safari): clicks now use thread-safe CoreGraphics Z-order checks to raise and activate occluded target windows before injection, and automatically follow macOS `NSWindowTabGroup` sibling `CGWindowID` swaps so switching tabs seamlessly retargets the live video stream.

### 日本語
- リモートデスクトップ操作時の遅延（追従遅れ）と低解像度ぼやけを解消：VSync Pacer がホスト側フレーム間隔と到着間隔を比較して実ネットワーク揺らぎのみを検知し、macOS の通常デスク操作時の静止間隔で 155〜220ms のバッファが溜まる問題を修正。ドラッグ即表示モード・操作時 24ms 上限・VideoToolbox `MaxFrameDelayCount=1` を導入し、ABR から 960px/1024px の低画質段を廃止（最低 1280px・通常時 1920/2560px Retina 維持）、輻輳回復ロックを 3.5 秒へ短縮し、Relay から直接接続へ昇格した際の帯域上限を自動解除します。
- 単一アプリ画面共有を高画質ハードウェアゼロコピー HEVC・高応答ドラッグへ刷新：macOS `ScreenCaptureKit` の NV12 ゼロコピー取得と偶数解像度アラインメント（奇数高さウィンドウで HEVC が失敗し H.264 へフォールバックする不具合を解消）およびクライアント側 `AVSampleBufferDisplayLayer` ハードウェア描画をアプリ共有にも解放。ウィンドウ原点キャッシュとドラッグ開始アンカー固定・125Hz 追従により、操作引っかかりと座標ドリフトを根絶しました。
- アプリ共有中の macOS ネイティブ複数タブアプリ（ターミナル、Finder、Safari 等）でタブ切替クリックが無反応になる／灰色停止する不具合を修正：クリック前にスレッドセーフな CoreGraphics Z オーダー判定で背面の対象ウィンドウを自動前面化し、`NSWindowTabGroup` でタブ切替時に切り替わる兄弟 `CGWindowID` を自動追跡して映像ストリームをシームレスに追従させます。

## 0.2.17

### 中文
- 修复 Windows 高 DPI 下被控端远程悬浮框收起态竖向小把手被 Win32 最小窗口宽度（`SM_CXMINTRACK`）拉宽溢出屏幕右侧的问题：收起态窗口在 Windows 上使用安全透明宽容器，实体 `36×52` / `104×28` 小把手采用显式定宽并按吸附边精准对齐（零白角、完整保留蓝色星标与三格信号阶梯），同时全局光标 Hover 命中区精确限定为可见实体矩形避免透明区误触。

### English
- Fixed Windows host floating status pill collapsed handles being clipped off-screen by Win32 `SM_CXMINTRACK`: kept the transparent collapsed HWND safely wider than the OS minimum tracking width on Windows while rendering the solid `36×52` / `104×28` edge handle at explicit size aligned to its snapped edge (preserving full Deneb star logo, 3-bar signal meter, and transparent corners), and scoped global cursor hover hit-testing strictly to the visible handle rectangle.

### 日本語
- Windows 環境でホスト側フローティング状態ピルの収納ハンドルが Win32 の最小ウィンドウ幅（`SM_CXMINTRACK`）により画面右端外へ押し出される問題を修正：Windows の収納ウィンドウ幅を透明余白付きで安全幅以上に保ち、実体 `36×52`／`104×28` ハンドルを吸着辺に合わせて固定サイズ描画（スターロゴ・3 段階信号・透過角を完全維持）し、グローバルカーソルのホバー判定も可視ハンドル領域のみに厳密限定しました。

## 0.2.16

### 中文
- 修复被控端远程状态悬浮框在后台非活跃状态下的交互问题：在悬浮框状态循环中接入跨平台全局光标位置命中检测，即使被控端正在操作其他前台应用，鼠标滑入贴边小把手也能立即丝滑展开、移出 400ms 后自动缩回；同时屏蔽 Windows 首次弹出时的系统布局 `OnMove` 误触发，保证初连完整展示 2.5 秒后再从容贴边收起。
- 消除跨公网高抖动弱网 60fps 远程桌面下的连环 IDR 关键帧风暴：将发送队列 P 帧抗抖动缓冲上限由 8 帧（133ms）提升至 24 帧（400ms，仍受字节硬上限约束）并将弱网恢复节流调整为 1.8 秒，平稳吸收 150–350ms 公网瞬时波动，大幅降低码率尖刺与画面停顿。

### English
- Fixed background hover expansion and initial Windows placement for the host floating status pill: wired cross-platform global cursor hit-testing into the 40ms dock loop so sliding onto a collapsed edge handle expands reliably even while another app holds foreground focus, and guarded initial window placement against spurious OS `OnMove` events so Windows holds the full 2.5s intro banner before snapping neatly to the right edge.
- Eliminated cascading IDR keyframe storms over high-jitter public Wi-Fi links at 60fps: raised the real-time video sender queue P-frame headroom from 8 frames (133ms) to 24 frames (400ms, still bounded by byte caps) and extended recovery keyframe throttling to 1.8s so transient 150–350ms wireless jitter drains smoothly without bitrate spikes or stalls.

### 日本語
- ホスト側フローティング状態ピルのバックグラウンド時ホバー展開と Windows 初期配置を修正：40ms ドックループにクロスプラットフォームのグローバルカーソル当たり判定を組み込み、他アプリが前面にある状態でも収納ハンドルへのホバーで確実に滑らか展開・離脱 400ms 後に自動収納できるようにしました。あわせて Windows 起動直後のシステム `OnMove` 誤検知を抑止し、初期 2.5 秒のフル表示後に右辺へ正しく収納します。
- 高ジッター公衆 Wi-Fi 下の 60fps リモートデスクトップで発生する連鎖 IDR キーフレーム嵐を解消：送信キューの P フレーム保持上限を 8 フレーム（133ms）から 24 フレーム（400ms、バイト上限は維持）へ引き上げ、回復キーフレーム抑制間隔を 1.8 秒へ調整することで 150〜350ms の瞬間揺らぎを安定吸収します。

## 0.2.15

### 中文
- 根治跨公网高抖动 Wi-Fi 下的远程桌面掉帧与码率延迟过山车：收紧 `denebd` 39810 双跳桥接内核写缓冲与 `TCP_NOTSENT_LOWAT` 反压并缩小转发块，消除外网拥塞时的发送队列积压；ABR 新增轻载抖动基线与冷启动采样保护，避免 Wi-Fi 正常周期抖动误砍码率与降分辨率；扩展跨网直连 VSync Pacer 抗抖动窗与自适应补水步长，并将顶栏码率与延迟切换为平滑遥测、拆出独立剪贴板协程避免阻塞鼠标输入。
- 彻底修复 macOS 终端（Terminal）多标签页点击无反应与原生应用操作失灵：被控端鼠标与键盘注入改用常驻 `HIDSystemState` 事件源，补齐配对递增 `kCGMouseEventNumber`、点击前精确 `MouseMoved` 预定位、`kCGEventFlagMaskNonCoalesced` 及完整设备级修饰位，点击切换标签页与长按拖拽窗口均稳定生效。
- 打通 macOS 远程桌面全量快捷键透传（含 `Cmd+W`、`Cmd+Q`、`Cmd+T`、`Cmd+Shift+]`、`Ctrl+Tab`、`Cmd+K` 等）与双向图文剪贴板穿透：通过窗口级本地 `NSEvent` 监听在应用菜单拦截前直接转发组合键，聚焦远程窗口时 `Cmd+W` 与 `Cmd+Q` 作用于远端而不误关本地窗口或退出本地 Deneb，同时保留中文输入法正常组合；解除剪贴板 64 条历史环永久拉黑，支持主机与被控机双向文本（1 MiB）与 PNG 图片（4 MiB）零竞态复制粘贴。
- 全面升级被控端远程状态悬浮框：支持屏幕顶/左/右三边磁吸自动隐藏（底部不吸附、多屏按当前显示器对齐）与鼠标 Hover 丝滑滑出展开；移除圆绿点，展开态与三边贴边小把手统一展示 Deneb 官方星标 Logo，并实时显示连接延迟与三格网络信号质量指示，全平台保持透明圆角零白角。

### English
- Eliminated frame drops and wild bitrate/latency swings over high-jitter cross-network Wi-Fi links: bounded both hops of the `denebd` port 39810 bridge with tight TX buffers, `TCP_NOTSENT_LOWAT`, and 16 KiB relay buffers to end Send-Q bufferbloat; added drop-free wireless jitter tracking and cold-start send-rate sampling to ABR so normal Wi-Fi variance no longer triggers bitrate collapse or encoder downscales; expanded WAN VSync Pacer stall coverage and refill cadence, smoothed titlebar RTT/bitrate telemetry, and moved clipboard polling off the mouse goroutine.
- Fixed unresponsive clicks on macOS Terminal tab bars and native AppKit controls: switched host mouse and keyboard injection to a persistent `HIDSystemState` event source with paired incrementing `kCGMouseEventNumber`, pre-click `MouseMoved` targeting, `kCGEventFlagMaskNonCoalesced`, and full device-level modifier masks so multi-tab clicking and window dragging work reliably.
- Enabled full macOS shortcut passthrough (including `Cmd+W`, `Cmd+Q`, `Cmd+T`, `Cmd+Shift+]`, `Ctrl+Tab`, and `Cmd+K`) and seamless bidirectional text/image clipboard sync: a window-scoped local `NSEvent` monitor forwards shortcut chords before the local menu bar intercepts them—sending `Cmd+W` and `Cmd+Q` to the remote host without closing the local viewer or quitting Deneb while preserving CJK IME composition; removed the 64-entry history blacklist so re-copying earlier items always syncs, and added zero-race pre-paste text (1 MiB) and PNG image (4 MiB) sync in both directions.
- Redesigned the host-side floating status pill with three-edge magnetic auto-hide (top/left/right with multi-monitor support, leaving bottom free for Dock/taskbar) and smooth hover-to-expand transitions; replaced the plain green dot with the official Deneb star logo across both expanded and collapsed edge handles, and added live RTT plus a 3-bar network quality indicator with crisp transparent corners across macOS and Windows.

### 日本語
- 高ジッター Wi-Fi 越しリモートデスクトップのフレーム落ちとビットレート／遅延の乱高下を根治：`denebd` 39810 番ポートの 2 ホップ中継に低送信バッファ・`TCP_NOTSENT_LOWAT`・16 KiB 転送単位を適用して送信キュー滞留を解消。ABR に無線ジッター基底推定とコールドスタート送信速度補完を追加し、Wi-Fi 周期揺らぎによる誤った解像度低下を防止。WAN VSync Pacer の揺らぎ吸収幅と補充速度を拡張し、タイトルバー表示の平滑化およびクリップボード監視のマウス処理からの分離を行いました。
- macOS ターミナルのタブ切替クリック無反応やネイティブアプリの操作不良を完全修正：ホスト側のマウス・キーボード注入を常駐 `HIDSystemState` イベントソースへ移行し、連番対応する `kCGMouseEventNumber`・クリック直前の `MouseMoved`・`kCGEventFlagMaskNonCoalesced`・デバイス修飾ビットを補完し、タブ切替とウィンドウドラッグを安定動作させました。
- macOS リモートデスクトップの全ショートカット透過（`Cmd+W`・`Cmd+Q`・`Cmd+T`・`Cmd+Shift+]`・`Ctrl+Tab`・`Cmd+K` 等）と双方向テキスト／画像クリップボード同期を実現：ウィンドウ単位のローカル `NSEvent` 監視により、ローカルメニューに奪われる前にショートカットを遠隔側へ転送し（リモート画面フォーカス中の `Cmd+W`/`Cmd+Q` でもローカル側を閉じず・終了せず、日本語／中国語 IME 入力も維持）、64 件履歴リングによる再コピー遮断を解消してテキスト（1 MiB）と PNG 画像（4 MiB）の双方向即時同期に対応しました。
- ホスト側フローティング状態ピルを刷新：画面の上／左／右の 3 辺マグネット自動収納（下辺は Dock／タスクバー回避のため非吸着、マルチディスプレイ対応）とマウスホバーによる滑らかな展開に対応。緑色の丸点を廃止して展開時・収納ハンドルともに公式 Deneb スターロゴを採用し、リアルタイム遅延と 3 段階ネットワーク品質インジケーターを追加しました。

## 0.2.14

### 中文
- 彻底修复 Windows 被控端悬浮状态胶囊在浅色模式下四个圆角外侧露出纯白三角的问题：将 `c.Root().Background(ui.Transparent)` 调整至 `colors(c)`（其内部调用 `c.SetTheme` 会将根背景重置为主题底色）之后，使 Windows DirectComposition 按像素保留全透明外角，并补充浅色模式四角 `Alpha = 0` 光栅回归单测与 Windows 实机逐像素验证。

### English
- Completely eliminated white corner artifacts around the Windows host floating status pill in light mode: moved `c.Root().Background(ui.Transparent)` after `colors(c)` (whose `c.SetTheme` reset the root fill back to opaque theme background) so Windows DirectComposition preserves true per-pixel alpha outside the rounded capsule, verified by light-mode corner-alpha unit tests and real Windows screenshot pixel inspection.

### 日本語
- Windows ホスト側のフローティング状態ピルでライトモード時に四隅の外側が白く欠ける問題を完全修正：`c.Root().Background(ui.Transparent)` を `colors(c)`（内部の `c.SetTheme` がルート背景を不透明なテーマ背景色へ上書き）の後ろへ移動し、Windows DirectComposition で丸角外側の透過を厳密に保持するようにしました。ライトモードの四隅アルファ検証単体テストおよび Windows 実機ピクセル検査で確認済みです。

## 0.2.13

### 中文
- macOS 观看端全面升级为原生 `AVSampleBufferDisplayLayer` 硬件零拷贝直渲与自适应抗周期抖动 VSync Frame Pacer：压缩码流跳过 CPU 解码回读、色彩重排与大纹理上传，单帧处理耗时从最高 47 ms 降至 0.2 ms 以内、主线程重绘从 60 Hz 降至 4 Hz；自动识别并平滑桥接 Wi-Fi / macOS AWDL 524 ms 周期离信道停顿，实测 60 fps 满帧输出零冻帧，全链路打通 4K/5K/6K（6144 px）与 60/120/240 fps 档位及 Wi-Fi WMM QoS / `TCP_NOTSENT_LOWAT` 内核低延迟调优。
- 根治 1.5–5 Mbps 弱网帧率骤降与锯齿抖动：Apple Silicon HEVC 切换为原生硬件 `ConstantBitRate` 零跳帧码控（彻底告别 `EnableLowLatencyRateControl` 在高动态弱网下丢弃 50%–85% 帧的硬限流），同步修复 ABR 假应用受限死锁、大 IDR 拥塞上报缺失、同向升档重置计时器与弱网首帧 IDR 过载问题，在 5M / 3M / 1.8M 弱网及带宽突变恢复场景下均稳定死保 60 fps。
- 彻底修复 macOS 远程长按标题栏拖拽窗口、连续画画不断笔与拖选文字：客户端全量鼠标事件改为严格 FIFO 单协程有序队列（250 Hz 拖拽事件 + 尾包补发 + 失焦自动释放按键），被控端补齐 `kCGMouseEventClickState` 与 `DeltaX/DeltaY` 注入及拖拽态兜底；同时修复 Windows 被控端悬浮状态胶囊四周白角漏边问题，并将全平台默认位置调整至屏幕工作区右上角。

### English
- Upgraded the macOS viewer to native `AVSampleBufferDisplayLayer` zero-copy hardware rendering paired with an adaptive VSync Frame Pacer: compressed H.264/HEVC frames bypass CPU readback, channel permutation, and texture uploads—cutting per-frame handling from up to 47 ms to <0.2 ms and dropping UI thread repaints from 60 Hz to 4 Hz—while automatically bridging periodic Wi-Fi / macOS AWDL 524 ms off-channel stalls for steady 60 fps with zero freezes; unlocked end-to-end 4K/5K/6K (6144 px) at 60/120/240 fps along with Wi-Fi WMM QoS and `TCP_NOTSENT_LOWAT` kernel tuning.
- Fixed weak-network FPS collapse and sawtooth oscillation across 1.5–5 Mbps links: switched Apple Silicon HEVC to native hardware `ConstantBitRate` zero-drop rate control (replacing `EnableLowLatencyRateControl` which silently dropped 50%–85% of frames on high-motion scenes), resolved the ABR false app-limited deadlock, big-IDR congestion blind spot, same-direction upscale timer resets, and oversized recreate keyframes so 5M / 3M / 1.8M links and bandwidth step transitions all hold a steady ~60 fps.
- Fixed macOS press-and-hold window dragging, continuous drawing, and text drag selection: viewer mouse events now travel through a strict FIFO worker (250 Hz `MouseDrag` with trailing flush and blur release) while the host injects `kCGMouseEventClickState` and `DeltaX/DeltaY` with pressed-state drag promotion; also eliminated white corner artifacts around the Windows host floating pill and moved its default anchor to the top-right of the primary work area.

### 日本語
- macOS ビューアをネイティブ `AVSampleBufferDisplayLayer` によるゼロコピーハードウェア直接描画と適応型 VSync Frame Pacer へ刷新：圧縮ストリームが CPU 読み戻し・色配列変換・テクスチャ転送をバイパスし、1 フレーム処理時間を最大 47 ms から 0.2 ms 未満へ、UI スレッド再描画を 60 Hz から 4 Hz へ削減。Wi-Fi / macOS AWDL の 524 ms 周期オフチャネル停止も自動吸収してフリーズゼロの滑らかな 60 fps を維持し、4K/5K/6K（6144 px）・60/120/240 fps 全経路および Wi-Fi WMM QoS / `TCP_NOTSENT_LOWAT` 最適化に対応しました。
- 1.5〜5 Mbps の低帯域環境でのフレームレート急落と振動を根治：Apple Silicon HEVC をハードウェアドロップなしのネイティブ `ConstantBitRate` 制御へ切替え（高動き場面で 50〜85% のフレームを落としていた `EnableLowLatencyRateControl` を置換）、ABR の誤アプリ律速デッドロック・大型 IDR の輻輳未検知・同方向解像度復帰タイマー初期化・切替初回 IDR 肥大を修正し、5M / 3M / 1.8M や帯域急変時でも安定した 60 fps を維持します。
- macOS のタイトルバー長押しウィンドウ移動・連続描画・テキストドラッグ選択を完全修正：ビューアのマウス入力を厳密な FIFO 順序キュー（250 Hz `MouseDrag`＋終端補完＋フォーカス喪失時のボタン自動解放）へ統合し、ホスト側で `kCGMouseEventClickState`・`DeltaX/DeltaY` 注入と押下中ドラッグ補正を実装。さらに Windows ホストのフローティングピルの四隅白欠けを解消し、デフォルト配置を画面作業領域の右上へ変更しました。

## 0.2.12

### 中文
- 紧急根治 v0.2.11 异步编码路径下 `CVPixelBuffer` 闭包置空泄漏导致 5 帧后画面永久冻死与无法看到输入响应的致命缺陷：改为独立转交标志释放 `ReleaseBuf`，100% 归还 `SCStream` 缓冲池，动态画面恢复持续满帧流畅输出。
- 彻底清除 macOS 采集热路径每帧 8.5~13.5 ms 的隐形权限 IPC 阻塞与 4 秒首帧撕扯：缓存录屏权限（3 秒）与辅助功能权限（2 秒）校验结果，消除每帧重复跨进程查询 `tccd`；修复首帧冷启动期间 `PreferNative` 回落导致 `SCStream` 来回销毁重建的 4 秒启动黑屏，并排空冗余唤醒信号将重复空转降低 90%，同时降低光标 TIFF 轮询开销。
- 修复首帧解码冷启动（120~265 ms）污染稳态解码耗时统计触发虚假 ABR 降速的问题，加快初始帧率显示响应（200 ms），并扩展 macOS 锁屏状态识别同时兼容 `CFBoolean` 与 `CFNumber` 字典类型，确保锁屏密码与桌面中英文输入稳定可靠。

### English
- Fixed a critical regression in v0.2.11 where mutating a captured `release` closure variable leaked every async-encoded `CVPixelBuffer`, exhausting the 5-frame `SCStream` pool and freezing the remote screen after 5 frames: buffer ownership transfer now uses an explicit flag so 100% of native buffers are released back to `SCStream`.
- Eliminated 8.5–13.5 ms/frame of hidden macOS permission IPC stalls and 4-second startup thrashing: cached granted `CGPreflightScreenCaptureAccess` (3s) and `AXIsProcessTrusted` (2s) checks off the 60 Hz hot path, prevented initial-frame warmup from tearing down and recreating the NV12 `SCStream` via BGRA fallback, drained stale wakeup tokens to cut duplicate capture spins by 90%, and eased idle cursor TIFF polling.
- Stopped one-time first-frame hardware decoder cold-start latency (120–265 ms) from poisoning steady-state decode EWMA and triggering false ABR bitrate drops, accelerated initial FPS readout to 200 ms, and expanded macOS lock-screen detection to accept both `CFBoolean` and `CFNumber` values so lock-screen and desktop typing stay reliable.

### 日本語
- v0.2.11 の非同期エンコード経路でクロージャ変数 `release` の上書きにより `CVPixelBuffer` が 100% リークし、5 フレーム目で `SCStream` プールが枯渇して画面が完全フリーズする致命的な不具合を修正：明示的な所有権移譲フラグへ変更し、全フレームを確実に解放して滑らかな 60fps 連続出力を回復しました。
- macOS キャプチャのホットパスで毎フレーム 8.5〜13.5 ms 消費していた権限 IPC 阻塞と起動時の 4 秒フリーズを解消：許可済みの画面収録（3 秒）およびアクセシビリティ（2 秒）チェックをキャッシュし、初回フレーム待機中の BGRA フォールバックによる `SCStream` 破壊・再生成ループを防止、冗長な起床シグナルを排出して重複空回りを 90% 削減するとともにカーソル TIFF ポーリング負荷を低減しました。
- 初回フレームのハードウェアデコーダ起動遅延（120〜265 ms）が定常デコード統計を汚染して ABR の誤降速を招く問題を修正し、初期 FPS 表示を 200 ms へ高速化、さらに macOS ロック画面判定で `CFBoolean` と `CFNumber` の両方に対応するよう拡張しました。

## 0.2.11

### 中文
- 彻底根治 macOS 远程桌面窗口失焦引发的彩虹球未响应卡死：修复 `releaseViewerModifiers` 持锁调用 `UnmarkText` 触发互斥锁重入自死锁的致命缺陷，为客户端控制通道补齐 200ms 写超时保护避免断网半开阻塞主线程，同时为 macOS 光标辅助功能查询加上 50ms IPC 超时上限。
- 重构抗应用受限（RFC 7661）自适应码控并剥离编解码 OWD 噪声，彻底消除静态桌面锁死 29 fps / 425 Kbps 的死亡螺旋：宿主机统计真实发包速率，画面静止期间绝不拿低吞吐反向砍低目标码率；帧时间戳改在发包前打点且客户端在解码前采样、跳过大关键帧序列化毛刺，还原纯粹网络排队延迟；视频通道发送缓冲扩至 512 KiB、队列上限扩至 4 帧并保底 1.2 Mbps 以上全程 60 fps。
- 将 Apple Silicon 硬件编码与客户端解码全面升级为极致并行流水线：新增 2 级在途异步 VideoToolbox 零拷贝编码提交（`EncodeNativeAsync`）并关闭电池省电降频（`MaximizePowerEfficiency=false`），实测 2560×1664 HEVC 原生编码吞吐提升至 97.2 fps（10.29 ms/帧）；采集队列扩至 5 槽并清理分辨率热切换残留帧；客户端拆分网络读取与硬件解码双协程并行，60Hz 热路径遥测锁降频至 250ms 且缩略图检查原子短路零锁开销。

### English
- Eliminated the macOS spinning beachball freeze ("Not Responding") on viewer window blur: fixed the non-reentrant mutex self-deadlock where `releaseViewerModifiers` called `UnmarkText` while holding `v.mu`, added a 200ms write deadline on the client control channel so half-open networks can never block the UI thread, and capped macOS Accessibility caret IPC queries at 50ms.
- Rebuilt application-limited (RFC 7661) adaptive bitrate control and pure-network OWD estimation to eliminate the 29 fps / 425 Kbps death spiral on static desktops: the host now tracks actual transmitted bitrate and refuses to anchor the target ceiling to idle screen output; wire timestamps are stamped immediately before socket write and sampled before decode while skipping large IDR serialization spikes; raised video socket TX buffer to 512 KiB and queue budget to 4 frames while preserving 60 fps down to 1.2 Mbps.
- Upgraded Apple Silicon encoding and client decoding into full parallel pipelines: added 2-deep asynchronous zero-copy VideoToolbox submission (`EncodeNativeAsync`) and disabled battery power-throttling (`MaximizePowerEfficiency=false`), pushing real 2560×1664 HEVC native encode throughput to 97.2 fps (10.29 ms/frame); expanded SCStream queue depth to 5 and purged stale frames on live resolution switches; decoupled client video socket reads from hardware decode across dedicated pipelined goroutines and removed per-frame double-lock telemetry and thumbnail contention.

### 日本語
- macOS でリモートデスクトップ画面からフォーカスが外れた際にレインボーカーソルで応答なしになる致命的なフリーズを根治：`releaseViewerModifiers` がロック保持中に `UnmarkText` を呼び再入デッドロックする不具合を修正し、クライアント制御チャネルに 200ms の書き込みタイムアウト、macOS アクセシビリティのキャレット取得に 50ms の IPC タイムアウト上限を追加しました。
- アプリケーション律速（RFC 7661）対応の適応ビットレート制御と純ネットワーク OWD 推定へ刷新し、静止画面で 29 fps / 425 Kbps に固定される劣化ループを解消：ホスト側の実送信レートを計測して静止時の低スループットで目標ビットレートを潰さないよう保護し、送信直前打刻・デコード前計測・大型 IDR 除外で純粋な回線遅延のみを観測。送信バッファを 512 KiB・キュー上限を 4 フレームへ最適化し、1.2 Mbps まで 60 fps を維持します。
- Apple Silicon のハードウェアエンコードとクライアントデコードを完全並列パイプライン化：最大 2 フレーム並列の非同期ゼロコピー VideoToolbox 投入（`EncodeNativeAsync`）とバッテリー省電力スロットリング無効化（`MaximizePowerEfficiency=false`）を導入し、2560×1664 HEVC 実測スループット 97.2 fps（10.29 ms/フレーム）を達成。SCStream キューを 5 段へ拡張し解像度切替時の旧フレーム残留を除去、クライアントも受信とデコードを専用ゴルーチンで並列化し 60Hz ホットパスのロック競合を排除しました。

## 0.2.10

### 中文
- 重构远程桌面全链路低延迟编解码与弱网自适应码控：macOS 启用 Apple Silicon 硬件低延迟码控（`EnableLowLatencyRateControl`）并修复低带宽突发下限错误，帧率与码率切换改为零中断热更新，分辨率调整通过 `SCStream.updateConfiguration` 无缝生效；解码端切换真正异步硬件解码并砍掉每帧重复 GPU 纹理上传与解码线程磁盘缩略图阻塞；新增 250ms 端到端单向排队延迟梯度（OWD）与物理视口反馈驱动的连续 AIMD 码控与 3 帧实时发送队列，弱网下优先保 60fps 丝滑跟手。
- 实现跨平台远程输入法光标精准跟随与锁屏双字符根治：macOS 通过系统辅助功能实时采集远程输入框真实文字插入点（`AXBoundsForRange` + 控件框兜底），Windows 通过 `GetGUIThreadInfo` 同步，控制端将本机输入法候选框与原位预编辑条严丝合缝锚定在远程文字光标下方；同时彻底修复远程锁屏密码框输入 1 个字符出现 2 个字符的问题，并移除 macOS 多屏列表中未拼接的占位项。
- 观看端顶栏与连接详情新增实时遥测指标：顶栏设备名旁以克制的等宽数字实时显示延迟、帧率与码率（支持窄窗自动折叠与高延迟语义着色），心跳探测频率提升至 1 秒，连接详情浮层同步展示实时码率。

### English
- Rebuilt the end-to-end low-latency remote desktop video pipeline and weak-network adaptive bitrate control: enabled Apple Silicon hardware low-latency rate control (`EnableLowLatencyRateControl`) and fixed the 3.07 Mbps burst floor bug, switched FPS and bitrate adjustments to zero-stall live property updates and resolution changes to `SCStream.updateConfiguration`, moved macOS hardware decode to true asynchronous decompression, eliminated duplicate per-frame GPU texture uploads and decode-thread thumbnail disk I/O, and added a 250ms one-way queuing delay gradient (OWD) + physical viewport feedback loop with continuous AIMD bitrate control and a 3-frame real-time sender queue to keep 60fps responsive even on constrained links.
- Added native remote IME caret tracking and eliminated lock-screen double typing: macOS queries the live remote text insertion rect via Accessibility (`AXBoundsForRange` with control-frame fallback) and Windows via `GetGUIThreadInfo`, anchoring the local IME candidate window and inline preedit directly beneath the remote text cursor; disconnected text input cleanly while the remote host is locked and guarded the commit sink so lock-screen password fields never double-type, while removing the unimplemented combined-screen placeholder on macOS.
- Added live telemetry to the viewer titlebar and connection details: displays crisp tabular-numeral latency, FPS, and live bitrate beside the device name with latency severity tinting and narrow-window compaction, increases ping cadence to 1 second, and adds live bitrate to the connection details popover.

### 日本語
- リモートデスクトップの低遅延エンコード／デコードと低帯域向け適応ビットレート制御を全面刷新：Apple Silicon のハードウェア低遅延レート制御（`EnableLowLatencyRateControl`）を有効化して低帯域バースト下限の不具合を修正し、FPS・ビットレート変更の無停止ホット更新と `SCStream.updateConfiguration` による解像度切替を導入。非同期ハードウェアデコード化および毎フレームの重複 GPU テクスチャ転送・サムネイル保存の非同期化に加え、250ms 周期の片道遅延勾配（OWD）と物理ビューポート通知に基づく連続 AIMD 制御と最大 3 フレーム送信キューで、不安定な回線でも 60fps の滑らかさを維持します。
- リモート IME キャレット追従の実装とロック画面での二重入力バグを根治：macOS はアクセシビリティ（`AXBoundsForRange`＋フォールバック）、Windows は `GetGUIThreadInfo` でリモート側の実際の入力カーソル位置をリアルタイム同期し、ローカル日本語／中国語 IME 候補ウィンドウと未確定文字列をリモート入力位置の真下へ正確に配置。ロック画面時のテキスト入力経路を切断・二重ガードしてパスワード欄の重複入力を完全に解消し、macOS の未実装な「すべての画面」項目を整理しました。
- ビューア上部バーと接続詳細にリアルタイム計測を追加：デバイス名の横に等幅数字で遅延・FPS・リアルタイムビットレートを表示（狭いウィンドウでは自動省略・高遅延時は警告色）、ping 周期を 1 秒へ短縮し、接続詳細ポップオーバーにもリアルタイムビットレートを追加しました。

## 0.2.9

### 中文
- 重构 macOS 权限引导伴随浮窗定位与磁吸跟随机制：独立于主窗口帧循环高频追踪系统设置窗口，支持多显示器工作区精确右栏对齐、底部空间不足或遇到程序坞自动翻至正上方，并在系统设置被其他应用遮挡时自动隐藏避让；启用非激活面板，点击与拖拽时不再弹出主窗口遮挡系统设置。
- 按 macOS 原生系统设置样式重写伴随浮窗与拖拽框：启用系统原生液态玻璃/毛玻璃材质与连续大圆角，实时跟随系统强调色与浅/深色外观；拖拽框改用系统设置同款分组卡片并调用系统原生应用图标与 48px 拖拽预览，配合原生胶囊按钮与玻璃圆钮彻底消除违和感。
- 彻底完善权限引导交互闭环：修复刚打开「录屏与系统录音」即误催重启的问题，清晰区分「已有直接开开关」与「无条目拖入添加」两条路径；新增拖拽进行态即时强调色反馈与落点区域校验，列表外误松手给出轻提示而不误切重启态，仅确认落入列表后升级为重启主操作。

### English
- Rebuilt macOS permission companion panel tracking and alignment: tracks System Settings on its own main-thread loop independently of occluded main-window frames, aligns flush to the right permission pane across multi-display work areas, flips cleanly above when near the bottom edge or Dock, auto-hides when System Settings is occluded by other apps, and uses a non-activating panel so clicking or dragging never raises the Deneb main window over System Settings.
- Rewrote the companion panel and drag item to match native macOS System Settings styling: adopts native Liquid Glass / system vibrancy with continuous corners, follows the live macOS accent color and light/dark appearance, renders the drag tile as a native Inset Grouped app row with the system NSWorkspace app icon and crisp 48px drag preview, and pairs native PushButton and glass circular controls.
- Completed the permission guidance interaction flow: fixed prematurely jumping to the relaunch prompt right upon opening Screen Recording, clarified toggling existing entries versus dragging Deneb.app in, added immediate accent feedback while dragging plus drop-zone coordinate validation so releases outside the list show a brief gentle hint instead of falsely switching to relaunch.

### 日本語
- macOS 権限ガイドのコンパニオンパネル追従と整列を刷新：メインウィンドウが隠れていても独立したメインスレッドループでシステム設定ウィンドウへ滑らかに磁着追従し、マルチディスプレイ対応の右ペイン整列、下端や Dock 接近時の上側自動反転、他アプリによる遮蔽時の自動非表示を実現しました。非アクティブパネル化によりクリックやドラッグ時に Deneb 本体がシステム設定を覆うこともありません。
- システム設定のネイティブスタイルに合わせてデザインを全面刷新：macOS ネイティブの Liquid Glass / バイブランシーと連続角丸を採用し、システムのアクセントカラーとライト／ダーク外観に自動追従。ドラッグ枠はシステム設定と同等のグループカード形式とし、NSWorkspace 由来の純正アプリアイコンと鮮明な 48px ドラッグプレビュー、ネイティブボタンとガラス丸ボタンで統一しました。
- 権限設定のインタラクションを徹底改善：「画面収録」を開いた直後に誤って再起動を促す不具合を修正し、既存項目のスイッチ操作とドラッグ追加の両導線を明確化。ドラッグ中の強調表示とドロップ領域判定を追加し、リスト外での誤ドロップ時は軽い案内のみを表示して誤遷移を防ぎます。

## 0.2.8

### 中文
- 修复远端锁屏时密码框消失与无法输入密码的问题：点击锁屏画面不再误建虚拟扩展副屏，仅在真实合盖无屏时启用虚拟屏；锁屏状态下直发物理按键绕过本机输入法，可稳定输入密码解锁，并新增后台自动恢复被控端注册与多屏状态实时同步。
- 彻底修复多应用切换、窗口标签与返回桌面流程：切换单应用、点选同应用多窗口标签或一键返回完整桌面均即时生效，不再卡在旧画面或互踢断开；无可见窗口的应用自动过滤或优雅回滚提醒，单应用顶栏新增「返回桌面」按钮，展开设置浮层自动刷新完整可滚动应用列表。
- 优化远程画面与浮层视觉细节：消除单应用窗体四角黑块并补齐四边等距留白与圆角投影，全桌面舞台改用深色底边消除左右白边；修复受控端贴顶胶囊延迟弹出、轻提示跨边、深浅切换标签闪烁及断开后「上次画面」未及时更新缩略图的问题。

### English
- Fixed disappearing lock-screen password prompts and broken password typing: clicking a locked screen no longer spawns an unintended virtual display (reserved strictly for closed-lid clamshell hosts); lock-screen typing bypasses local IME to send physical keycodes reliably, with automatic background host re-registration and live display-list sync.
- Fixed single-app switching, multi-window tabs, and returning to the full desktop: switching apps, selecting window tabs, or returning to the full desktop now updates the live stream immediately without freezing on stale frames or kicking existing sessions; windowless apps are filtered or roll back cleanly with a notice, single-app toolbars add a one-click Return to Desktop button, and opening settings refreshes the full scrollable app list.
- Refined remote canvas and overlay details: eliminated black corners on single-app windows with symmetric padding and rounded shadows, switched full-desktop pillarboxes to a dark canvas, and fixed delayed host presence pills, letterbox-straddling notices, theme-switch tab flashes, and missing last-frame thumbnails on zero-copy disconnect.

### 日本語
- ロック画面でパスワード欄が消える不具合と入力不可を修正：ロック中の画面クリックで仮想ディスプレイを誤起動しないよう修正（真のクラムシェル時のみ起動）し、ロック中はローカル IME を迂回して物理キー入力を確実に送信します。バックグラウンドでのホスト再登録復旧とディスプレイ一覧のリアルタイム同期も追加しました。
- アプリ切替・複数ウィンドウタブ・デスクトップ復帰を根本修正：単一アプリへの切替、同一アプリのウィンドウタブ選択、デスクトップ全体への復帰が即座に反映され、古い画面で固まったり既存セッションを切断したりしなくなりました。表示ウィンドウのないアプリは除外または通知付きで復帰し、上部バーに「デスクトップに戻る」ボタンを追加、設定メニュー展開時に全アプリ一覧を自動更新します。
- 画面表示と細部の品質を改善：単一アプリ四隅の黒欠けを解消し均等余白と角丸シャドウを整備、全画面モードの左右の白帯をダーク背景へ統一しました。被制御側カプセルの表示遅延、通知の境界またぎ、テーマ切替時のタブちらつき、切断時の最新サムネイル未保存もあわせて修正しました。

## 0.2.7

### 中文
- 支持远端无感自动唤醒与合盖流畅控制：连接远程桌面或点击画布、按键盘时自动唤醒休眠显示器，并在会话期间持续防止息屏；合盖无外接显示器时自动启用虚拟显示器托底输出画面，断开连接后自动销毁归位，全程无需弹窗操作。
- 彻底消除远程桌面双光标重影与追尾：修复鼠标滑到标题栏或移出窗口时画布边缘残留假光标的问题，并改用双端折线轨迹识别过滤高速滑鼠回声，仅在纯观看或对方本机真实移动鼠标时呈现远端光标，本端接管瞬间零重影。

### English
- Seamless remote display wake and clamshell support: connecting, clicking the canvas, or pressing a key automatically wakes sleeping displays and keeps them awake during the session; closed laptops without external monitors automatically spin up a virtual display for uninterrupted desktop streaming and clean it up on disconnect, with zero popups.
- Eliminated duplicate and trailing cursors during remote control: stopped ghost cursors from appearing at the canvas edge when moving onto the titlebar or outside the window, and added dual-side motion-trail filtering so fast pointer sweeps never spawn lagging echoes while genuine remote host movement still appears cleanly.

### 日本語
- リモート画面の自動復帰とクラムシェル対応：接続時や画面クリック・キー入力時にスリープ中のディスプレイを自動で復帰し、セッション中はスリープを防止します。外部モニターなしで閉じているMacBookでも仮想ディスプレイを自動起動して映像を途切れさせず、切断時に自動で片付けます。
- リモート操作時の二重カーソルと残像を根本解消：タイトルバーやウィンドウ外へ移動した際に画面端へ偽カーソルが残る不具合を修正し、双方向の軌跡フィルタリングで高速移動時の残像誤判定を排除しました。閲覧専用や相手側の実操作時のみ遠隔カーソルを表示します。

## 0.2.6

### 中文
- 彻底修复局域网直连高延迟与掉帧问题：重写 macOS 硬件编码码率控制、解码实时调度与低延迟视频发送缓冲，并消除查看器高频重绘与鼠标发送阻塞，直连场景稳定保持 60 / 120 fps 顺滑操控。
- 修复操作时鼠标锁定为文字「I」光标并支持实时显示对方鼠标：修正画布输入法覆写光标状态的问题，重写 macOS 光标形态识别并新增 60 Hz 光标同步与多屏原点校准；对方在本机移动鼠标时立即在画面上平滑呈现，本端接管后自动隐去无重影。
- 重构远程桌面设置浮层滚动条与列表间距：调整内外留白与轨道位置，让滚动条贴靠卡片右缘留白槽，彻底消除遮挡开关、勾选标记、应用悬停高亮及连接详情数值的问题。

### English
- Fixed severe latency and frame drops on direct LAN connections: rebuilt macOS hardware bitrate control, real-time decoding, and low-latency video send buffering while decoupling viewer redraws and pointer input, keeping 60 / 120 fps smooth and steady.
- Fixed stuck text I-beam cursor and made remote host mouse activity visible: stopped IME handling from overriding the canvas cursor, replaced macOS cursor detection with reliable shape matching and 60 Hz multi-display sync, and smoothly show the host cursor whenever the remote user moves it, hiding automatically once you take over.
- Refined the remote desktop settings popover layout and scrollbar placement: moved padding inside the scroll viewport so the scrollbar sits cleanly in the outer right gutter without overlapping toggles, checkmarks, hover highlights, or connection telemetry.

### 日本語
- LAN直接接続時の遅延とフレーム低下を根本修正：macOSハードウェアエンコードのビットレート制御・リアルタイムデコード・低遅延送信バッファを刷新し、ビューアー描画とポインタ送信の競合を解消して 60 / 120 fpsを安定維持します。
- 操作時にカーソルが文字入力「I」に固定される不具合を修正し、相手側のマウス操作を表示：入力メソッド処理によるカーソル上書きを解消し、macOSのカーソル形状認識と 60 Hz同期・マルチディスプレイ座標補正を刷新。相手が本体でマウスを動かすと画面上に滑らかに表示され、自分が操作を再開すると自動で非表示になります。
- リモートデスクトップ設定ポップオーバーのスクロールバーと余白を修正：内余白をスクロール領域の内側へ移し、スクロールバーを右端の余白に収めることで、スイッチ・チェックマーク・ホバー背景・接続詳細の数値との重なりを解消しました。

## 0.2.5

### 中文
- 新增 macOS「系统设置」伴随拖拽授权横条：点击去授权打开系统设置后，在其右侧权限列表正下方自动吸附弹出原生 macOS 风格引导横条，直接按住 `Deneb.app` 图标向上拖入列表即可完成授权，并自动接力跳转下一步。
- 精准防拖错引导与一键兜底：在「录屏与系统录音」页面明确区分上方主列表与下方「仅系统录音」分区，避免误拖；拖入后自动检测生效或提供一键重启与旧授权记录重置入口，贴近屏幕底边时自动翻转贴靠上方，关闭系统设置后自动收起。

### English
- Native macOS companion drag bar for effortless permission setup: when opening System Settings to authorize Deneb, a native-style floating bar anchors directly below the permission list—just drag the `Deneb.app` chip straight up into the list and Deneb automatically advances to the next step.
- Clear drop guidance and one-click recovery: highlights the top Screen Recording list versus the lower “System Audio Recording Only” section to prevent mis-drops, detects completion automatically or offers one-click relaunch and stale-entry reset, flips above System Settings near the screen bottom, and dismisses when Settings closes.

### 日本語
- macOS「システム設定」に寄り添うネイティブ風ドラッグバーを新設：権限設定を開くと権限リストの真下に自動で吸い付くフローティングバーを表示。`Deneb.app` アイコンをそのまま上のリストへドラッグするだけで許可でき、次のステップへ自動で進みます。
- 誤ドロップ防止ガイドとワンクリック復旧：「画面とシステムオーディオ録音」と下部の「システムオーディオ録音のみ」の違いを明示して迷いを解消。許可の即時検知・ワンクリック再起動・古い記録のリセットを備え、画面下端では上側へ自動反転し、設定を閉じると自動で消えます。

## 0.2.4

### 中文
- 原生 60 / 120 fps 超流畅硬件串流与接近原生画质：升级 macOS 零拷贝硬件采集与编码（NEON 加速及 BT.709 / sRGB 色彩校准），并在 Windows 上引入 DXGI 桌面采集与并行硬件编码，支持 60 / 120 fps 双档切换，彻底消除画面发灰、卡顿与高资源占用，原画模式下点对点呈现高清细节。
- 彻底修复输入法与双向剪贴板冲突：补全全键盘键码映射与中文/英文输入法组词隔离，接管系统复制、粘贴、剪切、全选与撤销快捷键并自动释放失焦残余修饰键；支持被控端反向实时回传剪贴板与防回声保护，未聚焦不覆盖本机内容，粘贴时即时同步。
- 修复查看器菜单点击、专业模拟光标与真实应用图标：解决设置菜单无法点击及关闭菜单穿透误触远端的问题，菜单内新增帧率切换与流畅开关反馈；提供清晰高对比模拟光标并保持原始比例 1:1 坐标映射；修复 macOS 应用图标泛绿模糊，展示正向高清彩色图标。
- 跨版本无感继承系统权限与全新权限引导体验：macOS 正式包启用长期稳定代码签名，后续升级无需反复重新授权；新增居中系统权限引导弹窗、顶栏轻提醒胶囊与首次引导权限页，支持返回窗口即时刷新、旧授权记录一键重置、安装包目录提醒及一键重启。

### English
- Native 60 / 120 fps hardware streaming with crisp, true-to-source color: upgraded macOS to zero-copy hardware capture and encoding with NEON acceleration and BT.709 / sRGB color calibration, and added DXGI Desktop Duplication plus parallel hardware encoding on Windows; switch between 60 and 120 fps with zero washed-out haze, stutter, or heavy CPU load, preserving native Retina sharpness in Original mode.
- Seamless IME input and bidirectional clipboard sync: completed full keycode mapping and CJK composition isolation, wired system Copy/Paste/Cut/Select All/Undo commands with automatic modifier release on focus loss, and added two-way echo-safe clipboard sync that never overwrites local content while unfocused and pushes fresh content right before pasting.
- Clickable viewer menu, crisp simulated cursor, and accurate app logos: fixed unclickable viewer settings and click-through when dismissing the popover, added a live frame-rate switcher and smooth toggle feedback, rendered a sharp simulated remote cursor with true aspect-ratio 1:1 pointer mapping, and fixed green-tinted blurry macOS app icons.
- Seamless macOS permission persistence across updates and guided setup: signed macOS releases with a long-lived stable identity so updates retain Screen Recording and Accessibility permissions automatically; introduced a centered permission guide, subtle top-bar reminder pill, and onboarding permission step with instant focus refresh, one-click stale-entry reset, installer-volume warning, and quick relaunch.

### 日本語
- ネイティブ 60 / 120 fps の滑らかなハードウェア配信と自然な発色：macOS でゼロコピーのハードウェア取得・エンコード（NEON 高速化と BT.709 / sRGB 色補正）へ刷新し、Windows でも DXGI デスクトップ取得と並列ハードウェアエンコードを導入。60 / 120 fps の切替に対応し、白っぽさやカクつき・高負荷を解消して原画モードで高精細に表示します。
- IME 入力と双方向クリップボードの競合を解消：フルキーコード変換と日本語・中国語 IME の変換中保護を実装し、コピー／貼り付け／切り取り／全選択／元に戻すコマンドとフォーカス喪失時の修飾キー自動解放に対応。双方向クリップボード同期もエコー防止付きで整備し、非フォーカス時にローカル内容を上書きせず貼り付け直前に即時同期します。
- ビューアーメニュー操作・模擬カーソル・実アプリアイコンを修正：設定メニューがクリックできない不具合とメニュー閉鎖時の誤クリック透過を解消し、フレームレート切替と滑らかなスイッチ反応を追加。高精細な模擬カーソルと元比率 1:1 座標マッピングを採用し、macOS アプリアイコンの緑変・ぼやけを修正しました。
- アップデート後も権限を引き継ぐ安定署名と新権限ガイド：macOS 正式版に長期固定の安定コード署名を適用し、今後の更新時に画面収録・アクセシビリティ権限を再付与する必要をなくしました。中央の権限ガイドモーダル、上部リマインダーカプセル、初回オンボーディング権限ステップを新設し、復帰時の即時更新・旧権限リセット・インストーラー起動警告・ワンクリック再起動を備えています。

## 0.2.3

### 中文
- 修复 macOS 远程画面红蓝反色并升级至原生 60fps 硬件流：按真实像素字节序零翻转读取画面并切换至 `SCStream` 持续推流采集，配合精准帧步调与解码缓冲复用，画面色彩准确、流畅度大幅提升；同步修复断开瞬间可能触发的队列竞态崩溃。
- 自有设备默认开启远程桌面并打通操控授权：同账号设备默认以「自有设备直连」开启远程桌面，无需逐台手动打开；被控端缺少辅助功能权限时悬浮条直接提供「授权控制」并在授权后自动解锁操控无需重连，控制端查看器清晰说明仅观看原因。
- 重塑唯一贴顶被控胶囊、补齐应用图标并移除多余标签栏：彻底消除主窗与独立浮窗的双重胶囊，改为单一紧凑的深色贴顶可拖拽指示胶囊；实时提取并展示 macOS 运行中应用的真实图标，全桌面模式隐藏多余的窗口标签条。
- 补全「我的设备」远程桌面入口与未加入局域网拓扑连线：「我的设备」卡片底部新增本机状态与在线设备一键连接入口；查看本机尚未加入的局域网时完整绘制设备与中转球拓扑连线，并在空闲区域提供「拖入本机加入」虚线锚点（支持拖拽吸附与点击直入）。

### English
- Fixed macOS red/blue color inversion and upgraded to native 60fps streaming: respects exact `CGBitmapInfo` pixel layouts with zero blind channel swapping, switches capture to continuous `SCStream` with frame-pacing and decoder buffer reuse, and fixes a disconnect-time video queue panic.
- Remote desktop on by default for your own devices with smoother control authorization: own devices now default to Own-Direct access out of the box; when Accessibility permission is missing, the host pill offers one-click "Allow control" and automatically upgrades active sessions to full control once granted, while the viewer explains why a session is view-only.
- Single compact top-center host pill, real app logos, and cleaner full-desktop viewer: eliminated duplicate host banners in favor of one sleek draggable dark top pill; macOS hosts now stream real cached app icons for the app switcher, and full-desktop mode hides the redundant window tab strip.
- Direct Remote Desktop shortcuts in My Devices and topology links for unjoined LANs: My Devices cards now include one-click connect and host status entries; LAN canvases you haven't joined yet render live device/relay topology cables and a smart non-overlapping dashed anchor to drag or click this computer right in.

### 日本語
- macOS の赤青色反転を修正しネイティブ 60fps ストリームへ刷新：`CGBitmapInfo` の正確な画素配列を読み取り `SCStream` の連続キャプチャとデコーダバッファ再利用へ移行し、自然な発色と滑らかな 60fps を実現。切断時のキュー競合クラッシュも修正しました。
- 自分の端末でリモートデスクトップを既定で有効化し操作権限フローを改善：同一アカウントの端末は初期設定から「自分の端末のみ直連」で利用可能に。アクセシビリティ権限が未許可のときはホスト側カプセルの「操作を許可」から許可でき、許可後は再接続なしで自動的に操作可能へ切り替わります。
- 単一のコンパクトなホスト上部カプセル・実アプリアイコン・余分なタブバー整理：重複していた 2 重カプセルを廃止しドラッグ可能な単一のダーク上部カプセルに刷新。macOS 稼働アプリの実アイコンを取得・表示し、フルデスクトップ表示時の不要なウィンドウタブバーを非表示にしました。
- 「自分のデバイス」のショートカット追加と未参加 LAN のトポロジー接続線表示：カード下部にリモートデスクトップ状態とワンクリック接続を配置。未参加の LAN キャンバスでも端末・中継サーバーの接続線を描画し、ドラッグまたはクリックで参加できる破線アンカーを表示します。

## 0.2.2

### 中文
- 补齐远程桌面 macOS 系统授权与开关持久化：开启本机远程桌面会自动保存并在重启后恢复；缺少权限时立即触发 macOS 原生屏幕录制与辅助功能授权，本机卡片与详情首屏提供一键「去授权」直达系统设置、自动刷新状态及快捷重启；对方未授屏幕录制时直接提示，不再黑屏等待。
- 重塑远端设备的「远程桌面」详情页并支持最后一帧预览：会话连接后自动缓存设备最后一帧画面，再次进入详情即可预览上次桌面画面与单应用快捷入口，未开启或离线状态下展示更协调的占位舞台。
- 优化安装命令展示与卡片悬停间距：「用我自己的服务器」与「添加 Linux 服务器」的长命令默认折叠为单行预览并保留一键复制，按需展开后提供多行终端语法高亮；修复设备卡片无服务时「+ 添加服务」与远程桌面悬停行之间缺少间隔的问题。

### English
- Native macOS remote desktop permissions and persistence: host toggle and settings now persist across restarts; enabling remote desktop triggers native Screen Recording and Accessibility prompts, adds one-click Allow shortcuts on both the device card and detail view with live status refresh and quick relaunch, and reports missing host screen recording clearly instead of hanging on a black screen.
- Redesigned peer Remote Desktop detail view with last-frame preview: automatically caches the latest remote screen thumbnail between sessions, pairs it with a crisp status overlay and single-app launch shortcuts, and replaces empty boxes with a balanced placeholder stage when unavailable.
- Collapsible syntax-highlighted install commands and card spacing polish: relay and Linux server install commands collapse into a clean one-line summary by default while keeping one-click copy, expanding smoothly into a syntax-highlighted terminal block on demand; added breathing room between "+ Add service" and the hovered Remote Desktop row.

### 日本語
- macOS のリモートデスクトップ権限要求と設定永続化に対応：ホストのオン／オフや設定を再起動後も保持し、有効化時にネイティブの画面収録・アクセシビリティ許可ダイアログを起動。デバイスカードと詳細画面からワンクリックでシステム設定へ移動・自動更新・再起動でき、画面収録未許可時は黒画面ではなく明確に案内します。
- 相手端末の「リモートデスクトップ」詳細画面を刷新し前回画面プレビューを追加：接続時の最新フレームをローカルにキャッシュして次回表示し、単一アプリ起動ショートカットを併設。未有効・オフライン時も整ったプレースホルダーを表示します。
- インストールコマンドの折りたたみ・シンタックスハイライトとホバー余白を改善：中継サーバーや Linux サーバー追加の長いコマンドを既定で 1 行サマリーに収め（ワンクリックコピー対応）、展開時に構文ハイライト付きで整形表示。サービス未登録時の「+ サービスを追加」とリモートデスクトップ行のホバー間隔も修正しました。

## 0.2.1

### 中文
- 重塑远程桌面窗口与连接体验：独立查看器支持顶栏自由拖拽并对齐原生标题栏；自动识别旧版对端零等待直出提示，新版未开启时 5 秒快速探测，全面替换底层连接报错。
- 启用 macOS 原生侧边栏毛玻璃材质并优化卡片悬停细节：macOS 主窗左侧边栏采用高斯模糊半透明材质与 1px 细分割线，深浅色均保持清晰对比度；修复设备卡片远程桌面行悬停贴边问题。
- 全局文案精简瘦身：桌面端与网页端移除冗余副标题与啰嗦提示，连接状态、设置项、朋友权限与邀请弹窗均改为更直白的简短表述。

### English
- Redesigned remote desktop window and connection flow: standalone viewer supports native titlebar dragging; outdated peers are detected immediately without waiting, unenabled peers time out in 5 seconds, and raw network errors are replaced with plain messages.
- Native macOS sidebar vibrancy and card hover polish: the macOS sidebar now uses translucent blur material with a crisp 1px divider and calibrated contrast in both light and dark modes; fixed flush hover edges on remote desktop card rows.
- App-wide copy simplification: removed redundant subtitles and wordy hints across desktop and web surfaces, tightening connection states, settings, friends permissions, and invite dialogs.

### 日本語
- リモートデスクトップ画面と接続体験を刷新：独立ウィンドウでタイトルバーの自由なドラッグに対応し、旧バージョン端末は待たずに即時案内。未有効端末は 5 秒で高速検知し、生の通信エラー表示をわかりやすい文言へ置き換えました。
- macOS ネイティブのサイドバー透過ブラーとカードホバー改善：macOS のメインサイドバーに半透明ブラー素材と 1px 区切り線を導入し、ライト・ダーク双方で視認性を確保。デバイスカード行のホバー余白も修正しました。
- アプリ全体の文言を簡潔化：デスクトップと Web の冗長な副見出しや説明文を削り、接続状態・設定・フレンド権限・招待ダイアログをすっきりとした表現へ整えました。

## 0.2.0

### 中文
- 全新原生远程桌面，点开设备即连：依托 Deneb 既有加密隧道与身份关系，无需设备码、无需另设密码即可一键连接自己的设备或好友共享的设备；全面支持全桌面多显示器实时切换，以及只共享单个应用的独立窗口流（macOS 支持将共享应用隔离至虚拟副屏，断开即自动归位）。
- 原生硬件编解码与跨系统顺手操控：桌面端原生支持 macOS 与 Windows 硬件 H.264/HEVC 高帧率画面与低延迟系统声音同步（支持自动静音被控端扬声器），内建 5 档画质切换、Windows 与 macOS 常用快捷键自动互换、中文输入法直通、双向剪贴板同步与文件拖拽直传。
- 全新免安装浏览器控制端与移动触控体验：在网页端设备卡片或临时访客链接中可直接打开远程桌面，无需下载客户端即可流畅观看与操控；支持独立子窗弹出、画中画、虚拟快捷键条与触控板手势，并提供清晰的双端实时连接详情。
- 清晰安心的隐私守护与一键急停：提供「仅自己的设备直连」「来访需本机同意」「始终仅观看」三种访问策略，来访审批弹窗附带防诈骗提醒；被控期间屏幕顶部常驻悬浮在场胶囊，清楚显示当前来访者与操控状态，随时一键暂停控制或毫秒级立即断开。

### English
- Built-in native remote desktop with one-click connect: powered by Deneb's existing encrypted tunnel and identity model—no device codes or extra passwords needed to connect to your own or shared devices; supports full-desktop live multi-display switching as well as single-app native window streaming (with virtual display isolation on macOS that cleanly returns windows on disconnect).
- Native hardware encoding and seamless cross-OS control: hardware-accelerated H.264/HEVC video and low-latency system audio capture on macOS and Windows (with automatic host speaker muting), five adaptive quality presets, automatic macOS/Windows shortcut mapping, CJK IME text commit, two-way clipboard sync, and drag-and-drop file transfer.
- Zero-install browser viewer with mobile touch support: launch remote desktop directly from any web device card or temporary guest screen link without installing an app; includes pop-out windows, Document Picture-in-Picture, shortcut keycap bar, touch/trackpad gestures, and live connection telemetry.
- Clear privacy controls and instant emergency stop: choose between direct access for your own devices, per-request approval with anti-scam warnings, or strict view-only mode; a floating presence pill stays visible on the host screen showing who is connected, with one click to pause control or disconnect immediately.

### 日本語
- ワンクリックでつながるネイティブリモートデスクトップを新搭載：Deneb の暗号化トンネルとアカウント認証をそのまま活かし、デバイスコードや追加パスワード不要で自分や共有先の端末へ接続できます。フルデスクトップでのマルチディスプレイ切替に加え、単一アプリのみのウィンドウ共有（macOS では仮想ディスプレイ隔離と切断時の自動復帰に対応）も利用できます。
- ハードウェアエンコードとクロス OS の快適な操作感：macOS と Windows でのハードウェア H.264/HEVC 映像と低遅延システム音声同期（ホスト側スピーカー自動ミュート対応）を実現。5 段階の画質プリセット、macOS／Windows 間のショートカット自動変換、日本語・中国語 IME 入力、双方向クリップボード同期、ドラッグ＆ドロップファイル送信に対応しました。
- インストール不要のブラウザ操作とモバイルタッチ対応：Web ページのデバイスカードや一時ゲストリンクからアプリ未導入のまま即座に接続可能。別ウィンドウ切り出し、ピクチャーインピクチャー、ショートカットキーバー、タッチ／トラックパッド操作、リアルタイム接続詳細を備えています。
- 安心のプライバシー制御と即時緊急停止：「自分の端末のみ直接接続」「毎回承認を求める」「閲覧のみに固定」の 3 ポリシーに対応し、承認ダイアログに詐欺防止の注意喚起を表示。接続中はホスト画面上部のカプセルで接続者と操作状態を常に把握でき、ワンクリックで操作一時停止や即時切断が可能です。

## 0.1.43

### 中文
- 修复底部托盘悬停时的双层提示重叠问题：移除托盘外层冗余的原生系统提示，悬停设备、3D 蓝晶中转图标与「+」按钮时仅显示各自干净的单一悬浮气泡，并在相邻图标间平滑切换不重影；同步收敛局域网设置浮卡的行级提示，避免与开关和下拉菜单冲突。
- 消除边缘节点「测速优选」时的页面跳动与重复加载反馈：移除按钮下方多余的条件进度条，锁定测速按钮最小宽度并在按钮内直接展示转圈与紧凑等宽进度，测速前、中、后节点表格与相邻「自定义 IP」按钮均保持纹丝不动。

### English
- Fixed overlapping double tooltips when hovering the bottom tray: removed the redundant outer tray native tooltip so hovering devices, the 3D crystal relay icon, or "+" shows only its single custom floating bubble with clean switching across adjacent items; scoped LAN card row tooltips to their text labels so they never clash with toggles or dropdown menus.
- Eliminated layout shift and duplicate loading chrome during Edge Node probing: removed the redundant conditional progress bar below the toolbar and fixed the Probe button's minimum width with compact inline progress, keeping both the node table and the adjacent "Custom IP" button completely steady throughout probing.

### 日本語
- 下部トレイのホバー時にツールチップが二重に重なる不具合を修正：トレイ外枠の不要なネイティブツールチップを削除し、デバイス・3D クリスタル中継アイコン・「+」ボタンのホバー時はそれぞれの単一バブルのみが滑らかに表示されるようにしました。あわせて LAN 設定カード行のツールチップもラベル部分へ限定し、スイッチやメニューとの干渉を防ぎました。
- エッジノードの速度測定中に発生する画面のガタつきと重複ローディングを解消：ツールバー直下の余分なプログレスバーを削除し、測定ボタンの最小幅を固定してボタン内だけで進捗を表示することで、測定前後もノード一覧や隣の「カスタム IP」ボタンが一切動かないようにしました。

## 0.1.42

### 中文
- 升级 3D 蓝晶中转图标并彻底修复中转名称截断：画布中转胶囊、底部托盘、中转详情卡与朋友页专用中转行全面换用 3D 金属蓝晶枢纽图标，浅色与深色模式下均高对比不融底；画布胶囊改用实时精确字宽测算并收紧最小宽度，彻底解决中转名称被挤成省略号与右侧空白偏大的问题。
- 彻底消除表格双重滚动条并重构「自定义 IP」入口：设置页「中转与节点」的边缘接入节点表及设备服务编辑态关闭内层纵向滚动条，全页仅保留唯一外层滚动条，杜绝首行被裁与末行腰斩；移除表格底部的长条入口，将「自定义 IP」按钮移至右上角紧邻「测速优选」，点击在表格正上方原地展开并配有「应用并测速」与回车直测体验。
- 完整恢复并打磨全应用数据表格的精致样式：边缘接入节点表、设备服务表与共享服务表全面恢复 12px 圆角外框、细腻描边、微灰圆角表头与圆角收口底栏；消除选中行右侧操作列的 1px 拼接竖缝，恢复服务协议柔和胶囊，并将多页当前页码升级为浅深色皆清晰的品牌蓝强调样式。

### English
- Upgraded relay icons to a 3D crystal hub figure and fixed truncated relay names: replaced plain double arrows across the canvas capsule, bottom tray, relay inspector, and Friends relay rows with a high-contrast 3D metallic blue crystal icon that stays crisp in both light and dark modes; switched canvas relay pills to exact glyph-width measurement with a tighter minimum width so names never collapse into ellipses or leave trailing blank space.
- Eliminated nested double scrollbars and relocated "Custom IP" above the table: disabled inner vertical scrolling for tables hosted inside scrollable panes (Edge Nodes in Settings and Services while editing) so only one outer scrollbar appears with zero clipped rows; removed the awkward bar below the Edge Nodes table and placed a "Custom IP" toggle beside "Probe now" that expands inputs right above the table with an "Apply & test" action and Enter-to-probe support.
- Restored crisp framed Satin styling across all data tables: reinstated the 12px rounded border frame, subtle header fill, and clean rounded bottom edges across Edge Nodes, Device Services, and Shared Services tables; fixed the 1px vertical seam on active highlighted rows, restored soft protocol badges, and upgraded active pagination buttons to a clear brand-accent style in both light and dark modes.

### 日本語
- 中継アイコンを 3D クリスタルハブへ刷新し、名称の省略切れを修正：キャンバスの中継カプセル・下部トレイ・詳細カード・フレンド画面の中継行で立体的な青いクリスタルアイコンを採用し、ライト／ダーク双方で高い視認性を確保しました。さらに実測文字幅に基づくサイズ計算と最小幅の調整により、中継名が「…」で途切れたり右側に余白が残る不具合を解消しました。
- テーブルの二重スクロールバーを解消し、「カスタム IP」を上部へ再配置：スクロール可能な設定画面内のエッジノード一覧やサービス編集時のテーブルで内側の縦スクロールを廃止し、単一スクロールバーで途中切れのない表示にしました。テーブル下部の不自然なバーを廃止し、「速度測定」横の「カスタム IP」ボタンからテーブル直上へ展開して「適用して計測」や Enter キーですぐ計測できるよう改善しました。
- 全データテーブルの洗練されたカードデザインを復元・改善：エッジノード一覧・サービス一覧・共有サービス一覧に 12px 角丸枠・繊細な罫線・角丸ヘッダーとフッターを復元。選択行の右端操作列にあった 1px の継ぎ目を解消し、プロトコルバッジと現在ページのブランドブルー強調表示も見やすく整えました。

## 0.1.41

### 中文
- 恢复官方蓝星标志并实现无闪屏即时切语言：桌面端侧栏、菜单栏、关于页及网页端全面回归官方原版双眼蓝星标志；切换界面语言改为当帧即时生效，彻底消除闪屏，并修复英文模式下未设昵称成员名漏译与日文分页文案问题。
- 全面优化「全部局域网」空间拓扑与拖拽连线观感：采用全局防碰撞空间布局，彻底解决多局域网多设备下的领地重叠、设备挤压与本机骑框线问题；画布与底部托盘 3D 设备图透明裸放，连线改为冷静柔蓝丝线，中转节点收紧为单行轻量路标。
- 全局化繁为简，彻底拆除多层容器套娃与视觉噪音：「朋友」页改为原生单线双栏分栏，「我的设备」全在线时自动隐藏冗余副标题与「离线 0」选项，侧栏正常运行的局域网开关改为悬停浮现，并清理右侧浮卡、菜单栏与引导页的多余嵌套边框。
- 精简设备详情、服务表格、设置弹窗与机型选择器：概览指标与系统规格移除冗余图标方盒与田字格硬线，单页服务表自动隐藏底部分页栏，设置外观与关于页去框平铺，设备机型选择器完整展示全部分类标签且消除提示条闪烁。

### English
- Restored the official blue star brand mark and eliminated language-switch flicker: brought back the original blue star logo across the desktop sidebar, menu bar, About view, and web surfaces; switching languages now takes effect immediately on the next frame with zero fade flash, and fixed untranslated fallback member labels in English and Japanese pagination copy.
- Upgraded the "All networks" spatial topology and drag-to-connect canvas: introduced a single-pass collision-free layout engine that prevents overlapping LAN regions, squeezed device cards, and center-node clipping across multi-network setups; rendered 3D hardware figures directly without heavy inset boxes, softened links into calm blue curves, and tightened relay badges into single-line pills.
- Removed redundant nested containers and visual clutter app-wide: rebuilt Friends with a native hairline split view, hid redundant subtitles and zero-offline filter pills in My Devices when everything is online, revealed active sidebar LAN toggles on hover, and flattened unnecessary nested borders across side cards, menus, and onboarding.
- Streamlined Device Details, tables, Settings, and pickers: stripped boxed icon chrome and heavy gridlines from hardware overview and system specs, auto-hid table pagination footers when all rows fit on one page, flattened Settings Appearance and About panes, widened the device model picker so category tabs never truncate, and eliminated toast resize flicker.

### 日本語
- 公式青い星ロゴを復元し、言語切替のちらつきを解消：デスクトップのサイドバー・メニューバー・バージョン情報および Web 全体で公式の青い星ロゴへ戻しました。言語切替はフェードなしの即時反映になり、英語表示でのメンバー名未翻訳と日本語ページ送りの表記も修正しました。
- 「すべてのネットワーク」空間レイアウトとドラッグ接続体験を刷新：グローバル衝突回避レイアウトにより、複数ネットワーク・多数デバイス環境でも領域の重なりや自機の枠線被りを解消。3D デバイス図を枠なしで軽やかに表示し、接続線と中継バッジもすっきり整えました。
- アプリ全体の多重枠と視覚ノイズを大幅に削減：「フレンド」画面をシンプルな 1px 区切りの 2 ペイン構成へ刷新し、「マイデバイス」では全機オンライン時に不要な「オフライン 0」を非表示化。稼働中ネットワークのスイッチはホバー表示にし、サイドカードやオンボーディングの余分な枠を取り除きました。
- デバイス詳細・テーブル・設定・モデル選択画面を簡潔化：概要の指標と仕様から装飾枠や格子線を外し、1 ページに収まるテーブルでは下部ページ送りを自動非表示化。設定画面をフラットに整理し、デバイスモデル選択のタブ切れや通知バーのちらつきも解消しました。

## 0.1.40

### 中文
- 统一全部主页面顶栏与「朋友」「我的设备」布局：收起旧有顶部冗余留白，使局域网画布、全部、共享给我、我的设备与朋友页在标题位置、副标题和主按钮高度上严格一致，切换页面与收起侧栏零跳动；同步重构「朋友」页去除多层卡片套娃，统一单层主卡、分组列表与等高行内编辑。
- 优化更新弹窗与全线对话框底栏布局：将「查看更新日志」收归底栏左侧，与标题和正文左对齐、与操作按钮保持同一水平中线，点击后平滑展开日志卡片；同步统一头像工坊、局域网图标、添加设备等所有居中对话框及双栏大弹窗的左栏宽度、顶栏高度与关闭按钮等距规范。
- 精简服务表格操作列并优化滚动体验：将「打开」「编辑」「删除」统一为等宽等高的轻量图标按钮，消除突兀的线框按钮混排；采用精确文本测宽消除宽屏下多余的底部横向滚动条，并将纵向滚动条稳置于表格最右内缘，避免窄屏压字与错位。
- 建立全应用统一的图标与排版尺度：统一图标偶数尺寸、描边粗细、字号阶梯、圆角等距内缩与间距体系，优化深色模式画布连接虚线的清晰度，提升跨页面整体视觉一致性。

### English
- Unified top headers across all primary pages and redesigned Friends & My Devices: removed excess top dead space so LAN canvas, All, Shared With Me, My Devices, and Friends share the exact same title alignment and primary action height with zero vertical shift when switching pages or collapsing the sidebar; flattened nested cards in Friends into a clean single-surface layout with uniform grouped rows and equal-height inline editors.
- Refined the Update modal and dialog footer layout: moved "View release notes" flush-left inside the bottom footer aligned with the title, body, and action buttons, expanding smoothly on click; unified left navigation width, header height, and equidistant close buttons across Settings, Device Details, avatar studios, and all modal dialogs.
- Streamlined Service table actions and scrolling behavior: replaced the mismatched outlined Open pill with uniform quiet icon buttons for Open, Edit, and Delete; switched to exact text measurement to eliminate phantom horizontal scrollbars on wide windows, and anchored vertical scrollbars along the outer right edge so content is never overlapped on narrow views.
- Standardized icons, spacing, and dark-mode contrast app-wide: aligned all icons to an even pixel scale with consistent stroke weight, harmonized font sizes, corner radii, and spacing rhythm, and improved connecting-line visibility on dark canvases.

### 日本語
- 全メインページのヘッダーと「フレンド」「マイデバイス」画面を統一：上部余白のばらつきを解消し、LAN キャンバス・すべて・共有されたデバイス・マイデバイス・フレンドの各画面でタイトル位置と主ボタンの高さを厳密に揃え、画面切替やサイドバー開閉時の上下ブレをなくしました。あわせて「フレンド」画面の多重カードを解消し、見やすい単層カードと高さの揃ったインライン編集へ刷新しました。
- アップデート画面と各種ダイアログのフッター配置を最適化：「更新内容を見る」をフッター左端へ配置してタイトル・本文および操作ボタンと整列させ、クリックで滑らかに展開できるよう改善しました。設定・デバイス詳細の両 2 ペイン画面やアバター編集など全ダイアログの左ナビ幅・ヘッダー高・閉じるボタン余白も統一しました。
- サービス一覧テーブルの操作列とスクロール表示を改善：「開く」「編集」「削除」を揃った軽量アイコンボタンへ統一し、枠付きボタンの混在を解消しました。正確な文字幅計測によりワイド画面での不要な横スクロールバーをなくし、縦スクロールバーをテーブル右端へ収めて狭い画面での文字被りを防ぎました。
- アプリ全体のアイコン・余白・ダーク表示を体系化：アイコン寸法を偶数スケールと均一な線幅へ揃え、文字サイズ・角丸・余白ルールを全体で統一。ダークモード時の接続中点線の視認性も向上させました。

## 0.1.39

### 中文
- 彻底消除弹窗打开与关闭时的卡顿与变色闪烁：重构设置、设备详情及所有对话框的进退场过渡方式，消除打开中途发灰偏色、内部卡片反相与分栏竖线透底问题，切换浅色与深色主题时整个窗口同帧同步生效。
- 优化侧边栏收起与展开时的界面稳定度：收起或展开侧边栏时，顶部右侧按钮、右侧详情面板以及画布上的设备节点与连线均保持原地不动，仅左侧标题顺滑水平让位；侧边栏以完整抽屉滑出左缘，文字与开关不再被中途裁切。
- 完善子页面对齐与收起态画布操作体验：「我的设备」与「朋友」页在收起侧边栏时垂直位置保持不变且标题与下方内容严格左对齐；收起后左侧释放出的新画布区域可直接拖放和点选设备，重新展开时被遮挡的设备自动顺滑退回可见区。
- 统一「我的设备」与多列网格卡片尺寸：修复最后一行卡片不足整行时末尾卡片变宽及高度不一的问题，所有设备卡片在任意列数和窗口宽度下保持严格等宽等高。
- 全新统一数据表格组件并覆盖服务与节点列表：全面重构设备服务表、共享服务表与边缘节点列表，消除乱换行与挤压截断，统一支持固定表头、自适应列宽、超宽横向平滑滚动与右侧固定操作列，以及固定底部分页栏（区间统计、每页条数切换与页码跳转）。
- 焕新设备详情「概览」页并新增跨平台 GPU 监控：新增 Linux、macOS 与 Windows 的 GPU 型号、显存及利用率采集，搭配 CPU、GPU、内存、存储与系统版本专属线性图标和对称卡片网格，移除冗余引导条目，信息一目了然。

### English
- Eliminated modal open/close stutter, mid-fade color shifts, and divider bleed: rebuilt enter and exit transitions across Settings, Device Details, and all dialogs so panels stay smooth without luminance inversion or hairline bleed-through, and light/dark theme switches apply in one synchronized frame.
- Kept the workspace steady when toggling the sidebar: collapsing or expanding the sidebar keeps top-right actions, side detail cards, and all canvas devices and links stationary on screen while only the top-left title glides horizontally and the full sidebar slides cleanly off the left edge without clipping labels or switches.
- Refined sub-page alignment and collapsed canvas interaction: My Devices and Friends headers keep constant vertical placement and stay flush with content below when collapsed; devices can be dragged into and clicked inside the newly revealed left canvas space and smoothly return to view when the sidebar re-expands.
- Unified card sizing across My Devices and multi-column grids: fixed trailing orphan cards stretching wider or varying in height so every card stays strictly uniform across 1-, 2-, and 3-column layouts.
- Introduced a unified desktop data table component across Services and Edge Nodes: rebuilt device services, shared services, and edge node lists to eliminate awkward wrapping and truncation, with sticky headers, adaptive widths, horizontal overflow scrolling with a pinned right actions column, and a fixed bottom pagination bar.
- Redesigned Device Overview with cross-platform GPU telemetry and hardware icons: added real GPU model, VRAM, and utilization reporting across Linux, macOS, and Windows with tailored icons for CPU, GPU, memory, storage, and OS details in a clean symmetric grid, removing redundant teaser clutter.

### 日本語
- モーダル開閉時のカクつき・変色ちらつき・境界線の透けを解消：設定・デバイス詳細および各種ダイアログの開閉アニメーションを刷新し、途中での色味変化や境界線の背景透けをなくしました。ライト／ダークテーマ切替も 1 フレームで同期反映されます。
- サイドバー開閉時の画面の安定性を大幅に向上：開閉中も右上の操作ボタン、右側の詳細カード、キャンバス上のデバイスと接続線は画面上で動かず、左上タイトルのみが水平に滑らかに移動します。サイドバー全体が左端へスライドするため、文字やスイッチが途中で切れることもありません。
- サブページの整列と折りたたみ時のキャンバス操作を改善：「マイデバイス」「フレンド」ではサイドバー格納時も上下位置が動かず下部コンテンツと左端が揃います。広がった左側エリアにもデバイスを自由に配置・選択でき、再展開時は重なったデバイスのみが見える範囲へ自動で戻ります。
- 「マイデバイス」などのマルチカラムカード寸法を統一：最終行のカード数が少ない場合に幅が広がる不具合や高さのばらつきを修正し、どの列数・ウィンドウ幅でも全カードの幅と高さを厳密に揃えました。
- 共通データテーブルコンポーネントを導入：サービス一覧・共有サービス一覧・エッジノード一覧を全面刷新し、不自然な折り返しや途切れを解消。固定ヘッダー、自動列幅調整、横スクロール対応と右端操作列固定、件数切替・ページ送りのフッターを統一しました。
- デバイス詳細「概要」タブ刷新とマルチプラットフォーム GPU 計測に対応：Linux・macOS・Windows で GPU モデル・VRAM・使用率の取得に対応し、CPU・GPU・メモリ・ストレージ・OS 専用アイコンを用いた整理されたグリッドへ刷新、不要な誘導カードを削除しました。

## 0.1.38

### 中文
- 全面优化画布拖拽手感并移除多余虚线框：彻底取消拖拽设备时的蓝色虚线落点框，并去除拖入底部存放栏时的强磁吸拉扯，实现全程 1:1 零延迟紧跟光标，松手后自然滑落归位。
- 重塑 macOS、Windows 与 Linux 三平台侧边栏切换样式与对齐精度：告别生硬边框方盒，统一升级为极简无边框纤细侧栏图标，并按各系统标题栏高度精确共线锚定（macOS 紧随红绿灯右侧同轴、Windows/Linux 左上角与系统窗口三键水平呼应），收起与展开零跳动、零错梯。
- 取消全部弹窗背景高斯模糊并大幅提速关闭动效：桌面端与网页端弹窗遮罩统一改为纯净轻透暗幕，彻底消除全屏模糊掉帧与关闭起手顿挫，打开与退出均保持 60fps 顺滑响应。

### English
- Sharper 1:1 canvas drag ergonomics without dashed drop ghosts: removed the dashed blue drop-outline box when dragging devices and eliminated the sticky magnetic pull over the bottom tray so cards track the pointer 1:1 and settle smoothly only on release.
- Native cross-platform sidebar toggle styling across macOS, Windows, and Linux: replaced boxed toggle buttons with a clean borderless sidebar icon aligned to each OS titlebar centerline (pinned next to macOS traffic lights, and level with Windows/Linux window controls) with zero jump or header step misalignment.
- Removed modal backdrop blur for crisp, stutter-free dismissal: replaced full-screen Gaussian blur overlays on desktop and web with a clean translucent scrim and tuned exit timing so dialogs close immediately and smoothly without lag.

### 日本語
- ドラッグ時の破線枠を廃止し、1:1 の軽快な追従感へ改善：デバイス移動時の青い破線ガイド枠と下部トレイ付近の強い吸着を撤廃し、カーソルに遅れなく追従してドロップ時に滑らかに収まるよう刷新しました。
- macOS・Windows・Linux 各環境でサイドバー開閉ボタンの造形と整列を最適化：枠付きのボタンを廃止して極細のボーダーレスアイコンへ統一し、macOS は信号ボタン右横に、Windows・Linux は右上ウィンドウボタンと同一水平軸に固定配置して段差や位置飛びを解消しました。
- モーダル背景のガウスぼかしを廃止し、閉じ動作のカクつきを解消：デスクトップ版・Web 版ともに軽量で澄んだ暗幕へ切り替え、終了カーブを調整して引っかかりのない滑らかな開閉を実現しました。

## 0.1.37

### 中文
- 全面焕新浅色与深色视觉体系，启用全新 Deneb 天鹅座折环标识：浅色模式升级为纯净高通透瓷白画布，深色模式重构为层次分明的石墨深灰表面，并同步启用全新几何品牌图标，桌面端与网页端视觉浑然一体。
- 全站升级 18 款内置正视 3D 硬件设备图标，告别图片上传繁琐：覆盖 MacBook、iMac、Windows 笔记本、塔式工作站、Wi-Fi 7 路由器、中转网关、服务器、NAS、Mac mini、云端节点、iPhone、Android、华为手机、平板以及 PS5、Xbox、Switch 与掌机，支持按分类一键点选并实时同步到设备卡片与局域网拓扑画布。
- 新增丝滑优雅的可收起展开侧边栏：桌面端与网页端均支持点击顶部按钮或快捷键 ⌘B / Ctrl+B 一键收起或展开侧边栏，展开按钮自动避让窗口按钮与标题，拓扑画布随宽屏空间实时平滑居中，窄窗口打开设备详情时自动收起侧栏留出充足视野。
- 升级双主题毛玻璃立体叠牌通知与空态体验：浅色下改为通透亮白毛玻璃胶囊、深色下为沉稳炭黑玻璃胶囊，配柔彩语义圆底图标与精细撤销倒计时环；网页端多条提示自动折叠为立体叠牌，悬停平滑展开并暂停倒计时，同时优化无设备空态布局与移动端窄屏提示间距。

### English
- Refreshed Light & Dark visual system with the new Cygnus Deneb emblem: introduced a crisp, high-clarity Porcelain Light theme and a layered Graphite Dark surface hierarchy alongside the new geometric brand emblem across both desktop and web.
- Upgraded to 18 curated front-facing 3D hardware icons with instant model switching: covers MacBook, iMac, Windows laptops, tower workstations, Wi-Fi 7 routers, relay gateways, servers, NAS, Mac mini, cloud nodes, iPhone, Android, Huawei phones, tablets, PS5, Xbox, Switch, and handhelds; pick by category without manual image uploads and see changes sync across cards and network canvases.
- Added a smooth collapsible sidebar on both desktop and web: collapse or expand the navigation rail anytime from the toggle button or via Cmd+B / Ctrl+B; the reopen button cleanly clears window controls and page titles, the topology canvas stays centered throughout the transition, and narrow desktop windows automatically fold the sidebar when inspecting a device.
- Refined dual-theme glass toast notifications and empty states: upgraded notices to luminous white frosted glass in Light mode and deep charcoal glass in Dark mode with soft semantic icon badges and delicate undo rings; stacked web notices smoothly expand on hover with countdown pause, alongside cleaner empty-state layouts and mobile spacing.

### 日本語
- ライト・ダーク配色体系の全面刷新と新 Deneb ロゴの採用：透き通るポーセリンライトと階調豊かなグラファイトダークへ刷新し、デスクトップ版・Web 版共通の新しい幾何学ブランドアイコンを導入しました。
- 18 種の内蔵正面 3D ハードウェアアイコンへ刷新（画像アップロード不要）：MacBook・iMac・Windows ノート・タワー型ワークステーション・Wi-Fi 7 ルーター・リレー・サーバー・NAS・Mac mini・クラウドノード・iPhone・Android・Huawei・タブレット・PS5・Xbox・Switch・携帯ゲーム機を網羅し、カテゴリから選ぶだけでカードとトポロジーへ即時反映されます。
- なめらかに開閉できるサイドバーをデスクトップ版・Web 版に追加：開閉ボタンまたはショートカット ⌘B / Ctrl+B でいつでもサイドバーを折りたため、再展開ボタンはウィンドウ制御やタイトルと重ならず、キャンバスも中央へ滑らかに再配置されます。狭いウィンドウでデバイス詳細を開く際は自動で折りたたまれ視界を確保します。
- デュアルテーマのガラス質感スタック通知と空状態表示を磨き上げ：ライトでは明るいフロストガラス、ダークでは落ち着いたチャコールガラスのカプセルへ刷新し、柔らかなセマンティックバッジと繊細な取り消しリングを採用。Web 版では複数通知が立体的に重なりホバーで滑らかに展開・一時停止され、空状態やモバイル表示の余白も整えました。

## 0.1.36

### 中文
- 取消默认局域网人数限制：默认不再限制局域网成员与设备共享人数，自由邀请好友加入无需担心名额用尽。
- 全面优化画布顶栏与拖拽提示位置：彻底移除桌面端与网页端顶栏右上角「还能加 N 人」悬空文字，保持顶栏干净对齐；同步将网页端拖拽共享提示升级为画布顶部居中浮动胶囊，与桌面端视觉完全统一。

### English
- Removed the default member cap: networks and device shares no longer impose a default people limit, letting you freely invite friends without running out of spots.
- Cleaned up top-bar layout and share prompts: removed the cramped "Room for N more" text from the top-right header on both desktop and web, and upgraded the web drag-to-share prompt into a centered floating capsule below the header matching the desktop app.

### 日本語
- 既定のメンバー人数制限を撤廃：ネットワークやデバイス共有における既定の人数上限をなくし、枠を気にせず自由にフレンドを招待できるようになりました。
- ヘッダーの余白と共有ヒント表示を刷新：デスクトップ版・Web 版ともにヘッダー右上の「あと N 人まで」表示を廃止してすっきり揃え、Web 版のドラッグ共有ヒントもデスクトップ版と統一されたキャンバス上部中央のフローティングカプセルへ刷新しました。

## 0.1.35

### 中文
- 全新头像工坊，桌面端与网页端同步焕新：内置 12 款柔和微立体萌物与人物预设、8 色极光首字徽章，以及支持实时拖拽缩放的本地照片裁剪工坊；无论是首次注册引导还是在设置中更换头像，都能即点即看、一键生效。
- 统一设备与局域网图标工坊，并全面清零多语言硬编码：设备与局域网图标同步升级为三合一工坊，96 款设备预设全部重绘为高对比柔彩渐变底，深浅模式均清晰醒目；他人共享给你的设备详情升级为清晰双栏工作台，中、英、日三语界面保持完全一致。
- 全面打磨画布微交互与细节手感：悬停连线即时浮现柔和延迟浮标，拖拽中转站时目标落点亮起虚线幽灵框；侧边栏待审批局域网新增蓝点提醒，顶栏成员头像叠加清晰隔离环；「我的设备」新增快捷搜索筛选，复制邀请与中转链接支持自动复位与撤销，虚拟网卡安装超时提供一键安全退出通道，网页端主题切换升级为平滑淡变。
- 全面模块化重构与稳定性提升：大幅重构桌面端、网页端、控制面与传输引擎模块结构，修复高清人物头像与设备图标缓存边界问题，统一朋友彩色标签与关系管理，显著提升跨平台运行稳定性与界面响应流畅度。

### English
- Brand-new Avatar Studio synced across desktop and web: includes 12 soft-3D illustrated presets, 8 luminous monogram palettes, and an interactive local photo cropper with live zoom and centering, available both during first-time sign-up and anytime in Settings.
- Unified device and network icon studios with complete trilingual polish: upgraded device and LAN icon editors to the same three-tab studio, redrew all 96 device presets on crisp soft-gradient canvases for both light and dark modes, redesigned shared-device details into a clean two-pane workspace, and removed remaining untranslated desktop strings across Chinese, English, and Japanese.
- Refined canvas micro-interactions and everyday ergonomics: hovering links now reveals a calm latency pill and dragging a relay highlights drop zones with a dashed ghost frame; added blue pending-approval badges in the sidebar, clean overlap rings on header avatars, quick filtering in My Devices, auto-resetting copy feedback with undo, a safe escape action when virtual-adapter setup stalls, and smooth cross-fade theme transitions on the web.
- Modular architecture refresh and stability improvements: reorganized desktop, web, control, and engine modules for clean boundaries, separated person and device avatar cache sizing to eliminate cache-limit regressions, unified 10-tone friend tags and relationship controls, and improved overall cross-platform reliability.

### 日本語
- デスクトップ版・Web 版共通の新しいアバタースタジオを搭載：柔らかな立体感のイラストプリセット 12 種類、8 色のイニシャルバッジ、リアルタイム拡大・位置調整対応の写真トリミング機能を備え、初回登録ガイドと設定画面のどちらからでも手軽に切り替えられます。
- デバイス・LAN アイコンスタジオの統一と多言語表示の徹底改善：デバイスと LAN のアイコン編集を共通の 3 タブ構成へ統一し、96 種類のデバイスプリセットを高視認のソフトグラデーション背景へ全面刷新しました。共有されたデバイスの詳細画面も 2 ペイン構成へ整理し、日本語・英語・中国語の未翻訳テキストを解消しています。
- キャンバスのマイクロインタラクションと操作性を細部まで磨き上げ：接続線へのホバー時に遅延ピルを表示し、リレーのドラッグ先には破線ゴースト枠を案内します。承認待ち LAN の青いバッジ、ヘッダーアバターの境界リング、「マイデバイス」の絞り込み検索、コピー完了の自動リセットと取り消し、仮想アダプタ導入停滞時の安全な中断導線、Web 版の滑らかなテーマ切替トランジションを追加しました。
- モジュール構造の全面刷新と安定性向上：デスクトップ・Web・制御・通信エンジンのモジュール構成を整理し、人物アバターとデバイスアイコンのキャッシュ上限処理を分離して不具合を根治。フレンドのカラータグと関係管理も統一し、各プラットフォームでの動作安定性と応答性を高めました。

## 0.1.34

### 中文
- 新增新用户自定义头像与名字引导，内置 12 款人物预设头像：邮箱首次注册登录（桌面端与网页端）后会自动引导起名字并挑选头像，支持直接选用 12 款预设人物头像或上传本地图片；老用户也可以点击左下角头像或在设置页随时更换。
- 修复朋友备注入口不可见问题并支持本机与云端双层保存：无论服务端是否已完成升级，朋友页面均常驻高亮「设置备注」入口，点击朋友名称也可直接修改备注与标签；本机实时生效，服务端就绪后自动同步至云端。
- 修复朋友页「我的中转服务器」空白行并全面白话化界面说明：未命名自建服务器自动显示地址不再留白，并将中转说明、设备访问权限与添加服务引导全部改写为直观易懂的日常用语。
- 优化好友邀请加入流程，取消冗余二次审批：通过邀请链接同意加入局域网的新朋友，在客户端首次接入第一台电脑时直接生效，无需房主再次手动同意；后续新增更多设备仍受安全审批保护。

### English
- Added new-user profile setup with 12 preset character avatars: first-time email sign-ups on both desktop and web now guide you to pick a display name and avatar from 12 built-in character presets or upload your own photo; existing users can switch avatars anytime from the bottom-left account card or Settings.
- Kept friend remark editing always visible with local and cloud storage: the Friends page now always shows the "Set remark" action and supports clicking a friend's name directly to edit remarks and tags, saving locally right away and automatically syncing once the server supports contacts.
- Fixed blank relay rows and simplified UI copy across the app: unnamed self-hosted relays now fall back to their address instead of rendering blank, and relay sharing, device access statuses, and service setup prompts use clear everyday wording.
- Removed redundant second approval for invited friends' first device: once a friend accepts your invite link, their first computer joins the network directly without requiring a second manual approval from the host, while additional devices remain protected by device approval.

### 日本語
- 新規ユーザー向けの名前・アバター設定ガイドと 12 種類のプリセットアバターを追加：デスクトップ版・Web 版ともに初回メール登録時に表示名とアバター設定へ案内し、12 種類の人物プリセット選択または画像アップロードに対応しました。既存ユーザーも左下のアカウントカードや設定からいつでも変更できます。
- フレンド備考の編集入口を常時表示し、ローカルとクラウドの両方に対応：サーバー側の更新状態にかかわらず「備考を設定」ボタンや名前クリックからいつでも備考・タグを編集でき、ローカルへ即時保存したうえで対応サーバー接続時に自動同期されます。
- 「自分のリレーサーバー」の空白行を修正し、画面の案内文を分かりやすく刷新：名前未設定のリレーはアドレスを表示して空白を防ぎ、リレー共有・デバイス権限・サービス追加の文言を専門用語のない自然な表現へ統一しました。
- 招待済みフレンドの初回デバイス追加時の二重承認を解消：招待リンクから参加を承諾したフレンドは、最初の 1 台目のパソコン追加時にホストの再承認なしでそのまま参加できるようになりました。2 台目以降は引き続き承認保護が有効です。

## 0.1.33

### 中文
- 全局配色与界面材质升级：彻底消除浅色模式下偏冷紫的大块灰色填充，切换为纯净呼吸白表面、1px 发丝中性描边与柔和微投影，同步优化深色中性石墨色阶，并将更新后的设计令牌完整同步至网页端与服务端。
- 新增「朋友」权限中心与跨设备私有备注：全局优先展示朋友备注与可读昵称，不再直接暴露纯数字账号编号；支持在侧边栏进入朋友中心或成员卡片快捷设置备注、彩色标签与私密附注（仅自己可见且跨设备同步），并一站管理对方在各台设备、局域网与中转站上的访问权限。
- 重构设备详情为双栏工作台并升级开放服务体验：采用类似设置的双栏布局，服务页升级为清晰表格与零门槛添加面板，可直接选择 SSH、网页、远程桌面或 TCP、UDP、TCP+UDP 协议，并支持填写可选目标内网 IP 实现自动透明转发。
- 优化延迟显示与测算稳定性、实时送达邀请与双选退出：统一由延迟数字承载绿/琥珀/红健康色而路径文字保持中性墨色，引入全链路延迟稳健滤波与中转往返测算以抑制剧烈跳动；修复邀请与加入审批延迟送达问题并新增审批提醒横幅；三端菜单栏与托盘新增「仅退出界面」与「断开连接并退出」双选退出。
- 控制端新增 PostgreSQL 存储引擎支持：支持配置 PostgreSQL 作为生产数据库，配套非阻塞逻辑快照备份、配置自检与 SQLite 无损迁移命令，同时保持开发模式与单机部署的 SQLite 兼容。

### English
- Refreshed global palette and surface styling: replaced heavy cool-grey blocks in light mode with crisp pure-white lifted controls, 1px neutral hairlines, and soft subtle shadows, refined dark mode to pure neutral graphite steps, and synced all updated design tokens across desktop, web, and control assets.
- Added the Friends & Permissions center with cross-device private remarks: displays your remark or readable display name instead of raw numeric account IDs everywhere, lets you edit remarks, colored tags, and private notes (visible only to you and synced across devices), and centralizes per-device, network, and relay access controls.
- Redesigned Device Details into a two-pane workspace with a structured Services table: introduced a Settings-style sidebar layout and an approachable Add Service composer supporting SSH, Web, Remote Desktop, TCP, UDP, and TCP+UDP presets plus optional target LAN IP transparent forwarding.
- Improved latency accuracy, color semantics, instant invite delivery, and dual-mode quit: kept connection path labels neutral while coloring latency numbers semantically, added robust filtering and two-hop relay RTT estimation to prevent erratic spikes, fixed delayed invite/approval delivery with an inline approval banner, and added "Quit interface only" vs. "Disconnect and quit" across macOS, Windows, and Linux trays.
- Added PostgreSQL backend support for the control server: supports running `deneb-control` on PostgreSQL with logical snapshot backups, config health checks, and lossless SQLite-to-PostgreSQL migration while preserving full SQLite compatibility for local and single-node setups.

### 日本語
- グローバル配色とサーフェス質感を刷新：ライトモードの重いグレー塗りを廃し、澄んだ白の浮遊サーフェス、1px のニュートラル細線、控えめな影へ全面刷新しました。ダークモードも純粋なグラファイト階調に整え、全デザイントークンを Web と制御側へ同期しています。
- 「フレンド」権限センターと端末間同期のプライベート備考を追加：数字のみのアカウント ID 表示を廃止し、設定した備考や分かりやすい表示名を全画面で優先表示します。サイドバーやメンバーカードから備考・カラータグ・自分専用のメモを編集でき、各デバイス・LAN・リレーのアクセス権限を一元管理できます。
- デバイス詳細を 2 ペインワークスペースへ刷新しサービス管理を強化：設定画面のようなサイドナビ構成へ再構築し、見やすいサービステーブルと直感的な追加パネルを搭載しました。SSH・Web・リモートデスクトップや TCP・UDP・TCP+UDP を選ぶだけで設定でき、任意の転送先 LAN IP による透過転送にも対応します。
- 遅延表示の色分け・計測安定化・招待の即時配信・2 択終了を改善：接続経路の文字は落ち着いた中立色に保ちつつ遅延数値で状態を色分けし、全経路の平滑化フィルタとリレー往復計測で急激な数値ブレを抑制しました。招待や参加承認の遅延を解消して承認バナーを追加し、全 OS のトレイに「画面のみ終了」と「接続を切断して終了」を搭載しました。
- 制御サーバーの PostgreSQL バックエンドに対応：本番向けデータベースとして PostgreSQL を選択可能にし、論理スナップショットバックアップ・設定診断・SQLite からの無損失移行コマンドを整備しました。開発環境や単体構成向けの SQLite 互換性も引き続き維持されます。

## 0.1.32

### 中文
- 全面焕新中转站卡片与局域网分配体验：将「用于哪些局域网」重构为带真实局域网头像的分组开关列表，清理多余圆点与重复标记；过长的防火墙放行提示默认折叠为单行柔和横幅、点击平滑展开，并修复中转状态行与「当前中转」信息不一致问题。
- 重构画布视觉与全局对齐精度：采用 Satin 克制选中态与纯净表面阶梯，移除设备图标底部的彩色光晕、画布静止空心连线点、页头与菜单栏发光圆点以及虚线按钮环；全站统一 4pt 网格与同心内边距，对齐页头水平基线并释放设备卡片状态文字空间。
- 统一全站按钮、弹窗与微动效手感：沉淀共享胶囊按钮、原位不抖动转圈状态、平滑折叠面板与带按下拉伸回弹的开关，同步覆盖设备卡片、局域网卡片、好友分享、一次性访客通行证与账号面板，并为可滚动卡片底部加入柔和渐隐羽化，避免窄窗口内容被截断。
- 精修「我的设备」浅/深色弹窗与全栈配色令牌：修复浅/深色模式下禁用态开关隐形及深色已选局域网标签对比度不足的问题，补齐弹窗分组分割线、真实局域网图标与处理器型号副标，并将更新后的设计 Token 同步至网页端与服务端。

### English
- Redesigned relay detail cards and LAN assignment: replaced cluttered dots and duplicate checkmarks in "Use for LANs" with an inset grouped switch list featuring real LAN icons, collapsed lengthy firewall guidance into a calm expandable banner, and resolved conflicting usage vs. active relay status readouts.
- Refined canvas clarity and layout precision: adopted restrained selection strokes and cleaner surface hierarchy across light and dark modes, removed heavy colored icon glows, idle hollow port dots, glowing header/menubar dots, and dashed button rings, and aligned every panel to a 4pt grid with flush header baselines and roomier device card labels.
- Unified buttons, dialogs, and micro-interactions across all panels: introduced shared soft pill buttons, width-stable inline spinners, spring collapsible sections, and stretch-feedback switches across device, LAN, sharing, guest-pass, and account views, plus a soft bottom fade on scrollable cards to prevent clipped text in narrow windows.
- Polished the "My Devices" modal in light and dark themes and synced design tokens: fixed near-invisible disabled switches and low-contrast dark selected chips, added inset group dividers, real LAN icons, and CPU model subtitles without duplicate percentages, and synced updated tokens across desktop, web, and control assets.

### 日本語
- リレー詳細カードと LAN 割り当て体験を刷新：「使用する LAN」の過剰なドットや重複チェックを廃し、実際の LAN アイコン付きグループスイッチ一覧へ再構築しました。長いファイアウォール案内は穏やかな 1 行バナーに折りたたんで滑らかに展開できるようにし、使用状況と現在リレー表示の矛盾も解消しました。
- キャンバスの視認性とレイアウト精度を向上：ライト／ダーク双方で控えめな選択枠と澄んだサーフェス階層を採用し、デバイスアイコン下の強い発光、静止時の空洞ポート点、ヘッダーやメニューバーの発光ドット、破線リングを整理。全画面を 4pt グリッドと同心余白に揃え、ヘッダー基準線とデバイス状態表示の余白を整えました。
- 全画面のボタン・ダイアログ・マイクロインタラクションを統一：共通のソフトピルボタン、幅がぶれないインラインスピナー、バネ展開パネル、押下時の伸縮フィードバック付きスイッチをデバイス・LAN・共有・ゲストリンク・アカウント画面へ横展開し、スクロール可能カード下端には狭い画面での文字切れを防ぐフェード処理を追加しました。
- 「マイデバイス」モーダルのライト／ダーク表示と共通デザイントークンを精修：無効状態スイッチの視認性低下やダークモード選択チップのコントラスト不足を修正し、グループ区切り線・実 LAN アイコン・CPU モデル副題を整えるとともに、更新したデザイントークンを Web と制御側へ同期しました。

## 0.1.31

### 中文
- 提速自建中转站安装与健康诊断：Linux 安装脚本优先拉取 `.gz` 压缩包并展示步骤进度、双重 SHA-256 校验与旧版兼容回退，随正式版本同步发布至下载站；中转站卡片状态行新增内联「重新检查」与云安全组/防火墙一键放行提示。
- 修复引擎多局域网与待机状态下的中转切路：补齐证书指纹与 IPv6 变更检测，确保自建中转在多局域网并存时始终优先于公共与边缘中转，空闲节点无需额外流量即可即时切换并刷新连接状态。
- 全新中转站多局域网勾选、好友分享与画布零弹窗拖拽：卡片内可一键开关多个局域网，并将自建中转授权给好友使用（按好友查看月流量或随时收回）；重做中转拖入画布替换与拖回托盘折叠飞回动效，拖回即刻生效不再弹出确认框，边缘中转卡片大幅精简。
- 打通桌面端全链路分享与一次性访客通道：修复单人局域网与「我的设备」分享入口，完整接入免账号一次性访客链接（支持选择服务或收件箱、1/6/24 小时时效、本地密钥与一键作废），并将「邀请朋友」升级为可直接查看和复制的明文链接弹窗。
- 全面清扫桌面端与网页端交互细节：边缘节点优选与探测收口至「设置 → 网络 → 高级设置」默认折叠区；移除多余的撤销红框与可逆低危确认弹窗，为账号登出增加非红色轻量确认，统一 `Esc` 与点击遮罩关闭体验，网页端同步支持中转健康告警、好友分享与替换。

### English
- Faster self-hosted relay installation and health diagnostics: the Linux installer now prefers `.gz` archives with step-by-step progress, dual SHA-256 verification, and legacy fallback, synced automatically with releases to the download mirror; relay cards add an inline re-check button and targeted firewall/security-group guidance.
- Reliable real-time relay switching across multiple LANs and idle peers: fixed relay change detection for certificate pin and IPv6 updates, ensured private relays consistently take priority over public and edge relays across multi-scope peers, and woke idle peers immediately when their relay changes.
- Multi-LAN relay toggling, friend sharing, and zero-modal canvas drag interactions: toggle a self-hosted relay across multiple LANs from its card or share it with friends (with per-friend monthly usage and instant revocation); rebuilt drag-to-replace target hints and zero-modal drag-back orb flights to the tray, while streamlining the edge relay card.
- Complete desktop sharing flow and one-time guest passes: fixed empty-network and "My Devices" sharing entry points, integrated zero-account guest links in the desktop app (service/inbox picker, 1h/6h/24h expiry, client-only secret fragment, and instant revocation), and upgraded "+ Invite friends" to a clear full-link modal.
- Global desktop and web UX cleanup: moved edge node selection and probing into a collapsed "Settings → Network → Advanced" section; removed noisy undo error boxes and redundant confirmations for reversible actions, added a non-destructive sign-out confirmation, unified `Esc` and backdrop dismissal, and synced relay health warnings, friend sharing, and replacement to the web app.

### 日本語
- 自前リレーの導入高速化と診断改善：Linux インストールスクリプトが `.gz` 圧縮アーカイブを優先取得し、進捗表示・二重 SHA-256 検証・旧版フォールバックに対応するとともにリリース時のダウンロードサイト同期へ統合しました。リレーカードの状態行には再チェックボタンとファイアウォール／セキュリティグループ設定案内を追加しています。
- 複数 LAN・待機中端末におけるリアルタイムなリレー切替を修正：証明書ピンおよび IPv6 変更検知を補完し、複数スコープに属する端末でも自前リレーがパブリック／エッジリレーより常に優先されるよう改善。待機中の端末でもトラフィックを待たず即座に新リレーへ切り替わります。
- リレーの複数 LAN 一括切替・フレンド共有・ゼロモーダル操作：カード内から複数 LAN への適用をワンクリックで切り替えられ、自前リレーをフレンドへ共有（フレンド別の月間利用量表示・即時解除）できます。キャンバス上でのドラッグ置換ヒントやトレイへの球体折りたたみ帰還アニメーションを刷新し、エッジリレーカードも簡潔化しました。
- デスクトップ版の共有導線とワンタイムゲストリンクを統合：単独 LAN や「マイデバイス」の共有導線を修正し、アカウント不要のワンタイムゲストリンク（サービス／受信箱選択・1/6/24 時間期限・ローカル鍵・即時失効）をデスクトップ UI へ組み込み、「友達を招待」も全文リンクを確認できるモーダルへ刷新しました。
- デスクトップ版・Web 版のノイズ除去と操作性統一：エッジノード選択と疎通検証を「設定 → ネットワーク → 詳細設定」の折りたたみ領域へ集約しました。過剰なエラー枠や可逆操作の確認ダイアログを整理し、ログアウトに軽量な確認を追加、`Esc` および背景クリックでの閉じる挙動を統一するとともに Web 版へもリレー警告・共有・置換を同期しました。

## 0.1.30

### 中文
- 全面升级传输引擎性能与复杂网络穿透能力：底层切换为连续缓冲 WireGuard 数据面，启用 UDP 批量收发、Linux GSO/GRO、高带宽延迟积 TCP 缓冲、安全 PMTU 渐进探测与黑洞自动回退、IPv6 双栈直连打洞及端口映射，并新增显式企业代理防中间人穿透、同端口 WebSocket 中转降级与假活中转主动探活自愈。
- 强化数据面安全防护与诊断可观测性：新增未知源 UDP 预筛限流、转发会话并发上限、本地代理自动回收与优雅 TCP 半关闭；内置防洪水去重连接审计日志并自动脱敏汇入诊断包，同时引入 256-bit WireGuard 预共享密钥与标准 ML-KEM-768 后量子混合密钥派生能力。
- 新增一次性免账号临时安全通道与浏览器端到端加密数据面：通过 `deneb pass` / `deneb guest` 与独立 `/t/` 访客落地页即可向外部人员开放短效只写投递箱或单端口访问，一次性密钥仅随链接 `#` 后片段传递、服务端不可见，过期或撤销即刻断开，移动端开着其他代理软件也可免安装安全传输。
- 新增命令行生产力套件与可选内嵌用户态 SSH/SFTP：支持免管理员权限、退出即销毁的阅后即焚临时节点（`--ephemeral`），以及多端口转发（`deneb forward` / `browse`）、内置隧道测速（`deneb perf`）、基于目录强隔离的端到端加密文件收发与只写收件箱（`deneb send` / `recv` / `fetch`），并提供默认关闭的可选用户态 `deneb ssh-serve` 服务。
- 精修桌面端按钮与弹窗交互细节：统一禁用按钮与弹窗微交互表现，消除裁切与重影，并在新建设备服务时自动开放对应端口，减少重复操作。

### English
- Upgraded core engine throughput and network traversal: migrated the WireGuard data plane to a contiguous-slab stack with UDP batching, Linux GSO/GRO, high-BDP TCP buffers, progressive safe PMTU probing with automatic blackhole fallback, IPv6 dual-stack hole punching and port mapping, plus MITM-safe enterprise proxy traversal, same-port WebSocket relay fallback, and active health probing to self-heal stale relay connections.
- Hardened data-plane security, observability, and post-quantum readiness: added unknown-source UDP pre-filtering and rate limiting, bounded forwarding concurrency, automatic stale port-mapping reclamation, graceful TCP half-close draining, flood-resistant deduplicated connection audit logs exported (redacted) into diagnostics, 256-bit WireGuard preshared keys, and standard ML-KEM-768 hybrid key derivation.
- Added zero-account short-lived guest passes and a browser WebAssembly end-to-end data plane: share a time-limited write-only dropbox or single TCP port via `deneb pass` / `deneb guest` or the standalone `/t/` web landing page, keeping the 256-bit key strictly in the URL `#` fragment out of server reach, revoking sessions immediately on expiry or cancellation, and working without occupying mobile VPN slots.
- Added CLI productivity tools and an opt-in embedded userspace SSH/SFTP server: run rootless burn-after-reading ephemeral nodes (`--ephemeral`), multi-port forwarding (`deneb forward` / `browse`), built-in tunnel speed testing (`deneb perf`), `os.OpenRoot`-jailed end-to-end encrypted file transfer and write-only inbox (`deneb send` / `recv` / `fetch`), and an opt-in `deneb ssh-serve` daemon.
- Polished desktop button and dialog interactions: unified disabled-button states and dialog transitions, eliminated clipping and ghosting artifacts, and automatically opened newly added device services.

### 日本語
- 転送エンジンの性能とネットワーク貫通力を大幅に強化しました。WireGuard データプレーンを連続スラブ方式へ刷新し、UDP バッチ送受信、Linux GSO/GRO、高 BDP TCP バッファ、ブラックホール自動復帰付きの段階的 PMTU 探索、IPv6 デュアルスタック直接接続とポートマッピングに対応。さらに MITM 防止付き企業プロキシ経由接続、同一ポート WebSocket リレーフォールバック、半死リレー接続の能動検知と自動復旧を追加しました。
- データプレーンの安全性・監査性・耐量子基盤を強化しました。不明発信元 UDP の事前フィルタとレート制限、転送セッション同時数上限、不要ポートマッピングの自動回収、グレースフルな TCP ハーフクローズを実装。フラッド耐性付き重複集約の接続監査ログを診断パックへ自動マスキング収録し、256-bit WireGuard 事前共有鍵および標準 ML-KEM-768 ハイブリッド鍵導出に対応しました。
- アカウント不要のワンタイム一時アクセスとブラウザ WebAssembly エンドツーエンド転送を追加しました。`deneb pass` / `deneb guest` および独立 `/t/` ページから期限付きの書込専用ドロップボックスや単一ポートを安全に共有でき、256-bit 鍵は URL の `#` フラグメントのみに保持されてサーバーには送信されず、期限切れや失効で即座に切断され、モバイル端末の VPN 枠も消費しません。
- CLI 生産性ツール群と任意の組み込みユーザー空間 SSH/SFTP を追加しました。管理者権限不要で終了時に痕跡を残さない使い捨てノード（`--ephemeral`）、複数ポート転送（`deneb forward` / `browse`）、内蔵トンネル速度測定（`deneb perf`）、ルート隔離された暗号化ファイル送受信・書込専用受信箱（`deneb send` / `recv` / `fetch`）、およびデフォルト無効の `deneb ssh-serve` を提供します。
- デスクトップ版のボタンとダイアログ操作を磨き上げました。無効状態のボタン表現とダイアログ遷移を統一し、見切れや残像を解消するとともに、新規作成したデバイスサービスを自動で公開するよう改善しました。

## 0.1.29

### 中文
- 优化代理 TUN Fake-IP 模式下的拨号回退：物理网卡绑定遇到 `198.18.0.0/15` 代理虚拟地址时立即回退系统路由表，不再空等 3 秒超时，修复边缘节点测速中「默认 DNS」必定超时与控制面首次建连卡顿问题。
- 清理内置 Cloudflare 边缘节点候选池中 8 个固定返回 403、证书不匹配或握手超时的无效地址并补充已验证节点，精简为 24 个有效内置节点以提升测速效率与成功率。

### English
- Improved fallback when a proxy TUN Fake-IP (`198.18.0.0/15`) is active: interface-pinned dialers now reject Fake-IP destinations immediately before connecting instead of waiting 3 seconds for the head-start timer, fixing guaranteed timeouts on the Default DNS probe row and avoiding 3-second stalls on initial control connections.
- Removed 8 built-in Cloudflare edge candidate IPs that consistently returned HTTP 403, mismatched TLS certificates, or handshake timeouts for custom Worker domains, and added a verified replacement, streamlining the built-in pool to 24 working ingress IPs for faster and cleaner probing.

### 日本語
- プロキシ TUN の Fake-IP（`198.18.0.0/15`）環境におけるフォールバックを改善しました。物理インターフェースに固定した接続先が Fake-IP の場合は 3 秒のタイムアウトを待たずに即座にシステムルーティングへ切り替わるようになり、エッジノード測定の「デフォルト DNS」行が必ずタイムアウトする不具合と初回接続の 3 秒停止を解消しました。
- 内蔵 Cloudflare エッジ候補リストから HTTP 403・TLS 証明書不一致・ハンドシェイク失敗となる 8 件の無効 IP を削除し、検証済み IP を補完して全 24 件の有効リストに整理することで、速度測定の所要時間と成功率を向上させました。

## 0.1.28

### 中文
- 修复应用下载更新前未重新核对最新版本、导致连续发版后用户被迫更新两次的严重问题：点击「下载更新」或「重试」前会强制实时向服务器核对当前最新清单，若发现更新版本将自动原地切换并一步直接下载安装最新版；重新打开已有更新或待重启弹窗、点击「检查更新」以及后台定时检查（周期缩短为 2 小时）均会自动静默刷新至最新版，同时为桌面端更新清单与 Linux 校验清单请求加上防代理缓存头，彻底杜绝旧版残留。

### English
- Fixed a bug where the app did not re-check for the latest release before downloading an update, which could force users to update twice after consecutive releases: clicking Download or Retry now verifies the live release manifest first and switches seamlessly to install the newest version in a single step; reopening a pending update/restart dialog, clicking Check for Updates, and 2-hour background checks also silently promote to any newer release, while desktop manifest and Linux checksum requests now send `Cache-Control: no-cache` headers to bypass stale proxy caches.

### 日本語
- アップデートのダウンロード開始前に最新バージョンを再確認せず、連続リリース後に 2 回続けて更新が必要になる不具合を修正しました。「ダウンロード」や「再試行」の直前にサーバーから最新のマニフェストを必ず確認し、より新しいバージョンがあれば自動的に切り替えて一度で最新版をインストールします。更新・再起動ダイアログを再度開いた際や「アップデートを確認」、2 時間ごとのバックグラウンド確認でも静かに最新版へ昇格し、デスクトップ版マニフェストおよび Linux チェックサム取得リクエストにプロキシキャッシュ防止ヘッダーを追加しました。

## 0.1.27

### 中文
- 新增 Linux 极简一键升级能力：已安装新版本的机器只需执行 `sudo deneb update`（支持别名 `upgrade` 及 `--check`、`--force`、`--from`），自动识别已安装的 `deneb-server` / `denebd` / `deneb` 软件包与架构、从内置源核对 `SHA256SUMS` 并无交互原地升级且保留配置与身份；任意过旧版本（含未内置在线更新的早期版本）均可通过 `curl -fsSL https://deneb.app/up | sudo sh`（兼容 `/upgrade` 与 `/install-linux.sh`）一键无损升级并平滑重启服务。
- 重设计画布拖动设备时的分享提示体验：将原紧贴顶栏「+ 邀请朋友」按钮底边的文字升级为画布顶部独立悬浮轻胶囊，居中稳态锚定于顶栏可分享成员头像组正下方并保留充沛呼吸间距；悬停不同成员头像时平滑滑移并切换蓝框可分享态或琥珀警示态（不可分享头像同步亮起柔和琥珀环），窄窗超长成员名仅截断名字并完整保留句末动作与原因，单人局域网拖动时完全静默不打扰。

### English
- Added one-command Linux self-update support: hosts running recent releases can simply run `sudo deneb update` (alias `upgrade`, with `--check`, `--force`, and `--from`) to auto-detect installed `deneb-server` / `denebd` / `deneb` packages and architecture, verify `SHA256SUMS`, upgrade non-interactively while preserving state and config, and restart `denebd`; older legacy installations can upgrade losslessly in place with `curl -fsSL https://deneb.app/up | sudo sh` (also served at `/upgrade` and `/install-linux.sh`).
- Redesigned the drag-to-share guidance hint on the desktop canvas: replaced the cramped top-bar caption beneath "+ Invite friends" with a standalone floating pill at the top of the canvas anchored cleanly beneath the shareable member avatar stack with generous vertical clearance, zero-overshoot steady positioning, smooth centered glide and blue/amber state transitions (paired with a soft amber ring on blocked avatars), name-only ellipsis truncation on narrow windows that preserves trailing actions/reasons, and complete silence in solo networks.

### 日本語
- Linux 向けのシンプルなワンコマンド更新機能を追加しました。新バージョン導入済みの環境では `sudo deneb update`（別名 `upgrade`、`--check`・`--force`・`--from` 対応）を実行するだけで、導入済みパッケージ（`deneb-server` / `denebd` / `deneb`）とアーキテクチャを自動判別し、`SHA256SUMS` 検証のうえ設定と状態を保ったまま非対話で更新・サービス再起動できます。オンライン更新非対応の旧バージョンでも `curl -fsSL https://deneb.app/up | sudo sh`（`/upgrade`・`/install-linux.sh` 互換）一行で無停止同様にアップグレード可能です。
- キャンバスでデバイスをドラッグする際の共有案内表示を刷新しました。上部バーの「+ 友達を招待」ボタン直下に密着していた文字を廃止し、共有可能なメンバーのアバター群の真下へゆとりある余白で浮かぶ独立カプセルへ再設計しました。ホバー対象に応じて滑らかに追従しつつ青枠（共有可）／アンバー（共有不可＋アバターのアンバーリング）へ切り替わり、狭い画面で長い名前でも末尾の操作・理由を保ったまま名前のみ省略し、単独ネットワークでは静かに非表示となります。

## 0.1.26

### 中文
- 全面升级画布为精致卡片流与顺滑三次贝塞尔连线：设备统一呈现为等距同心圆角卡片，中转节点升级为带实时延迟的全圆胶囊；连线改按真实卡片净间隙智能选取外缘端口与顶层端口圆环，彻底消除短距断刺、穿字与椭圆回环，并引入阻尼风筝线微摆、1:1 零抽搐跟手拖拽、悬停链路高亮及左下角一键「整理」排版。
- 深度打磨底部托盘与画布双向拖拽动画：从托盘拖入画布时图标在顶层无缝舒展为实底设备卡片并浮现实时虚线预接，松手零跳变落定且实线沿虚线轨道顺滑接管；拖回托盘时按空间距离提前收拢为纯净图标并强磁吸居中落入淡蓝空槽，移出落槽后再升起撤销条，点击撤销轻快让路展开归位。
- 修复从中转详情卡点击「节点优选与调试」打开设置后关闭时右侧详情卡消失的问题，同时优化设置页「边缘接入节点」列表右侧滚动条安全留白、悬停行标签高对比显示与模态弹窗先入后出磨砂遮罩体验。
- 修复边缘中转延迟口径混用与区域探测冷启动虚高：中转详情卡清晰区分本机到节点的实时接入延迟与经此中转设备的端到端延迟并统一全应用延迟语义色阶；传输引擎改为预热复用长连接热测区域延迟、切节点后同步刷新并扩充官方边缘候选地址段。

### English
- Rebuilt the network canvas into a crisp FlowCard topology with strictly monotonic cubic Bezier cables: devices render as concentric rounded cards and relays as full-pill capsules with live latency readouts; links route cleanly between exterior edge ports with foreground port rings (eliminating stubs, text gaps, and oval loops), paired with damped kite-string drag flex, 1:1 jitter-free dragging, hover lineage highlighting, and a bottom-left "Tidy" auto-layout button.
- Refined bidirectional bottom-tray drag transitions: dragging a device out of the tray smoothly morphs its 40px tile into an opaque FlowCard preview on the top overlay with a live dashed preview link that bridges seamlessly into the growing solid cable at 0px handoff jump; dragging back toward the tray collapses ahead of contact with magnetic slot snapping, clean post-landing undo toasts, and unobstructed undo flight back onto the canvas.
- Fixed the right-hand relay detail card disappearing after closing Settings opened via "Optimize & debug nodes", added dedicated right-side scrollbar clearance and higher-contrast hover badges in the Edge Ingress node list, and synchronized modal backdrop frost to lead on open and linger on close.
- Separated local edge-ingress latency from peer end-to-end latency on relay detail cards with unified latency color thresholds across the app, upgraded engine region RTT probing to reuse warmed Keep-Alive connections, refreshed region RTTs automatically after switching active edge nodes, and expanded built-in edge candidate ranges.

### 日本語
- ネットワークキャンバスを洗練されたカードフローと滑らかな 3 次ベジェ接続線へ刷新しました。デバイスを同心角丸カード、リレーをリアルタイム遅延付きの完全カプセルへ統一し、カード間の実余白に応じた外縁ポートと最前面ポートリングで短距離の途切れや楕円ループを根絶。ドラッグ時の繊細な揺らぎ、周囲が揺れない 1:1 追従操作、ホバー経路ハイライト、左下のワンクリック「整頓」ボタンを備えました。
- 下部トレイとキャンバス間の双方向ドラッグアニメーションを徹底的に磨き上げました。トレイから引き出すと最前面で不透明なカードへ連続変形しつつ破線の接続プレビューが現れ、離した瞬間に 0px のズレもなく実線へ滑らかに引き継ぎます。トレイへ戻す際は接触前にアイコンへ収束して空きスロット中央へ磁着し、着地後に取り消しトーストを表示して取り消し時も妨げなく元の位置へ戻ります。
- リレー詳細カードの「ノード最適化とデバッグ」から設定を開いて閉じた際に右側の詳細カードが消える不具合を修正し、エッジ接続ノード一覧のスクロールバー余白・ホバー時のバッジ視認性・モーダル開閉時の背景ぼかし同期を改善しました。
- リレー詳細カードで本機からノードまでの接続遅延と経由デバイスのエンドツーエンド遅延を明確に分離し、アプリ全体の遅延色分けを統一しました。あわせてエンジン側のリージョン遅延計測を Keep-Alive 接続の再利用によるウォーム計測へ改め、ノード切替時の自動再計測と候補アドレス帯域の拡充を行いました。

## 0.1.25

### 中文
- 重构设置及全局模态弹窗的出入场动效：统一背景毛玻璃与弹窗舞台为迅速敏捷的同步时间轴（190ms 入场、170ms 退场），采用固定半径实时高斯虚化平滑混合并修复垂直微上浮位移与退场双重叠乘发灰问题，同时均衡深色模式关闭圆钮轮廓。
- 新增画布底部托盘设备悬停识别与拖拽防护：悬停未入网设备图标时在正上方独立浮层平滑呈现设备名称与在线/离线状态（离线图标同步柔和灰化），不撑宽托盘、不引发图标横向移位；按下或开始拖拽瞬间立即让路隐藏，并优化右上角拖拽提示文案为顺序淡入淡出以消除叠字与右缘裁切。
- 修复画布中转节点标签位于上方时向下连线出现透明断口的细节问题，并将中转节点点击详情卡的核心信息（接入机房、接入 IP 一键复制、线路优化状态、实时延迟、当前中转设备与连接限速）直接前置展示，同步优化浅色分组内下拉选择器层次与窄屏详情卡滚动条圆角避让。

### English
- Rebuilt Settings and global modal open/close transitions with a brisk, synchronized timeline (190ms enter, 170ms exit), constant-radius frosted Gaussian blur blending, genuine subtle vertical glide, and single-channel opacity dismissal without alpha-stacking graying, alongside balanced dark-mode close button contrast.
- Added standalone hover name-and-status badges above bottom-tray device tiles (with muted grey styling for offline tiles) that glide smoothly across icons without shifting tray width or slot coordinates, dismiss immediately on press or drag to keep drag-to-join unobstructed, and sequenced top-right drag hint transitions to prevent text overlap and viewport clipping.
- Fixed a gap on downward relay links when a relay orb's label sits above the orb, surfaced full node telemetry (access PoP, copyable ingress IP, optimization state, live RTT, routed devices, and rate limit) directly when clicking any relay orb, and refined light-mode well dropdown elevation plus narrow-card scrollbar corner clearance.

### 日本語
- 設定および全モーダルの開閉アニメーションを刷新しました。背景のガウスぼかしと本体ステージを俊敏な同期タイムライン（表示 190ms・非表示 170ms）へ統一し、固定半径ブラーと自然な垂直スライド、単一透過チャネルによる濁りのない退場を実現するとともに、ダークモードの閉じるボタン視認性を整えました。
- キャンバス下部トレイのデバイスアイコンに独立したホバー名札（デバイス名とオンライン／オフライン状態、オフライン時のグレー表示）を追加しました。トレイ幅やアイコン位置を揺らさずアイコン間を滑らかに追従し、押下やドラッグ開始と同時に即時退避するほか、右上のドラッグ案内文言の重なりや画面端の見切れも解消しました。
- リレーノードのラベルが上部に配置された際に下向き接続線の一部が途切れる不具合を修正し、リレークリック時に接続拠点・接続 IP（ワンクリックコピー）・最適化状態・リアルタイム遅延・経由デバイス・帯域制限を直接表示するよう改善しました。あわせてライトモードのドロップダウン階層と狭幅カード角丸部のスクロールバー余白も調整しました。

## 0.1.24

### 中文
- 全新升级桌面端「设置」为双栏分栏工作台，并为全站弹窗引入跨平台实时背景高斯虚化（浅色通透柔光雾、深色 4 层海拔纵深）：左侧按「基础设置」「网络与连接」「系统与关于」清晰分组，将个人资料编辑与边缘接入节点优选调试完整融入右侧内容区，彻底消除弹窗套弹窗与杂乱堆砌，同时打磨 4pt 同心圆角、统一旋转加载弧段与退场同步虚化动效。
- 修复 Cloudflare 边缘节点测速延迟偏高问题：将节点探测由冷建连总耗时升级为复用 Keep-Alive 长连接的真实稳态往返延迟（RTT，连续采样取优并在不可复用时回退纯 TCP 建连 RTT），剔除 3–4 倍 TLS 握手水分与随机抖动，并补全西雅图、大阪、澳门、伦敦、巴黎等常用机房城市名称展示。
- 修复 Linux 服务器一键安装脚本（`/install-linux.sh`）在 `x86_64/amd64` 架构下因文件名误拼为 `deneb-server-amd64.deb` 导致的 404 下载失败问题，统一对齐下载站 `deneb-server.deb` / `deneb-server-arm64.deb` 固定别名并补齐临时安装包读取权限以消除 `apt-get` 权限警告。

### English
- Redesigned desktop Settings into a clean two-pane workspace floating over a cross-platform real-time frosted Gaussian backdrop blur (soft luminous veil in light mode, 4-step elevation hierarchy in dark mode): grouped navigation on the left with inline Profile editing and integrated Edge Ingress optimization on the right, eliminating nested modals and visual clutter alongside concentric 4pt radii, unified busy indicators, and synchronized blur fade-out.
- Fixed inflated Cloudflare edge node latency measurements: upgraded node probing from cold TCP+TLS handshake totals to steady-state round-trip latency (RTT) measured over reused Keep-Alive connections (with raw TCP connect RTT fallback), removing 3–4x cold-handshake distortion and jitter while adding localized city labels for Seattle, Osaka, Macau, London, Paris, and more.
- Fixed a 404 download error in the headless Linux one-line installer (`/install-linux.sh`) on `x86_64/amd64` servers caused by requesting `deneb-server-amd64.deb` instead of the published `deneb-server.deb` alias, and set world-readable permissions on the temporary `.deb` package to avoid `apt-get` sandbox warnings.

### 日本語
- デスクトップ版「設定」を 2 ペイン構成のワークスペースへ刷新し、全モーダルにクロスプラットフォーム対応のリアルタイム背景ガウスぼかし（ライトモードの柔らかなフロスト・ダークモードの 4 段階サーフェス階層）を導入しました。プロフィール編集とエッジ接続ノード最適化を右ペインへ統合し、モーダルの二重表示と雑然さを解消するとともに、4pt 同心角丸や統一スピナー、閉じ際の同期ぼかし解除を磨き上げました。
- Cloudflare エッジノード計測で遅延が高く表示される不具合を修正しました。従来のコールド接続合計時間ではなく Keep-Alive 再利用接続による定常往復遅延（RTT、未再利用時は TCP 接続 RTT にフォールバック）を計測する方式へ改め、3〜4 倍のハンドシェイク水増しと揺らぎを取り除くとともに、シアトル・大阪・マカオ・ロンドン・パリなど主要拠点の都市名表示を補完しました。
- Linux サーバー向けワンライナー導入スクリプト（`/install-linux.sh`）が `x86_64/amd64` 環境で存在しない `deneb-server-amd64.deb` を参照し 404 エラーになる不具合を修正し、配布エイリアス `deneb-server.deb` / `deneb-server-arm64.deb` へ整合させるとともに一時 `.deb` の読み取り権限を設定して `apt-get` の警告を解消しました。

## 0.1.23

### 中文
- 重做「添加设备」体验：自动适配当前站点真实地址，新增 Linux 服务器一键安装与自动登录命令（支持一次性接入令牌随时重生成，已安装客户端也可直接登录），并与桌面电脑三步引导采用无边框分段切换与实时到达提示。
- 升级成员头像组与公开资料体验：头像改用不透明底色与背景隔离环消除重叠穿透，悬停时平滑展开并展示姓名；点击任意成员头像可查看公开资料名片（个人简介、所在/共同局域网与在线设备），并支持在设置页编辑显示名称、个人简介与自定义头像跨成员同步。
- 全面优化设置页与中转调试：彻底去除桌面端与网页端选择器的硬边框，新增 Cloudflare 边缘节点可视化调试与一键锁定，支持在线优选 IP 订阅源校验、带进度指示的全量并发测速与就近最低延迟机房精准匹配，同时提供命令行 `deneb edge` 调试子命令。
- 超级管理后台（`/ops/`）全面回归 Satin 原生表格、指标卡、设置列表、状态胶囊与分段器组件，新增 Cloudflare 优选 IP 订阅源在线配置项，并精修窄屏抽屉、筛选条与表格对齐体验。

### English
- Rebuilt the "Add device" flow: automatically uses the real deployment address, adds a one-line Linux server install and automatic sign-in command powered by revocable single-use join tokens (plus a login-only command for existing installs), and pairs it with the desktop 3-step guide in a borderless segmented view with live arrival detection.
- Upgraded member avatar stacks and public profile cards: opaque fills with surface isolation rings eliminate overlap bleed, hover smoothly spreads avatars with name labels, and clicking any member avatar opens a public profile card showing bio, shared/joined networks, and online devices; Settings now lets you edit your display name, bio, and custom avatar synced across members.
- Polished Settings and edge relay diagnostics: removed hard borders from selectors across desktop and web, and added visual Cloudflare edge node diagnostics and one-click pinning with validated online preferred-IP feeds, concurrent probing with smooth progress feedback to match the lowest-latency PoP, and `deneb edge` CLI commands.
- Unified the Super Admin Console (`/ops/`) on native Satin tables, stat cards, setting lists, status tags, and segmented controls, added the runtime Cloudflare preferred-IP feed setting, and refined narrow-screen drawers, filters, and table alignment.

### 日本語
- 「デバイスを追加」を刷新しました。現在の実サイト URL に自動対応し、再生成可能なワンタイムトークンによる Linux サーバー向けワンライナー自動インストール・自動ログイン（既存環境向けのログイン専用コマンドも搭載）を追加。デスクトップ 3 ステップ案内と枠線なしセグメントで切り替え、接続完了をリアルタイムに検知します。
- メンバーのアバター束と公開プロフィールカードを刷新しました。不透明な塗りと背景分離リングで重なり透けを解消し、ホバー時に滑らかに広がって名前を表示。各メンバーをクリックすると自己紹介・ネットワーク数・オンライン端末数を確認でき、設定画面から表示名・自己紹介・カスタムアバターを編集してメンバー間へ同期できます。
- 設定画面とエッジ中継デバッグを改善しました。デスクトップ・Web 双方のセレクターから枠線を撤廃し、Cloudflare エッジノードの可視化デバッグとワンクリック固定を追加。オンライン優先 IP フィードの検証、進捗表示付きの並列レイテンシ計測による最速拠点の自動選定、および `deneb edge` CLI コマンドに対応しました。
- 管理コンソール（`/ops/`）を Satin ネイティブのテーブル・統計カード・設定リスト・ステータスタグ・セグメントコントロールへ全面統一し、Cloudflare 優先 IP フィード設定項目を追加するとともに、狭幅画面のドロワー・フィルター・テーブル整列を磨き上げました。

## 0.1.22

### 中文
- 新增全球边缘中转能力（覆盖东亚、东南亚、北美西部、北美东部、西欧、东欧与大洋洲七个大区）：直连或自建服务器不可达时自动就近接管，支持在设置与设备详情中为单台设备指定地区，并支持局域网拥有者为整个局域网固定优先地区；同时完整保留自建服务器与公共中转站能力，无公共中转站时界面自动精简。
- 传输引擎内置边缘入口自动优选：常规网络下保持低开销直连解析，当边缘入口延迟偏高或发生抖动时自动探测并切换至更快的接入节点，连接异常时自动快速回退，并在中转详情中展示接入机房、线路优化状态与实时延迟。
- 根治桌面端与网页端高频数字滚动与状态变动引发的邻近元素上下跳动问题，并优化窄窗口下的中转站避让防重叠、右侧浮卡防底部托盘遮挡与弹窗内即时撤销提示体验。

### English
- Added global edge relay support across seven regions (East Asia, Southeast Asia, US West, US East, Western Europe, Eastern Europe, and Oceania): automatically falls back to the nearest edge region when direct paths or self-hosted relays are unavailable, with per-device region preferences in Settings and device details plus owner-pinned network-wide regions, while preserving self-hosted and public relay support with a cleaner zero-public-relay layout.
- Built automatic edge entry optimization into the transport engine: keeps low-overhead default DNS resolution on healthy links, probes and switches to faster edge entries when latency rises or fluctuates, falls back swiftly on connection failures, and surfaces edge location, optimization status, and live latency in relay details.
- Eliminated vertical jitter on neighboring elements during live digit rolls and frequent status updates across desktop and web, and refined narrow-window relay avoidance, side-card clearance above the bottom tray, and above-modal toast undo feedback on desktop.

### 日本語
- 東アジア・東南アジア・北米西部・北米東部・西ヨーロッパ・東ヨーロッパ・オセアニアの 7 リージョンに対応したグローバルエッジ中継を追加しました。直接接続や自前サーバーが使えない場合に最寄りのリージョンへ自動で切り替わり、設定やデバイス詳細での端末別リージョン指定およびネットワーク所有者によるネットワーク全体の優先リージョン固定に対応します。自前サーバーやパブリック中継機能も引き続き利用でき、パブリック中継が 0 台のときは画面がすっきり整理されます。
- 転送エンジンにエッジ接続先の自動最適化を組み込みました。通常時は低負荷な既定の名前解決を使い、遅延増加や揺らぎを検知するとより高速なエッジ入口へ自動で切り替え、異常時には素早くフォールバックします。中継詳細では接続拠点・最適化状態・リアルタイム遅延を確認できます。
- デスクトップ版・Web 版で数値ロールや高頻度の状態変化に伴って隣接要素が上下に揺れる不具合を根本的に解消し、狭いウィンドウでのリレー自動退避、ボトムトレイとの重なり防止、モーダル上の即時取り消しトースト体験を改善しました。

## 0.1.21

### 中文
- 全面去除桌面端与网页端的多余横割线与嵌套卡片，将“我的设备”卡片中的所属局域网调整为无底色、无描边的轻量次级文本并去掉孤立右箭头，同步精简系统版本号、空状态提示与全在线摘要文案，并优化浅色弹窗遮罩通透度与深色外观明暗层次。
- 重构局域网设备详情浮卡与画布避让体验：选中任意节点展开右侧浮卡时画布自动平滑左移避让，零遮挡被选节点；画布连线在设备与中转站标签处自动留白断口，不再压字；浮卡内拆除嵌套灰底子卡改为简洁单行状态，并重构“更多”展开区为左标签右等宽对齐排版，支持点击地址或内网域名整块复制并自动绿勾复位。
- 修复在线直连设备在单次探测偶发超时时误显示红色及右上角延迟区域跳动的问题，新增 15 秒有效延迟短时防闪烁保活与统一整数毫秒等宽右对齐排版，并将延迟与资源负载数字升级为逐位定向推入微动效，变化更安静顺滑。

### English
- Removed superfluous horizontal dividers and nested card borders across desktop and web, turning LAN labels on "My Devices" cards into clean borderless secondary text without isolated chevrons, streamlining OS version labels, empty-state copy, and all-online summaries, and refining light modal scrims and dark surface elevation.
- Rebuilt the network canvas detail card and avoidance layout: selecting any device smoothly shifts the topology away from the right-hand sheet with zero overlap, while link lines automatically mask around device and relay labels so strokes never cross text; replaced nested grey status boxes with a single-line status row and aligned the "More" details with click-to-copy private IP and domain values that confirm with an auto-resetting check mark.
- Fixed an issue where active direct connections briefly turned red or flickered on transient probe misses by holding the last valid RTT for 15 seconds, locking integer millisecond formatting and right-aligned tabular slots for zero layout jitter, and upgrading live latency and load readouts to smooth per-digit directional push transitions.

### 日本語
- デスクトップ版・Web 版全体から不要な水平区切り線や入れ子カードを取り除き、「マイデバイス」カードの所属ネットワーク表示を背景・枠線なしの控えめなサブテキストへ整え、孤立した右矢印を廃止しました。あわせて OS バージョン表記・空状態文言・全オンライン時の要約を簡潔化し、ライト外観の背景幕とダーク外観の明暗階層を調整しました。
- ネットワーク詳細カードとキャンバス回避レイアウトを刷新し、ノード選択時にキャンバスが滑らかに退避してカードと重ならないようにしたほか、接続線がデバイスやリレーのラベル部分を自動で避けて文字を横切らないようにしました。カード内の入れ子ステータス枠をすっきりした 1 行表示へ統合し、「詳細」欄は左ラベル・右等幅揃えとアドレス／内部ドメインのワンクリックコピー（自動リセット付きチェック表示）に対応しました。
- オンラインの直接接続端末で一時的な計測失敗時に「直接接続」が赤く表示されたり遅延欄がガタついたりする不具合を修正しました。有効な遅延値を 15 秒間保持するちらつき防止と整数 ms・右揃え等幅スロットによるレイアウト固定を導入し、遅延および負荷数値に桁ごとの滑らかなプッシュ遷移アニメーションを採用しました。

## 0.1.20

### 中文
- 桌面端与网页端“我的设备”落地逐位数字滚动微动效，实时延迟以及处理器、内存与存储负载数值变化时仅变动数位按增减方向依次平滑滚动，不闪烁、不跳宽，并完整适配减弱动态效果设置。
- 彻底去除设备卡片内部与详情弹窗中的多余水平分割线，改以柔和留白与层次分明的轻量分区承载内容，视觉更清爽通透。
- 重塑详情弹窗中的连接与硬件信息区：顶部以柔和浅底连接摘要栏聚合实时信号、滚动延迟、链路路径、内网地址一键复制与系统运行状态，下方以对称三联硬件微仪表块配纤细负载进度条呈现处理器、内存与存储状态，并自动精简完整处理器型号独占一行展示，彻底消除省略号连环截断。

### English
- Added per-digit rolling number transitions to "My Devices" across desktop and web so live latency and CPU, memory, and storage percentages smoothly roll only changed digits by direction without flicker or layout shift, with full reduced-motion support.
- Removed unnecessary horizontal divider lines inside device cards and detail modals in favor of clean vertical breathing space and subtle tonal grouping.
- Redesigned the connection and hardware section of the device detail modal with a soft-surface connection summary bar (live signal, rolling latency, path, one-click address copy, and uptime/system info), a symmetric 3-up hardware meter grid with slim load bars for CPU, memory, and storage, and a clean full-width processor model line free of repeated ellipsis truncation.

### 日本語
- デスクトップ版・Web 版の「マイデバイス」に桁ごとのロール数値アニメーションを導入し、リアルタイム遅延や CPU・メモリ・ストレージ使用率が変化した際に変化した桁だけが増減方向へ滑らかにロールするようになり、ちらつきや横揺れを防ぎつつ「視差効果を減らす」設定にも対応しました。
- デバイスカード内および詳細モーダル内の余分な水平区切り線をすべて取り除き、ゆとりある余白と穏やかな面分けによって見通しよくすっきりとしたレイアウトに整えました。
- 詳細モーダルの接続・ハードウェア情報エリアを刷新し、上部にはリアルタイム信号・ロール遅延・経路・アドレスのワンクリックコピー・稼働およびシステム情報をまとめた柔らかな接続サマリーバーを配置、下部には CPU・メモリ・ストレージを細い負荷バーで示す対称 3 列のハードウェアメーターと省略記号の連鎖切れを解消したフル幅のプロセッサ型番表示を備えました。

## 0.1.19

### 中文
- 重塑桌面端与网页端“我的设备”卡片排版与质感，以 4 格实时信号条、等宽延迟读数和连接路径标签呈现链路质量，并为网页端补充悬停、按压、弹窗开合及复制地址等流畅微动效，同时完整适配减弱动态效果设置。
- 点击任意设备卡片即可打开轻量详情弹窗，集中查看系统信息、网络地址与连接状态；同时彻底移除“--”、“—”和“暂无局域网”等占位内容，缺少真实数据时不再强行填补空白，页面更清晰克制。
- 控制面新增原生实时链路延迟测量能力，在客户端尚未完成首轮上报或仍运行旧版本时自动补齐在线设备的真实延迟，让桌面端与网页端的连接状态更准确及时。

### English
- Refined the "My Devices" card layout and craft across desktop and web, featuring 4-bar live signal indicators, tabular latency readouts, and clear path labels, alongside smooth web micro-interactions for hover, press, modal transitions, and address copying with full reduced-motion support.
- Clicking any device card opens a lightweight detail modal showing system details, network addresses, and connection status; removed placeholder dashes and empty-state filler such as "--", "—", and "No networks" so sections only appear when real data is available.
- Added native control-plane link latency measurement to automatically fill in live round-trip latency for online devices before initial client reporting or on older client versions, keeping desktop and web status accurate and up to date.

### 日本語
- デスクトップ版・Web 版の「マイデバイス」カードのレイアウトと質感を刷新し、4 本のリアルタイム信号バー、等幅の遅延表示、接続経路ラベルで回線品質を分かりやすく示すとともに、Web 版ではホバー・押下・モーダル開閉・アドレスコピーなどの滑らかなマイクロモーションを「視差効果を減らす」設定にも対応して追加しました。
- 各デバイスカードをクリックすると軽量な詳細モーダルが開き、システム情報、ネットワークアドレス、接続状態をまとめて確認できます。あわせて「--」「—」「ネットワークなし」などのプレースホルダー表示を全面的に取り除き、実データがある場合のみ項目を表示するようにしました。
- コントロールプレーンにネイティブのリアルタイム回線遅延計測を追加し、クライアントの初回報告前や旧バージョン利用時でもオンライン端末の実際の遅延を自動補完することで、デスクトップ版・Web 版の状態表示をより正確に保てるようにしました。

## 0.1.18

### 中文
- 重构桌面端与网页端的“我的设备”页面，采用简洁明晰的多列卡片网格，直观呈现设备在线状态、实时连接延迟、直连或中转路径以及关键资源负载。
- 点击任意设备卡片即可打开轻量详情弹窗，集中查看处理器、内存、存储、网络地址与连接状态信息，并便捷完成重命名、更换头像或删除设备操作。
- 支持设备持续向控制面上报真实运行指标与连接延迟，确保桌面端与网页端状态同步准确；同时修复 macOS 状态栏首次下拉弹窗拉伸变形，并优化网页端局域网画布拖拽交互与界面一致性。

### English
- Redesigned "My Devices" on desktop and web as a clean multi-column card grid showing online status, live latency, direct or relay paths, and key resource usage at a glance.
- Clicking any device card now opens a lightweight detail modal bringing together CPU, memory, storage, network addresses, and connection details alongside renaming, avatar updates, and device removal.
- Devices now report real runtime metrics and live latency to the control plane for accurate cross-device status, alongside fixes for the stretched first-open macOS menu bar popover and improved web network canvas dragging and visual parity.

### 日本語
- デスクトップ版・Web 版の「マイデバイス」をすっきりと見やすいマルチカラムのカードグリッドへ刷新し、オンライン状態、リアルタイム遅延、直接接続・リレー経路、主要なリソース負荷を一目で確認できるようにしました。
- 各デバイスカードをクリックすると軽量な詳細モーダルが開き、CPU・メモリ・ストレージ・ネットワークアドレス・接続情報をまとめて確認できるほか、名前変更、アバター変更、デバイス削除をすばやく行えます。
- デバイスが実際の稼働指標と接続遅延をコントロールプレーンへ定期報告するようになり、デスクトップ版と Web 版で正確な状態を同期できるようになりました。あわせて macOS メニューバー初回表示時のポップオーバー変形を修正し、Web 版ネットワークキャンバスのドラッグ操作と視覚的な統一性を改善しました。

## 0.1.17

### 中文
- 桌面端成员头像改用中性预设头像，并为待确认与已拒绝状态配备清晰的虚线边框和高对比度斜线标识，在浅色与深色外观下都清晰可辨。
- 深色外观调整为层次分明的丝绒石墨色调，拉开背景、面板与交互控件之间的明暗过渡，使桌面端、网页端、官网、运营后台与系统邮件的视觉体验保持一致。
- 精简更新提示与中转站负载等界面文案，去除冗余状态用语，并优化网页端、官网与运营后台的页面排版、移动端触控及加载状态反馈。

### English
- Replaced desktop member avatars with neutral preset avatars, pairing pending states with a clean dashed ring and declined states with a high-contrast diagonal slash that remains clear in both light and dark appearance.
- Refined dark appearance to a velvety graphite palette with clearer tonal separation across backgrounds, panels, and controls, keeping a consistent look across the desktop app, web app, website, operations console, and system emails.
- Trimmed redundant status wording in update notices and relay load labels, and refined layout, mobile touch targets, and loading feedback across the web app, website, and operations console.

### 日本語
- デスクトップ版のメンバーアバターをニュートラルなプリセットアバターに変更し、承認待ちは破線リング、拒否状態は高コントラストの斜線で示すことで、ライト・ダーク両方の外観で判別しやすくしました。
- ダーク外観を階調の分かりやすいベルベットグラファイト基調へ調整し、背景・パネル・操作要素の明暗差を整えることで、デスクトップアプリ、Web アプリ、公式サイト、運用コンソール、システムメールの視覚的な統一感を高めました。
- アップデート通知やリレー負荷表示などの冗長な状態表現を簡潔に整えるとともに、Web アプリ、公式サイト、運用コンソールのレイアウト、モバイルでのタップ領域、読み込み時のフィードバックを改善しました。

## 0.1.16

### 中文
- 优化与常见代理软件的共存体验，更准确识别 Clash、Mihomo 等代理虚拟网卡，避免错误绑定代理隧道，同时兼容运营商 CGNAT 物理网络不误判。
- 加固 Windows 虚拟网卡与 DNS 体验，固定合理网卡跃点数（Metric=256）避免抢占系统组播与广播路由，清理多余 IPv6 与多播噪声，补齐 Windows 系统 DNS 缓存即时刷新以消除暂停恢复后的短暂解析滞留，并确保卸载服务时彻底清理 DNS 规则。
- 提升 Windows 地址冲突识别与命令行体验，自动过滤地址冲突失效的 IPv4 地址并给出限频诊断提示，同时修复 denebd service 子命令路由冲突。

### English
- Improved coexistence with common proxy software by more accurately detecting proxy virtual adapters (such as Clash and Mihomo) to avoid binding to proxy tunnels, while staying compatible with carrier-grade NAT (CGNAT) physical networks without false positives.
- Hardened Windows virtual adapter and DNS behavior by locking a safe interface metric (Metric=256) to avoid preempting system multicast and broadcast routes, reducing extraneous IPv6 and multicast noise, flushing the Windows DNS resolver cache immediately to eliminate brief stale lookups after pause and resume, and ensuring DNS rules are cleanly removed on service uninstall.
- Improved Windows address conflict detection and CLI behavior by automatically filtering out conflicted or invalid IPv4 addresses with rate-limited diagnostic notices, and fixed a subcommand routing conflict in denebd service.

### 日本語
- 一般的なプロキシソフトとの共存体験を改善し、Clash や Mihomo などのプロキシ仮想ネットワークアダプターをより正確に識別してプロキシトンネルへの誤バインドを防ぎつつ、キャリアグレード NAT（CGNAT）の物理ネットワークでの誤判定を回避しました。
- Windows の仮想ネットワークアダプターと DNS の安定性を強化し、適切なインターフェースメトリック（Metric=256）を固定してシステムのマルチキャスト／ブロードキャスト経路の奪取を防ぎ、不要な IPv6・マルチキャストノイズを抑制しました。あわせて Windows のシステム DNS キャッシュの即時フラッシュに対応して一時停止からの再開直後に古い名前解決結果が残る現象を解消し、サービスアンインストール時に DNS ルールを確実に削除するようにしました。
- Windows におけるアドレス競合の検知とコマンドライン体験を改善し、競合により無効となった IPv4 アドレスを自動除外してレート制限付きの診断通知を出力するとともに、denebd service サブコマンドのルーティング競合を修正しました。

## 0.1.15

### 中文
- 优化局域网与跨网直连选路，过滤链路本地（APIPA）地址上报并优先选择常规局域网直连，提升多网卡与跨网环境下的直连稳定性。
- 优化网络引擎稳定性与资源占用，收紧对称 NAT 环境下的候选地址上限并自动清理过期地址，消除离线设备重复唤醒握手与 macOS 虚拟网卡无关协议日志刷屏。
- 改进连接状态与诊断体验，修复未建连端口探测误报“正在使用”，暂停全部局域网时跳过多余的中转探测，并完善实时状态显示与诊断包采集（含 Linux systemd 日志采集与跳过自身虚拟网卡冲突误报）。

### English
- Improved LAN and cross-network direct path selection by filtering out link-local (APIPA) address reports and prioritizing standard LAN paths, enhancing direct connection stability across multi-interface and cross-network environments.
- Improved network engine stability and resource usage by capping and expiring stale candidate addresses under symmetric NAT, eliminating repeated wake handshakes for offline devices, and suppressing unrelated protocol log noise on macOS virtual interfaces.
- Refined status and diagnostics by fixing failed port probes falsely showing as "in use", skipping unnecessary relay probes when all networks are paused, and improving live status reporting and diagnostic bundles (including Linux systemd log collection and avoiding false self-interface conflict warnings).

### 日本語
- ローカルおよびネットワーク越しの直接接続の経路選択を最適化し、リンクローカル（APIPA）アドレスの報告を除外して通常のローカルネットワーク直結を優先することで、複数ネットワークインターフェースや異なるネットワーク環境での安定性を向上しました。
- ネットワークエンジンの安定性とリソース消費を改善し、対称型 NAT 環境での候補アドレス上限の見直しと期限切れアドレスの自動整理を行い、オフライン端末への不要な再ハンドシェイクや macOS 仮想ネットワークインターフェースでの無関係なプロトコルログ出力を抑えました。
- 接続状態と診断体験を改善し、未確立のポート疎通確認が「使用中」と誤表示される不具合の修正、すべてのネットワークを一時停止している際の不要なリレー探索のスキップ、さらにリアルタイム状態表示と診断パッケージ収集（Linux の systemd ログ収集や自身の仮想インターフェース競合の誤検知回避を含む）を強化しました。

## 0.1.14

### 中文
- 升级应用内更新弹窗为原生结构化排版，按当前界面语言精准展示对应更新说明，去除原始 Markdown 符号并优化滚动留白，避免滚动条遮挡文字。
- 修复设置弹窗“外观”主题预览块选中态蓝色圆角边框在 macOS 下的渲染缺口问题，确保浅色与深色主题下边框完整闭合、视觉层次更精致。

### English
- Upgraded the in-app update dialog to a native structured layout that displays release notes in your current interface language, strips raw Markdown symbols, and refines scroll padding so the scrollbar never overlaps text.
- Fixed a macOS rendering gap in the selected blue rounded border of the Appearance theme previews inside Settings, ensuring crisp, fully closed outlines in both light and dark modes.

### 日本語
- アプリ内のアップデートダイアログをネイティブな構造化レイアウトへ刷新し、現在の表示言語に合わせて更新内容を正確に表示するとともに、元の Markdown 記号を取り除きスクロール余白を調整してスクロールバーと文字の重なりを防ぎました。
- 設定ダイアログの「外観」テーマプレビューにおける選択時の青い角丸枠線が macOS で途切れて描画される問題を修正し、ライトモード・ダークモードの両方で枠線がきれいに閉じるようにしました。

## 0.1.13

### 中文
- 修复 macOS 本地网络权限状态的误报问题并移除过时提示，支持一键直达系统设置，在授予权限或切换网络后自动恢复正常状态。
- 重构桌面端“设置”弹窗，采用清晰的分组布局、可视化主题外观预览与简洁的语言下拉菜单，并统一校准全部弹窗与浮卡右上角关闭按钮的间距。
- 完善跨平台安装包元数据、签名标识与分发校验机制，提升应用更新的可靠性与安装体验。

### English
- Fixed false macOS local network permission warnings and removed outdated notices; you can now open System Settings in one click, and the status recovers automatically after granting permission or switching networks.
- Redesigned the desktop Settings dialog with clear grouped sections, visual theme previews, and a clean language dropdown menu, and aligned top-right close button spacing across all dialogs and popovers.
- Improved cross-platform installer metadata, signing identifiers, and distribution verification for more reliable app updates and a smoother installation experience.

### 日本語
- macOS でローカルネットワーク権限の状態が誤って警告される問題を修正し、古い案内文を削除しました。ワンクリックでシステム設定を開けるようになり、権限の付与やネットワーク切り替え後に自動で正常状態へ回復します。
- デスクトップ版の「設定」ダイアログを刷新し、見やすいグループ構成、テーマ外観のビジュアルプレビュー、すっきりした言語ドロップダウンメニューを採用しました。あわせて、すべてのダイアログとポップオーバー右上の閉じるボタンの余白を統一しました。
- クロスプラットフォームのインストーラーのメタデータ、署名識別子、および配布検証を整備し、アップデートの信頼性とインストール体験を向上しました。

## 0.1.12

### 中文
- 全面支持英文、简体中文和日语（默认英文），涵盖桌面端、网页端、官网、运营后台与系统邮件，可在设置中随时切换。
- 新增浅色与深色主题切换（支持跟随系统），并优化网页端在手机小屏下的排版与操作体验。
- 新增账户安全与隐私中心，支持查看近 90 天活动记录、管理已登录的浏览器会话并一键退出其他设备、安全导出不含密钥的个人数据，以及查阅隐私政策与服务条款。
- 桌面端与网页端支持删除局域网、退出局域网与撤回加入申请，高危操作提供清晰二次确认；设备头像与局域网图标改为按需缓存加载，同步更轻快。
- 运营后台焕新升级，新增超级管理员运行时设置，并对高危配置变更增加邮箱二次验证保护。
- 全面加固应用更新校验与撤销保护、Windows 系统权限与中转服务防滥用能力，并大幅提升大规模设备与网络下的同步响应速度与运行稳定性。

### English
- Full support for English, Simplified Chinese, and Japanese (defaulting to English) across the desktop app, web app, website, operations console, and system emails, with instant switching in Settings.
- Added light and dark theme switching (including following your system appearance) and refined the web app layout and controls for mobile screens.
- Added an account security and privacy center: view 90-day activity history, manage active browser sessions and sign out other devices in one click, export personal data with credentials redacted, and review privacy and terms pages.
- Added deleting networks, leaving networks, and withdrawing join requests on both desktop and web with clear confirmation dialogs for destructive actions; device avatars and network icons now load and cache on demand for faster syncing.
- Redesigned the operations console with super-administrator runtime settings and email verification before high-impact configuration changes.
- Strengthened update verification and revocation protection, Windows permission and relay abuse defenses, and significantly improved sync responsiveness and stability at large device scale.

### 日本語
- デスクトップアプリ、Web アプリ、公式サイト、運用コンソール、システムメールが英語・簡体字中国語・日本語に対応しました（既定は英語）。設定からいつでも切り替えられます。
- ライト／ダークテーマの切り替え（システム外観への連動に対応）を追加し、スマートフォン画面での Web アプリの表示と操作性を改善しました。
- アカウントのセキュリティとプライバシー機能を追加しました。直近 90 日間のアクティビティ履歴の確認、ログイン中のブラウザセッション管理と他端末の一括サインアウト、認証情報を除いた個人データのエクスポート、プライバシーポリシーおよび利用規約の閲覧に対応しています。
- デスクトップ版・Web 版の両方でネットワークの削除、退出、参加申請の取り消しに対応し、重要な操作には明確な確認ダイアログを設けました。デバイスアバターとネットワークアイコンはオンデマンド読み込みとキャッシュに対応し、同期がより軽快になりました。
- 運用コンソールを刷新し、スーパー管理者向けのランタイム設定と、影響の大きい設定変更時のメール追加認証による保護を追加しました。
- アップデートの検証と失効保護、Windows の権限管理およびリレーの悪用対策を強化し、大規模なデバイス環境における同期の応答速度と安定性を大幅に向上しました。

## 0.1.11

### 中文
- 查找外网地址时同时使用 Cloudflare 的公开服务，更多网络下设备之间可以直接连接。
- 局域网新增头像：新建时自动分配，拥有者可以换成其他预设或上传自己的图片。

### English
- Public address lookup now also uses Cloudflare's public STUN service, allowing direct connections on more networks.
- Networks now have avatars: assigned automatically on creation, and the owner can pick another preset or upload an image.

### 日本語
- グローバルアドレスの取得に Cloudflare の公開 STUN サービスも併用し、より多くの環境で直接接続できるようになりました。
- ネットワークにアイコンを追加しました。作成時に自動で割り当てられ、オーナーは他のプリセットを選ぶか画像をアップロードして変更できます。

## 0.1.10

- 切换局域网和侧栏菜单时画面平滑过渡，两边都有的设备留在原处移动到新位置。
- 等待时在点击的位置显示进行中，按下和悬停都有反馈。
- 去掉设置、账号卡片和设备详情里多余的分隔线。
- 菜单栏小窗在更新后不再变扁；启动页连上后平滑进入主界面。

## 0.1.9

- 连不上 Deneb 服务器或公共中转站时，自动改走备用线路，恢复后自动切回。
- 系统网卡更新时不再要求输入密码，更新期间窗口保持原样。
- 长时间连不上服务器时，启动页会说明情况并继续重试。
- 支持在浏览器中登录设备。
- “我的服务器”中转站可用一条命令安装、检查、更新和卸载，连不上时说明原因。

## 0.1.8

- 局域网卡片只移出当前网络，删除设备移至“我的设备”的详情。
- 删除前明确确认影响，设备页支持撤销、延后提交和失败恢复。
- 修正删除被同步拒绝时错误提示被覆盖的问题。

## 0.1.7

- “我的设备”改为独立页面，展示负载、配置、内存、存储和连接延迟。
- 设备监控只向拥有者提供，区分离线、过期与未采集数据。
- 无更新时在设置内显示结果，底部只保留可用更新与下载进度。

## 0.1.6

- 弹窗与遮罩平滑淡入淡出，关闭时保留完整过渡，支持减弱动态效果。
- 重绘全部预设头像，统一柔和材质、细节和浅色背景。

## 0.1.5

- “我的设备”打开完整设备列表，可直接重命名和修改头像。
- 重命名使用独立输入弹窗，支持确认、取消及键盘操作。
- 移除、删除、撤回和取消共享前增加二次确认，拖拽取消后留在原位。
- 头像支持上传预览、12 种图案、8 组配色和设备图标，保存后同步。

## 0.1.4

- 完善设置弹窗，修正关闭图标并验证单行底部工具栏。

## 0.1.3

- 更新入口并入底部工具栏，账号入口仅保留头像。
- 新增设置弹窗，集中版本、更新、隐私和账号管理；精简菜单文案。

## 0.1.2

- 自己的设备可重命名，支持上传头像、恢复设备图标并同步到其他客户端。
- 同名服务显示端口，避免打开入口混淆。
- 新增窗口内更新提示、下载进度、取消和重试、更新就绪与重启安装。
- macOS 支持安装系统网络服务，普通程序可访问 Deneb IP 与专用域名。

## 0.1.1

设备资料与签名更新链路的验收版本。

## 0.1.0

第一个公开测试版。
