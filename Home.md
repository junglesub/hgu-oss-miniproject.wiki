# 2021 OSS 미니 프로젝트 위키에 오신 것을 환영합니다.

## 가계부 프로그램

팀원: 🥕 21900048 권유리 🥕 22000462 유정섭

## 목차

  - [주제](#주제)
  - [담당자 및 개발일정](#담당자-및-개발일정)
    - [주차별 세부 진행사항](#주차별-세부-진행사항)
  - [빌드 방법](#빌드-방법)
  - [프로그램 함수 정의](#프로그램-함수-정의)
  - [프로그램 사용법](#프로그램-사용법)

---

## 주제

본 프로젝트는 가정의 연간 수입 및 지출 내역을 기록하는 가계부 프로그램입니다.  
일시, 수입 또는 지출, 세부 항목, 금액, 결제 수단 정보를 추가,조회,수정,삭제하는 CRUD 기능을 기본적으로 지원하고,  
월간,항목별,금액별,결제수단별 내역을 검색하여 사용자가 원하는 정보를 출력해주는 4가지 검색 기능또한 지원하는 프로그램입니다.  

## 담당자 및 개발일정

권유리(한동대학교 19학번)
- createRecord(기록 추가), updateRecord(기록 업데이트) 함수
- loadRecord(파일 불러오기), saveRecord(파일 저장), selectMenu(메뉴 선택), selectDataNo(번호 선택) 함수, Makefile 파일
- searchPrice(금액별 내역 검색) 함수

유정섭(한동대학교 20학번)
- readRecord(기록 1개 조회), deleteRecord(기록 삭제) 함수 
- listRecord(전체 기록 조회), .gitignore 파일
- searchMonth(월간 내역 검사),searchItem(항목별 내역 검사), searchPaymentMethod(결제수단별 내역 검색) 함수

### 개발일정
4/29-5/2(9주차)  
- 주제 선정 및 역할 분담  
- 프로그램 설계(10개 기능 선정)  
- README.md 파일 작성  

5/3-5/9(10주차)
- CRUD 기능 구현  
- Makefile 파일 작성  
- .gitignore 파일 작성  
- WIKI 작성(CRUD 기능)  

5/10-5/16(11주차)  
- 파일 저장, 불러오기 구현  
- 4가지 검색 기능 구현   
- Licence 추가  
- WIKI 최종 작성  

5/17-5/18(12주차)
- 피드백 반영하여 프로젝트 완료

### 주차별 세부 진행사항

[![](https://img.shields.io/github/milestones/progress/junglesub/hgu-oss-miniproject/3?style=for-the-badge)](https://github.com/junglesub/hgu-oss-miniproject/milestone/3?closed=1)
[![](https://img.shields.io/github/milestones/progress/junglesub/hgu-oss-miniproject/1?style=for-the-badge)](https://github.com/junglesub/hgu-oss-miniproject/milestone/1?closed=1)
[![](https://img.shields.io/github/milestones/progress/junglesub/hgu-oss-miniproject/2?style=for-the-badge)](https://github.com/junglesub/hgu-oss-miniproject/milestone/2?closed=1)

## 빌드 방법

1. 깃 클론을 하여 소스 코드를 다운 받는다.

   `git clone https://github.com/junglesub/hgu-oss-miniproject.git`

2. C 컴파일러를 이용하여 컴파일을 진행한다

   `make`

3. 빌드된 실행파일을 실행한다.

   `./ledger`

4. 실행 완료한 후 임시 파일과 실행파일을 삭제한다.

   `make clean`

## 프로그램 함수 정의
\>> 참고 문서: [함수정의](Functions)

## 프로그램 사용법

\>> 참고 문서: [사용법](Usuage)