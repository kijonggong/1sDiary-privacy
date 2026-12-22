---
title: 1s Diary
---
# Privacy Policy / 개인정보 처리 방침

**Last updated / 마지막 업데이트: 2026-12-23**

---

## English

**1s Diary** ("the app") records or imports short clips of your days and joins them into a montage. This policy explains what the app reads, stores, and sends, what permissions it uses, and what it does not do.

### What stays on your device

- Normalized clips (MP4 videos created from videos, photos, Motion Photos, or in-app camera captures) and their JPG thumbnails are stored in the app's private storage on your device.
- The app's local database stores projects, project settings, clips (dates, durations, framing, favorites, source URIs, GPS coordinates if present in the source media, and the time the source was captured), and day notes. The app does not write the source URI to a Drive or ZIP backup. A backup file written by version 0.5.0 or earlier keeps it until the app rewrites that file.
- Device-only preferences store your active project, default aspect ratio, theme mode, daily reminder toggle and time, background music URIs, camera grid setting, home screen background video setting, unmetered-network sync setting, connected Google email, the Drive permission ID, last sync time, the last sync problem and the number of clips whose video was missing in Drive, and whether the microphone prompt was shown. These device-only settings are not uploaded.
- When daily reminders are on, the app checks your local database on the device to see if today already has a clip before posting a notification.
- When you open **past-date auto-fill** or **smart-fill** (with gallery permission), the app reads candidate media on your device **before** you choose which clips to keep. Past-date auto-fill reads IDs, display names, dates taken, video durations, and preview thumbnails for the videos and accessible photos of that day. Smart-fill reads IDs, display names, dates taken, and video durations for videos and accessible photos in the displayed month. Nothing is saved or uploaded by this step; only items you confirm are imported.
- When you pick background music for a project, the app reads that audio file's display name and keeps read access to its URI on your device.
- The app has no analytics, crash reporting, advertising SDKs, or tracking SDKs. Smart-fill suggestions and recording-streak counts run locally on your device.

### How data can leave the app or device on your action

- **Sharing clips and montages:** Even without Drive sync, you can share a clip or exported montage to another app, or open an exported montage in an external player. This happens only when you choose to share or play, and the receiving app handles that data under its own privacy policy.
- **ZIP backup and restore:** You can export a project as a ZIP archive to any location or storage provider you pick (device storage or a cloud provider). This happens only when you export, and the chosen storage provider handles the file under its own privacy policy. The ZIP contains a metadata file with the same fields as Drive sync, the MP4 files of the clips that are not deleted, and the JPG thumbnails.
- **Saving to the device gallery:** Saving a clip or exporting a montage writes an MP4 file to the public `Movies/1s Diary` folder on your device, where other apps with media access can read it. Exported montages can include the dates of the clips, the project name on intro and outro cards, your chosen background music, day-note subtitles, and GPS coordinates rounded to one decimal place (if you turn on "Show the place").
- **Home-screen widget:** If you add the home-screen widget, the app sends today's status, streak or clip count, and a downsampled bitmap copy of today's clip thumbnail to your Android launcher.

### Google Drive sync (optional)

- Drive sync is **off by default**. It runs only after you choose your Google account in the Google account and consent dialog and grant the `https://www.googleapis.com/auth/drive.file` scope.
- Google grants this scope for the Drive files the app creates, the files you open with the app, and the files you share with the app. This app uses it only for its own `1sDiary` folder and the backup files inside it.
- When you connect a Google account, the app reads your email address and the Drive permission ID from the Drive API with the same `drive.file` token, and saves both locally. It requests no other scope. The permission ID tells the app which account its Drive links belong to. The app shows the email address in settings, schedules background sync every 24 hours, and obtains OAuth access tokens when needed. Each sync reads the email address and the permission ID again with the same token.
- Access tokens are sent only over HTTPS to Google's Drive servers and are not saved in preferences or snapshots.
- During sync, the app uploads clip MP4 files and one metadata JSON file per project to your `1sDiary` folder in Google Drive. Thumbnail JPG files are not uploaded to Drive; on restore, the app downloads missing MP4s and rebuilds thumbnails locally.
- Each project metadata file includes:
  - **Projects and settings:** project ID, name, aspect ratio, mode, created and updated timestamps, deletion flag, Drive folder ID, and all project settings (clip length, fit mode, resolution, date overlay toggle, date format, overlay colour, note subtitles toggle, location tag toggle, original audio toggle, intro card toggle, outro card toggle, and clip transition), and the ID of the clip chosen for the home screen.
  - **Clips:** clip ID, project ID, date, trim start offset, duration, clip and thumbnail file names, width and height, crop offset, order in the day, GPS latitude and longitude (if present in the imported media), source kind, rotation, fit mode, favorite flag, the time the source was captured, created and updated timestamps, deletion flag, and Drive file ID. (The app's internal sync bookkeeping is not included.)
  - **Day notes:** note ID, project ID, date, note text, subtitle toggle, created and updated timestamps, deletion flag, and Drive file ID.
- **GPS coordinates:** The app never requests device location permission or reads location sensors. If media you import has embedded GPS metadata, the app reads and stores those coordinates, includes them in Drive sync and ZIP backups, and can print rounded coordinates on exported montages if you enable "Show the place". To keep coordinates off Drive, keep sync off or remove location metadata from media before importing.
- **Network condition:** When "Sync on unmetered networks only" is on, sync runs only on unmetered connections (it blocks metered Wi-Fi and allows other unmetered networks).
- **Deletion and disconnecting:** Deleting a clip or project removes the clip video and thumbnail files from the device and marks the database rows with a deletion flag, so sync can propagate the deletion. Deleting a note marks its row with the same flag; a note has no media file. Deleted rows (including note text and clip GPS coordinates) can remain in the synced metadata snapshot, and sync deletes obsolete clip MP4s on Drive. Disconnecting clears your saved email, cancels periodic sync, and tries to revoke Drive access. It keeps local data. The app does not sign out of the Google account on your device. The Drive permission ID stays saved locally so reconnecting the same account can reuse its Drive file IDs, and backups already in Drive are not deleted.

### Permissions the app uses

- `CAMERA`: Records video clips when you use the in-app camera.
- `RECORD_AUDIO`: Optionally records audio during in-app camera capture; if denied, the camera records silent clips.
- `READ_MEDIA_VIDEO` and `READ_MEDIA_IMAGES`: List candidate videos and photos in your camera folder (`DCIM/Camera`) on Android 13 and above when you use past-date auto-fill or smart-fill.
- `READ_MEDIA_VISUAL_USER_SELECTED`: Reads only the media items you select on Android 14 and above when you grant partial gallery access.
- `READ_EXTERNAL_STORAGE` (Android 12 and below): Lists candidate videos and photos when you use past-date auto-fill or smart-fill.
- Gallery permissions for past-date auto-fill and smart-fill are optional; if you deny them, the app still works using Android's Photo Picker (which needs no storage permission) or the in-app camera.
- `WRITE_EXTERNAL_STORAGE` (Android 8.0–9): Saves individual clips or exported montages to the public `Movies/1s Diary` folder.
- `POST_NOTIFICATIONS` (Android 13 and above): Shows optional daily reminder notifications and montage export progress notifications.
- `FOREGROUND_SERVICE`: Keeps montage export running reliably in the background if you leave the app.
- `FOREGROUND_SERVICE_DATA_SYNC`: Declares the foreground service type used for montage export on Android 10–14.
- `FOREGROUND_SERVICE_MEDIA_PROCESSING`: Declares the foreground service type used for montage export on Android 15 and above.
- `INTERNET`: Connects to Google Drive APIs when you run Drive sync or restore.
- `ACCESS_NETWORK_STATE`: Checks whether the active network is unmetered before syncing when the unmetered-only setting is on.
- Library-added permissions (`WAKE_LOCK`, `RECEIVE_BOOT_COMPLETED`, and `com.onesdiary.app.DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION`): Added by the Android libraries that run background export, reminder, and sync work. They keep the device awake during that work, reschedule it after a reboot, and keep the app's internal broadcasts private.

### What the app never does

- It never reads contacts, messages, call logs, or browsing history, and it never queries your gallery unless you use past-date auto-fill or smart-fill with gallery permission.
- It never sells your data or sends it to advertising, analytics, or crash-reporting servers.
- Besides the Google account and consent dialog (Google Play services) and the Google Drive APIs (only when you connect Drive), the app talks to no server of its own; any other external transfer happens only to an app or storage provider you choose.

### Children

The app is not directed at children under 13 and does not knowingly collect their data. It asks for no age information and has no account creation of its own.

### Contact

For questions about this policy, email <airgunkk@gmail.com>.

---

## 한국어

**1s Diary**(이하 "앱")는 하루의 짧은 클립을 찍거나 가져와 하나의 영상으로 만듭니다. 이 방침은 앱이 무엇을 읽고, 저장하고, 보내는지, 어떤 권한을 쓰는지, 무엇을 하지 않는지 설명합니다.

### 기기에 저장하고 처리하는 것

- 정규화한 클립(동영상·사진·모션 포토·앱 내 카메라 촬영본을 MP4 파일로 만든 것)과 JPG 썸네일은 기기의 앱 전용 저장소에 저장합니다.
- 앱의 로컬 데이터베이스에는 프로젝트, 프로젝트 설정, 클립(날짜, 길이, 프레이밍, 즐겨찾기, 원본 URI, 원본 미디어에 포함된 경우의 GPS 좌표, 원본을 찍은 시각), 날짜 메모를 저장합니다. 앱은 원본 URI를 Drive 백업과 ZIP 백업에 쓰지 않습니다. 0.5.0 이하 버전이 쓴 백업 파일에는 앱이 그 파일을 다시 쓸 때까지 남아 있습니다.
- 기기 전용 환경 설정에는 활성 프로젝트, 기본 화면 비율, 테마 모드, 일일 알림 켜기/끄기와 시각, 배경 음악 URI, 카메라 격자 설정, 첫 화면 배경 영상 설정, 비종량제 네트워크 동기화 설정, 연결된 Google 이메일, Drive 권한 ID, 최근 동기화 시각, 최근 동기화 문제와 Drive에 동영상이 없던 클립 수, 마이크 권한 요청 여부를 저장합니다. 이 기기 전용 설정은 업로드하지 않습니다.
- 일일 알림을 켜면 앱은 알림을 띄우기 전에 기기의 로컬 데이터베이스에서 오늘 클립이 있는지 확인합니다.
- 갤러리 권한이 있는 상태에서 **지난 날짜 자동 채우기**나 **스마트 자동 채우기**를 열면, 사용자가 보관할 클립을 고르기 **전에** 기기의 후보 미디어를 조회합니다. 지난 날짜 자동 채우기는 해당 날짜의 동영상과 접근 가능한 사진의 ID, 표시 이름, 촬영 시각, 동영상 길이, 미리보기 썸네일을 읽습니다. 스마트 자동 채우기는 표시 중인 달의 동영상과 접근 가능한 사진의 ID, 표시 이름, 촬영 시각, 동영상 길이를 읽습니다. 이 단계에서는 아무것도 저장하거나 업로드하지 않으며, 사용자가 확정한 항목만 가져옵니다.
- 프로젝트의 배경 음악을 고르면 앱은 선택한 오디오 파일의 표시 이름을 읽고 기기에서 해당 URI의 읽기 권한을 유지합니다.
- 앱에는 분석 도구, 원격 오류 보고, 광고 SDK, 추적 SDK가 없습니다. 스마트 자동 채우기 추천과 연속 기록 일수 계산은 기기 안에서만 실행됩니다.

### 사용자 선택으로 앱이나 기기 밖으로 나가는 것

- **클립 및 영상 공유:** Drive 동기화를 쓰지 않아도 클립이나 내보낸 영상을 다른 앱으로 공유하거나 외부 재생기로 열 수 있습니다. 이는 사용자가 직접 공유 또는 재생을 선택할 때만 실행되며, 수신 앱은 자체 개인정보 처리 방침에 따라 데이터를 처리합니다.
- **ZIP 백업 및 복원:** 사용자는 프로젝트를 ZIP 파일로 만들어 자신이 고른 기기 저장소나 클라우드 문서 제공자에 저장할 수 있습니다. 이는 사용자가 직접 내보낼 때만 실행되며, 선택한 제공자가 자체 개인정보 처리 방침에 따라 파일을 처리합니다. ZIP에는 Drive 동기화와 같은 항목을 담은 메타데이터 파일, 삭제되지 않은 클립의 MP4 파일, JPG 썸네일이 들어갑니다.
- **기기 공용 갤러리 저장:** 클립을 저장하거나 영상을 내보내면 기기의 공용 `Movies/1s Diary` 폴더에 MP4 파일이 저장되어 미디어 접근 권한이 있는 다른 앱이 읽을 수 있습니다. 내보낸 영상에는 클립의 날짜, 인트로·아웃트로 카드의 프로젝트 이름, 선택한 배경 음악, 날짜 메모 자막, 소수점 한 자리로 반올림한 GPS 좌표("장소 표시"를 켠 경우)가 들어갈 수 있습니다.
- **홈 화면 위젯:** 홈 화면 위젯을 추가하면 앱은 오늘 기록 여부, 연속 기록 일수 또는 클립 수, 축소한 오늘의 썸네일 비트맵 사본을 Android 런처에 전달합니다.

### Google Drive 동기화 (선택)

- Drive 동기화는 **기본값이 꺼짐**입니다. Google 계정과 권한을 묻는 창에서 계정을 고르고 `https://www.googleapis.com/auth/drive.file` 범위를 허용한 뒤에만 동작합니다.
- Google은 이 범위를 앱이 만든 Drive 파일, 사용자가 앱으로 연 파일, 사용자가 앱에 공유한 파일에 부여합니다. 이 앱은 자신의 `1sDiary` 폴더와 그 안의 백업 파일만 다룹니다.
- Google 계정을 연결하면 앱은 같은 `drive.file` 토큰으로 Drive API에서 이메일 주소와 Drive 권한 ID를 읽어 기기에 저장합니다. 다른 범위는 요청하지 않습니다. Drive 권한 ID는 Drive 링크가 어느 계정의 것인지 가르는 값입니다. 앱은 이메일 주소를 설정에 보여 줍니다. 24시간 간격의 정기 동기화를 예약합니다. 필요할 때 OAuth 액세스 토큰을 받습니다. 동기화할 때마다 같은 토큰으로 두 값을 다시 읽습니다.
- 토큰은 HTTPS로만 Google Drive 서버에 보냅니다. 환경 설정이나 스냅샷에는 저장하지 않습니다.
- 동기화할 때 앱은 클립 MP4 파일과 프로젝트별 메타데이터 JSON 파일 하나를 사용자 Google Drive의 `1sDiary` 폴더에 올립니다. 썸네일 JPG 파일은 Drive에 올리지 않습니다. 복원할 때는 빠진 MP4를 내려받아 기기에서 썸네일을 다시 만듭니다.
- 프로젝트별 메타데이터 파일에는 다음 항목이 들어갑니다.
  - **프로젝트 및 설정:** 프로젝트 ID, 이름, 화면 비율, 모드, 생성·수정 시각, 삭제 표식, Drive 폴더 ID, 모든 프로젝트 설정(클립 길이, 화면 맞춤 모드, 해상도, 날짜 표시 여부, 날짜 형식, 오버레이 색, 메모 자막 여부, 장소 표시 여부, 원음 포함 여부, 인트로·아웃트로 카드 여부, 전환 효과), 첫 화면 대표로 고른 클립의 ID.
  - **클립:** 클립 ID, 프로젝트 ID, 날짜, 시작 지점, 길이, 클립·썸네일 파일 이름, 가로·세로 크기, 크롭 위치, 하루 안에서의 순서, GPS 위도·경도(가져온 미디어에 포함된 경우), 원본 유형, 회전 각도, 화면 맞춤 모드, 즐겨찾기 여부, 원본을 찍은 시각, 생성·수정 시각, 삭제 표식, Drive 파일 ID. (앱 내부의 동기화 상태 값은 제외합니다.)
  - **날짜 메모:** 메모 ID, 프로젝트 ID, 날짜, 메모 본문, 자막 표시 여부, 생성·수정 시각, 삭제 표식, Drive 파일 ID.
- **GPS 좌표:** 앱은 기기 위치 권한을 요청하지 않고 위치 센서를 읽지 않습니다. 가져온 미디어에 GPS 메타데이터가 있으면 좌표를 읽어 저장합니다. 좌표는 Drive 동기화와 ZIP 백업에 포함됩니다. "장소 표시"를 켜면 내보낸 영상에 반올림한 좌표를 넣을 수 있습니다. 좌표를 Drive에 올리지 않으려면 동기화를 끄거나 가져오기 전에 미디어의 위치 정보를 지우세요.
- **네트워크 조건:** "비종량제 네트워크에서만 동기화"를 켜면 비종량제 연결에서만 동기화합니다(종량제 Wi-Fi는 막고, 다른 비종량제 연결은 허용합니다).
- **삭제 및 연결 해제:** 클립이나 프로젝트를 삭제하면 클립의 동영상 파일과 썸네일 파일을 기기에서 지우고 데이터베이스 행에 삭제 표식을 붙입니다. 동기화가 이 삭제를 전파합니다. 메모를 삭제하면 같은 삭제 표식만 붙습니다. 메모에는 미디어 파일이 없습니다. 삭제된 행(메모 본문과 클립 GPS 좌표 포함)은 메타데이터 스냅샷에 남을 수 있습니다. 동기화는 더 이상 쓰지 않는 클립 MP4 파일을 Drive에서 지웁니다. 연결 해제는 저장한 이메일을 지우고 정기 동기화를 취소합니다. 그 계정의 Drive 권한 철회를 시도합니다. 앱은 기기의 Google 계정에서 로그아웃하지 않습니다. 로컬 데이터는 유지합니다. Drive 권한 ID는 같은 계정을 다시 연결할 때 Drive 파일 ID를 재사용하기 위해 기기에 남습니다. Drive에 이미 저장된 백업은 삭제되지 않습니다.

### 앱이 사용하는 권한

- `CAMERA`: 앱 내 카메라로 클립을 촬영할 때 사용합니다.
- `RECORD_AUDIO`: 앱 내 카메라 촬영 시 소리를 함께 녹음하기 위해 선택적으로 요청하며, 거부하면 무음으로 촬영합니다.
- `READ_MEDIA_VIDEO`, `READ_MEDIA_IMAGES`: Android 13 이상에서 지난 날짜 자동 채우기나 스마트 자동 채우기를 쓸 때 카메라 폴더(`DCIM/Camera`)의 후보 동영상과 사진을 조회합니다.
- `READ_MEDIA_VISUAL_USER_SELECTED`: Android 14 이상에서 부분 갤러리 접근을 허용했을 때 사용자가 고른 미디어에만 접근합니다.
- `READ_EXTERNAL_STORAGE` (Android 12 이하): 지난 날짜 자동 채우기나 스마트 자동 채우기를 쓸 때 후보 동영상과 사진을 조회합니다.
- 지난 날짜 자동 채우기와 스마트 자동 채우기에 쓰는 갤러리 권한은 선택 사항입니다. 거부해도 앱은 계속 동작합니다. 저장소 권한이 필요 없는 Android Photo Picker나 앱 내 카메라로 기본 기능을 쓸 수 있습니다.
- `WRITE_EXTERNAL_STORAGE` (Android 8.0–9): 클립이나 내보낸 영상을 공용 `Movies/1s Diary` 폴더에 저장할 때 사용합니다.
- `POST_NOTIFICATIONS` (Android 13 이상): 선택적인 일일 알림과 영상 내보내기 진행 알림을 표시합니다.
- `FOREGROUND_SERVICE`: 영상 내보내기 중에 앱을 나가도 작업이 중단되지 않도록 합니다.
- `FOREGROUND_SERVICE_DATA_SYNC`: Android 10–14에서 영상 내보내기 포그라운드 서비스 유형을 지정합니다.
- `FOREGROUND_SERVICE_MEDIA_PROCESSING`: Android 15 이상에서 영상 내보내기 포그라운드 서비스 유형을 지정합니다.
- `INTERNET`: Drive 동기화나 복원을 실행할 때 Google Drive API와 통신합니다.
- `ACCESS_NETWORK_STATE`: 비종량제 네트워크 전용 옵션이 켜진 경우 현재 연결이 비종량제인지 확인합니다.
- 라이브러리 추가 권한(`WAKE_LOCK`, `RECEIVE_BOOT_COMPLETED`, `com.onesdiary.app.DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION`): 백그라운드 내보내기·알림·동기화 작업을 돌리는 Android 라이브러리가 추가합니다. 작업 중 기기 절전을 막고, 재부팅 후 작업을 다시 예약하고, 앱 내부 브로드캐스트 수신자를 앱 안으로 제한합니다.

### 앱이 하지 않는 것

- 연락처, 메시지, 통화 기록, 검색 기록을 읽지 않습니다. 사용자가 갤러리 권한으로 지난 날짜 자동 채우기나 스마트 자동 채우기를 쓰지 않는 한 갤러리를 조회하지 않습니다.
- 데이터를 판매하거나 광고·분석·원격 오류 보고 서버로 보내지 않습니다.
- Google 계정과 권한을 묻는 창(Google Play services)과 Google Drive API(Drive 연결 시에만) 외에 앱이 자체적으로 통신하는 서버는 없습니다. 그 밖의 외부 전송은 사용자가 직접 고른 앱이나 저장소 제공자로만 이루어집니다.

### 어린이

이 앱은 13세 미만 아동을 대상으로 하지 않으며, 아동의 데이터를 의도적으로 수집하지 않습니다. 나이를 묻지 않고 자체 계정 가입 절차도 없습니다.

### 문의

이 방침에 대한 문의는 <airgunkk@gmail.com>으로 보내 주세요.
