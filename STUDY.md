# SQL 하루에 하나씩 학습 로드맵

프로그래머스 SQL Kit와 함께 매일 하나씩 익히는 주제 목록입니다.  
체크해 가면서 진행해 보세요.

---

## 1단계: 기초 (SELECT·조건·정렬)

| # | 주제 | 한 줄 요약 | 예시/키워드 |
|---|------|------------|-------------|
| 1 | **SELECT, 컬럼 조회** | 원하는 컬럼만 골라 보기 | `SELECT col1, col2 FROM table` |
| 2 | **WHERE** | 조건으로 행 걸러내기 | `WHERE col = '값'`, `>, <, >=, <=, <>` |
| 3 | **ORDER BY** | 정렬 (오름차순/내림차순) | `ORDER BY col ASC/DESC`, 여러 컬럼 정렬 |
| 4 | **WHERE IN / NOT IN** | 여러 값 중 하나라도 맞으면 | `WHERE col IN (1,2,3)` 또는 서브쿼리 |
| 5 | **LIKE, 패턴 매칭** | 문자열 부분 일치 | `LIKE 'A%'`, `LIKE '%abc%'`, `_` 한 글자 |
| 6 | **IS NULL / IS NOT NULL** | NULL 처리 | NULL 비교는 `=` 대신 IS NULL 사용 |
| 7 | **DISTINCT** | 중복 제거 | `SELECT DISTINCT col FROM table` |
| 8 | **LIMIT / OFFSET** | 상위 N개, 페이징 | `LIMIT 10 OFFSET 20` (MySQL 등) |

---

## 2단계: 함수·연산

| # | 주제 | 한 줄 요약 | 예시/키워드 |
|---|------|------------|-------------|
| 9 | **집계 함수** | COUNT, SUM, AVG, MIN, MAX | `SELECT COUNT(*), AVG(price) FROM ...` |
| 10 | **GROUP BY** | 그룹별로 묶어서 집계 | `GROUP BY col` + 집계 함수 |
| 11 | **HAVING** | 그룹 필터링 (GROUP BY 이후) | `HAVING COUNT(*) > 1` |
| 12 | **문자 함수** | CONCAT, SUBSTRING, UPPER, LOWER, LENGTH | `CONCAT(first, ' ', last)` |
| 13 | **숫자 함수** | ROUND, CEIL, FLOOR, MOD | `ROUND(price, 2)` |
| 14 | **날짜/시간 함수** | DATE_FORMAT, YEAR, MONTH, DATEDIFF | `DATE_FORMAT(date_col, '%Y-%m')` |
| 15 | **CASE WHEN** | 조건별로 값 바꾸기 | `CASE WHEN col > 0 THEN 'A' ELSE 'B' END` |
| 16 | **COALESCE / IFNULL** | NULL 대체값 | `COALESCE(col, 0)` |

---

## 3단계: 조인·서브쿼리

| # | 주제 | 한 줄 요약 | 예시/키워드 |
|---|------|------------|-------------|
| 17 | **INNER JOIN** | 양쪽 다 있는 행만 | `FROM A JOIN B ON A.id = B.a_id` |
| 18 | **LEFT JOIN** | 왼쪽 전부 + 오른쪽 매칭 | `FROM A LEFT JOIN B ON ...` |
| 19 | **RIGHT JOIN, FULL OUTER** | 오른쪽 전부 / 양쪽 전부 | DB별 지원 다름 |
| 20 | **서브쿼리 (WHERE)** | 조건 안에 SELECT | `WHERE col IN (SELECT id FROM ...)` ← 이미 사용 중 |
| 21 | **서브쿼리 (FROM)** | FROM 안에 SELECT (인라인 뷰) | `FROM (SELECT ...) AS sub` |
| 22 | **서브쿼리 (스칼라)** | 한 값만 나오는 서브쿼리 | `SELECT (SELECT MAX(x) FROM t) FROM ...` |
| 23 | **SELF JOIN** | 같은 테이블끼리 조인 | 별칭 두 개로 `A JOIN A AS B` |
| 24 | **다중 조인** | 테이블 3개 이상 조인 | `A JOIN B ON ... JOIN C ON ...` |

---

## 4단계: 고급·실무 감각

| # | 주제 | 한 줄 요약 | 예시/키워드 |
|---|------|------------|-------------|
| 25 | **UNION / UNION ALL** | 결과 합치기 (세로) | `SELECT a UNION SELECT b` / 중복 허용은 ALL |
| 26 | **윈도우 함수 (RANK, ROW_NUMBER)** | 순위·행번호 | `RANK() OVER (ORDER BY score DESC)` |
| 27 | **윈도우 함수 (PARTITION BY)** | 그룹 안에서 순위/집계 | `SUM() OVER (PARTITION BY dept)` |
| 28 | **윈도우 함수 (LAG, LEAD)** | 이전/다음 행 값 참조 | `LAG(price) OVER (ORDER BY date)` |
| 29 | **CTE (WITH)** | 가독성 좋은 임시 결과 집합 | `WITH sub AS (SELECT ...) SELECT * FROM sub` |
| 30 | **인덱스 개념** | 검색 속도와 INDEX | CREATE INDEX, 어떤 컬럼에 쓰는지 |
| 31 | **트랜잭션** | COMMIT, ROLLBACK | 여러 쿼리를 하나의 작업 단위로 |
| 32 | **INSERT / UPDATE / DELETE** | 데이터 넣기·수정·삭제 | INSERT INTO, UPDATE SET, DELETE FROM |

---

## 활용 팁

- **오늘 주제** 정한 뒤 → 프로그래머스 SQL에서 해당 키워드로 필터해서 1~2문제 풀기  
- **복습**: 전날 주제 한 번만 다시 써 보기 (SELECT만 써도 OK)  
- **정리**: 이 레포에 `주제명.sql` 예제 파일 하나씩 만들어 두면 나중에 참고하기 좋음  

예: `SELECT/09_aggregate_count.sql`, `JOIN/17_inner_join.sql` 식으로 폴더·파일 나누기

---

## 프로그래머스 SQL 문제 레벨 매핑 (참고)

- **LV1**: SELECT, WHERE, ORDER BY, 기본 함수  
- **LV2**: JOIN, 서브쿼리, GROUP BY, HAVING, 문자열/날짜 함수  
- **LV3**: 윈도우 함수, CTE, 복합 조인  
- **LV4**: 상위 집계, 복잡한 서브쿼리, 비즈니스 로직  

원하면 특정 날짜 주제로 “오늘 할 문제 번호”만 골라서 정리해 줄 수도 있어요.
