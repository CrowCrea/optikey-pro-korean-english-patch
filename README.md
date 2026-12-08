**[한국어](#ko) · [简体中文](#zh) · [English](#en)**

[한국어 · 中文 · English on CrowCrea](https://crowcrea.com/optikey-pro-3-2-5-korean-english-patch/)

- [Patch ZIP · 패치 · 补丁](https://crowcrea.com/wp-content/uploads/2026/11/OptiKey-Pro-3.2.5-Korean-patch.zip) — replacement DLL, optional MouseSlim layout, and license.
- [Full source · 소스 코드 · 源码](https://crowcrea.com/wp-content/uploads/2026/11/OptiKey-Pro-3.2.5-Korean-source.zip) — corresponding source under GPLv3, including build instructions.

<a id="ko"></a>

### 숫자 사전 통합판

`112233`, `001122`처럼 숫자만으로 이루어진 항목을 사용자 사전에 저장할 수 있습니다. [v3.2.5-ko-en.2 릴리스](https://github.com/CrowCrea/optikey-pro-korean-english-patch/releases/tag/v3.2.5-ko-en.2)에서 교체용 DLL과 GPLv3 전체 소스를 받을 수 있습니다. [통합 소스 패치](OptiKey-Pro-3.2.5-Korean-Numeric.patch)는 공식 `v3.2.5` 소스에 적용합니다.

## OptiKey Pro 3.2.5 한·영 입력 패치
Windows용 OptiKey Pro 3.2.5에서 한국어 키보드에 영어 입력을 추가하고, 숫자·기호 키와 화면 가장자리의 배치를 조정한 비공식 패치입니다. 전체 화면 대화 모드에서도 한글과 영어를 같은 입력창에 섞어 쓸 수 있습니다.
### 일반 입력

- 한글 두 페이지와 숫자·기호 세 페이지에서 넓어진 **ABC** 키를 누르면 영어 QWERTY 키보드가 열립니다. 영어 키보드의 검은색 **한글** 키는 직전에 사용한 페이지로 돌아갑니다. 영어 **Shift**는 한 번 누르면 다음 글자만 대문자, 두 번 누르면 대문자 고정, 다시 누르면 고정 해제입니다.
- 한글·영어의 오른쪽 위 메뉴 자리에 검은색 **?** 키를 배치했습니다. 기호 페이지에서는 이 자리를 페이지 전환 키에 합쳤고, 첫 페이지의 **!**와 **?**를 서로 바꿨습니다. 세 기호 페이지에서 문자로 돌아가는 키에는 언어 아이콘과 **글자**가 표시됩니다.
- 아래쪽 키는 모두 검은색입니다. **Enter**는 두 칸으로 넓혔고, 마우스 왼쪽 클릭 키를 오른쪽으로 옮기면서 별도 더블 클릭 키를 뺐습니다. **Win**, **Alt**, **Del**, **Pg Up**, **Pg Dn** 자리를 정리해 전환 키와 오른쪽 홈 키의 크기를 늘렸습니다. 왼쪽의 사전 추가 키는 **Esc**로 바꿨고, 읽어 주기 키 자리를 입력창에 합쳤습니다.
- 마우스 아이콘은 `MouseSlim.xml`, 오른쪽 홈 아이콘은 `Central.xml`(Control)을 엽니다. 해당 파일이 없으면 기본 마우스 키보드나 기본 메뉴가 각각 열립니다.

### 전체 화면 대화

- 한글 화면의 왼쪽 아래 **ABC**가 보정 키 자리를 대신합니다. 영어 화면에서 **Shift**로 대소문자를 바꾸고, **한글**로 돌아와 계속 입력하세요. 언어와 기호 페이지를 바꿔도 입력창의 문장이 이어집니다. 예를 들어 `안녕하세요, ChatGPT!`처럼 쓸 수 있습니다.
- 숫자·기호 화면의 왼쪽 아래에는 **ABC**와 넓어진 **한글** 키가 있습니다. 오른쪽 아래의 뒤로 가기 키는 화면 끝까지 넓혔습니다.

### 설치와 복구

1. Windows에 OptiKey Pro **3.2.5**가 설치되어 있는지 확인하고 OptiKey를 완전히 종료합니다. [공식 3.2.5 릴리스](https://github.com/OptiKey/OptiKey/releases/tag/v3.2.5)
2. 설치 폴더의 `OptiKey.dll`을 다른 폴더에 백업합니다. 기본 설치 경로의 예는 `C:\Program Files (x86)\Optikey Pro\`입니다. 패치 ZIP을 풀고, 관리자 권한으로 `OptiKey.dll`을 교체합니다.
3. OptiKey를 다시 실행합니다. 키보드 및 사전 언어를 한국어로 설정한 뒤 **ABC**, **Shift**, **한글**을 확인합니다. 선택 항목인 `MouseSlim.xml`은 동적 키보드 폴더에 복사합니다. 기본 경로는 `%APPDATA%\Optikey\OptiKey\Keyboards`입니다. `Central.xml`은 사용자가 별도로 준비하는 레이아웃입니다.
4. 원래 버전으로 돌아가려면 OptiKey를 종료하고 백업한 DLL을 설치 폴더에 복원한 뒤 다시 실행합니다.

빌드, 키보드 렌더링, 한·영 전환, 대소문자 입력, 기호 페이지 이동을 Windows에서 자동 검사했습니다. 실제 시선 추적 장치에서의 동작은 미검증 상태입니다. 이 패치는 3.2.5를 대상으로 하며, 소스는 GPLv3로 제공됩니다.

<a id="zh"></a>
## OptiKey Pro 3.2.5 韩英输入补丁
这是面向 Windows 版 OptiKey Pro 3.2.5 的非官方补丁。它给韩文键盘加入英文输入，调整数字和符号页及屏幕边缘的按键布局。全屏对话中也可以在同一个输入框里混输韩文和英文。
### 普通输入

- 韩文两页和数字符号三页都可用加宽的 **ABC** 键打开英文 QWERTY 键盘。英文页上的黑色 **한글** 键会回到切换前的页面。英文 **Shift** 选一次只大写下一个字母，连续选两次锁定大写，再选一次解锁。
- 韩文和英文页右上角的菜单键换成黑底 **?** 键。符号页把原菜单位并给翻页键，第一页的 **!** 和 **?** 对调。三个符号页的文字切换键都显示语言图标和 **글자** 标签。
- 底行统一改为黑底，**Enter** 加宽到两格，鼠标左键右移，独立双击键移除。**Win**、**Alt**、**Del**、**Pg Up** 和 **Pg Dn** 让位给更大的切换键和右侧主页键。添加词条键改为 **Esc**，朗读键的位置并入输入框。
- 鼠标图标打开 `MouseSlim.xml`，右侧主页图标打开 `Central.xml`（Control）。缺少对应文件时，会分别打开原装鼠标键盘和原装菜单。

### 全屏对话

- 韩文页左下角的校准键换成 **ABC**。切到英文后可用 **Shift** 输入大小写，再选 **한글** 回韩文页继续写。切换语言或符号页时会保留输入框里的文字，例如可以输入 `안녕하세요, ChatGPT!`。
- 数字符号页左下角并排放置 **ABC** 和加宽的 **한글**，右下角的返回键加宽到屏幕右边缘。

### 安装与还原

1. 确认 Windows 已安装 OptiKey Pro **3.2.5**，然后彻底退出 OptiKey。[官方 3.2.5 发行版](https://github.com/OptiKey/OptiKey/releases/tag/v3.2.5)
2. 把安装目录里的原始 `OptiKey.dll` 备份到其他位置。常见安装目录为 `C:\Program Files (x86)\Optikey Pro\`。解压补丁 ZIP，用管理员权限替换安装目录中的 `OptiKey.dll`。
3. 重开 OptiKey，把键盘与词典语言设为韩文，试用 **ABC**、**Shift** 和 **한글**。如需单行鼠标键盘，将可选的 `MouseSlim.xml` 放入动态键盘目录，默认路径是 `%APPDATA%\Optikey\OptiKey\Keyboards`。`Central.xml` 是需自行准备的布局。
4. 如需还原，退出 OptiKey，把备份的原始 DLL 放回安装目录，再重新启动。

已在 Windows 上自动验证构建、键盘渲染、韩英切换、大小写输入和符号翻页。实体眼动仪的操作尚待验证。补丁针对 3.2.5，源码采用 GPLv3。

<a id="en"></a>
## OptiKey Pro 3.2.5 Korean–English typing patch
This unofficial patch for OptiKey Pro 3.2.5 on Windows adds English typing to the Korean keyboard and rearranges the symbol pages and keys around the edges. In full-screen conversation mode, you can type Korean and English into the same scratchpad.
### Standard typing

- The wider **ABC** key on both Korean pages and all three number and symbol pages opens an English QWERTY keyboard. Its black **한글** key returns to the page you came from. Select English **Shift** once for the next capital letter, twice to lock uppercase, and once more to unlock it.
- A black **?** key takes the upper-right menu slot on Korean and English layouts. On symbol pages the page switch takes up the extra space, and **!** and **?** trade places on page one. All three symbol pages show a language icon and **글자** on the letter-switch key.
- All bottom-row keys have black backgrounds. **Enter** spans two cells, left click moves one cell right, and the separate double-click key is removed. The former **Win**, **Alt**, **Del**, **Pg Up**, and **Pg Dn** slots make room for larger switching and Home keys. **Esc** replaces Add to Dictionary, and the scratchpad takes up the former Speak slot.
- The mouse icon opens `MouseSlim.xml` and the Home icon opens `Central.xml` (Control). If either file is absent, its shortcut opens the built-in mouse keyboard or main menu, respectively.

### Full-screen conversation

- The Korean layout’s lower-left calibration key becomes **ABC**. Use **Shift** for English capitals and **한글** to go back to Korean. The scratchpad keeps your text when you switch languages or open symbols. For example, you can enter `안녕하세요, ChatGPT!`.
- The number and symbol layout places **ABC** and a wider **한글** side by side at the lower left. The wider Back key reaches the right edge.

### Installation and rollback

1. Confirm that OptiKey Pro **3.2.5** is installed on Windows, then exit OptiKey completely. [Official 3.2.5 release](https://github.com/OptiKey/OptiKey/releases/tag/v3.2.5)
2. Back up the installed `OptiKey.dll` to a separate folder. A typical installation folder is `C:\Program Files (x86)\Optikey Pro\`. Extract the patch ZIP and replace `OptiKey.dll` in the installation folder with administrator privileges.
3. Start OptiKey again, set the keyboard and dictionary language to Korean, and try **ABC**, **Shift**, and **한글**. To use the optional one-row mouse keyboard, copy `MouseSlim.xml` into your dynamic keyboards folder. The default is `%APPDATA%\Optikey\OptiKey\Keyboards`. `Central.xml` is a layout you supply.
4. To roll back, exit OptiKey, restore the backed-up DLL to the installation folder, and start OptiKey again.

Windows automated checks covered the build, keyboard rendering, language switching, letter case, and symbol-page navigation. Physical eye-tracker testing remains outstanding. This patch targets 3.2.5 and the source is available under GPLv3.

### SHA-256

| File | SHA-256 |
| --- | --- |
| Patch ZIP | `d2991ca853d0c1d71b2c3245058f9ccde9c742183750149f969b5cdb6f19e767` |
| Source ZIP | `bfff36fcf8a3fac52abcfdf5b04dacc1875e449ce9689cfcfd20204963705796` |
