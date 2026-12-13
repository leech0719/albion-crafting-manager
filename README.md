# Albion Guild Crafting Manager

로그인 없이 누구나 플레이어를 등록·수정·삭제할 수 있는 공개형 알비온 제작 일정 관리 사이트입니다.

## 기능
- 플레이어 이름, 마지막 집중 사용 시각, 주력 제작 품목 관리
- 마지막 집중 사용 시각에서 정확히 72시간 뒤 제작 예정일 자동 계산
- 제작 예정 / 24시간 이내 상태 표시
- 이름 및 품목 검색, 다음 제작일/이름/등록순 정렬
- CSV 백업
- Supabase Realtime을 통한 여러 기기 간 변경 반영
- 모바일/PC 반응형 화면

## 1. Supabase 데이터베이스 만들기
1. https://supabase.com 에서 계정을 만들고 New project를 선택합니다.
2. 프로젝트가 준비되면 왼쪽 **SQL Editor**를 엽니다.
3. 이 폴더의 `schema.sql` 내용을 붙여넣고 **Run**을 누릅니다.
4. **Project Settings → API**에서 Project URL과 `anon` 또는 `publishable` 공개 키를 복사합니다.
   - `service_role` 또는 secret 키는 절대로 브라우저 코드에 넣지 마세요.
5. Supabase의 **Database → Replication** 또는 **Publications** 설정에서 `craft_players` 테이블의 Realtime 변경 이벤트가 활성화되어 있는지 확인합니다. 필요하면 `supabase_realtime` publication에 테이블을 추가합니다.

## 2. 사이트에 연결 정보 넣기
`index.html` 파일을 열고 아래 두 줄을 실제 프로젝트 값으로 바꿉니다.

```js
const SUPABASE_URL = 'YOUR_SUPABASE_URL';
const SUPABASE_ANON_KEY = 'YOUR_SUPABASE_ANON_KEY';
```

## 3. Vercel에 배포하기
1. https://github.com 에 로그인하고 새 Repository를 만듭니다.
2. 이 폴더 안의 `index.html`, `schema.sql`, `README.md`를 저장소에 업로드합니다.
3. https://vercel.com 에서 GitHub로 로그인합니다.
4. **Add New → Project**에서 방금 만든 저장소를 Import합니다.
5. Framework Preset은 **Other**, Build Command와 Output Directory는 비워둔 채 Deploy를 누릅니다.
6. 배포가 끝나면 `https://프로젝트이름.vercel.app` 주소가 생성됩니다. 이 주소를 길드 디스코드에 공유하면 됩니다.

## 공개 권한 및 보안 주의
요청하신 대로 로그인 없이 `anon` 역할에 SELECT/INSERT/UPDATE/DELETE 권한을 열어 둡니다. 따라서 사이트 주소를 아는 누구나 데이터를 읽고 변경하거나 삭제할 수 있습니다. 주소 자체는 비밀번호가 아닙니다. 이 사이트에는 플레이어 게임 닉네임과 제작 일정처럼 공개해도 되는 정보만 입력하세요. 악의적인 변경이나 스팸을 막는 관리자 인증은 포함되어 있지 않습니다.

`anon` 키는 브라우저 공개용 키이며, 데이터 접근은 Supabase RLS 정책으로 제어됩니다. `service_role` 키를 절대 공개하지 마세요.

## 로컬 테스트
`index.html`을 직접 열면 Supabase 연결 전용 안내 화면이 표시됩니다. Supabase 설정을 완료한 후 Vercel로 배포하거나 로컬 정적 서버에서 실행하세요.
