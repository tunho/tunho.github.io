---
date: 2023-10-24
type: landing
title: 'JBNU Junho Lee – Portfolio (Department of Computer & AI, MacsLAB)'
slug: 'jbnu-junho-lee' # URL: /ko/jbnu-junho-lee/
keywords:
  [
    'JBNU',
    'Jeonbuk National University',
    'Department of Computer & AI',
    'Junho Lee',
    'Developer',
  ]
header:
  image: 'my-image.png' # <-- change to a PNG filename instead of SVG
draft: false
design:
  # Default section spacing
  spacing: '6rem'

sections:
  - block: hero
    content:
      title: '<span style="white-space: nowrap;">Hello, I’m Junho Lee.</span>'
      primary_action:
        text: "Read the WACV study"
        url: /en/research/selective-calibration/
        icon: user
      secondary_action:
        text: 'Earlier CV (Korean PDF)'
        url: '/resume-en.pdf'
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
            First-author paper accepted · selective knee-angle calibration
        - statistic: 'Medical CV · Pose'
          description: |
            Medical-image detection · human pose · OOD safety
        - statistic: 'LLM · RAG'
          description: |
            Clinical decision support · retrieval · Agentic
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
        # --- 👇 Keep a single item like this ---
        - title: 'Hello, I’m Junho Lee 👋'
          text: "I’m Junho Lee, an undergraduate researcher at MacsLAB in the Department of Computer & Artificial Intelligence at Jeonbuk National University. My interests are computer vision and medical AI. I evaluate how well models work and build software that puts the results to use."
          image: my-image.jpg

          # Link the button to your GitHub profile or any desired page
          button:
            text: Learn more
            url: '/en/blog/my-introduce'

    design:
      # You can add section background color and other design options here.
      css_class: 'bg-gray-100 dark:bg-gray-900'

  - block: features
    id: features
    content:
      title: Core Competencies
      text: I’m a researcher and developer exploring trustworthy medical AI systems. 🤖
      items:
        - name: Medical Computer Vision
          icon: cpu-chip
          description: I integrate detection models into DICOM viewers so reviewers can inspect suspected lesions on the original image.
        - name: Human Pose Estimation
          icon: user
          description: I correct the errors of single-RGB-camera 3D pose estimation and apply it to exercise and rehabilitation analysis.
        - name: Uncertainty · OOD Safety
          icon: shield-check
          description: I quantify predictive uncertainty (e.g., MC-Dropout) and evaluate how well models detect out-of-distribution movements.
        - name: LLM · RAG / Clinical Decision Support
          icon: chat-bubble-left-right
          description: I design evidence-grounded retrieval and judgment systems, with deterministic structures that reduce LLM hallucination.
        - name: Full-Stack · Deployment
          icon: computer-desktop
          description: I turn research models into tools for image review and decision support with FastAPI, Vue, and AWS.
        - name: Research Collaboration
          icon: users
          description: I work across lab, medical-school, and nursing-school collaborations to deliver accurate, reproducible results through data and code.

  - block: markdown
    id: project-title
    content:
      title: "Featured research · WACV 2027"
      text: |
        **Learning When to Correct: Selective Calibration for Monocular Kinematics** · First author, accepted to the main conference. We studied how to preserve accurate knee angles while correcting other frames in squat videos.

        [Method and evaluation](/en/research/selective-calibration/)
    design:
      css_class: 'text-center pb-0'

  - block: cta-image-paragraph
    id: project
    content:
      title: ''
      items:
        - title: "Detecting unfamiliar squat movements"
          text: "First author and designated poster presenter, KIISE KCC 2026 (accepted). ConvNeXt1D classified familiar movements most accurately, while BCNN1D was best at detecting unfamiliar ones."
          image: proj-ood.png
          button:
            text: Project details
            url: /en/research/squat-ood/
        - title: "Earlier work on knee-angle residual correction"
          text: "I evaluated residual learning for MediaPipe knee angles. Across four pooled datasets with 84 participants, MAE fell from 13.74° to 8.47°."
          image: proj-squat.png
          button:
            text: Project details
            url: /en/research/residual-correction/
        - title: "Atypical femoral fracture detection system"
          text: "I built the DICOM viewer and served the lab’s detection models through FastAPI so suspected lesions could be reviewed on the original X-ray."
          image: proj-aff.png
          button:
            text: Project details
            url: /en/research/aff-system/
        - title: "Thyroid supplement decision support"
          text: "I connected PubMed evidence retrieval to a rule engine that evaluates patient and supplement information. A language model explains the resulting decision."
          image: proj-thyroid.png
          button:
            text: Project details
            url: /en/research/thyroid-cdss/

    design:
      # Section background color (CSS class)
      css_class: 'bg-gray-100 dark:bg-gray-900'

  - block: markdown
    id: more-projects
    content:
      title: "More projects"
      text: |
        - **AIGO farmland mapping.** I was part of the capstone team that matched building footprints from drone imagery with cadastral and registry records. The team narrowed 295 buildings on farmland to 147 candidates for field inspection. [Team project](https://github.com/tunho/aigo-farmland-building-detection)

        - **WikIR search engine.** For an information retrieval course, I built a positional index over 369,721 English Wikipedia documents and implemented BM25 ranking and RM3 query expansion. [Search code](https://github.com/tunho/ir_project/blob/main/irsearch/searcher.py)

        - **Healthcare RAG.** In a nursing-school collaboration, I adapted hierarchical document retrieval to find supporting material for answers to nursing questions.

        - **Confidence-Gated Reflection.** I implemented a loop that uses a model’s self-reported confidence and a fixed iteration budget to decide whether to revise an answer. [Implementation](https://github.com/tunho/agentic-cgr/blob/main/cgr/pattern.py)

  - block: features
    id: experience
    content:
      title: 'Experience'
      items:
        - name: 'Undergraduate Researcher in Medical AI'
          icon: beaker
          description: |
            Since 2025 I have studied error and uncertainty in pose estimation and developed tools for medical image review at MacsLAB, Jeonbuk National University.
    design:
      spacing:
        padding: ['6rem', 0, 0, 0]

  - block: markdown
    id: location
    content:
      title: 'Getting Here'
      text: |

        We are located at JBNU College of Engineering, Building 7.  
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
      title: An AI Researcher Growing Together
      text: I aim to help the world understand more precisely through new medical AI technologies.
      button:
        text: Propose Collaboration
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
          <a href="/resume-en.pdf" class="fab" title="Resume" target="_blank" rel="noopener">📄</a>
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
