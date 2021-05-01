# OSS 미니 프로젝트 위키에 오신 것을 환영합니다.

팀원: 🥕 22000462 유정섭 🥕 21900048 권유리

## 설명

본 프로젝트는 수입과 지출 항목을 기록하는 기업 지출서를 프로그램화 해봤습니다.

## 함수

### CRUD

#### 기록 삭제
> 기록을 삭제하고 싶을 때 사용하는 함수입니다.

```C
void deleteRecord(Record r[], int count, int delIndex)
```
**리턴값:** 없음
| 파라미터 | 설명 |
| --- | ---|
| `Record r[]` | 기록을 담고있는 배열 |
| `int count` | 배열에 있는 총 `Record ` 갯수 |
| `int delIndex` | 삭제하고 싶은 `Record` 의 인덱스 번호 |


### 검색기능

#### 월 검색
> 해당 월에 기록된 모든 수입/지출 기록을 출력합니다.

```C
void printMonthRecords(Record r[], int count, char* yearmonth);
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
void printPaymentMethod(Record r[], int count, char paymentmethod);
```
**리턴값:** 없음
| 파라미터 | 설명 |
| --- | ---|
| `Record r[]` | 기록을 담고있는 배열 |
| `int count` | 배열에 있는 총 `Record ` 갯수 |
| `char paymentmethod` | 검색하고 싶은 결제수단 |

### 파일 불러오기 및 저장

#### 기록 저장
> 기록을 파일에 저장하고 싶을때 사용합니다.

```C
void save(Record r[], int count, char* filename);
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
void load(Record r[], int* count, char* filename);
```
**리턴값:** 없음
| 파라미터 | 설명 |
| --- | ---|
| `Record r[]` | 기록을 담고있는 배열 |
| `int* count` | 배열에 있는 총 `Record ` 갯수의 포인터 |
| `char* filename`| 저장할 파일 이름|