```python
import pandas as pd
import numpy as np

print("=== Pandas DataFrame 초보자 가이드 ===\n")

# ============================================
# 1. DataFrame 생성하기
# ============================================
print("1. DataFrame 생성 방법들")
print("-" * 30)

# 1-1. 딕셔너리로 생성
data = {
    '이름': ['김철수', '이영희', '박민수', '최수진', '정다은'],
    '나이': [25, 30, 35, 28, 32],
    '도시': ['서울', '부산', '대구', '서울', '광주'],
    '급여': [3000, 3500, 4000, 3200, 3800]
}
df = pd.DataFrame(data)
print("딕셔너리로 생성한 DataFrame:")
print(df)
print()

# 1-2. 리스트로 생성
data_list = [
    ['김철수', 25, '서울', 3000],
    ['이영희', 30, '부산', 3500],
    ['박민수', 35, '대구', 4000]
]
df_list = pd.DataFrame(data_list, columns=['이름', '나이', '도시', '급여'])
print("리스트로 생성한 DataFrame:")
print(df_list)
print()

# ============================================
# 2. 기본 정보 확인하기
# ============================================
print("2. DataFrame 기본 정보")
print("-" * 30)

print("DataFrame 크기 (행, 열):", df.shape)
print("컬럼 이름들:", list(df.columns))
print("인덱스:", list(df.index))
print("데이터 타입:")
print(df.dtypes)
print()

print("기본 통계 정보:")
print(df.describe())
print()

print("DataFrame 정보 요약:")
print(df.info())
print()

# ============================================
# 3. 데이터 조회하기 (가장 중요!)
# ============================================
print("3. 데이터 조회 방법들")
print("-" * 30)

# 3-1. 전체 데이터 보기
print("처음 3개 행:")
print(df.head(3))
print()

print("마지막 2개 행:")
print(df.tail(2))
print()

# 3-2. 특정 컬럼 선택
print("이름 컬럼만 선택:")
print(df['이름'])
print()

print("여러 컬럼 선택:")
print(df[['이름', '급여']])
print()

# 3-3. 조건으로 데이터 필터링
print("나이가 30 이상인 사람들:")
print(df[df['나이'] >= 30])
print()

print("서울에 사는 사람들:")
print(df[df['도시'] == '서울'])
print()

print("나이가 30 이상이고 급여가 3500 이상인 사람:")
print(df[(df['나이'] >= 30) & (df['급여'] >= 3500)])
print()

# 3-4. 특정 위치의 데이터 선택
print("2번째 행의 데이터:")
print(df.iloc[1])  # 인덱스 번호로 선택
print()

print("1~3번째 행, 1~2번째 열:")
print(df.iloc[0:3, 0:2])
print()

# ============================================
# 4. 데이터 추가/수정/삭제
# ============================================
print("4. 데이터 추가/수정/삭제")
print("-" * 30)

# DataFrame 복사 (원본 보존)
df_copy = df.copy()

# 4-1. 새로운 컬럼 추가
df_copy['부서'] = ['개발', '마케팅', '영업', '개발', '인사']
print("부서 컬럼 추가:")
print(df_copy)
print()

# 4-2. 기존 컬럼 값 수정
df_copy['급여'] = df_copy['급여'] * 1.1  # 급여 10% 인상
print("급여 10% 인상 후:")
print(df_copy[['이름', '급여']])
print()

# 4-3. 새로운 행 추가
new_person = {'이름': '홍길동', '나이': 27, '도시': '인천', '급여': 3300, '부서': '디자인'}
df_copy = pd.concat([df_copy, pd.DataFrame([new_person])], ignore_index=True)
print("새로운 사람 추가:")
print(df_copy.tail(2))
print()

# 4-4. 컬럼 삭제
df_copy = df_copy.drop('부서', axis=1)  # axis=1은 컬럼 삭제
print("부서 컬럼 삭제 후:")
print(df_copy.head())
print()

# ============================================
# 5. 데이터 정렬
# ============================================
print("5. 데이터 정렬")
print("-" * 30)

print("나이순 정렬 (오름차순):")
print(df.sort_values('나이'))
print()

print("급여순 정렬 (내림차순):")
print(df.sort_values('급여', ascending=False))
print()

print("도시별, 나이별 정렬:")
print(df.sort_values(['도시', '나이']))
print()

# ============================================
# 6. 그룹화와 집계
# ============================================
print("6. 그룹화와 집계")
print("-" * 30)

print("도시별 평균 나이:")
print(df.groupby('도시')['나이'].mean())
print()

print("도시별 통계:")
print(df.groupby('도시').agg({
    '나이': 'mean',
    '급여': ['mean', 'max', 'min']
}))
print()

# ============================================
# 7. 결측값(NaN) 처리
# ============================================
print("7. 결측값 처리")
print("-" * 30)

# 결측값이 있는 데이터 생성
df_with_nan = df.copy()
df_with_nan.loc[1, '급여'] = np.nan
df_with_nan.loc[3, '나이'] = np.nan

print("결측값이 있는 데이터:")
print(df_with_nan)
print()

print("결측값 확인:")
print(df_with_nan.isnull().sum())
print()

print("결측값 채우기 (평균값으로):")
df_filled = df_with_nan.fillna(df_with_nan.mean())
print(df_filled)
print()

print("결측값이 있는 행 삭제:")
df_dropped = df_with_nan.dropna()
print(df_dropped)
print()

# ============================================
# 8. 파일 입출력
# ============================================
print("8. 파일 저장 및 불러오기")
print("-" * 30)

# CSV 파일로 저장
df.to_csv('sample_data.csv', index=False, encoding='utf-8')
print("CSV 파일로 저장 완료: sample_data.csv")

# CSV 파일 불러오기
df_loaded = pd.read_csv('sample_data.csv', encoding='utf-8')
print("CSV 파일에서 불러온 데이터:")
print(df_loaded)
print()

# Excel 파일로 저장 (openpyxl 라이브러리 필요: pip install openpyxl)
try:
    df.to_excel('sample_data.xlsx', index=False)
    print("Excel 파일로 저장 완료: sample_data.xlsx")
except:
    print("Excel 저장을 위해 'pip install openpyxl'을 실행하세요")

# ============================================
# 9. 유용한 메서드들
# ============================================
print("9. 자주 사용하는 유용한 메서드들")
print("-" * 30)

print("고유값 개수:")
print(df['도시'].value_counts())
print()

print("중복 제거:")
print(df['도시'].unique())
print()

print("컬럼별 최대값:")
print(df.max())
print()

print("컬럼별 최소값:")
print(df.min())
print()

print("특정 조건의 개수:")
print(f"나이가 30 이상인 사람 수: {len(df[df['나이'] >= 30])}")
print()

# ============================================
# 10. 실전 예제 - 데이터 분석
# ============================================
print("10. 실전 예제 - 간단한 데이터 분석")
print("-" * 40)

print("📊 데이터 분석 결과:")
print(f"• 총 인원: {len(df)}명")
print(f"• 평균 나이: {df['나이'].mean():.1f}세")
print(f"• 평균 급여: {df['급여'].mean():.0f}만원")
print(f"• 가장 많이 사는 도시: {df['도시'].value_counts().index[0]}")
print(f"• 최고 급여자: {df.loc[df['급여'].idxmax(), '이름']}")
print(f"• 최연소자: {df.loc[df['나이'].idxmin(), '이름']}")

print("\n✨ 초보자를 위한 팁:")
print("1. df.head()로 항상 데이터 구조를 먼저 파악하세요")
print("2. df.info()로 데이터 타입과 결측값을 확인하세요")  
print("3. 조건 필터링할 때는 괄호 ()를 잘 사용하세요")
print("4. 에러가 나면 데이터 타입을 먼저 확인해보세요")
print("5. 원본 데이터 보존을 위해 .copy()를 활용하세요")

print("\n🚀 다음 단계 학습 주제:")
print("- 데이터 병합 (merge, join)")
print("- 시계열 데이터 처리") 
print("- 데이터 시각화 (matplotlib, seaborn)")
print("- 고급 그룹화 및 피벗 테이블")
```