# HTTP Client 사용법

## 설정

### 환경 변수 설정

`VITE_API_URL` 환경 변수를 사용하여 기본 URL을 설정

```bash
# .env 파일
VITE_API_URL=https://api.example.com
```

## 기본 사용법

타입 지정이 필수

### GET 요청

```typescript
interface User {
  id: number;
  name: string;
  email: string;
}

// 타입 미지정으로 에러
const users = await api.get('/users');

// 정상 동작
const users = await api.get<User[]>('/users');

// 쿼리 파라미터와 함께 GET 요청
const userById = await api.get<User>('/users/123');

// 헤더 옵션과 함께 GET 요청
const data = await api.get<User[]>('/users', {
  headers: {
    'Authorization': `Bearer ${token}`
  }
});
```

### POST 요청

```typescript
// 기본 POST 요청
const newUser = {
  name: 'John Doe',
  email: 'john@example.com'
};

const createdUser = await api.post<User>('/users', newUser);

// 헤더와 함께 POST 요청
const result = await api.post<User>('/users', newUser, {
  headers: {
    'Authorization': `Bearer ${token}`
  }
});

// 파일 업로드 (FormData)
const formData = new FormData();
formData.append('file', file);

const uploadResult = await api.post<{url: string}>('/upload', formData, {
  headers: {
    // Content-Type을 설정하지 않으면 브라우저가 자동으로 설정
  }
});
```

### PUT 요청

```typescript
// 전체 리소스 업데이트
const updatedUser = {
  id: 123,
  name: 'Jane Doe',
  email: 'jane@example.com'
};

const result = await api.put<User>('/users/123', updatedUser);
```

### PATCH 요청

```typescript
// 부분 업데이트
const partialUpdate = {
  name: 'Updated Name'
};

const result = await api.patch<User>('/users/123', partialUpdate);
```

### DELETE 요청

```typescript
// 리소스 삭제
await api.delete('/users/123');

// 응답 데이터가 있는 경우
const deleteResult = await api.delete<{message: string}>('/users/123');
```

### 헤더 추가

```typescript
// 객체 형식
const options1 = {
  headers: {
    'Authorization': 'Bearer token',
    'X-Custom-Header': 'value'
  }
};

// Headers 객체
const headers = new Headers();
headers.append('Authorization', 'Bearer token');
const options2 = {
  headers: headers
};

// 배열 형식
const options3 = {
  headers: [
    ['Authorization', 'Bearer token'],
    ['X-Custom-Header', 'value']
  ]
};

const data = await api.get<any>('/data', options1);
```

## 기타

- `Content-Type: application/json`이 기본값
- interceptor, token은 추후 인증 관련 로직 작업 시 별도 파일로 추가 예정
