`<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Footer Media DQPC</title>
  <style>
    * {
      box-sizing: border-box;
    }

    html, body {
      margin: 0;
      padding: 0;
      max-width: 100%;
      overflow-x: hidden;
      font-family: Arial, sans-serif;
    }

    footer {
      background-color: #1c4587;
      color: white;
      display: flex;
      flex-direction: column;
      align-items: center;
      padding: 15px 10px;
    }

    .footer-text {
      text-align: center;
      font-size: 14px;
      margin-bottom: 10px;
      padding: 0 10px;
    }

    .social-icons {
      display: flex;
      gap: 20px;
      flex-wrap: wrap;
      justify-content: center;
    }

    .social-icons a svg {
      width: 8vw;
      max-width: 40px;
      height: auto;
      transition: transform 0.2s ease;
    }

    .social-icons a:hover svg {
      transform: scale(1.2);
      opacity: 0.85;
    }

    @media (min-width: 600px) {
      footer {
        flex-direction: row;
        justify-content: space-between;
        padding: 10px 30px;
      }

      .footer-text {
        margin-bottom: 0;
        flex: 1;
        text-align: center;
      }

      .social-icons {
        justify-content: flex-end;
        flex: 1;
      }
    }
  </style>
</head>
<body>

<footer>
  <div class="footer-text">
    @2025 Media DQPC All Rights Reserved
  </div>
  <div class="social-icons">

    <!-- YouTube -->
    <a href="https://www.youtube.com/@Pesantrendaqu_cikarang" target="_blank" aria-label="YouTube">
      <svg viewBox="0 0 40 40" fill="none">
        <circle cx="20" cy="20" r="19" stroke="#ffffff" stroke-width="2"/>
        <path fill="#ffffff" d="M27.8 15.4c-.2-1.2-1.2-2.1-2.4-2.3-2-.3-5.3-.3-5.3-.3s-3.3 0-5.3.3c-1.2.2-2.2 1.1-2.4 2.3-.3 1.7-.3 4.6-.3 4.6s0 2.9.3 4.6c.2 1.2 1.2 2.1 2.4 2.3 2 .3 5.3.3 5.3.3s3.3 0 5.3-.3c1.2-.2 2.2-1.1 2.4-2.3.3-1.7.3-4.6.3-4.6s0-2.9-.3-4.6zM18 23.5v-7l6 3.5-6 3.5z"/>
      </svg>
    </a>

    <!-- Instagram -->
    <a href="https://www.instagram.com/pesantrendaqu_cikarang/" target="_blank" aria-label="Instagram">
      <svg viewBox="0 0 40 40" fill="none">
        <circle cx="20" cy="20" r="19" stroke="#ffffff" stroke-width="2"/>
        <path fill="#ffffff" d="M20 13.2c1.8 0 2 .01 2.7.04.7.03 1.1.14 1.4.23.35.13.6.28.87.55.27.27.42.52.55.87.09.3.2.7.23 1.4.03.7.04.9.04 2.7s-.01 2-.04 2.7c-.03.7-.14 1.1-.23 1.4-.13.35-.28.6-.55.87-.27.27-.52.42-.87.55-.3.09-.7.2-1.4.23-.7.03-.9.04-2.7.04s-2-.01-2.7-.04c-.7-.03-1.1-.14-1.4-.23-.35-.13-.6-.28-.87-.55-.27-.27-.42-.52-.55-.87-.09-.3-.2-.7-.23-1.4-.03-.7-.04-.9-.04-2.7s.01-2 .04-2.7c.03-.7.14-1.1.23-1.4.13-.35.28-.6.55-.87.27-.27.52-.42.87-.55.3-.09.7-.2 1.4-.23.7-.03.9-.04 2.7-.04Zm0-1.2c-1.9 0-2.1.01-2.9.04-.76.03-1.3.15-1.8.34a3.7 3.7 0 0 0-1.4.9 3.7 3.7 0 0 0-.9 1.4c-.19.5-.31 1.1-.34 1.8-.03.8-.04 1-.04 2.9s.01 2.1.04 2.9c.03.76.15 1.3.34 1.8.2.5.5.9.9 1.4.4.4.9.7 1.4.9.5.19 1.1.31 1.8.34.8.03 1 .04 2.9.04s2.1-.01 2.9-.04c.76-.03 1.3-.15 1.8-.34a3.7 3.7 0 0 0 1.4-.9 3.7 3.7 0 0 0 .9-1.4c.19-.5.31-1.1.34-1.8.03-.8.04-1 .04-2.9s-.01-2.1-.04-2.9c-.03-.76-.15-1.3-.34-1.8a3.7 3.7 0 0 0-.9-1.4 3.7 3.7 0 0 0-1.4-.9c-.5-.19-1.1-.31-1.8-.34-.8-.03-1-.04-2.9-.04Zm0 3a3.9 3.9 0 1 0 0 7.8 3.9 3.9 0 0 0 0-7.8Zm0 6.4a2.5 2.5 0 1 1 0-5 2.5 2.5 0 0 1 0 5Zm4.8-7.1a.9.9 0 1 1-1.8 0 .9.9 0 0 1 1.8 0Z"/>
      </svg>
    </a>

    <!-- Facebook -->
    <a href="https://www.facebook.com/profile.php?id=61554157538242&mibextid=ZbWKwL&_rdc=2&_rdr#" target="_blank" aria-label="Facebook">
      <svg viewBox="0 0 40 40" fill="none">
        <circle cx="20" cy="20" r="19" stroke="#ffffff" stroke-width="2"/>
        <path fill="#ffffff" d="M22.5 13h2.5V9.5h-3c-2.5 0-4 1.5-4 4v2H16v4h2v10h4v-10h3l1-4h-4v-1.5c0-.6.4-1 1-1z"/>
      </svg>
    </a>

    <!-- TikTok -->
    <a href="https://www.tiktok.com/@pesantrendaqu_cikarang" target="_blank" aria-label="TikTok">
      <svg viewBox="0 0 40 40" fill="none">
        <circle cx="20" cy="20" r="19" stroke="#ffffff" stroke-width="2"/>
        <path fill="#ffffff" d="M27 13.5c-1.7 0-3.1-1.1-3.6-2.5V24c0 3.6-2.9 6.5-6.5 6.5S10.5 27.6 10.5 24s2.9-6.5 6.5-6.5c.4 0 .9 0 1.3.1v3.1c-.4-.2-.8-.3-1.3-.3-1.9 0-3.4 1.5-3.4 3.4S15.1 27 17 27s3.4-1.5 3.4-3.4v-14c1 .9 2.2 1.5 3.6 1.5v2.8z"/>
      </svg>
    </a>

  </div>
</footer>

</body>
</html>
`