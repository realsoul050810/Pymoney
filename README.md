# 💰 Pymoney - 데이터 시각화 기반 개인 자산 관리 매니저

> **경북대학교 컴퓨팅 사고와 SW코딩 (005 분반)** > **프로젝트 개발자:** 2025012933 김진솔  
> **제출일:** 2025년 11월 27일 (목)

---

## 1. 프로젝트 개요 📌
[cite_start]기존의 복잡한 가계부 앱 대신, 파이썬의 **Pandas**와 **Matplotlib**을 활용하여 사용자가 원하는 형태의 데이터를 분석하고 시각화할 수 있는 '사용자 맞춤형' 자산 관리 소프트웨어입니다. [cite: 6, 9]

## 2. 주요 기능 🚀
1. [cite_start]**데이터 관리**: 지출/수입 내역 입력, 수정, 삭제 및 목록 확인 [cite: 17, 19, 20]
2. [cite_start]**데이터 영속성**: 모든 내역은 `data.csv` 파일로 자동 저장 및 프로그램 실행 시 자동 로드 [cite: 22, 23]
3. **데이터 시각화**: 
   - [cite_start]카테고리별 지출 비중 (Pie Chart) [cite: 26]
   - [cite_start]월별 지출 추이 (Line Plot) [cite: 26]
4. [cite_start]**예외 처리**: 잘못된 데이터(문자 입력 등) 입력 시 경고 팝업을 통한 프로그램 안정성 확보 [cite: 35, 47]

## 3. 기술 스택 🛠
- **Language**: Python 3.x
- **Libraries**: 
  - [cite_start]`Pandas`: 데이터 분석 및 관리 [cite: 67]
  - [cite_start]`Matplotlib`: 데이터 시각화 구현 [cite: 68]
  - [cite_start]`Tkinter`: GUI(Graphic User Interface) 환경 구축 [cite: 69]

## 4. 실행 방법 (How to Run) 💻
1. 파이썬이 설치되어 있는지 확인합니다.
2. 필수 라이브러리를 설치합니다.
   ```bash
   pip install pandas matplotlib
