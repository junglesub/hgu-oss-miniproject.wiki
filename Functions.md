# 함수

## 목차

- [목차](#목차)
  - [📖 CRUD](#-crud)
    - [C: 기록 추가](#c-기록-추가)
    - [R: 기록 조회](#r-기록-조회)
    - [U: 기록 업데이트](#u-기록-업데이트)
    - [D: 기록 삭제](#d-기록-삭제)
  - [🔍 검색기능](#-검색기능)
    - [월간 검색](#월간-검색)
    - [항목별 검색](#항목별-검색)
    - [금액별 검색](#금액별-검색)
    - [결제 수단별 검색](#결제-수단별-검색)
  - [💾 파일 저장 및 불러오기](#-파일-저장-및-불러오기)
    - [기록 저장](#기록-저장)
    - [기록 불러오기](#기록-불러오기)
  - [🎸 기타](#-기타)
    - [메뉴 선택](#메뉴-선택)
    - [특정 기록 번호 선택](#특정-기록-번호-선택)
    - [전체 기록 조회](#전체-기록-조회)

---

### 📖 CRUD

#### C: 기록 추가 
> 기록을 추가 하고 싶을 때 사용하는 함수입니다.

```C
int createRecord(Record *r[], int count)
```
**리턴값:** (int) 성공여부
| 파라미터 | 설명 |
| --- | ---|
| `Record *r[]` | 기록을 담고있는 포인터 배열 |
| int count | 배열에 있는 총 `Record` 개수 |

#### R: 기록 조회 
> 한 개의 기록을 조회하고 형식에 맞춰 보여줍니다.

```C
void readRecord(Record *r, int redIndex)
```
**리턴값:** 없음 
| 파라미터 | 설명 |
| --- | ---|
| `Record *r` | 출력할 `Record`의 위치 |
| int redIndex | 형식에 맞춰 보여줄 번호 |

#### U: 기록 업데이트
> 기록을 업데이트 하고 싶을 때 사용하는 함수입니다.

```C
int updateRecord(Record *r[], int updIndex)
```
**리턴값:** (int) 성공여부 1일 경우 성공, 0일 경우 실패
| 파라미터 | 설명 |
| --- | ---|
| `Record *r[]` | 기록을 담고있는 포인터 배열 |
| int updIndex | 배열에서 업데이트 할 인덱스 |

#### D: 기록 삭제
> 기록을 삭제하고 싶을 때 사용하는 함수입니다.

```C
void deleteRecord(Record *r[], int *count, int delIndex)
```
**리턴값:** 없음
| 파라미터 | 설명 |
| --- | ---|
| `Record *r[]` | 기록을 담고있는 포인터 배열 |
| `int *count` | 배열에 있는 총 `Record ` 개수 포인터 (함수가 자동으로 1을 감소함) |
| `int delIndex` | 삭제하고 싶은 `Record` 의 인덱스 번호 |

### 🔍 검색기능

#### 월간 검색
> 해당 월에 기록된 모든 수입/지출 기록을 출력합니다.

```C
void searchMonth(Record *r[], int count, int cat, char* yearmonth)
```
**리턴값:** 없음
| 파라미터 | 설명 |
| --- | ---|
| `Record *r[]` | 기록을 담고있는 배열 |
| `int count` | 배열에 있는 총 `Record ` 개수 |
| `int cat` | 검색할 category |
| `char* yearmonth` | 검색하고 싶은 년-월 (형식 필수) |

#### 항목별 검색
> 해당 항목을 가지고 있는 모든 수입/지출 기록을 출력합니다.

```C
void searchItem(Record *r[], int count, int management_category int management_type)
```
**리턴값:** 없음
| 파라미터 | 설명 |
| --- | ---|
| `Record *r[]` | 기록을 담고있는 배열 |
| `int count` | 배열에 있는 총 `Record ` 개수 |
| `int management_category` | 검색할 category |
| `int management_type` | 찾고 싶은 항목 번호 |

#### 금액별 검색
> 검색하고 싶은 금액을 입력받고 해당 금액 범위에 있는 항목을 검색합니다.

```C
void searchPrice(Record *r[], int count, int management_category)
```
**리턴값:** 없음
| 파라미터 | 설명 |
| --- | ---|
| `Record *r[]` | 기록을 담고있는 배열 |
| `int count` | 배열에 있는 총 `Record ` 개수 |
| `int management_category` | 검색할 category |

#### 결제 수단별 검색
> 해당 결제 수단으로 등록된 모든 수입/지출 기록을 출력합니다.

```C
void searchPaymentMethod(Record *r[], int count, char paymentmethod)
```
**리턴값:** 없음
| 파라미터 | 설명 |
| --- | ---|
| `Record *r[]` | 기록을 담고있는 배열 |
| `int count` | 배열에 있는 총 `Record ` 개수 |
| `int cat` | 검색할 category |
| `char paymentmethod` | 검색하고 싶은 결제수단 |

### 💾 파일 저장 및 불러오기

#### 기록 저장
> 기록을 `record.txt` 파일에 저장하고 싶을때 사용합니다.

```C
void saveRecord(Record *r[], int count)
```
**리턴값:** 없음
| 파라미터 | 설명 |
| --- | ---|
| `Record *r[]` | 기록을 담고있는 포인터 배열 |
| `int count` | 배열에 있는 총 `Record` 개수 |

#### 기록 불러오기
> `record.txt` 파일에서 기록을 불러오고 싶을 때 사용합니다.

```C
int loadRecord(Record *r[])
```
**리턴값:** (int) 불러온 아이템의 개수.
| 파라미터 | 설명 |
| --- | ---|
| `Record *r[]` | 기록을 담고있는 포인터 배열 |

### 🎸 기타

#### 메뉴 선택 
> 사용자에게 사용 가능한 메뉴를 보여주고 메뉴 입력을 받습니다.

```C
int selectMenu(void)
```
**리턴값:** (int) 사용자가 선택한 입력값 
| 파라미터 | 설명 |
| --- | ---|
| 없음 |

#### 특정 기록 번호 선택
> 특정 기록 번호를 입력 받을 때 사용합니다.

```C
int selectDataNo(Record *r[], int count) 
```
**리턴값:** (int) 선택된 데이터
| 파라미터 | 설명 |
| --- | ---|
| `Record *r[]` | 기록을 담고있는 포인터 배열 |
| int count | 배열에 있는 총 `Record` 개수 |

#### 전체 기록 조회 
> 모든 기록을 출력하고 싶을 때 사용하는 함수입니다.

```C
void listRecord(Record *r[], int count) 
```
**리턴값:** 없음
| 파라미터 | 설명 |
| --- | ---|
| `Record *r[]` | 기록을 담고있는 포인터 배열 |
| int count | 배열에 있는 총 `Record` 개수 |