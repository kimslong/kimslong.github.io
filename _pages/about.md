---
permalink: /
title: ""
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

<section class="sj-hero">

  <h1> 👋 I'm Shilong Jin</h1>
  <p class="sj-hero__lead" align="center">
  Ph.D. Candidate at NUAA, supervised by Prof. <a href="https://sites.google.com/site/firmamentqj/"><b>Jie Qin</b></a>.<br>
  </p>
  <div class="sj-shield-row sj-shield-row--hero">
    <a href="mailto:shilonnng@gmail.com">
      <img src="https://img.shields.io/badge/Gmail-shilonnng%40gmail.com-D14836?style=flat&logo=gmail&logoColor=white" alt="Gmail: shilonnng@gmail.com" />
    </a>
    <a href="https://github.com/kimslong">
      <img src="https://img.shields.io/badge/GitHub-kimslong-181717?style=flat&logo=github&logoColor=white" alt="GitHub: kimslong" />
    </a>
  </div>

  <div class="sj-hero-gallery" aria-label="Featured gallery">
    {% include sj-gallery-track.html folder="/images/相册/" %}
  </div>

</section>

{% assign mt_hoi = site.publications | where: "permalink", "/publication/mt-hoi" | first %}
<section class="sj-section" id="news">
  <div class="sj-section__heading">
    <h2>🔥 News</h2>
  </div>
  <ul class="sj-news-list">
    <li>
      <time datetime="2026-12">2026.12</time>
      <div>
        <span>🎉 We released <a href="{{ mt_hoi.officialurl }}"><strong>MT-HOI</strong></a>, a technical report on egocentric motion–tactile data.</span>
        <div class="sj-shield-row">
          <img src="{{ '/images/se7fw-x7o1t.png' | relative_url }}" alt="Meituan logo" />
          <a href="{{ mt_hoi.paperurl }}"><img src="https://img.shields.io/badge/TECHNICAL_REPORT-2ea44f?style=flat" alt="Technical Report" /></a>
        </div>
      </div>
    </li>
    <li>
      <time>2026.09</time>
      <div>💼 Algorithm Intern at <strong>Meituan</strong> (Beijing HQ) <img class="sj-inline-logo-lenovo" src="{{ '/images/se7fw-x7o1t.png' | relative_url }}" alt="Meituan logo" /></div>
    </li>
    <li>
      <time>2026.05</time>
      <div>
        <span>🎉 My work has been selected as a poster presentation at <b>VALSE 2026</b></span> <img class="sj-inline-logo-valse" src="{{ '/images/valse-logo.png' | relative_url }}" alt="Valse logo" />
      </div>
    </li>
    <li>
      <time>2026.04</time>
      <div>
        <span>🎉 My paper <a href="https://github.com/GAInuist/ConsDreamer"><strong>ConsDreamer</strong></a> accepted to <strong>IEEE TIP'26</strong>.</span>
        <div class="sj-shield-row">
          <img src="https://img.shields.io/badge/SCI-Q1_Top-b31b1b?style=flat" alt="SCI Q1 Top" />
          <img src="https://img.shields.io/badge/CCF-A-b31b1b?style=flat" alt="CCF-A" />
          <img src="https://img.shields.io/badge/IF-15.3-blue?style=flat" alt="IF 15.3" />
        </div>
      </div>
    </li>
    <li>
      <time>2026.01</time>
      <div>🎓 Admitted as a prospective Ph.D. candidate in Embodied Intelligence, <strong>NUAA</strong> <img class="sj-inline-logo-ei" src="{{ '/images/机械臂.png' | relative_url }}" alt="EI logo" /></div>
    </li>
    <li>
      <time>2025.11</time>
      <div>
        <span>🎉 My paper <a href="https://github.com/kimslong/AAAI26-TDAttn"><strong>TD-Attn</strong></a> accepted to <strong>AAAI'26</strong>.</span>
        <div class="sj-shield-row">
          <img src="https://img.shields.io/badge/CCF-A-b31b1b?style=flat" alt="CCF-A" />
        </div>
      </div>
    </li>
    <li>
      <time>2025.11</time>
      <div>
        <span>🎉 My paper <a href="https://github.com/robin-hlt/AAAI26-ReaSon"><strong>ReaSon</strong></a> accepted to <strong>AAAI'26</strong>.</span>
        <div class="sj-shield-row">
          <img src="https://img.shields.io/badge/CCF-A-b31b1b?style=flat" alt="CCF-A" />
        </div>
      </div>
    </li>
    <li>
      <time>2025.10</time>
      <div>
        <span>🎉 My paper <a href="https://github.com/GAInuist/ZeroDINO"><strong>ZeroDINO</strong></a> accepted to <strong>MMM'26</strong>.</span>
        <div class="sj-shield-row">
          <img src="https://img.shields.io/badge/CCF-C-orange?style=flat" alt="CCF-C" />
        </div>
      </div>
    </li>
    <li>
      <time>2025.09</time>
      <div>💼 Algorithm Intern at <strong>Lenovo Research</strong> (Beijing HQ) <img class="sj-inline-logo-lenovo" src="{{ '/images/Lenovo-China-logo-02.png' | relative_url }}" alt="Lenovo logo" /></div>
    </li>
  </ul>
</section>



<section class="sj-section" id="selected-publications">
  <div class="sj-section__heading">
    <h2>📝 Publications</h2>
  </div>

  <table class="sj-paper-table">
    <tr>
      <td class="sj-paper-table__media">
        <img src="{{ '/images/consdreamer_poster.png' | relative_url }}" alt="ConsDreamer: Advancing Multi-View Consistency for Zero-Shot Text-to-3D Generation" />
      </td>
      <td class="sj-paper-table__content">
        <img class="sj-paper-table__venue-logo sj-paper-table__venue-logo--lg" src="{{ '/images/TIP26_icon.png' | relative_url }}" alt="TIP26 icon" />
        <div class="sj-shield-row sj-shield-row--center">
          <img src="https://img.shields.io/badge/IEEE-TIP'26-2ea44f?style=flat" alt="IEEE TIP'26" />
          <img src="https://img.shields.io/badge/SCI-Q1_Top-b31b1b?style=flat" alt="SCI Q1 Top" />
          <img src="https://img.shields.io/badge/CCF-A-b31b1b?style=flat" alt="CCF-A" />
          <img src="https://img.shields.io/badge/IF-15.3-blue?style=flat" alt="IF 15.3" />
        </div>
        <h3>ConsDreamer: Advancing Multi-View Consistency for Zero-Shot Text-to-3D Generation</h3>
        <p class="sj-paper-table__authors">Authors: Yuan Zhou, <strong class="sj-name-emph">Shilong Jin</strong>, Litao Hua, Wanjun Lv, Haoran Duan, Jungong Han</p>
        <div class="sj-shield-row sj-shield-row--center">
          <a href="https://arxiv.org/abs/2504.02316"><img src="https://img.shields.io/badge/arXiv-2504.02316-b31b1b?style=flat&logo=arxiv&logoColor=white" alt="arXiv: 2504.02316" /></a>
          <a href="https://ieeexplore.ieee.org/document/11505712"><img src="https://img.shields.io/badge/IEEE_Xplore-10.1109%2FTIP.2026.3688156-blue?style=flat" alt="IEEE Xplore Official" /></a>
          <a href="https://github.com/GAInuist/ConsDreamer"><img src="https://img.shields.io/badge/Code-GitHub-181717?style=flat&logo=github&logoColor=white" alt="Code" /></a>
        </div>
      </td>
    </tr>
  </table>

  <table class="sj-paper-table">
    <tr>
      <td class="sj-paper-table__media">
        <img src="{{ '/images/poster_1.png' | relative_url }}" alt="Debiasing Diffusion Priors via 3D Attention for Consistent Gaussian Splatting" />
      </td>
      <td class="sj-paper-table__content">
        <img class="sj-paper-table__venue-logo" src="{{ '/images/aaai_icon_raw.png' | relative_url }}" alt="AAAI icon" />
        <div class="sj-shield-row sj-shield-row--center">
          <img src="https://img.shields.io/badge/AAAI%2726-2ea44f?style=flat" alt="AAAI'26" />
          <img src="https://img.shields.io/badge/CCF-A-b31b1b?style=flat" alt="CCF-A" />
          <a href="https://underline.io/lecture/140473-debiasing-diffusion-priors-via-3d-attention-for-consistent-gaussian-splatting"><img src="https://img.shields.io/badge/Poster-Singapore-9cf?style=flat" alt="Poster" /></a>
        </div>
        <h3>Debiasing Diffusion Priors via 3D Attention for Consistent Gaussian Splatting</h3>
        <p class="sj-paper-table__authors">Authors: <strong class="sj-name-emph">Shilong Jin</strong>, Haoran Duan, Litao Hua, Wentao Huang, Yuan Zhou</p>
        <div class="sj-shield-row sj-shield-row--center">
          <a href="https://arxiv.org/pdf/2512.07345"><img src="https://img.shields.io/badge/arXiv-2512.07345-b31b1b?style=flat&logo=arxiv&logoColor=white" alt="arXiv: 2512.07345" /></a>
          <a href="https://ojs.aaai.org/index.php/AAAI/article/view/37470"><img src="https://img.shields.io/badge/AAAI_Official-10.1609%2Faaai.v40i7.37470-blue?style=flat" alt="AAAI Official" /></a>
          <a href="https://github.com/kimslong/AAAI26-TDAttn"><img src="https://img.shields.io/badge/Code-GitHub-181717?style=flat&logo=github&logoColor=white" alt="Code" /></a>
        </div>
      </td>
    </tr>
  </table>

  <table class="sj-paper-table">
    <tr>
      <td class="sj-paper-table__media">
        <img src="{{ mt_hoi.header.teaser | prepend: '/images/' | relative_url }}" alt="MT-HOI benchmark poster" />
      </td>
      <td class="sj-paper-table__content">
        <img class="sj-paper-table__venue-logo" src="{{ '/images/se7fw-x7o1t.png' | relative_url }}" alt="Meituan logo" />
        <div class="sj-shield-row sj-shield-row--center">
          <img src="https://img.shields.io/badge/TECHNICAL_REPORT-2ea44f?style=flat" alt="Technical Report" />
        </div>
        <h3>{{ mt_hoi.title }}</h3>
        <p class="sj-paper-table__authors">Authors: {{ mt_hoi.authors }}</p>
        <div class="sj-shield-row sj-shield-row--center">
          <a href="{{ mt_hoi.paperurl }}"><img src="https://img.shields.io/badge/arXiv-2612.07365-b31b1b?style=flat&logo=arxiv&logoColor=white" alt="arXiv: 2612.07365" /></a>
          <a href="{{ mt_hoi.officialurl }}"><img src="https://img.shields.io/badge/Project_Page-blue?style=flat" alt="Project page" /></a>
          <a href="{{ mt_hoi.repositoryurl }}"><img src="https://img.shields.io/badge/Repo-GitHub-181717?style=flat&logo=github&logoColor=white" alt="GitHub repository" /></a>
        </div>
      </td>
    </tr>
  </table>

  <table class="sj-paper-table">
    <tr>
      <td class="sj-paper-table__media">
        <img src="{{ '/images/reason_poster.png' | relative_url }}" alt="ReaSon: Reinforced Causal Search with Information Bottleneck for Video Understanding" />
      </td>
      <td class="sj-paper-table__content">
        <img class="sj-paper-table__venue-logo" src="{{ '/images/aaai_icon_raw.png' | relative_url }}" alt="AAAI icon" />
        <div class="sj-shield-row sj-shield-row--center">
          <img src="https://img.shields.io/badge/AAAI%2726-2ea44f?style=flat" alt="AAAI'26" />
          <img src="https://img.shields.io/badge/CCF-A-b31b1b?style=flat" alt="CCF-A" />
          <a href="https://underline.io/lecture/140468-reason-reinforced-causal-search-with-information-bottleneck-for-video-understanding"><img src="https://img.shields.io/badge/Poster-Singapore-9cf?style=flat" alt="Poster" /></a>
        </div>
        <h3>ReaSon: Reinforced Causal Search with Information Bottleneck for Video Understanding</h3>
        <p class="sj-paper-table__authors">Authors: Yuan Zhou, Litao Hua, <strong class="sj-name-emph">Shilong Jin</strong>, Wentao Huang, Haoran Duan</p>
        <div class="sj-shield-row sj-shield-row--center">
          <a href="https://arxiv.org/abs/2511.12530"><img src="https://img.shields.io/badge/arXiv-2511.12530-b31b1b?style=flat&logo=arxiv&logoColor=white" alt="arXiv: 2511.12530" /></a>
          <a href="https://ojs.aaai.org/index.php/AAAI/article/view/38387"><img src="https://img.shields.io/badge/AAAI_Official-10.1609%2Faaai.v40i16.38387-blue?style=flat" alt="AAAI Official" /></a>
          <a href="https://github.com/robin-hlt/AAAI26-ReaSon"><img src="https://img.shields.io/badge/Code-GitHub-181717?style=flat&logo=github&logoColor=white" alt="Code" /></a>
        </div>
      </td>
    </tr>
  </table>

  <table class="sj-paper-table">
    <tr>
      <td class="sj-paper-table__media">
        <img src="{{ '/images/mmm_poster.png' | relative_url }}" alt="ZeroDINO: Entropy-Driven Granularity-Aware Semantic Fusion for Zero-Shot Learning" />
      </td>
      <td class="sj-paper-table__content">
        <img class="sj-paper-table__venue-logo" src="{{ '/images/mmm_icon_raw.png' | relative_url }}" alt="MMM icon" />
        <div class="sj-shield-row sj-shield-row--center">
          <img src="https://img.shields.io/badge/MMM%2726-2ea44f?style=flat" alt="MMM'26" />
          <img src="https://img.shields.io/badge/CCF-C-orange?style=flat" alt="CCF-C" />
        </div>
        <h3>ZeroDINO: Entropy-Driven Granularity-Aware Semantic Fusion for Zero-Shot Learning</h3>
        <p class="sj-paper-table__authors">Authors: Zhixuan Deng, Yifan Zhu, Lei Xiang, <strong class="sj-name-emph">Shilong Jin</strong>, Haoran Duan, Yang Long, Yuan Zhou</p>
        <div class="sj-shield-row sj-shield-row--center">
          <a href="https://link.springer.com/chapter/10.1007/978-981-95-6960-1_43"><img src="https://img.shields.io/badge/Springer-10.1007%2F978--981--95--6960--1_43-009639?style=flat&logo=springer&logoColor=white" alt="Springer" /></a>
          <a href="https://github.com/GAInuist/ZeroDINO"><img src="https://img.shields.io/badge/Code-GitHub-181717?style=flat&logo=github&logoColor=white" alt="Code" /></a>
        </div>
      </td>
    </tr>
  </table>

  <table class="sj-paper-table">
    <tr>
      <td class="sj-paper-table__media">
        <img src="{{ '/images/VTR.png' | relative_url }}" alt="Dual Semantic-Controlled Conversion of Virtual to Real Images for Maritime Unmanned Boats" />
      </td>
      <td class="sj-paper-table__content">
        <div class="sj-shield-row sj-shield-row--center">
          <img src="https://img.shields.io/badge/Control_Engineering%2726-2ea44f?style=flat" alt="Control Engineering" />
        </div>
        <h3>Dual Semantic-Controlled Conversion of Virtual to Real Images for Maritime Unmanned Boats</h3>
        <p class="sj-paper-table__authors">Authors: Fan Liu, Qihiang Wang, Yifan Zhu, Lei Xiang, <strong class="sj-name-emph">Shilong Jin</strong>, Yuan Zhou</p>
        <div class="sj-shield-row sj-shield-row--center">
          <a href="https://github.com/GAInuist/CVR"><img src="https://img.shields.io/badge/Code-GitHub-181717?style=flat&logo=github&logoColor=white" alt="Code" /></a>
        </div>
      </td>
    </tr>
  </table>

  <table class="sj-paper-table">
    <tr>
      <td class="sj-paper-table__media">
        <img src="{{ '/images/fmzl.jpg' | relative_url }}" alt="Chinese invention patent certificate" />
      </td>
      <td class="sj-paper-table__content">
        <div class="sj-shield-row sj-shield-row--center">
          <img src="https://img.shields.io/badge/Chinese_Invention_Patent-2ea44f?style=flat" alt="Chinese Invention Patent" />
          <img src="https://img.shields.io/badge/Authorized-2025.05.27-blue?style=flat" alt="Authorized: 2025.05.27" />
        </div>
        <h3>一种增强视角一致性的零样本3D生成方法</h3>
        <p class="sj-paper-table__authors">Inventors: Yuan Zhou, <strong class="sj-name-emph">Shilong Jin</strong></p>
      </td>
    </tr>
  </table>
</section>

<section class="sj-section" id="research">
  <div class="sj-section__heading">
    <h2>🔬 Research Interests</h2>
  </div>
  <div class="sj-interest-grid">
    <div><strong>🐿 3D Generation & Editing</strong><span>multi-view consistency, text-to-3D, Gaussian splatting</span></div>
    <div><strong>✋ Hand Reconstruction & Pose Estimation</strong><span>hand-eye intent, interaction understanding</span></div>
    <div><strong>🤖 Embodied Intelligence & World Model</strong><span>agent perception, scene reasoning, structured priors</span></div>
    <div><strong>🎬 Video Understanding</strong><span>causal search, information bottleneck, temporal reasoning</span></div>
  </div>
</section>

<section class="sj-section" id="experience">
  <div class="sj-section__heading">
    <h2>💼 Internships</h2>
  </div>
  <table class="sj-paper-table sj-paper-table--experience">
    <tr>
      <td class="sj-paper-table__media sj-paper-table__media--wide">
        <img src="{{ '/images/n2pdo-bu81m.png' | relative_url }}" alt="Meituan logo" />
      </td>
      <td class="sj-paper-table__content sj-paper-table__content--left">
        <h3>Meituan (Beijing HQ)</h3>
        <p class="sj-paper-table__subline">UAV - Algorithms - Perception</p>
        <p class="sj-paper-table__authors"><strong>Algorithm Intern</strong> · Sep. 2026 - Present</p>
        <p>Pretrained Models for Embodied Intelligence</p>
      </td>
    </tr>
    <tr>
      <td class="sj-paper-table__media sj-paper-table__media--wide">
        <img src="{{ '/images/Lenovo-China-logo-02.png' | relative_url }}" alt="Lenovo Research logo" />
      </td>
      <td class="sj-paper-table__content sj-paper-table__content--left">
        <h3>Lenovo Research (Beijing HQ)</h3>
        <p class="sj-paper-table__subline">CTOO Human-centered Innovation Intelligence and Insights</p>
        <p class="sj-paper-table__authors"><strong>Algorithm Intern</strong> · Sep. 2025 - Jan. 2026</p>
        <p>Hand-Eye Intent Interaction Understanding · Pose Estimation Algorithms</p>
      </td>
    </tr>
  </table>
</section>

<section class="sj-section" id="circle">
  <div class="sj-section__heading">
    <h2>👥 My Circle</h2>
  </div>
  <div class="sj-people-grid">
    <div><span>Ph.D. Advisor</span><a href="https://sites.google.com/site/firmamentqj/">Jie Qin</a><small>NUAA</small></div>
    {% comment %}
    <div><span>Master's Advisor</span><a href="https://github.com/GAInuist">Yuan Zhou</a><small>NUIST</small></div>
    {% endcomment %}
    <div><span>Close Collaborator</span><a href="https://haoranduan.com/">Haoran Duan</a><small>Tsinghua University</small></div>
    {% comment %}
    <div class="sj-people-grid__labmates"><span>Labmates</span><p><a href="https://robin-hlt.github.io/">Litao Hua</a>, <a href="https://github.com/huangHH73">Wentao Huang</a>, Lei Xiang, Yifan Zhu, Zhixuan Deng</p></div>
    {% endcomment %}
  </div>
</section>
