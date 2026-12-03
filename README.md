# 단간론파 1·2 Reload 한국어 패치

《단간론파 1·2 Reload》 **PS Vita 일본판**의 비공식 한국어 패치입니다. 1편과 2편이 한 번에 적용됩니다.

**[0.9.0 패치 받기](https://github.com/lf-idonotknow/Danganronpa-12-Reload-PS-Vita-Korean-Patch/releases/tag/v0.9.0)** · **[오류·번역 제보](https://github.com/lf-idonotknow/Danganronpa-12-Reload-PS-Vita-Korean-Patch/issues/new/choose)**

**2026-12-03 설치기 수정 3 (r3)** · 비타 원본에 암호화된 파일과 이미 복호화된 파일이 섞여 있어도 설치기가 자동으로 읽습니다.

- **처음 받는 분**은 [전체 묶음](https://github.com/lf-idonotknow/Danganronpa-12-Reload-PS-Vita-Korean-Patch/releases/download/v0.9.0/Danganronpa-12-Reload-PS-Vita-Korean-Patch-0.9.0-r3-win-x64.zip)을 받고 PC에서 **모두 압축 풀기**를 선택하세요.
- **기존 0.9.0 이용자**는 [설치기 교체 파일](https://github.com/lf-idonotknow/Danganronpa-12-Reload-PS-Vita-Korean-Patch/releases/download/v0.9.0/Danganronpa-12-Reload-PS-Vita-Korean-Patch-0.9.0-r3-installer-only.zip)만 받으시면 됩니다. 설치기를 닫고 기존 `patch-data.zip`이 있는 폴더에 압축을 풀어 덮어쓰세요. 실행 창 제목에 **설치기 수정 3**이 표시됩니다.

설치가 멈추면 오류 창에서 **코드 복사**를 누른 뒤 기존 댓글이나 [설치 오류 제보](https://github.com/lf-idonotknow/Danganronpa-12-Reload-PS-Vita-Korean-Patch/issues/new?template=installer_error.yml)에 한 줄을 붙여넣어 주세요.

## 한글화 내용

- 1·2편 본편 대사와 선택지, 메뉴, 도움말
- 학급재판과 미니게임에서 표시되는 문구
- 일부 게임 내 이미지와 영상의 일본어 문구
- PS Vita 전자 설명서

## 설치하기 전에

Windows 64비트 PC와 PS Vita 일본판(`PCSG00202`)이 필요합니다. **기본판 `01.00`으로 설치할 수 있습니다.** 공식 업데이트 `01.01`을 설치해 둔 경우에는 설치기가 그 상태를 자동으로 확인합니다.

PC에 다음 Microsoft Visual C++ 실행 구성 요소를 설치해 주세요. 이미 설치되어 있으면 설치 창에서 **복구(Repair)**를 선택할 수 있습니다. 설치 프로그램에서 재시작을 요청하면 PC를 재시작한 뒤 패치를 실행하세요.

- **최신 Visual C++ v14 x64** · `MSVCP140.dll`, `VCRUNTIME140.dll` 계열 실행에 필요합니다. [Microsoft 공식 설치 파일](https://aka.ms/vc14/vc_redist.x64.exe)
- **Visual C++ 2012 Update 4 x64** · 복호화 도구의 `MSVCP110.dll`, `MSVCR110.dll` 실행에 필요합니다. 다운로드 목록에서 **vcredist_x64.exe**를 선택하세요. [Microsoft 공식 다운로드](https://www.microsoft.com/en-us/download/details.aspx?id=30679)

위의 **전체 묶음**을 받고, PC 폴더에 **모두 압축 풀기**를 하세요. 압축을 푼 폴더에서 `Danganronpa12KoreanPatch.exe`를 엽니다. 첫 설치 때 필요한 도구를 받으려면 인터넷에 연결되어 있어야 합니다. PC에는 15GB 정도, 실기로 복사할 저장소에는 4GB 정도의 여유 공간을 확보해 주세요.

| 플레이 환경 | 설치기에서 선택할 항목 |
| --- | --- |
| USB로 연결한 PS Vita | **PS Vita에 설치** |
| Windows의 Vita3K | **Vita3K에 설치** |
| Vita TV, PC의 원본 백업, SD카드 직접 연결 | **실기용 패치 폴더만 만들기** |

### PS Vita에 USB로 설치

1. 비타에 일본판 게임을 설치하고, **rePatch와 NoNpDrm 플러그인**이 활성화되어 있는지 확인하세요. 일본판 게임을 한 번 실행한 뒤 완전히 닫아 주세요.
2. 게임을 완전히 닫고 **VitaShell**을 여세요. **START**를 눌러 **SELECT button**을 **USB**로 설정합니다. **USB device**에는 게임이 설치된 메모리나 SD2Vita를 선택하세요.
3. 설정을 닫고 USB 케이블을 PC에 연결한 다음, VitaShell에서 **SELECT**를 누르세요. PC에 USB 드라이브가 나타나면 설치기에서 **PS Vita에 설치**를 누릅니다. 드라이브 선택 창이 뜨면 해당 USB 드라이브를 고르세요.
4. **완료** 창이 뜨면 VitaShell USB 연결을 종료하고 게임을 실행하세요. 비타의 `ux0:rePatch/PCSG00202`에 패치가 적용됩니다.

### Windows의 Vita3K에 설치

1. Vita3K 메뉴에서 본인이 보유한 일본판 게임을 설치하세요. 공식 업데이트를 쓰실 경우 이때 함께 설치합니다.
2. Vita3K 왼쪽 위 **Open(열기) → Open Emulated Storage Path(에뮬레이터 저장 위치 열기)**로 데이터 폴더를 열어 두고, **Vita3K를 완전히 종료**하세요.
3. 설치기에서 **Vita3K에 설치**를 누르세요. 폴더 선택 창이 뜨면 2단계에서 열어 둔 위치 중 `ux0` 폴더가 보이는 위치를 선택합니다. 포터블 설치의 기본 위치는 Vita3K 실행 파일 옆의 `portable/fs`입니다.
4. **완료** 창이 뜨면 Vita3K를 다시 열고 게임을 실행하세요.

Windows Vita3K의 일반 설치에서 기본판과 업데이트가 합쳐진 상태를 지원합니다. 게임이나 업데이트를 수동으로 배치한 뒤 설치기가 판본을 찾지 못하면 Vita3K 메뉴에서 일본판 원본을 설치한 뒤 시도해 주세요.

### Vita TV 또는 PC에서 실기용 폴더 만들기

Vita TV는 USB 모드 없이 **VitaShell의 FTP 전송**이나 **SD카드 직접 연결**로 진행할 수 있습니다.

1. NoNpDrm와 rePatch가 활성화된 비타에서 일본판 게임을 한 번 실행하고 완전히 닫으세요. USB나 SD카드로 저장소를 직접 연결하면 설치기가 게임 파일과 해당 게임의 라이선스를 함께 찾습니다.
2. FTP로 복사할 경우 PC에 `원본백업` 폴더를 만들고 비타에 있는 폴더를 아래와 같은 구조로 복사하세요. `patch`는 공식 업데이트를 설치한 경우에만 복사합니다.

   ```text
   원본백업/
     app/PCSG00202/                    ← ux0:app/PCSG00202 전체
     patch/PCSG00202/                  ← ux0:patch/PCSG00202 전체 (업데이트 사용 시)
     nonpdrm/license/app/PCSG00202/     ← 비타에 있을 때
     license/app/PCSG00202/             ← 비타에 있을 때
   ```

3. **실기용 패치 폴더만 만들기**를 누르고 **원본백업** 폴더를 선택하세요. SD카드를 직접 연결했다면 복사 대신 카드의 **최상위 위치**를 선택할 수 있습니다. 이어서 결과를 저장할 **PC 폴더**를 고릅니다. 복호화는 설치기가 PC에서 자동으로 처리합니다.
4. 완료 후 결과물인 `rePatch` 폴더를 비타의 `ux0:` 최상위에 복사하세요. SD카드를 사용하는 경우 게임 저장소의 최상위에 복사하고 안전하게 분리해 비타에 다시 연결합니다. 이미 `rePatch`가 있으면 폴더를 합칩니다. 다른 게임의 패치 폴더는 그대로 두세요.

### 설치가 잘 안 될 때

- **MSVCP140.dll·VCRUNTIME140.dll·MSVCP110.dll·MSVCR110.dll이 없다고 할 때** · 위의 Visual C++ 실행 구성 요소 두 종류를 설치하거나 복구한 뒤 패치 설치기를 다시 여세요. DLL 누락 창 다음에 나오는 **게임 원본을 PC에서 복호화하지 못했습니다** 메시지도 도구 실행 실패에 따라 표시될 수 있습니다.
- **설치 중단 원인 창이 뜰 때** · **코드 복사**를 누르고 [설치 오류 제보](https://github.com/lf-idonotknow/Danganronpa-12-Reload-PS-Vita-Korean-Patch/issues/new?template=installer_error.yml)에 붙여넣어 주세요.
- **Vita3K에서 첫 교실 조사가 진행되지 않을 때** · 게임을 종료하고 **Settings → Graphics**(구형 화면은 **Configuration → Settings → GPU**)에서 **Disable Surface Sync**를 끄고 저장한 뒤 다시 실행하세요. 게임별 설정이 있으면 단간론파의 **Custom Config**에서 바꿔 주세요. [Windows·Android 설정 경로](https://github.com/lf-idonotknow/Danganronpa-12-Reload-PS-Vita-Korean-Patch/issues/1#issuecomment-6729615380)
- **비타를 못 찾을 때** · VitaShell 화면에 USB 연결 상태가 표시되는지, PC에 USB 드라이브가 보이는지, **USB device**가 게임이 설치된 저장소인지 확인하세요.
- **패치 데이터를 못 찾을 때** · ZIP을 모두 풀고 실행 파일과 `patch-data.zip`이 같은 폴더에 있는지 확인하세요.
- **원본이나 판본이 다르다고 할 때** · 일본판 `PCSG00202`인지 확인하세요. Vita3K에서 다른 패치를 사용했다면 수정 전 일본판 게임을 다시 설치해 주세요. 업데이트를 설치하거나 제거해 판본이 바뀌면 한글 패치도 해당 판본에 다시 적용하세요.
- **파일을 읽거나 복사하지 못할 때** · 설치 대상이 연결되어 있는지, 필요한 여유 공간이 있는지 확인하고 다시 시도해 주세요. 설치 중에는 USB를 분리하거나 Vita3K를 실행하지 마세요.
- **패치를 원래대로 돌릴 때** · 실기는 `rePatch/PCSG00202`를 PC로 옮기면 됩니다. Vita3K는 게임을 닫고 원본을 다시 설치하거나, 설치기가 PC에 보관한 파일을 게임 폴더의 같은 위치에 복사하면 됩니다. 백업은 탐색기 주소 표시줄에 `%LOCALAPPDATA%\Danganronpa12KoreanPatch\Backups`를 넣어 찾을 수 있습니다.

## 0.9.0 확인 범위

실기에서 공식 업데이트 `01.01` 상태의 USB 설치를 확인했습니다. Windows에서 기본판과 업데이트판에 대한 패치 파일 생성을 확인했습니다. Vita3K에서는 두 판본의 합본 메뉴와 1·2편 초반 한글 대사 진행을 확인했습니다. 실기 게임 실행과 전체 진행은 제보를 받고 있습니다.

설치기 수정 3은 Windows에서 기본판 40개 파일과 공식 업데이트판 41개 파일의 설치 결과를 검증했습니다. 실기 본체에서의 수정 3 동작은 아직 확인 전입니다.

## 제보

설치 오류 창이 표시됐으면 [설치 오류 제보](https://github.com/lf-idonotknow/Danganronpa-12-Reload-PS-Vita-Korean-Patch/issues/new?template=installer_error.yml)에 복사한 코드 한 줄을 붙여넣어 주세요.

[오류·번역 제보](https://github.com/lf-idonotknow/Danganronpa-12-Reload-PS-Vita-Korean-Patch/issues/new/choose)에서 실기 또는 Vita3K, 기본판 또는 업데이트판, 1편 또는 2편, 문제가 생긴 장면을 함께 적어 주세요. 화면 사진이나 오류 메시지가 있으면 첨부해 주세요.

