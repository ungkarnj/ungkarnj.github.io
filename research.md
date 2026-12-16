---
layout: default
title: Research
---

<!-- ลิงก์ฟอนต์และสไตล์ที่กำหนดไว้ (หากไม่ได้ถูกโหลดอัตโนมัติจากไฟล์ layout หรือ style.scss แล้ว) -->
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap" rel="stylesheet">

<!-- App Navigation Bar (แถบเมนูนำทางแบบ Sticky Top) -->
<div class="app-header">
  <a href="./">Home</a>
  <a href="./research.html" class="active">Research</a>
  <a href="./collaboration.html">Collaborations</a>
</div>

<!-- Page Title Header (หัวข้อหลักของหน้าผลงานวิจัย) -->
<div class="app-title-section">
  <h1>Featured Research</h1>
  <p>Exploring cutting-edge optical engineering, digital microscopy, and deep learning-assisted fluid dynamics.</p>
</div>

<!-- ส่วนแสดงผลงานวิจัยแบบการ์ด (App Cards) -->
<div class="research-container">

  <!-- Card 1: Smartphone-Based Platform -->
  <div class="app-card">
    <img src="img/lumisizer.jpg" alt="Smartphone-based nanoparticle sizing platform" class="card-img">
    <div class="card-badge-group">
      <span class="badge">Nanoparticle Sizing</span>
      <span class="badge">DDM</span>
      <span class="badge">Point-of-Care</span>
    </div>
    <h2 class="card-title">Smartphone-Based Platform for Micro- and Nanoparticle Sizing</h2>
    <div class="card-text">
      <p>Micro- and nanoparticle sizing plays a vital role in fields such as medical diagnostics, environmental monitoring, and nanomaterial synthesis. Conventional differential dynamic microscopy (DDM) systems remain bulky, expensive, and unable to resolve multi-modal size distributions.</p>
      <p>We developed a compact, low-cost smartphone-based DDM platform utilizing a reversed lens and 3D-printed housing to create a portable microscope for non-destructive, label-free particle sizing. Coupled with non-negative least squares algorithms, the system accurately measures particles down to <strong>30 nm</strong> from a 10 µL sample within 4 minutes.</p>
      
      <p style="margin-top: 16px; font-size: 0.85rem; border-top: 1px solid var(--border-color); padding-top: 12px; color: var(--text-secondary);">
        <strong>Related Publication:</strong><br>
        <strong>Jarujareet, U.</strong>, & Koonyosying, P. (2026). A smartphone platform for portable and cost-effective micro- and nanoparticle sizing. <em>Sensors and Actuators A: Physical</em>, 117372.
      </p>
    </div>
    <a href="https://doi.org/10.1016/j.sna.2025.117372" target="_blank" class="app-btn">
      <span>🔗 View Publisher DOI</span>
    </a>
  </div>

  <!-- Card 2: Beta-Thalassemia Classification -->
  <div class="app-card">
    <img src="img/cddm-thalasemia.jpg" alt="Beta-Thalassemia variant classification" class="card-img">
    <div class="card-badge-group">
      <span class="badge">Deep Learning</span>
      <span class="badge">Medical Imaging</span>
      <span class="badge">Hematology</span>
    </div>
    <h2 class="card-title">Beta-Thalassemia Variant Classification via Deep Learning</h2>
    <div class="card-text">
      <p>We introduced the <strong>Image Structure Function Image (ISFI)</strong> of whole blood as a novel spatial-temporal feature representation for blood disease characterization. By processing dynamic light fluctuations with deep learning architectures, this approach enables automated classification of severe thalassemia variants (including $\beta$-thalassemia major and $\text{HbE}/\beta$-thalassemia), supporting rapid diagnostic triage in clinical settings.</p>
      
      <p style="margin-top: 16px; font-size: 0.85rem; border-top: 1px solid var(--border-color); padding-top: 12px; color: var(--text-secondary);">
        <strong>Related Publication:</strong><br>
        <strong>Jarujareet, U.</strong>, Wiratchawa, K., Petiwathayakorn, T., Koonyosying, P., Hantrakool, S., Srichairatanakool, S., & Intharah, T. (2025). Classification of beta-thalassemia major and HbE/beta-thalassemia via deep learning of image structure function image. <em>Biomedical Signal Processing and Control</em>, 102, 107265.
      </p>
    </div>
    <a href="https://doi.org/10.1016/j.bspc.2024.107265" target="_blank" class="app-btn">
      <span>🔗 View Publisher DOI</span>
    </a>
  </div>

  <!-- Card 3: Microrheology Devices -->
  <div class="app-card">
    <img src="img/device1.jpg" alt="Portable microrheology device" class="card-img">
    <div class="card-badge-group">
      <span class="badge">Microrheology</span>
      <span class="badge">Bio-fluid Dynamics</span>
      <span class="badge">Biomaterials</span>
    </div>
    <h2 class="card-title">Portable Devices for Microrheological Characterization</h2>
    <div class="card-text">
      <p>We designed portable optical instrumentation to measure viscoelastic parameters (such as storage/loss modulus and shear viscosity) in micro-volume biological fluids. Applications include early detection of hypercoagulable states in transfusion-dependent patients and evaluating artificial saliva formulations for dentin remineralization.</p>
      
      <div style="margin-top: 16px; font-size: 0.85rem; border-top: 1px solid var(--border-color); padding-top: 12px; color: var(--text-secondary);">
        <strong>Related Publications:</strong>
        <p style="margin: 8px 0;">
          • Petiwathayakorn, T., et al. (2024). A Compact cDDM Device for Early Detection of Hypercoagulable State in Transfusion-Dependent-$\beta$-Thalassemia Patients. <em>ACS Applied Bio Materials</em>.
          <br><a href="https://doi.org/10.1021/acsabm.4c00516" target="_blank" style="color: var(--accent); text-decoration: none; font-weight: 600;">DOI: 10.1021/acsabm.4c00516</a>
        </p>
        <p style="margin: 8px 0 0 0;">
          • Srisomboon, S., Intharah, T., <strong>Jarujareet, U.</strong>, et al. (2024). The in vitro assessment of rheological properties and dentin remineralization of saliva substitutes. <em>PLOS ONE</em>.
          <br><a href="https://doi.org/10.1371/journal.pone.0304156" target="_blank" style="color: var(--accent); text-decoration: none; font-weight: 600;">DOI: 10.1371/journal.pone.0304156</a>
        </p>
      </div>
    </div>
  </div>

  <!-- Card 4: DeepDDM -->
  <div class="app-card">
    <img src="img/DeepDDM.jpg" alt="DeepDDM Platform" class="card-img">
    <div class="card-badge-group">
      <span class="badge">DeepDDM</span>
      <span class="badge">AI in Fluid Dynamics</span>
      <span class="badge">Micro-rheology</span>
    </div>
    <h2 class="card-title">DeepDDM: Deep Learning-Assisted Microrheology</h2>
    <div class="card-text">
      <p>DeepDDM integrates convolutional neural networks into dynamic light scattering image processing, reducing micro-rheological assessment times for ultra-low volume samples ($< 10\ \mu\text{L}$) while providing real-time property extraction for bio-fluids and biomaterial characterization.</p>
      
      <p style="margin-top: 16px; font-size: 0.85rem; border-top: 1px solid var(--border-color); padding-top: 12px; color: var(--text-secondary);">
        <strong>Related Publication:</strong><br>
        <strong>Jarujareet, U.</strong>, Wiratchawa, K., Panpisut, P., & Intharah, T. (2023). DeepDDM: A Compact Deep-Learning Assisted Platform for Micro-Rheological Assessment of Micro-Volume Fluids. <em>IEEE Access</em>, 11, 68900-68910.
      </p>
    </div>
    <a href="https://doi.org/10.1109/ACCESS.2023.3290496" target="_blank" class="app-btn">
      <span>🔗 View Publisher DOI</span>
    </a>
  </div>

  <!-- Card 5: Smartphone Spectrometer -->
  <div class="app-card">
    <img src="img/spectro.png" alt="Dual-beam smartphone spectrometer" class="card-img">
    <div class="card-badge-group">
      <span class="badge">Optical Spectroscopy</span>
      <span class="badge">Portable Instrumentation</span>
      <span class="badge">Chemical Sensing</span>
    </div>
    <h2 class="card-title">Low-Cost Dual-Beam Smartphone Spectrometer</h2>
    <div class="card-text">
      <p>Optical spectroscopy quantifies light absorption across visible wavelengths for biochemical sensing. By leveraging modern smartphone image sensors and a dual-beam optical design, we created an ultra-portable, low-cost spectrometer suitable for point-of-care diagnostics, agricultural analysis, and educational instrumentation.</p>
      
      <p style="margin-top: 16px; font-size: 0.85rem; border-top: 1px solid var(--border-color); padding-top: 12px; color: var(--text-secondary);">
        <strong>Related Publication:</strong><br>
        <strong>Jarujareet, U.</strong>, Pichayawaytin, G., et al. (2023). A Low-Cost Dual-Beam Smartphone Visible Spectrometer. <em>Journal of Chemical Education</em>, 100(2), 546–553.
      </p>
    </div>
    <a href="https://doi.org/10.1021/acs.jchemed.2c00642" target="_blank" class="app-btn">
      <span>🔗 View Publisher DOI</span>
    </a>
  </div>

</div>
