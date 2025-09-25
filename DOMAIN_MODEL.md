# Splearn

## 도메인 모델

---

### 회원(Member)
_Entity_
#### 속성
- `id`: `Long`
- `email`: 이메일 (ID)
- `nickname`: 닉네임
- `passwordHash`: 비밀번호
- `status`: `MemberStatus` 회원 상태

#### 행위
- `static register()`: 회원 등록: email, nickname, password, passwordEncoder
- `activate()`: 등록을 완료시킨다
- `deactivate()`: 탈퇴시킨다
- `verifyPassword()`: 비밀번호를 검증한다
- `changeNickname()`
- `changePassword()`

#### 규칙
- 회원 생성 후 상태는 등록 대기
- 일정 조건을 만족하면 등록 완료가 된다
- 등록 대기 상태에서만 등록 완료가 될 수 있다
- 등록 완료 상태에서는 탈퇴할 수 있다
- 회원의 비밀번호는 해시를 만들어서 저장한다

### 회원 상태 (MemberStatus)
_Enum_
#### 상수
- `PENDING`: 등록 대기
- `ACTIVE`: 등록 완료
- `DEACTIVATED`: 탈퇴 

### DuplicateEmailException
_Exception_

### 비밀번호 인코더 (PasswordEncoder)
_Domain Service_
#### 행위
- `encode()`: 비밀번호 암호화하기
- `matches()`: 비밀번호가 일치하는지 확인

### 강사

### 강의

### 수업

### 수강

### 진도

