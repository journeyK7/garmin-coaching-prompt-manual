# Muse에서 가민(Garmin) Personal API 연동하기

Muse는 가민이 요구하는 `Authorization: ApiKey <키>` 형식을 보안 저장소에서 그대로 보낼 수 없어서, 개인 키를 직접 등록해도 토큰 발급이 401로 거절됩니다.
해결법은 **Google Apps Script(GAS)를 중계기로 두는 것**입니다. 가민 키는 GAS 안에만 있고, Muse는 비밀 문자열로 GAS를 호출해 단기 토큰(Bearer)만 받아 가민 데이터를 직접 조회합니다. 키가 채팅이나 Muse 쪽을 거치지 않습니다.

준비물: 가민 Personal API 키, Google 계정, Muse

---

## 1단계. 가민 Personal API 키 발급

Garmin Connect Web에서 Personal API Key를 발급받습니다.
안내: https://developer.garmin.com/gc-developer-program/personal/personal-api/

- 키는 채팅창에 붙여넣지 마세요.
- 키를 새로 발급받으면 예전 키는 무효가 될 수 있습니다. 실제로 쓰는 키인지 확인하세요. (키가 안 맞으면 토큰 발급이 401로 거절됩니다.)

## 2단계. Google Apps Script 중계기 배포

1. [script.google.com](https://script.google.com) → **새 프로젝트**
2. 기본 코드를 지우고 아래 코드를 붙여넣고 저장합니다.

```javascript
// Garmin Personal API token relay for Muse
// Script Properties required:
//   GARMIN_API_KEY : Garmin Personal API key
//   RELAY_SECRET   : a secret string you choose (Muse sends it as ?secret=...)

function doGet(e) {
  return handle_(e);
}

function doPost(e) {
  return handle_(e);
}

function handle_(e) {
  var props = PropertiesService.getScriptProperties();
  var secret = props.getProperty('RELAY_SECRET');
  var apiKey = props.getProperty('GARMIN_API_KEY');

  if (!secret || !apiKey) {
    return json_({ status: 500, error: 'script properties not set' });
  }
  if (!e || !e.parameter || e.parameter.secret !== secret) {
    return json_({ status: 403, error: 'unauthorized' });
  }

  var res = UrlFetchApp.fetch(
    'https://personal.connectapi.garmin.com/personalapitoken-service/personal-api/personal-api-key/token',
    {
      method: 'post',
      headers: { Authorization: 'ApiKey ' + apiKey },
      muteHttpExceptions: true,
    }
  );

  return json_({ status: res.getResponseCode(), body: res.getContentText() });
}

function json_(obj) {
  return ContentService.createTextOutput(JSON.stringify(obj)).setMimeType(
    ContentService.MimeType.JSON
  );
}
```

3. 왼쪽 톱니바퀴(**프로젝트 설정**) → 아래쪽 **스크립트 속성** → 속성 추가
   - `GARMIN_API_KEY` : 가민 Personal API 키 (앞뒤 공백 주의)
   - `RELAY_SECRET` : 직접 정한 비밀 문자열 (영문+숫자 20자 이상 권장, 나중에 Muse 보안 입력에 같은 값을 넣어야 하니 적어두세요)
4. 오른쪽 위 **배포 → 새 배포** → 톱니바퀴에서 **웹 앱** 선택
   - 다음 사용자 권한으로 실행: **나**
   - 액세스 권한이 있는 사용자: **모든 사용자** (가장 중요)
5. 권한 승인 창에서 **고급 → 프로젝트로 이동(안전하지 않음) → 허용**
6. 완료 화면의 **웹 앱 URL** (`https://script.google.com/macros/s/.../exec`)을 복사합니다.

## 3단계. Muse에 중계기 연결

Muse에게 이렇게 말합니다.

> 가민 GAS 중계기 배포했어. 웹 앱 URL은 https://script.google.com/macros/s/.../exec 야. 비밀 문자열 입력할 보안 카드 띄워줘.

- URL은 채팅에 붙여넣어도 됩니다. 비밀 문자열(`RELAY_SECRET`)은 채팅에 적지 말고 보안 입력 카드에만 넣으세요.
- Muse가 `script.google.com` 호스트에 `?secret=` 쿼리 파라미터 방식으로 커넥터를 등록합니다.

## 4단계. 동작 확인

Muse에게 "가민 최근 활동 가져와줘"라고 하면, Muse가 중계기에서 토큰을 받아 가민 Personal API를 직접 조회합니다.
확인된 데이터: 활동 기록(거리·페이스·심박·훈련 부하), 랩 스플릿, 일일 요약(걸음·안정시 심박), 수면, HRV, 바디배터리, VO2max.

---

## 자주 겪는 오류

1. **토큰 발급 401**
   - GAS 스크립트 속성의 `GARMIN_API_KEY`가 가민에서 거절된 경우입니다.
   - 키 앞뒤 공백, 예전(무효) 키인지 확인하세요. 가민에서 키를 새로 발급받아 속성 값만 교체하면 됩니다. 재배포는 필요 없습니다.

2. **중계기 403 unauthorized**
   - Muse 보안 입력에 넣은 비밀 문자열과 GAS의 `RELAY_SECRET`이 다릅니다. 같은 값으로 맞추세요.

3. **중계기 500 script properties not set**
   - 스크립트 속성이 비어 있습니다. `GARMIN_API_KEY`와 `RELAY_SECRET` 둘 다 넣었는지 확인하세요.

4. **403 You need access HTML 페이지**
   - 배포 액세스 권한이 `모든 사용자`가 아닙니다. **배포 → 배포 관리 → 수정**에서 액세스 권한을 `모든 사용자`로 바꾸면 기존 URL 그대로 작동합니다.

5. **코드를 수정했는데 반영이 안 됨**
   - **배포 → 배포 관리 → 수정 → 새 버전**으로 다시 배포해야 합니다. (스크립트 속성 값 교체는 재배포 없이 반영됩니다.)

## 보안 메모

- 가민 키는 GAS 스크립트 속성에만 있고, Muse는 키를 보지 못합니다.
- 중계기는 비밀 문자열이 맞는 요청에만 토큰을 발급합니다. 비밀 문자열은 길게 정하고 채팅에 적지 마세요.
- 토큰은 단기 토큰이라 매번 새로 발급받아 사용합니다.
