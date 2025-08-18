<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>KREAM 포트폴리오</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    html, body {
      height: 100%;
      font-family: 'Noto Sans KR', sans-serif;
      scroll-behavior: smooth;
      overflow: hidden;
    }

    .wrapper {
      height: 100vh;
      overflow-y: scroll;
      scroll-snap-type: y mandatory;
    }

    section {
      height: 100vh;
      scroll-snap-align: start;
      display: flex;
      justify-content: center;
      align-items: center;
    }

    /* 영상 섹션 */
    .video-section {
      background-color: #FFF7D3;
    }

    video {
      width: 90%;
      height: 90%;
      object-fit: contain;
    }

    /* 이미지 섹션 (기본 배경: 밝은 회색) */
    .image-section {
      background-color: #FFF7D3;
    }

    .image-section.black-bg {
      background-color: #FFF7D3;
    }

    .image-section img {
      max-width: 90%;
      max-height: 90%;
      object-fit: contain;
    }
  </style>
</head>
<body>
  <div class="wrapper">

    <!-- 1. KREAM 영상 -->
    <section class="video-section">
      <video autoplay muted playsinline loop controls>
        <source src="kream 홍보 영상.mp4" type="video/mp4">
        브라우저가 영상을 지원하지 않아요.
      </video>
    </section>

    <!-- 2. 앱 개요 -->
    <section class="image-section">
      <img src="앱의 개요,목적.jpg" alt="앱 개요 및 핵심 기능">
    </section>

    <!-- 3. 스토리보드 (배경 검정) -->
    <section class="image-section black-bg">
      <img src="스토리보드.jpg" alt="스토리보드">
    </section>

  </div>
</body>
</html>

