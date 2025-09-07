## Streamlit 개요
Streamlit은 Python으로 데이터 사이언스 및 머신러닝 웹 애플리케이션을 빠르게 만들 수 있는 오픈소스 프레임워크입니다.

주요 특징:

* 별도의 HTML/CSS/JavaScript 지식 없이 Python만으로 웹앱 개발
* 실시간 코드 변경 반영 (Hot Reload)
* 다양한 위젯과 차트 지원
* 간단한 배포 옵션

```bash
# 설치:
bashpip install streamlit

# 실행:
bashstreamlit run 파일명.py
```

웹 브라우저에서 자동으로 열리며, 기본 주소는 http://localhost:8501

### 주요 Streamlit 위젯들

- 텍스트 관련: st.title(), st.header(), st.write(), st.markdown()
- 입력 위젯: st.text_input(), st.number_input(), st.slider(), st.selectbox()
- 데이터 표시: st.dataframe(), st.table(), st.json()
- 차트: st.line_chart(), st.bar_chart(), st.pyplot()
- 미디어: st.image(), st.audio(), st.video()
- 레이아웃: st.columns(), st.sidebar, st.tabs()

### 유용한 팁

- 캐싱: @st.cache_data 데코레이터로 데이터 로딩 속도 개선
- 세션 상태: st.session_state로 앱 상태 관리
- 컬럼 레이아웃: st.columns()로 화면을 나누어 배치
- 사이드바: st.sidebar로 설정 메뉴 생성
