
`datetime은 Python 내장 라이브러리 (별도 설치 불필요)`

```python
from datetime import datetime, date, time, timedelta, timezone
import calendar
import time as time_module  # time 모듈과 구분하기 위해

print("=== Python datetime 라이브러리 완벽 가이드 ===\n")

# ============================================
# 1. datetime 라이브러리 기본 개념
# ============================================
print("1. datetime 라이브러리 기본 개념")
print("-" * 40)

print("📅 datetime 라이브러리 주요 클래스:")
print("• datetime: 날짜와 시간을 함께 표현")
print("• date: 날짜만 표현 (년, 월, 일)")
print("• time: 시간만 표현 (시, 분, 초, 마이크로초)")
print("• timedelta: 시간 간격을 표현")
print("• timezone: 시간대 정보")
print()

# ============================================
# 2. 현재 날짜와 시간 구하기
# ============================================
print("2. 현재 날짜와 시간 구하기")
print("-" * 40)

# 현재 날짜와 시간
now = datetime.now()
print(f"현재 날짜와 시간: {now}")
print(f"타입: {type(now)}")

# 현재 날짜만
today = date.today()
print(f"오늘 날짜: {today}")
print(f"타입: {type(today)}")

# UTC 기준 현재 시간
utc_now = datetime.utcnow()
print(f"UTC 현재 시간: {utc_now}")

# 타임스탬프 (UNIX 시간)
timestamp = datetime.now().timestamp()
print(f"현재 타임스탬프: {timestamp}")
print()

# ============================================
# 3. 특정 날짜와 시간 만들기
# ============================================
print("3. 특정 날짜와 시간 만들기")
print("-" * 40)

# 3-1. datetime 객체 직접 생성
specific_datetime = datetime(2024, 12, 25, 15, 30, 45)  # 년, 월, 일, 시, 분, 초
print(f"크리스마스 특정 시간: {specific_datetime}")

# 3-2. date 객체 생성
specific_date = date(2024, 12, 25)  # 년, 월, 일
print(f"크리스마스 날짜: {specific_date}")

# 3-3. time 객체 생성
specific_time = time(15, 30, 45)  # 시, 분, 초
print(f"특정 시간: {specific_time}")

# 3-4. 문자열에서 datetime 생성 (strptime)
date_string = "2024-12-25 15:30:45"
parsed_date = datetime.strptime(date_string, "%Y-%m-%d %H:%M:%S")
print(f"문자열에서 파싱: {parsed_date}")

# 다양한 날짜 형식 파싱 예제
date_formats = [
    ("2024/12/25", "%Y/%m/%d"),
    ("25-12-2024", "%d-%m-%Y"),
    ("Dec 25, 2024", "%b %d, %Y"),
    ("2024년 12월 25일", "%Y년 %m월 %d일")
]

print("\n다양한 형식 파싱:")
for date_str, format_str in date_formats:
    try:
        parsed = datetime.strptime(date_str, format_str)
        print(f"'{date_str}' → {parsed}")
    except:
        print(f"'{date_str}' → 파싱 실패")
print()

# ============================================
# 4. 날짜/시간 정보 추출하기
# ============================================
print("4. 날짜/시간 정보 추출하기")
print("-" * 40)

sample_datetime = datetime(2024, 12, 25, 15, 30, 45, 123456)
print(f"샘플 날짜시간: {sample_datetime}")

# 개별 구성요소 추출
print(f"년도: {sample_datetime.year}")
print(f"월: {sample_datetime.month}")
print(f"일: {sample_datetime.day}")
print(f"시간: {sample_datetime.hour}")
print(f"분: {sample_datetime.minute}")
print(f"초: {sample_datetime.second}")
print(f"마이크로초: {sample_datetime.microsecond}")

# 요일 정보
print(f"요일 (숫자): {sample_datetime.weekday()}")  # 월요일=0, 일요일=6
print(f"요일 (ISO): {sample_datetime.isoweekday()}")  # 월요일=1, 일요일=7

# 요일을 한글로 표시
weekdays = ['월요일', '화요일', '수요일', '목요일', '금요일', '토요일', '일요일']
print(f"요일 (한글): {weekdays[sample_datetime.weekday()]}")

# 몇 번째 날인지
print(f"올해의 몇 번째 날: {sample_datetime.timetuple().tm_yday}")

# 주차 정보
week_number = sample_datetime.isocalendar()[1]
print(f"올해의 몇 번째 주: {week_number}")
print()

# ============================================
# 5. 날짜/시간 형식 변환 (strftime)
# ============================================
print("5. 날짜/시간 형식 변환 (strftime)")
print("-" * 40)

now = datetime.now()
print(f"원본: {now}")

# 다양한 형식으로 변환
formats = {
    "기본": now.strftime("%Y-%m-%d %H:%M:%S"),
    "한국식": now.strftime("%Y년 %m월 %d일 %H시 %M분"),
    "영문 긴 형식": now.strftime("%B %d, %Y at %I:%M %p"),
    "영문 짧은 형식": now.strftime("%b %d, %Y"),
    "ISO 형식": now.isoformat(),
    "날짜만": now.strftime("%Y-%m-%d"),
    "시간만": now.strftime("%H:%M:%S"),
    "12시간 형식": now.strftime("%I:%M:%S %p"),
    "요일 포함": now.strftime("%A, %B %d, %Y")
}

for description, formatted in formats.items():
    print(f"{description}: {formatted}")

print("\n📝 주요 형식 코드:")
print("• %Y: 4자리 년도 (2024)")
print("• %y: 2자리 년도 (24)")
print("• %m: 월 (01-12)")
print("• %d: 일 (01-31)")
print("• %H: 시간 24시간 형식 (00-23)")
print("• %I: 시간 12시간 형식 (01-12)")
print("• %M: 분 (00-59)")
print("• %S: 초 (00-59)")
print("• %p: AM/PM")
print("• %A: 요일 전체 이름 (Monday)")
print("• %a: 요일 축약 이름 (Mon)")
print("• %B: 월 전체 이름 (January)")
print("• %b: 월 축약 이름 (Jan)")
print()

# ============================================
# 6. 날짜/시간 계산 (timedelta)
# ============================================
print("6. 날짜/시간 계산 (timedelta)")
print("-" * 40)

# timedelta로 시간 간격 표현
one_day = timedelta(days=1)
one_week = timedelta(weeks=1)
one_hour = timedelta(hours=1)
mixed_delta = timedelta(days=7, hours=3, minutes=30, seconds=15)

print(f"하루: {one_day}")
print(f"일주일: {one_week}")
print(f"한 시간: {one_hour}")
print(f"복합 시간: {mixed_delta}")

# 날짜 계산
today = datetime.now()
yesterday = today - timedelta(days=1)
tomorrow = today + timedelta(days=1)
next_week = today + timedelta(weeks=1)
next_month = today + timedelta(days=30)  # 근사치

print(f"\n오늘: {today.strftime('%Y-%m-%d %H:%M')}")
print(f"어제: {yesterday.strftime('%Y-%m-%d %H:%M')}")
print(f"내일: {tomorrow.strftime('%Y-%m-%d %H:%M')}")
print(f"다음 주: {next_week.strftime('%Y-%m-%d %H:%M')}")
print(f"다음 달(30일 후): {next_month.strftime('%Y-%m-%d %H:%M')}")

# 두 날짜 사이의 차이 계산
birthday = datetime(2024, 1, 1)
days_passed = today - birthday
print(f"\n2024년 1월 1일부터 지난 시간: {days_passed}")
print(f"지난 일수: {days_passed.days}일")
print(f"총 초: {days_passed.total_seconds()}초")

# D-Day 계산
christmas = datetime(2024, 12, 25)
days_to_christmas = christmas - today
if days_to_christmas.days > 0:
    print(f"크리스마스까지: {days_to_christmas.days}일 남음")
else:
    print(f"크리스마스가 {abs(days_to_christmas.days)}일 전에 지났습니다")
print()

# ============================================
# 7. 실전 활용 예제들
# ============================================
print("7. 실전 활용 예제들")
print("-" * 40)

# 7-1. 나이 계산기
def calculate_age(birth_date):
    """생년월일로 나이 계산"""
    today = date.today()
    age = today.year - birth_date.year
    
    # 생일이 아직 안 지났으면 나이에서 1을 뺌
    if today.month < birth_date.month or (today.month == birth_date.month and today.day < birth_date.day):
        age -= 1
    
    return age

birth_date = date(1990, 5, 15)
age = calculate_age(birth_date)
print(f"생년월일 {birth_date}인 사람의 나이: {age}세")

# 7-2. 근무 시간 계산
def calculate_work_hours(start_time, end_time):
    """근무 시간 계산"""
    work_duration = end_time - start_time
    hours = work_duration.total_seconds() / 3600
    return hours

start_work = datetime(2024, 8, 17, 9, 0)  # 오전 9시 출근
end_work = datetime(2024, 8, 17, 18, 30)  # 오후 6시 30분 퇴근
work_hours = calculate_work_hours(start_work, end_work)
print(f"근무 시간: {work_hours}시간")

# 7-3. 월말 날짜 구하기
def get_last_day_of_month(year, month):
    """해당 월의 마지막 날 구하기"""
    next_month = month + 1 if month < 12 else 1
    next_year = year if month < 12 else year + 1
    last_day = date(next_year, next_month, 1) - timedelta(days=1)
    return last_day

last_day = get_last_day_of_month(2024, 2)  # 2024년 2월 (윤년)
print(f"2024년 2월의 마지막 날: {last_day}")

# 7-4. 다음 월요일 찾기
def get_next_monday():
    """다음 월요일 날짜 구하기"""
    today = date.today()
    days_until_monday = (7 - today.weekday()) % 7
    if days_until_monday == 0:  # 오늘이 월요일이면 다음 월요일
        days_until_monday = 7
    next_monday = today + timedelta(days=days_until_monday)
    return next_monday

next_monday = get_next_monday()
print(f"다음 월요일: {next_monday}")

# 7-5. 특정 요일의 날짜들 구하기
def get_all_mondays_in_month(year, month):
    """특정 달의 모든 월요일 날짜 구하기"""
    mondays = []
    first_day = date(year, month, 1)
    
    # 첫 번째 월요일 찾기
    days_to_monday = (7 - first_day.weekday()) % 7
    first_monday = first_day + timedelta(days=days_to_monday)
    
    # 해당 월의 모든 월요일 찾기
    current = first_monday
    while current.month == month:
        mondays.append(current)
        current += timedelta(weeks=1)
    
    return mondays

mondays_in_august = get_all_mondays_in_month(2024, 8)
print(f"2024년 8월의 모든 월요일: {mondays_in_august}")
print()

# ============================================
# 8. 시간대(Timezone) 다루기
# ============================================
print("8. 시간대(Timezone) 다루기")
print("-" * 40)

# UTC 시간대
utc_time = datetime.now(timezone.utc)
print(f"UTC 시간: {utc_time}")

# 한국 시간대 (UTC+9)
korea_tz = timezone(timedelta(hours=9))
korea_time = datetime.now(korea_tz)
print(f"한국 시간: {korea_time}")

# 시간대 변환
utc_dt = datetime(2024, 8, 17, 12, 0, tzinfo=timezone.utc)
korea_dt = utc_dt.astimezone(korea_tz)
print(f"UTC {utc_dt} → 한국 시간 {korea_dt}")

# 다른 시간대들
timezones = {
    "뉴욕": timezone(timedelta(hours=-5)),  # EST
    "런던": timezone(timedelta(hours=0)),   # GMT
    "도쿄": timezone(timedelta(hours=9)),   # JST
    "시드니": timezone(timedelta(hours=11)) # AEDT
}

base_time = datetime(2024, 8, 17, 12, 0, tzinfo=timezone.utc)
print(f"\nUTC 정오 시간: {base_time}")
for city, tz in timezones.items():
    local_time = base_time.astimezone(tz)
    print(f"{city}: {local_time.strftime('%H:%M')}")
print()

# ============================================
# 9. 달력 정보 활용 (calendar 모듈)
# ============================================
print("9. 달력 정보 활용")
print("-" * 40)

# 달력 출력
print("2024년 8월 달력:")
print(calendar.month(2024, 8))

# 윤년 확인
print(f"2024년은 윤년인가? {calendar.isleap(2024)}")
print(f"2023년은 윤년인가? {calendar.isleap(2023)}")

# 월의 일수
print(f"2024년 2월의 일수: {calendar.monthrange(2024, 2)[1]}일")
print(f"2023년 2월의 일수: {calendar.monthrange(2023, 2)[1]}일")

# 요일 이름
print(f"월요일의 번호: {calendar.MONDAY}")
print(f"일요일의 번호: {calendar.SUNDAY}")
print()

# ============================================
# 10. 성능과 시간 측정
# ============================================
print("10. 성능과 시간 측정")
print("-" * 40)

# 코드 실행 시간 측정
start_time = datetime.now()

# 시간이 걸리는 작업 시뮬레이션
time_module.sleep(0.1)  # 0.1초 대기

end_time = datetime.now()
execution_time = end_time - start_time

print(f"시작 시간: {start_time}")
print(f"종료 시간: {end_time}")
print(f"실행 시간: {execution_time}")
print(f"실행 시간 (초): {execution_time.total_seconds()}")

# 더 정확한 시간 측정을 위한 방법
import time
start = time.perf_counter()
time.sleep(0.1)
end = time.perf_counter()
print(f"perf_counter 사용: {end - start:.4f}초")
print()

# ============================================
# 11. 로그용 타임스탬프 생성
# ============================================
print("11. 로그용 타임스탬프 생성")
print("-" * 40)

# 다양한 로그 형식
now = datetime.now()

log_formats = {
    "표준 로그": now.strftime("%Y-%m-%d %H:%M:%S"),
    "ISO 형식": now.isoformat(),
    "파일명용": now.strftime("%Y%m%d_%H%M%S"),
    "밀리초 포함": now.strftime("%Y-%m-%d %H:%M:%S.%f")[:-3],
    "타임존 포함": now.strftime("%Y-%m-%d %H:%M:%S %z"),
    "RFC 형식": now.strftime("%a, %d %b %Y %H:%M:%S")
}

for description, formatted in log_formats.items():
    print(f"{description}: {formatted}")

# 로그 생성 함수 예제
def create_log_message(level, message):
    """로그 메시지 생성"""
    timestamp = datetime.now().strftime("%Y-%m-%d %H:%M:%S")
    return f"[{timestamp}] {level}: {message}"

print(f"\n로그 예제:")
print(create_log_message("INFO", "프로그램 시작"))
print(create_log_message("WARNING", "메모리 사용량 높음"))
print(create_log_message("ERROR", "데이터베이스 연결 실패"))
print()

# ============================================
# 12. 실무에서 자주 사용하는 패턴들
# ============================================
print("12. 실무에서 자주 사용하는 패턴들")
print("-" * 40)

# 12-1. 날짜 범위 생성
def date_range(start_date, end_date):
    """시작일부터 종료일까지의 모든 날짜 생성"""
    current = start_date
    while current <= end_date:
        yield current
        current += timedelta(days=1)

start = date(2024, 8, 15)
end = date(2024, 8, 20)
print("날짜 범위:")
for d in date_range(start, end):
    print(f"  {d} ({weekdays[d.weekday()]})")

# 12-2. 비즈니스 데이 계산 (주말 제외)
def add_business_days(start_date, days):
    """비즈니스 데이 추가 (주말 제외)"""
    current = start_date
    added_days = 0
    
    while added_days < days:
        current += timedelta(days=1)
        if current.weekday() < 5:  # 월~금 (0~4)
            added_days += 1
    
    return current

business_day = add_business_days(date.today(), 5)
print(f"\n오늘부터 5 영업일 후: {business_day}")

# 12-3. 월 첫째 날, 마지막 날
def get_month_boundaries(year, month):
    """월의 첫째 날과 마지막 날"""
    first_day = date(year, month, 1)
    if month == 12:
        last_day = date(year + 1, 1, 1) - timedelta(days=1)
    else:
        last_day = date(year, month + 1, 1) - timedelta(days=1)
    return first_day, last_day

first, last = get_month_boundaries(2024, 8)
print(f"2024년 8월: {first} ~ {last}")

# 12-4. 데이터 백업용 날짜 폴더명
def get_backup_folder_name():
    """백업용 폴더명 생성"""
    now = datetime.now()
    return f"backup_{now.strftime('%Y%m%d_%H%M%S')}"

backup_folder = get_backup_folder_name()
print(f"백업 폴더명: {backup_folder}")
print()

# ============================================
# 13. 주의사항과 팁
# ============================================
print("13. 주의사항과 팁")
print("-" * 40)

print("⚠️ 주의사항:")
print("1. 시간대 정보가 없는 datetime은 naive 객체라고 함")
print("2. naive 객체와 aware 객체는 직접 비교할 수 없음")
print("3. 윤년과 월말 계산시 주의 필요")
print("4. 문자열 파싱시 형식이 정확히 맞아야 함")

print("\n✅ 유용한 팁:")
print("1. isoformat()은 JSON 호환 문자열 생성")
print("2. timestamp()로 UNIX 시간 변환 가능")
print("3. replace()로 특정 구성요소만 변경 가능")
print("4. 성능이 중요한 곳에서는 time 모듈 사용")

# replace() 예제
sample_date = datetime(2024, 8, 17, 15, 30, 45)
new_date = sample_date.replace(year=2025, hour=10)
print(f"\nreplace() 예제:")
print(f"원본: {sample_date}")
print(f"변경: {new_date}")

print("\n🚀 고급 활용:")
print("• dateutil 라이브러리: 더 강력한 날짜 파싱")
print("• pytz 라이브러리: 더 정확한 시간대 처리")
print("• arrow 라이브러리: 더 간편한 날짜 조작")
print("• pandas: 시계열 데이터 분석")

print("\n📚 자주 사용하는 형식 코드 요약:")
print("• %Y-%m-%d: 2024-08-17 (ISO 날짜)")
print("• %Y-%m-%d %H:%M:%S: 2024-08-17 15:30:45 (표준 로그)")
print("• %B %d, %Y: August 17, 2024 (영문 긴 형식)")
print("• %Y%m%d: 20240817 (파일명용)")
```

## 핵심 개념 요약

### 📅 **주요 클래스**
- **datetime**: 날짜 + 시간 (가장 많이 사용)
- **date**: 날짜만
- **time**: 시간만  
- **timedelta**: 시간 간격
- **timezone**: 시간대

### 🔧 **핵심 기능들**

**1. 현재 시간 구하기**
```python
datetime.now()     # 현재 날짜+시간
date.today()       # 오늘 날짜
```

**2. 특정 날짜 만들기**
```python
datetime(2024, 12, 25, 15, 30)  # 직접 생성
datetime.strptime("2024-12-25", "%Y-%m-%d")  # 문자열 파싱
```

**3. 형식 변환**
```python
dt.strftime("%Y-%m-%d %H:%M:%S")  # datetime → 문자열
```

**4. 날짜 계산**
```python
today + timedelta(days=7)  # 일주일 후
end_date - start_date      # 기간 계산
```

### 💡 **실무 활용 패턴**

**로그 타임스탬프**
```python
datetime.now().strftime("%Y-%m-%d %H:%M:%S")
```

**나이 계산**
```python
today.year - birth_year - (생일 안 지났으면 1)
```

**비즈니스 데이 계산**
```python
weekday() < 5  # 월~금 체크
```

**파일명용 날짜**
```python
datetime.now().strftime("%Y%m%d_%H%M%S")
```

## 자주 사용하는 형식 코드

- `%Y`: 4자리 년도 (2024)
- `%m`: 월 (01-12)  
- `%d`: 일 (01-31)
- `%H`: 24시간 형식 시간 (00-23)
- `%M`: 분 (00-59)
- `%S`: 초 (00-59)
- `%A`: 요일 전체 (Monday)
- `%B`: 월 전체 (January)