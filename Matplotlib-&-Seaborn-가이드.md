```python
# 설치: pip install matplotlib seaborn

import matplotlib.pyplot as plt
import seaborn as sns
import pandas as pd
import numpy as np
from datetime import datetime, timedelta

# 한글 폰트 설정 (Windows: 'Malgun Gothic', Mac: 'AppleGothic')
plt.rcParams['font.family'] = 'DejaVu Sans'  # 기본 폰트
plt.rcParams['axes.unicode_minus'] = False  # 마이너스 기호 깨짐 방지

print("=== Matplotlib & Seaborn 초보자 가이드 ===\n")

# ============================================
# 1. Matplotlib vs Seaborn 차이점 이해
# ============================================
print("1. Matplotlib vs Seaborn 차이점")
print("-" * 40)

print("📊 Matplotlib:")
print("• Python의 기본 시각화 라이브러리")
print("• 세밀한 커스터마이징 가능")
print("• 저수준 API (더 많은 코드 필요)")
print("• 모든 종류의 그래프 생성 가능")

print("\n🎨 Seaborn:")
print("• Matplotlib 기반의 고수준 라이브러리")
print("• 통계적 시각화에 특화")
print("• 아름다운 기본 스타일")
print("• 적은 코드로 복잡한 그래프 생성")
print("• pandas DataFrame과 완벽 호환")
print()

# ============================================
# 2. 기본 설정과 스타일
# ============================================
print("2. 기본 설정과 스타일")
print("-" * 40)

# Seaborn 스타일 설정
sns.set_style("whitegrid")  # 격자 있는 흰 배경
# 다른 옵션: "white", "dark", "darkgrid", "ticks"

# 색상 팔레트 설정
sns.set_palette("husl")  # 컬러풀한 팔레트
# 다른 옵션: "deep", "muted", "bright", "pastel", "dark", "colorblind"

print("✅ 기본 설정 완료!")
print("• 스타일: whitegrid (격자 있는 흰 배경)")
print("• 팔레트: husl (다양한 색상)")
print()

# ============================================
# 3. 샘플 데이터 생성
# ============================================
print("3. 실습용 샘플 데이터 생성")
print("-" * 40)

# 학생 성적 데이터
np.random.seed(42)
n_students = 200

students_data = pd.DataFrame({
    'student_id': range(1, n_students + 1),
    'math': np.random.normal(75, 15, n_students),
    'science': np.random.normal(80, 12, n_students),
    'english': np.random.normal(70, 18, n_students),
    'grade': np.random.choice(['A', 'B', 'C', 'D'], n_students, p=[0.2, 0.3, 0.3, 0.2]),
    'study_hours': np.random.gamma(2, 2, n_students),  # 감마 분포
    'gender': np.random.choice(['Male', 'Female'], n_students),
    'school_type': np.random.choice(['Public', 'Private'], n_students, p=[0.7, 0.3])
})

# 점수가 0-100 범위를 벗어나지 않도록 조정
students_data[['math', 'science', 'english']] = students_data[['math', 'science', 'english']].clip(0, 100)

# 평균 점수 계산
students_data['average'] = students_data[['math', 'science', 'english']].mean(axis=1)

print("샘플 데이터 생성 완료!")
print("데이터 크기:", students_data.shape)
print("컬럼:", list(students_data.columns))
print("\n데이터 미리보기:")
print(students_data.head())
print()

# 매출 데이터 (시계열)
dates = pd.date_range('2023-01-01', periods=365, freq='D')
sales_data = pd.DataFrame({
    'date': dates,
    'sales': 1000 + 200 * np.sin(2 * np.pi * np.arange(365) / 365) + np.random.normal(0, 50, 365),
    'month': dates.month,
    'quarter': dates.quarter
})

print("시계열 데이터도 준비 완료!")
print()

# ============================================
# 4. Matplotlib 기본 그래프들
# ============================================
print("4. Matplotlib 기본 그래프")
print("-" * 40)

# 4-1. 선 그래프 (Line Plot)
"""
🎯 plt.figure(figsize=(12, 8))
- 새로운 그림(Figure) 객체를 생성합니다
- figsize=(12, 8): 그림의 크기를 설정
  * 12: 가로 길이 (인치 단위)
  * 8: 세로 길이 (인치 단위)
- 기본값은 (6.4, 4.8)이므로 더 큰 그래프를 만들겠다는 의미
- Figure는 모든 그래프 요소들을 담는 전체 캔버스 역할
"""
plt.figure(figsize=(12, 8))

"""
🎯 plt.subplot(2, 2, 1)
- subplot: 하나의 Figure 안에 여러 개의 작은 그래프를 배치
- 첫 번째 2: 전체를 세로로 2등분 (2행)
- 두 번째 2: 전체를 가로로 2등분 (2열)
- 마지막 1: 첫 번째 위치 선택 (왼쪽 위)

배치 구조:
┌─────┬─────┐
│  1  │  2  │  <- 첫 번째 행
├─────┼─────┤
│  3  │  4  │  <- 두 번째 행
└─────┴─────┘

즉, 2x2 격자에서 첫 번째(왼쪽 위) 칸을 활성화
"""
plt.subplot(2, 2, 1)

"""
🎯 plt.plot(x축_데이터, y축_데이터, 스타일_옵션들)

각 부분 설명:
- sales_data['date'][:30]: x축 데이터
  * sales_data DataFrame의 'date' 컬럼
  * [:30]: 처음 30개 데이터만 선택 (슬라이싱)
  
- sales_data['sales'][:30]: y축 데이터
  * sales_data DataFrame의 'sales' 컬럼
  * [:30]: 처음 30개 데이터만 선택
  
- marker='o': 각 데이터 포인트를 원(○)으로 표시
  * 다른 옵션: 's'(사각형), '^'(삼각형), '*'(별) 등
  
- linewidth=2: 선의 굵기를 2로 설정
  * 기본값은 1.0
  * 숫자가 클수록 더 굵은 선
"""
plt.plot(sales_data['date'][:30], sales_data['sales'][:30], marker='o', linewidth=2)

"""
🎯 plt.title('제목_텍스트')
- 현재 활성화된 서브플롯의 제목을 설정
- 'Daily Sales (First 30 Days)': 제목으로 표시될 텍스트
- 제목은 그래프 상단 중앙에 표시됨
- 추가 옵션: fontsize, fontweight, color 등 가능
  예: plt.title('제목', fontsize=14, fontweight='bold')
"""
plt.title('Daily Sales (First 30 Days)')

"""
🎯 plt.xlabel('레이블_텍스트')
- x축(가로축)의 레이블을 설정
- 'Date': x축 아래쪽에 표시될 텍스트
- 데이터가 무엇을 나타내는지 명확히 알려주는 역할
- x축 하단 중앙에 위치
"""
plt.xlabel('Date')


"""
🎯 plt.ylabel('레이블_텍스트')
- y축(세로축)의 레이블을 설정
- 'Sales': y축 왼쪽에 표시될 텍스트
- 90도 회전되어 세로로 표시됨
- y축 중앙 왼쪽에 위치
"""
plt.ylabel('Sales')

"""
🎯 plt.xticks(rotation=각도)
- x축의 눈금 레이블(tick labels)을 회전시킴
- rotation=45: 시계방향으로 45도 회전
- 날짜나 긴 텍스트가 겹치지 않도록 할 때 유용
- 다른 각도도 가능: 0, 30, 60, 90도 등
- 음수도 가능: -45 (반시계방향)

회전 예시:
rotation=0   → 2024-01-01 (수평)
rotation=45  → 2024-01-01 (대각선)
rotation=90  → 2024-01-01 (수직)
"""
plt.xticks(rotation=45)

"""
🎯 plt.grid(표시여부, 투명도_옵션)
- 그래프에 격자(grid)를 표시
- True: 격자를 보이게 함 (False면 숨김)
- alpha=0.3: 격자의 투명도 설정
  * alpha 값 범위: 0.0 (완전 투명) ~ 1.0 (완전 불투명)
  * 0.3은 상당히 연한 격자선을 의미
  * 데이터 읽기 도움, 하지만 너무 진하면 방해가 됨

격자의 역할:
- 값을 더 정확히 읽을 수 있게 도움
- 그래프 전체적인 패턴 파악에 도움
"""
plt.grid(True, alpha=0.3)
plt.show()

# 4-2. 막대 그래프 (Bar Plot)
plt.subplot(2, 2, 2)
grade_counts = students_data['grade'].value_counts()
plt.bar(grade_counts.index, grade_counts.values, color=['#ff9999', '#66b3ff', '#99ff99', '#ffcc99'])
plt.title('Grade Distribution')
plt.xlabel('Grade')
plt.ylabel('Count')

# 4-3. 히스토그램 (Histogram)
plt.subplot(2, 2, 3)
plt.hist(students_data['math'], bins=20, alpha=0.7, color='skyblue', edgecolor='black')
plt.title('Math Score Distribution')
plt.xlabel('Math Score')
plt.ylabel('Frequency')

# 4-4. 산점도 (Scatter Plot)
plt.subplot(2, 2, 4)
plt.scatter(students_data['study_hours'], students_data['average'], alpha=0.6, c='coral')
plt.title('Study Hours vs Average Score')
plt.xlabel('Study Hours')
plt.ylabel('Average Score')

plt.tight_layout()
plt.show()

# ============================================
# 5. Seaborn 기본 그래프들
# ============================================
print("5. Seaborn 기본 그래프 (더 아름답고 간단!)")
print("-" * 40)

# 5-1. 분포 시각화
fig, axes = plt.subplots(2, 2, figsize=(15, 10))

# 히스토그램 + 밀도 곡선
sns.histplot(data=students_data, x='math', kde=True, ax=axes[0,0])
axes[0,0].set_title('Math Score Distribution (with KDE)')

# 박스 플롯
sns.boxplot(data=students_data, x='grade', y='average', ax=axes[0,1])
axes[0,1].set_title('Average Score by Grade')

# 바이올린 플롯
sns.violinplot(data=students_data, x='gender', y='science', ax=axes[1,0])
axes[1,0].set_title('Science Score by Gender')

# 산점도 + 회귀선
sns.scatterplot(data=students_data, x='study_hours', y='average', hue='grade', ax=axes[1,1])
sns.regplot(data=students_data, x='study_hours', y='average', scatter=False, ax=axes[1,1], color='red')
axes[1,1].set_title('Study Hours vs Average (with Regression)')

plt.tight_layout()
plt.show()

# ============================================
# 6. 상관관계 시각화
# ============================================
print("6. 상관관계 시각화")
print("-" * 40)

# 상관관계 행렬
correlation_matrix = students_data[['math', 'science', 'english', 'study_hours', 'average']].corr()

plt.figure(figsize=(12, 5))

# 6-1. 히트맵
plt.subplot(1, 2, 1)
sns.heatmap(correlation_matrix, annot=True, cmap='coolwarm', center=0, 
           square=True, fmt='.2f', cbar_kws={'shrink': .8})
plt.title('Correlation Heatmap')

# 6-2. 페어플롯 (일부 변수만)
plt.subplot(1, 2, 2)
# 페어플롯은 별도 그림으로 생성
plt.text(0.5, 0.5, 'Pair Plot\n(별도 창에서 확인)', 
         ha='center', va='center', fontsize=14, transform=plt.gca().transAxes)
plt.axis('off')

plt.tight_layout()
plt.show()

# 페어플롯 (별도로 생성)
print("페어플롯 생성 중...")
sns.pairplot(students_data[['math', 'science', 'english', 'grade']], 
             hue='grade', diag_kind='hist', plot_kws={'alpha': 0.6})
plt.show()

# ============================================
# 7. 범주형 데이터 시각화
# ============================================
print("7. 범주형 데이터 시각화")
print("-" * 40)

plt.figure(figsize=(15, 10))

# 7-1. 카운트 플롯
plt.subplot(2, 3, 1)
sns.countplot(data=students_data, x='grade', hue='gender')
plt.title('Grade Count by Gender')

# 7-2. 막대 플롯
plt.subplot(2, 3, 2)
sns.barplot(data=students_data, x='grade', y='average', hue='school_type', ci=95)
plt.title('Average Score by Grade & School Type')

# 7-3. 포인트 플롯
plt.subplot(2, 3, 3)
sns.pointplot(data=students_data, x='grade', y='math', hue='gender', dodge=True)
plt.title('Math Score Trends')

# 7-4. 스트립 플롯
plt.subplot(2, 3, 4)
sns.stripplot(data=students_data, x='grade', y='science', size=4, jitter=True, alpha=0.7)
plt.title('Science Score Distribution')

# 7-5. 스웜 플롯
plt.subplot(2, 3, 5)
sns.swarmplot(data=students_data, x='gender', y='english', hue='school_type', size=3)
plt.title('English Score by Gender & School')

# 7-6. 박스엔플롯
plt.subplot(2, 3, 6)
sns.boxenplot(data=students_data, x='grade', y='study_hours')
plt.title('Study Hours Distribution by Grade')

plt.tight_layout()
plt.show()

# ============================================
# 8. 시계열 데이터 시각화
# ============================================
print("8. 시계열 데이터 시각화")
print("-" * 40)

plt.figure(figsize=(15, 8))

# 8-1. 기본 시계열 플롯
plt.subplot(2, 2, 1)
plt.plot(sales_data['date'], sales_data['sales'], linewidth=1)
plt.title('Daily Sales Over Time')
plt.xlabel('Date')
plt.ylabel('Sales')
plt.xticks(rotation=45)

# 8-2. 월별 평균 매출
plt.subplot(2, 2, 2)
monthly_sales = sales_data.groupby('month')['sales'].mean()
sns.barplot(x=monthly_sales.index, y=monthly_sales.values)
plt.title('Average Monthly Sales')
plt.xlabel('Month')
plt.ylabel('Average Sales')

# 8-3. 분기별 박스플롯
plt.subplot(2, 2, 3)
sns.boxplot(data=sales_data, x='quarter', y='sales')
plt.title('Sales Distribution by Quarter')

# 8-4. 이동평균
plt.subplot(2, 2, 4)
sales_data['sales_ma7'] = sales_data['sales'].rolling(window=7).mean()
sales_data['sales_ma30'] = sales_data['sales'].rolling(window=30).mean()

plt.plot(sales_data['date'], sales_data['sales'], alpha=0.3, label='Daily Sales', linewidth=0.5)
plt.plot(sales_data['date'], sales_data['sales_ma7'], label='7-day MA', linewidth=2)
plt.plot(sales_data['date'], sales_data['sales_ma30'], label='30-day MA', linewidth=2)
plt.title('Sales with Moving Averages')
plt.xlabel('Date')
plt.ylabel('Sales')
plt.legend()
plt.xticks(rotation=45)

plt.tight_layout()
plt.show()

# ============================================
# 9. 고급 시각화 기법
# ============================================
print("9. 고급 시각화 기법")
print("-" * 40)

# 9-1. FacetGrid - 조건별 분할 시각화
print("FacetGrid로 조건별 분할 시각화...")
g = sns.FacetGrid(students_data, col='gender', row='school_type', margin_titles=True, height=4)
g.map_dataframe(sns.scatterplot, x='study_hours', y='average', alpha=0.7)
g.add_legend()
plt.show()

# 9-2. 다중 서브플롯 with seaborn
fig, axes = plt.subplots(2, 2, figsize=(15, 10))

# 각 성별의 점수 분포
sns.histplot(data=students_data[students_data['gender'] == 'Male'], 
            x='average', alpha=0.7, label='Male', ax=axes[0,0])
sns.histplot(data=students_data[students_data['gender'] == 'Female'], 
            x='average', alpha=0.7, label='Female', ax=axes[0,0])
axes[0,0].set_title('Average Score Distribution by Gender')
axes[0,0].legend()

# 학교 유형별 과목 점수
subject_data = students_data.melt(id_vars=['school_type'], 
                                 value_vars=['math', 'science', 'english'],
                                 var_name='subject', value_name='score')
sns.boxplot(data=subject_data, x='subject', y='score', hue='school_type', ax=axes[0,1])
axes[0,1].set_title('Subject Scores by School Type')

# 성적과 공부시간 관계 (등급별)
for grade in students_data['grade'].unique():
    grade_data = students_data[students_data['grade'] == grade]
    axes[1,0].scatter(grade_data['study_hours'], grade_data['average'], 
                     label=f'Grade {grade}', alpha=0.6, s=50)
axes[1,0].set_xlabel('Study Hours')
axes[1,0].set_ylabel('Average Score')
axes[1,0].set_title('Study Hours vs Average Score by Grade')
axes[1,0].legend()
axes[1,0].grid(True, alpha=0.3)

# 누적 막대 그래프
grade_gender = pd.crosstab(students_data['grade'], students_data['gender'])
grade_gender.plot(kind='bar', stacked=True, ax=axes[1,1], color=['lightcoral', 'lightblue'])
axes[1,1].set_title('Grade Distribution by Gender (Stacked)')
axes[1,1].set_xlabel('Grade')
axes[1,1].set_ylabel('Count')
axes[1,1].legend(title='Gender')
axes[1,1].tick_params(axis='x', rotation=0)

plt.tight_layout()
plt.show()

# ============================================
# 10. 그래프 커스터마이징
# ============================================
print("10. 그래프 커스터마이징")
print("-" * 40)

# 10-1. 색상, 스타일, 크기 조정
plt.figure(figsize=(12, 8))

# 커스텀 색상 팔레트
custom_colors = ['#FF6B6B', '#4ECDC4', '#45B7D1', '#FFA07A', '#98D8C8']
sns.set_palette(custom_colors)

plt.subplot(2, 2, 1)
sns.violinplot(data=students_data, x='grade', y='math', inner='box')
plt.title('Math Scores by Grade', fontsize=14, fontweight='bold', pad=20)
plt.xlabel('Grade', fontsize=12)
plt.ylabel('Math Score', fontsize=12)

# 10-2. 테마와 스타일 변경
plt.subplot(2, 2, 2)
with sns.axes_style("darkgrid"):
    sns.regplot(data=students_data, x='study_hours', y='average', 
               scatter_kws={'alpha': 0.6}, line_kws={'color': 'red', 'linewidth': 3})
plt.title('Study Hours vs Average (Dark Theme)')

# 10-3. 주석과 텍스트 추가
plt.subplot(2, 2, 3)
sns.scatterplot(data=students_data, x='math', y='science', hue='grade', s=60)
plt.annotate('High performers', xy=(90, 90), xytext=(70, 95),
            arrowprops=dict(arrowstyle='->', color='red', lw=2),
            fontsize=12, color='red')
plt.title('Math vs Science Scores')

# 10-4. 그리드와 축 조정
plt.subplot(2, 2, 4)
sns.barplot(data=students_data, x='school_type', y='average', ci=95, capsize=0.05)
plt.title('Average Scores by School Type')
plt.ylim(50, 90)  # y축 범위 조정
plt.grid(axis='y', alpha=0.3)

plt.tight_layout()
plt.show()

# ============================================
# 11. 실전 대시보드 예제
# ============================================
print("11. 실전 대시보드 만들기")
print("-" * 40)

# 학생 성적 분석 대시보드
fig = plt.figure(figsize=(20, 12))

# 제목
fig.suptitle('📊 Student Performance Dashboard', fontsize=20, fontweight='bold', y=0.98)

# 1. 전체 통계 (텍스트)
ax1 = plt.subplot(3, 4, 1)
ax1.axis('off')
stats_text = f"""
📈 Overall Statistics

Total Students: {len(students_data)}
Average Score: {students_data['average'].mean():.1f}
Std Deviation: {students_data['average'].std():.1f}

Top Score: {students_data['average'].max():.1f}
Bottom Score: {students_data['average'].min():.1f}

A Grade: {len(students_data[students_data['grade']=='A'])} ({len(students_data[students_data['grade']=='A'])/len(students_data)*100:.1f}%)
B Grade: {len(students_data[students_data['grade']=='B'])} ({len(students_data[students_data['grade']=='B'])/len(students_data)*100:.1f}%)
"""
ax1.text(0.1, 0.9, stats_text, fontsize=11, va='top', ha='left', 
         bbox=dict(boxstyle="round,pad=0.5", facecolor="lightgray", alpha=0.8))

# 2. 성적 분포
ax2 = plt.subplot(3, 4, 2)
sns.histplot(data=students_data, x='average', bins=20, kde=True, ax=ax2)
ax2.set_title('Score Distribution', fontweight='bold')
ax2.axvline(students_data['average'].mean(), color='red', linestyle='--', label='Mean')
ax2.legend()

# 3. 등급별 학생 수
ax3 = plt.subplot(3, 4, 3)
grade_counts = students_data['grade'].value_counts()
colors = ['gold', 'silver', '#CD7F32', 'gray']
wedges, texts, autotexts = ax3.pie(grade_counts.values, labels=grade_counts.index, 
                                  autopct='%1.1f%%', colors=colors, startangle=90)
ax3.set_title('Grade Distribution', fontweight='bold')

# 4. 과목별 평균 점수
ax4 = plt.subplot(3, 4, 4)
subject_means = students_data[['math', 'science', 'english']].mean()
bars = ax4.bar(subject_means.index, subject_means.values, 
               color=['#FF6B6B', '#4ECDC4', '#45B7D1'])
ax4.set_title('Average Scores by Subject', fontweight='bold')
ax4.set_ylim(0, 100)
# 막대 위에 값 표시
for bar, value in zip(bars, subject_means.values):
    ax4.text(bar.get_x() + bar.get_width()/2, bar.get_height() + 1, 
             f'{value:.1f}', ha='center', va='bottom', fontweight='bold')

# 5. 성별별 점수 비교
ax5 = plt.subplot(3, 4, 5)
sns.boxplot(data=students_data, x='gender', y='average', ax=ax5)
ax5.set_title('Scores by Gender', fontweight='bold')

# 6. 학교 유형별 비교
ax6 = plt.subplot(3, 4, 6)
sns.violinplot(data=students_data, x='school_type', y='average', ax=ax6)
ax6.set_title('Scores by School Type', fontweight='bold')

# 7. 공부시간 vs 성적 관계
ax7 = plt.subplot(3, 4, 7)
sns.scatterplot(data=students_data, x='study_hours', y='average', hue='grade', ax=ax7, s=40)
sns.regplot(data=students_data, x='study_hours', y='average', scatter=False, ax=ax7, color='red')
ax7.set_title('Study Hours vs Performance', fontweight='bold')

# 8. 과목간 상관관계
ax8 = plt.subplot(3, 4, 8)
corr_subjects = students_data[['math', 'science', 'english']].corr()
sns.heatmap(corr_subjects, annot=True, cmap='RdYlBu_r', center=0, ax=ax8, cbar=False)
ax8.set_title('Subject Correlations', fontweight='bold')

# 9. 등급별 과목 성적
ax9 = plt.subplot(3, 4, (9, 10))
subject_data_melted = students_data.melt(id_vars=['grade'], 
                                        value_vars=['math', 'science', 'english'],
                                        var_name='subject', value_name='score')
sns.boxplot(data=subject_data_melted, x='grade', y='score', hue='subject', ax=ax9)
ax9.set_title('Subject Scores by Grade', fontweight='bold')

# 10. 성적 추세 (가상의 시간 데이터)
ax10 = plt.subplot(3, 4, (11, 12))
# 월별 평균 점수 시뮬레이션
months = ['Jan', 'Feb', 'Mar', 'Apr', 'May', 'Jun', 'Jul', 'Aug', 'Sep', 'Oct', 'Nov', 'Dec']
monthly_scores = 70 + 10 * np.sin(np.linspace(0, 2*np.pi, 12)) + np.random.normal(0, 2, 12)
ax10.plot(months, monthly_scores, marker='o', linewidth=3, markersize=8, color='#FF6B6B')
ax10.fill_between(months, monthly_scores, alpha=0.3, color='#FF6B6B')
ax10.set_title('Monthly Average Trends', fontweight='bold')
ax10.set_ylabel('Average Score')
ax10.tick_params(axis='x', rotation=45)
ax10.grid(True, alpha=0.3)

plt.tight_layout()
plt.show()

# ============================================
# 12. 초보자를 위한 팁과 주의사항
# ============================================
print("12. 초보자를 위한 팁과 주의사항")
print("-" * 40)

print("✅ Matplotlib 핵심 팁:")
print("1. plt.figure(figsize=(width, height)) - 그래프 크기 조정")
print("2. plt.subplot(rows, cols, index) - 여러 그래프 배치")
print("3. plt.tight_layout() - 자동 레이아웃 조정")
print("4. plt.savefig('filename.png', dpi=300) - 고품질 저장")
print("5. plt.show() - 그래프 출력")

print("\n✅ Seaborn 핵심 팁:")
print("1. sns.set_style() - 전체 스타일 변경")
print("2. sns.set_palette() - 색상 팔레트 설정")
print("3. hue, size, style 매개변수 - 추가 차원 표현")
print("4. data= 매개변수 - pandas DataFrame 직접 사용")
print("5. ax= 매개변수 - subplot에 그리기")

print("\n✅ 자주 사용하는 그래프 유형:")
print("• 분포: histplot, boxplot, violinplot")
print("• 관계: scatterplot, regplot, heatmap")
print("• 범주: barplot, countplot, pointplot")
print("• 시계열: lineplot, 이동평균")

print("\n⚠️ 주의사항:")
print("1. 한글 폰트 설정 필수 (한글 깨짐 방지)")
print("2. 색맹 친화적 색상 팔레트 사용")
print("3. 그래프 크기와 해상도 적절히 설정")
print("4. 축 레이블과 제목 명확히 작성")
print("5. 범례와 주석 활용으로 가독성 향상")

print("\n🚀 다음 단계 학습:")
print("• 인터랙티브 시각화 (Plotly)")
print("• 지도 시각화 (Folium)")
print("• 웹 대시보드 (Dash, Streamlit)")
print("• 애니메이션 그래프")

print("\n🎯 실무 활용 예제:")
print("• 비즈니스 KPI 대시보드")
print("• A/B 테스트 결과 분석")
print("• 고객 세그멘테이션 시각화")
print("• 재무 데이터 차트")
```