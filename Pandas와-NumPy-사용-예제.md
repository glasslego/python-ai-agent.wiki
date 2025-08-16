```python
# 설치: pip install pandas numpy matplotlib

import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
from datetime import datetime, timedelta

# 한글 폰트 설정 (matplotlib에서 한글 표시)
plt.rcParams['font.family'] = 'DejaVu Sans'  # 또는 시스템에 맞는 폰트

print("=== Pandas & NumPy 실전 활용 가이드 ===\n")

# ============================================
# 1. NumPy로 데이터 생성 → Pandas DataFrame으로 변환
# ============================================
print("1. NumPy로 데이터 생성하기")
print("-" * 40)

# 1-1. 정규분포 데이터 생성
np.random.seed(42)  # 재현 가능한 랜덤값

# 학생 성적 데이터 생성 (정규분포)
n_students = 1000
math_scores = np.random.normal(75, 15, n_students)  # 평균 75, 표준편차 15
science_scores = np.random.normal(80, 12, n_students)  # 평균 80, 표준편차 12
english_scores = np.random.normal(70, 18, n_students)  # 평균 70, 표준편차 18

# 점수가 0-100 범위를 벗어나지 않도록 조정
math_scores = np.clip(math_scores, 0, 100)
science_scores = np.clip(science_scores, 0, 100)
english_scores = np.clip(english_scores, 0, 100)

# DataFrame 생성
students_df = pd.DataFrame({
    'student_id': range(1, n_students + 1),
    'math': math_scores,
    'science': science_scores,
    'english': english_scores
})

print("생성된 학생 성적 데이터:")
print(students_df.head())
print(f"데이터 크기: {students_df.shape}")
print()

# ============================================
# 2. NumPy 함수로 새로운 컬럼 계산
# ============================================
print("2. NumPy 함수로 계산된 컬럼 추가")
print("-" * 40)

# 2-1. 평균, 표준편차 계산
students_df['average'] = np.mean(students_df[['math', 'science', 'english']], axis=1)
students_df['std_dev'] = np.std(students_df[['math', 'science', 'english']], axis=1)

# 2-2. 최고점, 최저점
students_df['max_score'] = np.max(students_df[['math', 'science', 'english']], axis=1)
students_df['min_score'] = np.min(students_df[['math', 'science', 'english']], axis=1)

# 2-3. 조건부 계산 (numpy.where 활용)
students_df['grade'] = np.where(students_df['average'] >= 90, 'A',
                       np.where(students_df['average'] >= 80, 'B',
                       np.where(students_df['average'] >= 70, 'C',
                       np.where(students_df['average'] >= 60, 'D', 'F'))))

print("계산된 컬럼들:")
print(students_df[['student_id', 'average', 'std_dev', 'grade']].head(10))
print()

# ============================================
# 3. 수학적 연산 (NumPy + Pandas)
# ============================================
print("3. 고급 수학적 연산")
print("-" * 40)

# 3-1. 로그 변환
students_df['math_log'] = np.log(students_df['math'] + 1)  # +1로 0 방지

# 3-2. 제곱근 변환
students_df['science_sqrt'] = np.sqrt(students_df['science'])

# 3-3. 지수 함수
students_df['english_exp'] = np.exp(students_df['english'] / 100)

# 3-4. 삼각함수 (점수를 각도로 변환)
students_df['math_sin'] = np.sin(np.radians(students_df['math']))

print("수학적 변환 결과:")
print(students_df[['math', 'math_log', 'math_sin']].head())
print()

# ============================================
# 4. 배열 연산과 브로드캐스팅
# ============================================
print("4. 배열 연산과 브로드캐스팅")
print("-" * 40)

# 4-1. 모든 점수에 가중치 적용
weights = np.array([0.4, 0.3, 0.3])  # 수학 40%, 과학 30%, 영어 30%
scores_array = students_df[['math', 'science', 'english']].values

# 브로드캐스팅을 이용한 가중평균 계산
students_df['weighted_avg'] = np.sum(scores_array * weights, axis=1)

# 4-2. 표준화 (Z-score)
for subject in ['math', 'science', 'english']:
    mean_score = np.mean(students_df[subject])
    std_score = np.std(students_df[subject])
    students_df[f'{subject}_zscore'] = (students_df[subject] - mean_score) / std_score

print("가중평균과 표준화 점수:")
print(students_df[['math', 'math_zscore', 'weighted_avg']].head())
print()

# ============================================
# 5. 시계열 데이터 처리
# ============================================
print("5. 시계열 데이터 생성 및 처리")
print("-" * 40)

# 5-1. 시간 데이터 생성
start_date = datetime(2024, 1, 1)
dates = [start_date + timedelta(days=i) for i in range(365)]

# 5-2. 시계열 패턴 생성 (트렌드 + 계절성 + 노이즈)
t = np.arange(365)
trend = 0.1 * t  # 선형 트렌드
seasonal = 10 * np.sin(2 * np.pi * t / 365)  # 연간 계절성
noise = np.random.normal(0, 2, 365)  # 노이즈

sales_data = 100 + trend + seasonal + noise

# DataFrame 생성
timeseries_df = pd.DataFrame({
    'date': dates,
    'sales': sales_data
})
timeseries_df['date'] = pd.to_datetime(timeseries_df['date'])
timeseries_df.set_index('date', inplace=True)

print("시계열 데이터:")
print(timeseries_df.head())
print()

# 5-3. 이동평균 계산
timeseries_df['ma_7'] = timeseries_df['sales'].rolling(window=7).mean()
timeseries_df['ma_30'] = timeseries_df['sales'].rolling(window=30).mean()

# 5-4. 차분 계산
timeseries_df['sales_diff'] = timeseries_df['sales'].diff()

# 5-5. 백분위수 계산
timeseries_df['sales_percentile'] = timeseries_df['sales'].rank(pct=True)

print("시계열 분석 결과:")
print(timeseries_df[['sales', 'ma_7', 'ma_30', 'sales_diff']].head(10))
print()

# ============================================
# 6. 고급 집계 및 그룹화
# ============================================
print("6. NumPy 함수를 활용한 고급 집계")
print("-" * 40)

# 성적 등급별 분석
grade_analysis = students_df.groupby('grade').agg({
    'math': [np.mean, np.std, np.median, np.min, np.max],
    'science': [np.mean, np.std, np.median],
    'english': [np.mean, np.std, np.median],
    'average': [np.mean, np.std]
})

print("등급별 상세 분석:")
print(grade_analysis.round(2))
print()

# ============================================
# 7. 이상치 탐지 및 처리
# ============================================
print("7. 이상치 탐지 및 처리")
print("-" * 40)

def detect_outliers(data, threshold=3):
    """Z-score를 이용한 이상치 탐지"""
    z_scores = np.abs((data - np.mean(data)) / np.std(data))
    return z_scores > threshold

# 각 과목별 이상치 탐지
for subject in ['math', 'science', 'english']:
    outliers = detect_outliers(students_df[subject])
    students_df[f'{subject}_outlier'] = outliers
    print(f"{subject} 이상치 개수: {np.sum(outliers)}")

# IQR을 이용한 이상치 탐지
def detect_outliers_iqr(data):
    """IQR을 이용한 이상치 탐지"""
    Q1 = np.percentile(data, 25)
    Q3 = np.percentile(data, 75)
    IQR = Q3 - Q1
    lower_bound = Q1 - 1.5 * IQR
    upper_bound = Q3 + 1.5 * IQR
    return (data < lower_bound) | (data > upper_bound)

students_df['math_outlier_iqr'] = detect_outliers_iqr(students_df['math'])
print(f"수학 점수 IQR 이상치: {np.sum(students_df['math_outlier_iqr'])}개")
print()

# ============================================
# 8. 상관관계 분석
# ============================================
print("8. 상관관계 분석")
print("-" * 40)

# 상관계수 행렬 계산
correlation_matrix = np.corrcoef([
    students_df['math'].values,
    students_df['science'].values, 
    students_df['english'].values
])

corr_df = pd.DataFrame(
    correlation_matrix,
    index=['Math', 'Science', 'English'],
    columns=['Math', 'Science', 'English']
)

print("과목별 상관관계:")
print(corr_df.round(3))
print()

# ============================================
# 9. 데이터 변환 및 정규화
# ============================================
print("9. 데이터 정규화 방법들")
print("-" * 40)

# Min-Max 정규화
def min_max_normalize(data):
    return (data - np.min(data)) / (np.max(data) - np.min(data))

# Standard 정규화 (Z-score)
def standard_normalize(data):
    return (data - np.mean(data)) / np.std(data)

# Robust 정규화 (중앙값과 MAD 사용)
def robust_normalize(data):
    median = np.median(data)
    mad = np.median(np.abs(data - median))
    return (data - median) / mad

# 정규화 적용
students_df['math_minmax'] = min_max_normalize(students_df['math'])
students_df['math_standard'] = standard_normalize(students_df['math'])
students_df['math_robust'] = robust_normalize(students_df['math'])

print("다양한 정규화 결과:")
print(students_df[['math', 'math_minmax', 'math_standard', 'math_robust']].head())
print()

# ============================================
# 10. 성능 최적화 팁
# ============================================
print("10. 성능 최적화 - NumPy vs Pandas")
print("-" * 40)

# 대용량 데이터 생성
large_data = pd.DataFrame({
    'values': np.random.randn(100000)
})

# NumPy 방식 (빠름)
import time

start = time.time()
result_numpy = np.sqrt(large_data['values'].values)
numpy_time = time.time() - start

# Pandas 방식 (상대적으로 느림)
start = time.time()
result_pandas = large_data['values'].apply(np.sqrt)
pandas_time = time.time() - start

print(f"NumPy 방식 시간: {numpy_time:.4f}초")
print(f"Pandas apply 시간: {pandas_time:.4f}초")
print(f"NumPy가 {pandas_time/numpy_time:.1f}배 빠름")
print()

# ============================================
# 11. 실전 예제 - 포트폴리오 분석
# ============================================
print("11. 실전 예제 - 투자 포트폴리오 분석")
print("-" * 40)

# 주식 수익률 데이터 시뮬레이션
np.random.seed(123)
n_days = 252  # 1년 거래일
n_stocks = 5

# 주식별 일일 수익률 생성 (정규분포)
returns_data = np.random.multivariate_normal(
    mean=[0.001, 0.0008, 0.0012, 0.0005, 0.0015],  # 일평균 수익률
    cov=np.array([
        [0.0004, 0.0001, 0.0002, 0.0001, 0.0002],
        [0.0001, 0.0003, 0.0001, 0.0001, 0.0001], 
        [0.0002, 0.0001, 0.0005, 0.0002, 0.0002],
        [0.0001, 0.0001, 0.0002, 0.0002, 0.0001],
        [0.0002, 0.0001, 0.0002, 0.0001, 0.0006]
    ]),  # 공분산 행렬
    size=n_days
)

portfolio_df = pd.DataFrame(
    returns_data,
    columns=['Stock_A', 'Stock_B', 'Stock_C', 'Stock_D', 'Stock_E']
)

# 누적 수익률 계산
portfolio_df['cumulative_A'] = (1 + portfolio_df['Stock_A']).cumprod()
portfolio_df['cumulative_B'] = (1 + portfolio_df['Stock_B']).cumprod()

# 포트폴리오 가중치
weights = np.array([0.2, 0.2, 0.2, 0.2, 0.2])  # 균등 가중

# 포트폴리오 일일 수익률
portfolio_df['portfolio_return'] = np.dot(portfolio_df[['Stock_A', 'Stock_B', 'Stock_C', 'Stock_D', 'Stock_E']], weights)

# 포트폴리오 누적 수익률
portfolio_df['portfolio_cumulative'] = (1 + portfolio_df['portfolio_return']).cumprod()

# 리스크 지표 계산
portfolio_volatility = np.std(portfolio_df['portfolio_return']) * np.sqrt(252)  # 연간 변동성
portfolio_sharpe = (np.mean(portfolio_df['portfolio_return']) * 252) / portfolio_volatility  # 샤프 지수

print("포트폴리오 분석 결과:")
print(f"연간 수익률: {np.mean(portfolio_df['portfolio_return']) * 252 * 100:.2f}%")
print(f"연간 변동성: {portfolio_volatility * 100:.2f}%")
print(f"샤프 지수: {portfolio_sharpe:.3f}")
print(f"최대 일일 손실: {np.min(portfolio_df['portfolio_return']) * 100:.2f}%")
print(f"최대 일일 수익: {np.max(portfolio_df['portfolio_return']) * 100:.2f}%")

print("\n포트폴리오 데이터 샘플:")
print(portfolio_df[['Stock_A', 'Stock_B', 'portfolio_return', 'portfolio_cumulative']].head())
print()

# ============================================
# 12. 요약 및 팁
# ============================================
print("12. Pandas & NumPy 활용 팁")
print("-" * 40)

print("✅ 성능 최적화 팁:")
print("1. 벡터화 연산 사용 (apply 대신 NumPy 함수)")
print("2. .values로 NumPy 배열 접근")
print("3. 브로드캐스팅 활용")
print("4. 메모리 효율적인 데이터 타입 선택")

print("\n✅ 실무에서 자주 사용하는 패턴:")
print("1. np.where() - 조건부 값 할당")
print("2. np.clip() - 값의 범위 제한") 
print("3. np.percentile() - 백분위수 계산")
print("4. np.corrcoef() - 상관관계 분석")
print("5. rolling().apply() - 이동 윈도우 계산")

print("\n🚀 고급 활용:")
print("- 시계열 분석 (ARIMA, 계절성)")
print("- 머신러닝 전처리")
print("- 금융 데이터 분석")
print("- 이미지/신호 처리")
```