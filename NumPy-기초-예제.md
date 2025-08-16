```python

import numpy as np
import time

print("=== NumPy 기초 완벽 가이드 ===\n")

# ============================================
# 1. NumPy란? 기본 개념
# ============================================
print("1. NumPy 기본 개념")
print("-" * 30)

print("NumPy (Numerical Python):")
print("• 과학 계산을 위한 핵심 라이브러리")
print("• N차원 배열 객체 (ndarray) 제공")
print("• C로 구현되어 Python 리스트보다 훨씬 빠름")
print("• 벡터화 연산 지원")
print("• 선형대수, 푸리에 변환, 난수 생성 등 다양한 기능\n")

# 파이썬 리스트 vs NumPy 배열 비교
python_list = [1, 2, 3, 4, 5]
numpy_array = np.array([1, 2, 3, 4, 5])

print("Python 리스트:", python_list, type(python_list))
print("NumPy 배열:", numpy_array, type(numpy_array))
print()

# ============================================
# 2. 배열 생성 방법들
# ============================================
print("2. 배열 생성 방법들")
print("-" * 30)

# 2-1. 리스트로부터 생성
arr1 = np.array([1, 2, 3, 4, 5])
print("1차원 배열:", arr1)

# 2-2. 2차원 배열 생성
arr2d = np.array([[1, 2, 3], [4, 5, 6]])
print("2차원 배열:")
print(arr2d)

# 2-3. 3차원 배열 생성
arr3d = np.array([[[1, 2], [3, 4]], [[5, 6], [7, 8]]])
print("3차원 배열:")
print(arr3d)
print()

# 2-4. 특수한 배열 생성 함수들
print("특수 배열 생성:")

# 영배열 (zeros)
zeros = np.zeros(5)
print("영배열:", zeros)

zeros_2d = np.zeros((3, 4))
print("2차원 영배열:")
print(zeros_2d)

# 일배열 (ones)
ones = np.ones(5)
print("일배열:", ones)

# 단위행렬 (identity matrix)
identity = np.eye(3)
print("단위행렬:")
print(identity)

# 연속된 수 생성 (arange)
arange_arr = np.arange(0, 10, 2)  # 시작, 끝(미포함), 간격
print("arange로 생성:", arange_arr)

# 균등분할 (linspace)
linspace_arr = np.linspace(0, 1, 5)  # 0부터 1까지 5개로 균등분할
print("linspace로 생성:", linspace_arr)

# 랜덤 배열
random_arr = np.random.random(5)  # 0~1 사이 랜덤값
print("랜덤 배열:", random_arr)
print()

# ============================================
# 3. 배열의 속성 (Shape, Size, Dtype)
# ============================================
print("3. 배열의 속성")
print("-" * 30)

sample_array = np.array([[1, 2, 3, 4], [5, 6, 7, 8], [9, 10, 11, 12]])

print("배열:")
print(sample_array)
print(f"차원 (ndim): {sample_array.ndim}")
print(f"모양 (shape): {sample_array.shape}")  # (행, 열)
print(f"크기 (size): {sample_array.size}")    # 전체 원소 개수
print(f"데이터 타입 (dtype): {sample_array.dtype}")
print(f"각 원소 크기 (itemsize): {sample_array.itemsize} bytes")
print()

# 데이터 타입 지정
int_array = np.array([1, 2, 3], dtype=np.int32)
float_array = np.array([1, 2, 3], dtype=np.float64)
print("정수형 배열:", int_array, int_array.dtype)
print("실수형 배열:", float_array, float_array.dtype)
print()

# ============================================
# 4. 배열 인덱싱과 슬라이싱
# ============================================
print("4. 배열 인덱싱과 슬라이싱")
print("-" * 30)

arr = np.array([0, 1, 2, 3, 4, 5, 6, 7, 8, 9])

# 기본 인덱싱
print("원본 배열:", arr)
print("첫 번째 원소:", arr[0])
print("마지막 원소:", arr[-1])

# 슬라이싱
print("처음 5개:", arr[:5])
print("3번째부터 7번째까지:", arr[3:8])
print("짝수 인덱스:", arr[::2])
print("역순:", arr[::-1])
print()

# 2차원 배열 인덱싱
arr2d = np.array([[1, 2, 3], [4, 5, 6], [7, 8, 9]])
print("2차원 배열:")
print(arr2d)
print("첫 번째 행:", arr2d[0])
print("첫 번째 열:", arr2d[:, 0])
print("특정 원소 (1행 2열):", arr2d[1, 2])
print("부분 행렬:", arr2d[0:2, 1:3])
print()

# ============================================
# 5. 배열 연산 (벡터화)
# ============================================
print("5. 배열 연산 (벡터화)")
print("-" * 30)

a = np.array([1, 2, 3, 4])
b = np.array([5, 6, 7, 8])

print("배열 a:", a)
print("배열 b:", b)

# 기본 산술 연산
print("덧셈 (a + b):", a + b)
print("뺄셈 (a - b):", a - b)
print("곱셈 (a * b):", a * b)
print("나눗셈 (a / b):", a / b)
print("거듭제곱 (a ** 2):", a ** 2)
print()

# 스칼라와의 연산 (브로드캐스팅)
print("스칼라와의 연산:")
print("a + 10:", a + 10)
print("a * 2:", a * 2)
print()

# 비교 연산
print("비교 연산:")
print("a > 2:", a > 2)
print("a == 3:", a == 3)
print()

# ============================================
# 6. 유용한 수학 함수들
# ============================================
print("6. 수학 함수들")
print("-" * 30)

data = np.array([1, 4, 9, 16, 25])
print("원본 데이터:", data)

# 기본 수학 함수
print("제곱근:", np.sqrt(data))
print("로그:", np.log(data))
print("지수:", np.exp(np.array([1, 2, 3])))

# 삼각함수
angles = np.array([0, np.pi/6, np.pi/4, np.pi/3, np.pi/2])
print("각도:", angles)
print("sin 값:", np.sin(angles))
print("cos 값:", np.cos(angles))
print()

# 반올림 함수
decimal_arr = np.array([1.2, 2.7, 3.1, 4.9])
print("원본:", decimal_arr)
print("반올림:", np.round(decimal_arr))
print("올림:", np.ceil(decimal_arr))
print("내림:", np.floor(decimal_arr))
print()

# ============================================
# 7. 통계 함수들
# ============================================
print("7. 통계 함수들")
print("-" * 30)

data = np.array([[1, 2, 3], [4, 5, 6], [7, 8, 9]])
print("데이터:")
print(data)

print(f"합계: {np.sum(data)}")
print(f"평균: {np.mean(data)}")
print(f"중앙값: {np.median(data)}")
print(f"표준편차: {np.std(data)}")
print(f"분산: {np.var(data)}")
print(f"최댓값: {np.max(data)}")
print(f"최솟값: {np.min(data)}")
print(f"최댓값 인덱스: {np.argmax(data)}")
print(f"최솟값 인덱스: {np.argmin(data)}")

# 축(axis)별 계산
print("\n축별 계산:")
print("각 열의 합계:", np.sum(data, axis=0))  # 세로 방향
print("각 행의 합계:", np.sum(data, axis=1))  # 가로 방향
print()

# ============================================
# 8. 배열 모양 변경
# ============================================
print("8. 배열 모양 변경")
print("-" * 30)

original = np.arange(12)
print("원본 배열:", original)

# reshape: 모양 변경
reshaped = original.reshape(3, 4)
print("3x4로 변경:")
print(reshaped)

reshaped_3d = original.reshape(2, 2, 3)
print("2x2x3으로 변경:")
print(reshaped_3d)

# flatten: 1차원으로 평탄화
flattened = reshaped.flatten()
print("평탄화:", flattened)

# transpose: 전치
transposed = reshaped.T
print("전치:")
print(transposed)
print()

# ============================================
# 9. 배열 합치기와 분할하기
# ============================================
print("9. 배열 합치기와 분할")
print("-" * 30)

arr1 = np.array([1, 2, 3])
arr2 = np.array([4, 5, 6])

# concatenate: 배열 합치기
combined = np.concatenate([arr1, arr2])
print("배열 합치기:", combined)

# stack: 새로운 축으로 쌓기
stacked = np.stack([arr1, arr2])
print("세로로 쌓기:")
print(stacked)

horizontal_stack = np.hstack([arr1, arr2])
print("가로로 합치기:", horizontal_stack)

vertical_stack = np.vstack([arr1, arr2])
print("세로로 합치기:")
print(vertical_stack)

# split: 배열 분할
data = np.arange(8)
split_result = np.split(data, 4)  # 4개로 분할
print("배열 분할:", split_result)
print()

# ============================================
# 10. 조건부 선택과 필터링
# ============================================
print("10. 조건부 선택과 필터링")
print("-" * 30)

data = np.array([1, 5, 3, 8, 2, 7, 4, 9, 6])
print("원본 데이터:", data)

# 조건 만족하는 원소 선택
condition = data > 5
print("5보다 큰 조건:", condition)
print("5보다 큰 원소들:", data[condition])

# where: 조건부 값 선택
result = np.where(data > 5, data, 0)  # 5보다 크면 원래값, 아니면 0
print("조건부 치환:", result)

# 여러 조건
complex_condition = (data > 3) & (data < 8)
print("3보다 크고 8보다 작은 원소:", data[complex_condition])
print()

# ============================================
# 11. 선형대수 연산
# ============================================
print("11. 선형대수 연산")
print("-" * 30)

# 행렬 생성
A = np.array([[1, 2], [3, 4]])
B = np.array([[5, 6], [7, 8]])

print("행렬 A:")
print(A)
print("행렬 B:")
print(B)

# 행렬 곱셈
matrix_mult = np.dot(A, B)  # 또는 A @ B
print("행렬 곱셈 (A @ B):")
print(matrix_mult)

# 벡터 내적
v1 = np.array([1, 2, 3])
v2 = np.array([4, 5, 6])
dot_product = np.dot(v1, v2)
print(f"벡터 내적: {dot_product}")

# 역행렬
try:
    A_inv = np.linalg.inv(A)
    print("A의 역행렬:")
    print(A_inv)
except:
    print("역행렬이 존재하지 않습니다.")

# 고유값과 고유벡터
eigenvalues, eigenvectors = np.linalg.eig(A)
print("고유값:", eigenvalues)
print("고유벡터:")
print(eigenvectors)
print()

# ============================================
# 12. 랜덤 숫자 생성
# ============================================
print("12. 랜덤 숫자 생성")
print("-" * 30)

# 시드 설정 (재현가능한 랜덤)
np.random.seed(42)

# 다양한 랜덤 생성
print("0~1 사이 랜덤:", np.random.random(5))
print("정규분포 랜덤:", np.random.normal(0, 1, 5))  # 평균 0, 표준편차 1
print("정수 랜덤:", np.random.randint(1, 10, 5))    # 1~9 사이 정수

# 배열 섞기
arr = np.array([1, 2, 3, 4, 5])
np.random.shuffle(arr)
print("섞인 배열:", arr)

# 랜덤 샘플링
original = np.array([1, 2, 3, 4, 5, 6, 7, 8, 9, 10])
sample = np.random.choice(original, 5, replace=False)  # 비복원추출
print("랜덤 샘플:", sample)
print()

# ============================================
# 13. 성능 비교 - Python 리스트 vs NumPy
# ============================================
print("13. 성능 비교")
print("-" * 30)

# 큰 배열 생성
size = 1000000

# Python 리스트
python_list = list(range(size))
start_time = time.time()
python_result = [x * 2 for x in python_list]
python_time = time.time() - start_time

# NumPy 배열
numpy_array = np.arange(size)
start_time = time.time()
numpy_result = numpy_array * 2
numpy_time = time.time() - start_time

print(f"Python 리스트 시간: {python_time:.4f}초")
print(f"NumPy 배열 시간: {numpy_time:.4f}초")
print(f"NumPy가 {python_time/numpy_time:.1f}배 빠름")
print()

# ============================================
# 14. 실전 예제
# ============================================
print("14. 실전 예제 - 간단한 데이터 분석")
print("-" * 40)

# 학생 점수 데이터 생성
np.random.seed(100)
students = 50
subjects = 4

scores = np.random.normal(75, 15, (students, subjects))  # 평균 75, 표준편차 15
scores = np.clip(scores, 0, 100)  # 0~100 범위로 제한

print("점수 데이터 (처음 5명):")
print(scores[:5])

# 분석
print(f"\n📊 분석 결과:")
print(f"총 학생 수: {students}명")
print(f"과목 수: {subjects}개")
print(f"전체 평균: {np.mean(scores):.2f}점")
print(f"전체 표준편차: {np.std(scores):.2f}")

# 과목별 분석
subject_names = ['수학', '과학', '영어', '국어']
print(f"\n과목별 평균:")
for i, subject in enumerate(subject_names):
    avg = np.mean(scores[:, i])
    print(f"{subject}: {avg:.2f}점")

# 학생별 분석
student_averages = np.mean(scores, axis=1)
best_student = np.argmax(student_averages)
worst_student = np.argmin(student_averages)

print(f"\n최고점 학생 (학생 {best_student+1}): {student_averages[best_student]:.2f}점")
print(f"최저점 학생 (학생 {worst_student+1}): {student_averages[worst_student]:.2f}점")

# 등급 분배
grades = np.where(student_averages >= 90, 'A',
         np.where(student_averages >= 80, 'B', 
         np.where(student_averages >= 70, 'C',
         np.where(student_averages >= 60, 'D', 'F'))))

unique, counts = np.unique(grades, return_counts=True)
print(f"\n등급 분포:")
for grade, count in zip(unique, counts):
    print(f"{grade}등급: {count}명 ({count/students*100:.1f}%)")

# ============================================
# 15. 핵심 팁과 주의사항
# ============================================
print("\n15. NumPy 핵심 팁")
print("-" * 30)

print("✅ 성능 최적화:")
print("1. 벡터화 연산 사용 (for문 대신)")
print("2. 적절한 데이터 타입 선택 (int32 vs int64)")
print("3. 브로드캐스팅 활용")
print("4. in-place 연산 사용 (메모리 절약)")

print("\n✅ 자주 사용하는 함수:")
print("• 생성: array(), zeros(), ones(), arange(), linspace()")
print("• 통계: mean(), std(), sum(), max(), min()")
print("• 변형: reshape(), transpose(), flatten()")
print("• 조건: where(), clip(), any(), all()")

print("\n⚠️  주의사항:")
print("1. 배열은 같은 데이터 타입만 저장 가능")
print("2. 슬라이싱은 뷰(view)를 반환 (복사본 아님)")
print("3. 브로드캐스팅 규칙 이해 필요")
print("4. 축(axis) 개념 중요")

print("\n🚀 다음 단계:")
print("- Pandas와 함께 사용하기")
print("- 머신러닝 라이브러리 (scikit-learn)")
print("- 이미지 처리 (OpenCV)")
print("- 과학 계산 (SciPy)")

```

NumPy의 기본 개념부터 실용적인 예시까지 체계적으로 정리해드리겠습니다!NumPy의 기본 개념부터 실전 활용까지 체계적으로 정리했습니다!

## 핵심 개념 요약

**1. NumPy란?**
- N차원 배열 객체(ndarray) 제공
- C로 구현되어 Python 리스트보다 10-100배 빠름
- 벡터화 연산으로 효율적인 계산

**2. 가장 중요한 개념들**
- **Shape**: 배열의 차원과 크기
- **Broadcasting**: 다른 크기 배열간 연산
- **Vectorization**: 반복문 없이 전체 배열 연산
- **Indexing/Slicing**: 효율적인 데이터 접근

**3. 필수 기능들**
- 배열 생성: `array()`, `zeros()`, `ones()`, `arange()`
- 통계 함수: `mean()`, `std()`, `sum()`, `max()`
- 수학 함수: `sqrt()`, `log()`, `sin()`, `cos()`
- 배열 조작: `reshape()`, `transpose()`, `concatenate()`

## 실무에서 자주 사용하는 패턴

1. **데이터 전처리**: 정규화, 표준화
2. **조건부 처리**: `np.where()`, 불린 인덱싱
3. **통계 분석**: 평균, 표준편차, 상관관계
4. **선형대수**: 행렬 곱셈, 역행렬, 고유값

## 성능상 장점

- **메모리 효율성**: 연속 메모리 배치
- **연산 속도**: C 구현으로 빠른 계산
- **브로드캐스팅**: 메모리 복사 없이 연산

특정 주제(선형대수, 통계, 이미지 처리 등)에 대한 더 자세한 예제가 필요하시면 말씀해 주세요!