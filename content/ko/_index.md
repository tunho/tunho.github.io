---
date: 2025-10-14
type: landing
title: '전북대 이준호 – 포트폴리오(컴퓨터인공지능학부, MacsLAB)'
slug: 'jbnu-junho-lee' # URL: /ko/jbnu-junho-lee/
keywords:
  ['전북대', '전북대학교', 'JBNU', '컴퓨터인공지능학부', '이준호', '개발자']
header:
  image: 'my-image.png' # <-- svg가 아닌 png 파일 이름으로 변경
draft: false
design:
  # Default section spacing
  spacing: '6rem'

sections:
  - block: hero
    content:
      title: '<span style="white-space: nowrap;">안녕하세요, 이준호입니다.</span>'
      primary_action:
        text: "WACV 연구 보기"
        url: /research/selective-calibration/
        icon: user
      secondary_action:
        text: '기존 이력서 (PDF)'
        url: '/resume.pdf'
        icon: document-text

    design:
      css_class: 'dark'
      background:
        color: 'navy'
        image:
          filename: bg-triangles.svg
          filters:
            brightness: 0.5
          size: cover
          position: center
          parallax: false

  - block: stats
    content:
      items:
        - statistic: 'WACV 2027'
          description: |
            단안 무릎각 선택적 보정 · 제1저자 채택
        - statistic: '의료 CV · Pose'
          description: |
            의료영상 검출 · 인체 자세추정 · OOD 안전성
        - statistic: 'LLM · RAG'
          description: |
            임상 의사결정 지원 · 근거 검색 · Agentic
    design:
      # Section background color (CSS class)
      css_class: 'bg-gray-100 dark:bg-gray-900'
      # Reduce spacing
      spacing:
        padding: ['1rem', 0, '1rem', 0]
  - block: cta-image-paragraph
    id: about
    content:
      items:
        # --- 👇 아이템을 이렇게 하나만 남깁니다 ---
        - title: '안녕하세요, 이준호입니다 👋'
          text: "전북대학교 컴퓨터인공지능학부 MacsLAB 학부연구생 이준호입니다. 컴퓨터 비전과 의료 AI에 관심이 있습니다. 모델의 성능을 실험으로 검증하고, 연구 결과를 활용할 수 있는 소프트웨어를 만듭니다."
          image: my-image.jpg

          # 버튼은 GitHub 프로필 등 원하는 링크로 연결
          button:
            text: 자세히 보기
            url: '/blog/my-introduce'

    design:
      # 섹션 배경색 등 필요에 따라 디자인을 추가할 수 있습니다.
      css_class: 'bg-gray-100 dark:bg-gray-900'

  - block: features
    id: features
    content:
      title: 주요 역량
      text: 인공지능으로 신뢰할 수 있는 의료 시스템을 탐구하는 연구자이자 개발자입니다. 🤖
      items:
        - name: 의료 컴퓨터비전 (Medical CV)
          icon: cpu-chip
          description: 연구실 검출 모델을 DICOM 뷰어에 연결해 원본 영상 위에서 병변 후보를 검토할 수 있게 합니다.
        - name: 인체 자세추정 (Human Pose)
          icon: user
          description: 단일 RGB 카메라 기반 3D 자세추정의 오차를 보정하고, 운동·재활 분석에 적용합니다.
        - name: 불확실성 · OOD 안전성
          icon: shield-check
          description: MC-Dropout 등으로 예측 불확실성을 정량화하고, 분포 밖(OOD) 동작을 얼마나 잘 식별하는지 평가합니다.
        - name: LLM · RAG / 임상 의사결정 지원
          icon: chat-bubble-left-right
          description: 근거에 정합된 검색·판정 시스템을 설계하고, LLM 환각을 줄이는 결정론적 구조를 연구합니다.
        - name: 풀스택 · 배포
          icon: computer-desktop
          description: FastAPI·Vue·AWS로 연구 모델을 영상 검토 및 의사결정 지원 시스템으로 구현합니다.
        - name: 연구 협업
          icon: users
          description: 연구실·의대·간호대 협업 환경에서 데이터와 코드를 통해 정확하고 재현 가능한 결과를 도출합니다.
  - block: markdown
    id: project-title
    content:
      title: "대표 연구 · WACV 2027"
      text: |
        **Learning When to Correct: Selective Calibration for Monocular Kinematics** · 제1저자, 본회의 채택. 스쿼트 영상에서 보정 전 무릎각이 이미 정확한 프레임을 보존하는 방법을 연구했습니다.

        [방법과 평가 결과](/research/selective-calibration/)
    design:
      css_class: 'text-center pb-0'

  - block: cta-image-paragraph
    id: project
    content:
      title: ''
      items:
        - title: "스쿼트 동작의 분포 밖 탐지"
          text: "KIISE KCC 2026 게재 확정 · 제1저자, 포스터 발표자. 익숙한 동작에서 정확도가 가장 높았던 ConvNeXt1D와 낯선 동작 탐지에서 가장 뛰어났던 BCNN1D를 비교했습니다."
          image: proj-ood.png
          button:
            text: 프로젝트 상세
            url: /research/squat-ood/
        - title: "무릎각 잔차 보정 선행 연구"
          text: "MediaPipe의 추정 오차를 학습하는 잔차 회귀를 평가했습니다. 네 데이터셋 84명의 통합 평가에서 무릎각 MAE가 13.74°에서 8.47°로 줄었습니다."
          image: proj-squat.png
          button:
            text: 프로젝트 상세
            url: /research/residual-correction/
        - title: "비전형 대퇴골골절 진단 보조 시스템"
          text: "DICOM 뷰어를 개발하고 연구실의 검출 모델을 FastAPI로 서빙해 의심 병변을 원본 X-ray 위에 표시했습니다."
          image: proj-aff.png
          button:
            text: 프로젝트 상세
            url: /research/aff-system/
        - title: "갑상선 영양제 의사결정 지원"
          text: "PubMed에서 논문을 검색하고, 환자 상태와 성분에 규칙을 적용해 판정한 뒤, 언어 모델이 그 결과를 설명하는 상담 흐름을 구현했습니다."
          image: proj-thyroid.png
          button:
            text: 프로젝트 상세
            url: /research/thyroid-cdss/

    design:
      # Section background color (CSS class)
      css_class: 'bg-gray-100 dark:bg-gray-900'

  - block: markdown
    id: more-projects
    content:
      title: "다른 프로젝트"
      text: |
        - **AIGO 농지 건물 탐지.** 캡스톤 팀원으로 참여했습니다. 팀은 드론 영상의 건물 윤곽과 지적·등록 정보를 대조해 농지 위 건물 295동을 현장 확인 후보 147동으로 좁혔습니다. [팀 프로젝트](https://github.com/tunho/aigo-farmland-building-detection)

        - **WikIR 검색 엔진.** 정보검색 과목에서 영문 위키백과 문서 369,721개를 색인하고 BM25 랭킹과 RM3 질의 확장을 구현했습니다. [검색 코드](https://github.com/tunho/ir_project/blob/main/irsearch/searcher.py)

        - **Healthcare RAG.** 간호대 협업으로 제공된 문서를 계층적으로 요약·검색해 간호 관련 질문의 답변 근거를 찾는 시스템을 개발했습니다.

        - **Confidence-Gated Reflection.** 모델이 보고한 신뢰도와 남은 반복 예산을 이용해 답을 다시 검토할지 정하는 로직을 구현했습니다. [구현 코드](https://github.com/tunho/agentic-cgr/blob/main/cgr/pattern.py)

  - block: features
    id: experience
    content:
      title: '경력'
      items:
        - name: '메디컬 인공지능 학부연구생'
          icon: beaker
          description: |
            전북대학교 MacsLAB · 2025년부터 자세추정의 오차와 불확실성을 연구하고, 의료영상 검토 도구를 개발하고 있습니다.
    design:
      spacing:
        padding: ['6rem', 0, 0, 0]
  - block: markdown
    id: location
    content:
      title: '오시는 길'
      text: |

        전북대학교 공과대학 7호관에 있습니다.  
        <br><br>

        <div class="flex justify-center">
          <iframe 
            src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3238.8039403927413!2d127.1345!3d35.84605!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x35702f78ad5e5c0b%3A0x6f5e5d36e189a0db!2z7KCc64Ko64yA6rSR7Jet7IucIOyngOyYgeyLnCDslYjrj5k!5e0!3m2!1sko!2skr!4v1698153912345"
            width="100%" height="450" style="border:0;"
            allowfullscreen="" loading="lazy"
            referrerpolicy="no-referrer-when-downgrade">
          </iframe>
        </div>

  - block: cta-card
    content:
      title: 함께 성장하는 AI 연구자
      text: 새로운 의료 AI 기술을 통해 세상을 조금 더 정확하게 이해하고자 합니다.
      button:
        text: 협업 제안하기
        url: 'mailto:tjens2322@gmail.com'
    design:
      card:
        css_class: 'bg-primary-300'
        css_style: ''
  - block: markdown
    id: fab
    content:
      title: ''
      text: |
        <!-- ✅ Floating Action Buttons -->
        <div class="fab-container">
          <a href="mailto:tjens2322@gmail.com" class="fab" title="E-mail">📧</a>
          <a href="https://github.com/tunho" class="fab" title="GitHub" target="_blank" rel="noopener">💻</a>
          <a href="https://linkedin.com/in/준호-이-05a711310" class="fab" title="LinkedIn" target="_blank" rel="noopener">💼</a>
          <a href="/resume.pdf" class="fab" title="Resume" target="_blank" rel="noopener">📄</a>
        </div>

        <style>
        .fab-container {
          position: fixed;
          bottom: 24px;
          right: 24px;
          display: flex;
          flex-direction: column;
          gap: 10px;
          z-index: 9999;
        }
        .fab {
          width: 52px;
          height: 52px;
          background: #2563eb;
          color: white;
          font-size: 24px;
          border-radius: 50%;
          display: flex;
          align-items: center;
          justify-content: center;
          box-shadow: 0 4px 8px rgba(0,0,0,0.2);
          transition: transform 0.2s ease, background 0.3s;
          text-decoration: none;
        }
        .fab:hover {
          transform: translateY(-4px);
          background: #1e40af;
        }
        </style>

---
