# Email Document Processing Workflow

이메일로 수신된 문서를 자동으로 분류하고 파싱하는 n8n 워크플로우입니다. PDF 문서의 OCR 처리, AI 기반 문서 분류, 데이터베이스 저장 및 실시간 알림 기능을 제공합니다.

## 📋 목차
- [주요 기능](#주요-기능)
- [지원 문서 유형](#지원-문서-유형)
- [워크플로우 구조](#워크플로우-구조)
- [핵심 노드 설명](#핵심-노드-설명)
- [문서별 파싱 스키마](#문서별-파싱-스키마)
- [환경 설정](#환경-설정)
- [데이터베이스 스키마](#데이터베이스-스키마)
- [사용 예시](#사용-예시)

## 주요 기능

- 📧 **이메일 자동 수신**: IMAP 프로토콜을 통한 실시간 이메일 모니터링
- 📄 **PDF 텍스트 추출**: 내장 텍스트 추출 및 OCR 폴백 처리
- 🤖 **AI 문서 분류**: GPT-4 기반 문서 자동 분류 및 파싱
- 💾 **자동 저장**: 파일 해싱, SFTP 업로드, MySQL 저장
- 🔔 **실시간 알림**: Redis Pub/Sub을 통한 즉시 알림

## 지원 문서 유형

### 자동 분류 카테고리
- **사업자등록증** (bizlicense)
- **견적서** (quotation)
- **발주서** (purchase_order)
- **통장사본** (bank_statement)
- **계약서** (contract)
- **기타 문서** (other)

## 워크플로우 구조
```
Email Trigger → 첨부파일 추출 → PDF 필터링
                                    ↓
                            PDF 텍스트 추출
                                    ↓
                        텍스트 없음? → Upstage OCR
                                    ↓
                            파일 해싱 & 업로드
                                    ↓
                            AI 문서 분류/파싱
                                    ↓
                            DB 저장 → Redis 알림
```

## 핵심 노드 설명

### 1. Email Trigger (IMAP)
IMAP 프로토콜로 이메일을 실시간 모니터링하고 첨부파일을 자동으로 추출합니다.

**설정:**
- Mailbox: `INBOX`
- Format: `resolved`
- Post Process Action: `nothing`

### 2. Process Each Attachment
각 첨부파일을 개별 아이템으로 분리하고 메타데이터를 추출합니다.

**추출 정보:**
- 파일명, 확장자
- 파일 크기 (bytes)
- MIME 타입
- 파일 유형 플래그 (PDF, Excel, Word, Image)

### 3. Extract PDF
PDF 파일에서 직접 텍스트를 추출합니다. 실패 시 다음 단계(OCR)로 자동 폴백됩니다.

**설정:**
- Operation: `pdf`
- Join Pages: `false`
- Error Handling: `continueRegularOutput`

### 4. If OCR?
추출된 텍스트가 10자 이상인지 확인하여 OCR 필요 여부를 판단합니다.

**조건:**
```javascript
{{ $json.isPDF.length }} > 10
```

### 5. Upstage OCR
텍스트 추출에 실패한 PDF를 OCR 처리합니다 (스캔 문서, 이미지 기반 PDF).

**API 설정:**
- Endpoint: `https://api.upstage.ai/v1/document-digitization`
- Method: `POST`
- Model: `ocr`

### 6. Hash File
SHA-256 해시를 사용하여 고유한 파일명을 생성하고 중복을 방지합니다.

**해시 타입:** SHA256
**적용 대상:** Binary 데이터

### 7. FTP Upload
해시된 파일명으로 SFTP 서버에 업로드합니다.

**저장 경로:**
```
/data/saleser/files/{gid}/_email/{sha256}.{extension}
```

### 8. Get File Info (AI Chain)
GPT-4.1 Mini 모델을 사용하여 문서를 분류하고 구조화된 데이터로 파싱합니다.

**AI 모델:** `gpt-4.1-mini-2025-04-14`

**입력 데이터:**
- 파일명, 크기, 확장자
- 추출된 텍스트 (최대 1000자)
- 이메일 메타데이터 (발신자, 수신자, 일시)
- 파일 경로

**출력 스키마:** JSON Schema로 검증된 구조화 데이터

### 9. DB Insert
MySQL 데이터베이스에 파싱 결과를 저장합니다.

**저장 테이블:** `files`

**저장 필드:**
- 기본 정보: gid, uid, saleser
- 파일 정보: fname, hashed_fname, fpath, fsize, format
- 분류 정보: category, parsed, source
- 내용: ocr_result, parsing_result, metadata

### 10. Redis Publish
처리 완료 후 Redis Pub/Sub을 통해 실시간 알림을 발송합니다.

**채널 형식:** `noti:group:{gid}:email`

**메시지 구조:**
```json
{
  "gid": 1,
  "type": "email",
  "title": "이메일 제목",
  "message": "이메일 본문",
  "data": "[파싱된 첨부파일 배열]",
  "timestamp": "2025-01-07 15:30:00"
}
```

## 문서별 파싱 스키마

### 견적서 (Quotation)
```json
{
  "documentType": "quotation",
  "parsedData": {
    "project": "사업 또는 프로젝트명",
    "summary": "요약",
    "name": "발행업체명",
    "recv": "수신업체명",
    "date": "2025-01-07",
    "edate": "2025-02-07",
    "amnt": 10000000,
    "vat": 1000000,
    "total": 11000000,
    "items": [
      {
        "product": "품명",
        "qty": 5,
        "price": 200000,
        "amnt": 1000000
      }
    ]
  }
}
```

### 사업자등록증 (Business License)
```json
{
  "documentType": "bizlicense",
  "parsedData": {
    "name": "상호",
    "bnum": "123-45-67890",
    "ceo": "대표자명",
    "btype": "업태",
    "bkind": "업종",
    "addr": "주소",
    "ai_name": "주식회사 제거된 상호",
    "ai_addr": "서울시 강남구",
    "ai_cate": "일반기업"
  }
}
```

### 발주서 (Purchase Order)
```json
{
  "documentType": "purchase_order",
  "parsedData": {
    "project": "사업 또는 프로젝트명",
    "summary": "요약",
    "name": "발주업체명",
    "recv": "수주업체명",
    "date": "2025-01-07",
    "edate": "2025-02-07",
    "amnt": 5000000,
    "items": [
      {
        "product": "품명",
        "qty": 10,
        "price": 500000,
        "amnt": 5000000
      }
    ]
  }
}
```

### 통장사본 (Bank Statement)
```json
{
  "documentType": "bank_statement",
  "parsedData": {
    "name": "예금주",
    "bank": "은행명",
    "account": "계좌번호"
  }
}
```

### 계약서 (Contract)
```json
{
  "documentType": "contract",
  "parsedData": {
    "contract_num": "계약번호",
    "contract_name": "계약명",
    "date": "2025-01-07",
    "start_date": "2025-01-15",
    "end_date": "2025-12-31",
    "amount": 50000000,
    "vat": "포함",
    "party_a_name": "발주자 회사명",
    "party_a_ceo": "발주자 대표자명",
    "party_a_addr": "발주자 주소",
    "party_b_name": "수주자 회사명",
    "party_b_ceo": "수주자 대표자명",
    "party_b_addr": "수주자 주소",
    "summary": "계약 주요내용 요약",
    "payment_terms": "대금 지급 조건"
  }
}
```

### 기타 문서 (Other)
```json
{
  "documentType": "other",
  "parsedData": {
    "detected_type": "보정서",
    "summary": "문서 주요 내용 요약"
  }
}
```

## 환경 설정

### 필수 Credentials

#### 1. IMAP (Email)
```
Host: imap.example.com
Port: 993
User: your-email@example.com
Password: your-password
TLS: true
```

#### 2. OpenAI API
```
API Key: sk-...
Organization ID: org-...
```

#### 3. Upstage API
```
API Key: up_...
```

#### 4. MySQL
```
Host: localhost
Port: 3306
Database: saleser
User: your-user
Password: your-password
```

#### 5. SFTP
```
Host: your-sftp-server.com
Port: 22
User: sftp-user
Password: sftp-password
```

#### 6. Redis
```
Host: localhost
Port: 6379
Password: (optional)
Database: 0
```

### 환경 변수 예시
```bash
# OpenAI
OPENAI_API_KEY=sk-proj-xxxxx

# Upstage OCR
UPSTAGE_API_KEY=up_xxxxx

# MySQL
DB_HOST=localhost
DB_PORT=3306
DB_USER=saleser_user
DB_PASSWORD=secure_password
DB_NAME=saleser

# SFTP
SFTP_HOST=files.example.com
SFTP_PORT=22
SFTP_USER=sftp_user
SFTP_PASSWORD=sftp_password
SFTP_BASE_PATH=/data/saleser/files

# Redis
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_PASSWORD=
REDIS_DB=0

# Email (IMAP)
IMAP_HOST=imap.gmail.com
IMAP_PORT=993
IMAP_USER=your-email@gmail.com
IMAP_PASSWORD=your-app-password
```

## 데이터베이스 스키마
```sql
CREATE TABLE files (
  id INT AUTO_INCREMENT PRIMARY KEY,
  gid INT NOT NULL COMMENT '그룹 ID',
  uid INT NOT NULL COMMENT '사용자 ID',
  saleser VARCHAR(255) COMMENT '영업담당자',
  fname VARCHAR(255) NOT NULL COMMENT '원본 파일명',
  hashed_fname VARCHAR(255) NOT NULL COMMENT '해시된 파일명',
  fpath VARCHAR(512) NOT NULL COMMENT '파일 저장 경로',
  fsize BIGINT NOT NULL COMMENT '파일 크기 (bytes)',
  format VARCHAR(50) NOT NULL COMMENT '파일 확장자',
  category VARCHAR(50) NOT NULL COMMENT '문서 카테고리',
  parsed TINYINT(1) NOT NULL DEFAULT 0 COMMENT '파싱 성공 여부 (0: 실패, 1: 성공)',
  source VARCHAR(50) NOT NULL COMMENT '문서 출처 (email, web, mobile, etc)',
  ocr_result TEXT COMMENT 'OCR 추출 원문',
  parsing_result JSON COMMENT '파싱된 구조화 데이터',
  metadata JSON COMMENT '메타데이터 (sender, receiver)',
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  
  INDEX idx_gid (gid),
  INDEX idx_category (category),
  INDEX idx_source (source),
  INDEX idx_parsed (parsed),
  INDEX idx_created_at (created_at),
  FULLTEXT INDEX ft_ocr_result (ocr_result)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

## 에러 처리

### PDF 텍스트 추출 실패
- **자동 폴백**: Upstage OCR로 자동 전환
- **설정**: `onError: continueRegularOutput`
- **결과**: OCR 결과가 `attached_content`에 저장됨

### 문서 분류 실패 시 처리
```json
{
  "category": "other",
  "parsing_result": {
    "documentType": "other",
    "parsedData": {
      "detected_type": "분류불가",
      "summary": "첨부파일 내용을 읽을 수 없음"
    }
  },
  "parsed": 0,
  "ocr_result": "내용 없음"
}
```

### 첨부파일 없는 이메일
```json
{
  "has_attachments": false,
  "total_attachments": 0,
  "processed_at": "2025-01-07T15:30:00.000Z"
}
```

## 성능 최적화

### 배치 처리 전략
1. **Loop Over Items**: 이메일 단위 순차 처리
2. **Loop**: 첨부파일 단위 PDF 추출
3. **Aggregate**: 모든 파싱 결과 수집 후 일괄 알림

### 데이터 중복 방지
- SHA-256 해시 기반 파일명 생성
- 동일 파일 자동 감지 및 스킵 가능

### 메모리 관리
- PDF 추출 시 페이지별 처리
- 대용량 파일 스트리밍 업로드
- 텍스트 1000자 제한으로 AI 요청 최적화

### 병렬 처리 제한
- 이메일당 순차 처리로 리소스 과부하 방지
- SFTP 동시 연결 수 제한

## 사용 예시

### 시나리오 1: 견적서 수신
```
1. 고객이 "견적서_20250107.pdf"를 이메일로 전송
2. IMAP 트리거가 이메일 감지
3. PDF 첨부파일 추출
4. 텍스트 직접 추출 성공
5. AI가 "quotation"으로 분류
6. 품목, 금액, 일자 등 파싱
7. SHA-256 해시: e3b0c44298fc...
8. SFTP 업로드: /data/saleser/files/1/_email/e3b0c44298fc.pdf
9. MySQL 저장 완료
10. Redis 알림: noti:group:1:email
```

### 시나리오 2: 스캔 문서 (OCR 필요)
```
1. 스캔된 사업자등록증 PDF 수신
2. PDF 텍스트 추출 실패 (텍스트 없음)
3. Upstage OCR 자동 실행
4. OCR 텍스트 추출 성공
5. AI가 "bizlicense"로 분류
6. 사업자번호, 상호, 대표자명 등 파싱
7. 파일 저장 및 DB 등록
8. 알림 발송
```

### 시나리오 3: 복수 첨부파일
```
1. 이메일에 견적서 2개, 계약서 1개 첨부
2. 각 파일을 개별 아이템으로 분리
3. 3개 파일 각각 처리:
   - 견적서 1 → quotation
   - 견적서 2 → quotation
   - 계약서 1 → contract
4. 3개 레코드 DB 저장
5. 1개의 통합 알림 발송 (data 배열에 3개 파일 정보)
```

### Redis 알림 메시지 예시
```json
{
  "gid": 1,
  "type": "email",
  "title": "[중요] 2025년 1분기 견적서",
  "message": "안녕하세요. 견적서 송부드립니다.\n\n검토 부탁드립니다.",
  "data": "[{\"fname\":\"견적서_20250107.pdf\",\"category\":\"quotation\",\"parsing_result\":{...}}]",
  "timestamp": "2025-01-07 15:30:00"
}
```

## 확장 가능성

### 단기 개선
- [ ] Excel/Word 문서 파싱 지원
- [ ] 이미지 파일 (JPG, PNG) OCR 처리
- [ ] 압축 파일 (ZIP) 자동 추출
- [ ] 이메일 본문 텍스트 분석

### 중기 개선
- [ ] 다중 언어 지원 (영어, 중국어)
- [ ] 사용자 정의 문서 타입 추가
- [ ] 문서 버전 관리 시스템
- [ ] 웹훅 통합 (Slack, Teams)

### 장기 개선
- [ ] 기계학습 모델 자체 학습
- [ ] 문서 유사도 검색
- [ ] 자동 응답 이메일 생성
- [ ] 블록체인 기반 문서 인증

## 트러블슈팅

### 문제 1: PDF 텍스트 추출 실패
**증상:** 모든 PDF가 OCR로 처리됨  
**원인:** PDF가 이미지 기반이거나 암호화됨  
**해결:** 정상 동작 (OCR 폴백이 정상 작동)

### 문제 2: AI 파싱 실패
**증상:** `category: "other"`, `parsed: 0`  
**원인:** 문서 형식이 지원되지 않음  
**해결:** AI 프롬프트 개선 또는 새 카테고리 추가

### 문제 3: SFTP 업로드 실패
**증상:** 파일이 저장되지 않음  
**원인:** 디렉토리 권한 부족  
**해결:** 
```bash
mkdir -p /data/saleser/files/1/_email
chmod 755 /data/saleser/files/1/_email
```

### 문제 4: Redis 알림 미수신
**증상:** DB는 저장되나 알림 없음  
**원인:** Redis 연결 문제  
**해결:**
```bash
redis-cli ping
# 응답: PONG
redis-cli SUBSCRIBE noti:group:1:email
```

## 모니터링

### 주요 지표
- 이메일 처리 성공률
- PDF 텍스트 추출 성공률
- OCR 사용 비율
- AI 분류 정확도
- 평균 처리 시간

### 로그 확인
```bash
# n8n 워크플로우 실행 로그
docker logs -f n8n

# Redis 알림 모니터링
redis-cli SUBSCRIBE "noti:group:*"

# MySQL 최근 저장 데이터
mysql> SELECT * FROM files ORDER BY created_at DESC LIMIT 10;
```

## 라이선스

MIT License

## 기여

Pull Request는 언제나 환영합니다!

### 기여 가이드
1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 문의

- Email: hellocosmos@gmail.com
