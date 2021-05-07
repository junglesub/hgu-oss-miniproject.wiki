# 함수

## 목차

- [함수](#함수)
  - [목차](#목차)
    - [CRUD](#crud)
      - [C: 기록 추가](#c-기록-추가)
      - [R: 기록 읽기](#r-기록-읽기)
      - [U: 기록 업데이트](#u-기록-업데이트)
      - [D: 기록 삭제](#d-기록-삭제)
    - [검색기능](#검색기능)
      - [월 검색](#월-검색)
      - [결제수단 검색](#결제수단-검색)
      - [항목별 내용 확인](#항목별-내용-확인)
      - [금액 내용 확인](#금액-내용-확인)
    - [파일 불러오기 및 저장](#파일-불러오기-및-저장)
      - [기록 저장](#기록-저장)
      - [기록 불러오기](#기록-불러오기)
    - [기타](#기타)
      - [메뉴 선택](#메뉴-선택)
      - [모든 기록 출력](#모든-기록-출력)
      - [데이터 선택 함수](#데이터-선택-함수)

---

### CRUD

#### C: 기록 추가 
> 기록을 추가 하고 싶을 때 사용하는 함수입니다.

```C
int createRecord(Record *r[], int count)
```
**리턴값:** (int) 성공여부
| 파라미터 | 설명 |
| --- | ---|
| `Record *r[]` | 기록을 담고있는 포인터 배열 |
| int count | 배열에 있는 총 `Record` 갯수 |

#### R: 기록 읽기 
> 기록을 읽고 싶을 때 사용하는 기능입니다.

```C
void readRecord(Record *r[], int count, int readIndex)
```
**리턴값:** 없음 
| 파라미터 | 설명 |
| --- | ---|
| `Record *r[]` | 기록을 담고있는 포인터 배열 |
| int count | 배열에 있는 총 `Record` 갯수 |
| int readIndex | 배열에서 읽을 index |

#### U: 기록 업데이트
> 기록을 업데이트 하고 싶을 때 사용하는 함수입니다.

```C
int updateRecord(Record *r[], int record_num)
```
**리턴값:** (int) 성공여부
| 파라미터 | 설명 |
| --- | ---|
| `Record *r[]` | 기록을 담고있는 포인터 배열 |
| int update | 배열에서 업데이트 할 인덱스 |

#### D: 기록 삭제
> 기록을 삭제하고 싶을 때 사용하는 함수입니다.

```C
void deleteRecord(Record *r[], int count, int delIndex)
```
**리턴값:** 없음
| 파라미터 | 설명 |
| --- | ---|
| `Record *r[]` | 기록을 담고있는 포인터 배열 |
| `int count` | 배열에 있는 총 `Record ` 갯수 |
| `int delIndex` | 삭제하고 싶은 `Record` 의 인덱스 번호 |


### 검색기능

#### 월 검색
> 해당 월에 기록된 모든 수입/지출 기록을 출력합니다.

```C
void printMonthRecords(Record r[], int count, char* yearmonth)
```
**리턴값:** 없음
| 파라미터 | 설명 |
| --- | ---|
| `Record r[]` | 기록을 담고있는 배열 |
| `int count` | 배열에 있는 총 `Record ` 갯수 |
| `char* yearmonth` | 검색하고 싶은 년-월 (형식 필수) |

#### 결제수단 검색
> 해당 결제 수단으로 등록된 모든 수입/지출 기록을 출력합니다.

```C
void printPaymentMethod(Record r[], int count, char paymentmethod)
```
**리턴값:** 없음
| 파라미터 | 설명 |
| --- | ---|
| `Record r[]` | 기록을 담고있는 배열 |
| `int count` | 배열에 있는 총 `Record ` 갯수 |
| `char paymentmethod` | 검색하고 싶은 결제수단 |

#### 항목별 내용 확인 
> 해당 항목을 가지고 있는 모든 수입/지출 기록을 출력합니다.

```C
void searchBreakdown(Record *r, char management_type[])
```
**리턴값:** 없음
| 파라미터 | 설명 |
| --- | ---|
| `Record r[]` | 기록을 담고있는 배열 |
| `int count` | 배열에 있는 총 `Record ` 갯수 |
| `char management_type[]` | 찾고 싶은 항목 |

#### 금액 내용 확인 
> 해당 금액을 가지고 있는 모든 수입/지출 기록을 출력합니다.

```C
void void searchPrice(Record *r, char management_type[])
```
**리턴값:** 없음
| 파라미터 | 설명 |
| --- | ---|
| `Record r[]` | 기록을 담고있는 배열 |
| `int count` | 배열에 있는 총 `Record ` 갯수 |
| `char management_type[]` | 찾고 싶은 항목 |



### 파일 불러오기 및 저장

#### 기록 저장
> 기록을 파일에 저장하고 싶을때 사용합니다.

```C
void save(Record r[], int count, char* filename)
```
**리턴값:** 없음
| 파라미터 | 설명 |
| --- | ---|
| `Record r[]` | 기록을 담고있는 배열 |
| `int count` | 배열에 있는 총 `Record ` 갯수 |
| `char* filename`| 저장할 파일 이름|

#### 기록 불러오기
> 파일에서 기록을 불러오고 싶을 때 사용합니다.

```C
void load(Record r[], int* count, char* filename)
```
**리턴값:** 없음
| 파라미터 | 설명 |
| --- | ---|
| `Record r[]` | 기록을 담고있는 배열 |
| `int* count` | 배열에 있는 총 `Record ` 갯수의 포인터 |
| `char* filename`| 저장할 파일 이름|

### 기타

#### 메뉴 선택 
> 사용자에게 메뉴 입력을 받습니다.

```C
int selectMenu()
```
**리턴값:** (int) 사용자가 선택한 입력값 
| 파라미터 | 설명 |
| --- | ---|
| 없음 |

#### 모든 기록 출력 
> 모든 기록을 출력하고 싶을 때 사용하는 함수입니다.

```C
void listRecord(Record *r[], int count) 
```
**리턴값:** 없음
| 파라미터 | 설명 |
| --- | ---|
| `Record *r[]` | 기록을 담고있는 포인터 배열 |
| int count | 배열에 있는 총 `Record` 갯수 |

#### 데이터 선택 함수 
> 모든 기록을 출력하고 싶을 때 사용하는 함수입니다.

```C
int selectDataNo(Record *r[], int count) 
```
**리턴값:** (int) 선택된 데이터
| 파라미터 | 설명 |
| --- | ---|
| `Record *r[]` | 기록을 담고있는 포인터 배열 |
| int count | 배열에 있는 총 `Record` 갯수 |