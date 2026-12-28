<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="theme-color" content="#071b16">

    <title>Colab Studio | Coming Soon</title>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            min-height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            padding: 24px;
            font-family: Inter, -apple-system, BlinkMacSystemFont,
                         "Segoe UI", sans-serif;
            color: #e5eee9;
            background:
                radial-gradient(
                    ellipse at 50% 0%,
                    rgba(26, 91, 65, 0.25),
                    transparent 65%
                ),
                #071b16;
        }

        .container {
            width: 100%;
            max-width: 520px;
            text-align: center;
        }

        .logo {
            width: 58px;
            height: 58px;
            display: flex;
            align-items: center;
            justify-content: center;
            margin: 0 auto 30px;
            border: 1px solid rgba(112, 190, 148, 0.25);
            border-radius: 17px;
            background: rgba(34, 105, 72, 0.18);
        }

        .logo svg {
            width: 32px;
            height: 32px;
        }

        .status {
            display: inline-flex;
            align-items: center;
            gap: 9px;
            padding: 8px 13px;
            margin-bottom: 25px;
            border: 1px solid rgba(112, 190, 148, 0.2);
            border-radius: 30px;
            background: rgba(34, 105, 72, 0.12);
            color: #9acbad;
            font-size: 12px;
            letter-spacing: 1px;
            text-transform: uppercase;
        }

        .dot {
            width: 7px;
            height: 7px;
            flex-shrink: 0;
            border-radius: 50%;
            background: #69d49a;
            box-shadow: 0 0 10px rgba(105, 212, 154, 0.7);
            animation: pulse 1.8s ease-in-out infinite;
        }

        @keyframes pulse {
            0%, 100% {
                opacity: 1;
                transform: scale(1);
                box-shadow: 0 0 5px rgba(105, 212, 154, 0.5);
            }

            50% {
                opacity: 0.55;
                transform: scale(0.8);
                box-shadow: 0 0 13px rgba(105, 212, 154, 0.9);
            }
        }

        h1 {
            margin-bottom: 16px;
            font-size: clamp(32px, 7vw, 46px);
            font-weight: 650;
            letter-spacing: -1.8px;
        }

        h1 span {
            color: #80c99e;
        }

        .description {
            max-width: 420px;
            margin: 0 auto;
            color: #91a79b;
            font-size: 15px;
            line-height: 1.8;
        }

        .footer {
            margin-top: 65px;
            color: #536d60;
            font-size: 12px;
            letter-spacing: 0.4px;
        }

        @media (max-width: 480px) {
            .footer {
                margin-top: 50px;
            }
        }

        @media (prefers-reduced-motion: reduce) {
            .dot {
                animation: none;
            }
        }
    </style>
</head>

<body>

    <main class="container">

        <div class="logo">
            <svg viewBox="0 0 40 40" fill="none"
                 xmlns="http://www.w3.org/2000/svg">

                <rect x="5" y="7" width="21" height="17"
                      rx="5" stroke="#80C99E" stroke-width="2"/>

                <rect x="14" y="16" width="21" height="17"
                      rx="5" stroke="#80C99E" stroke-width="2"/>

                <path d="M13 15H18M22 25H27"
                      stroke="#B0E5C3" stroke-width="2"
                      stroke-linecap="round"/>

            </svg>
        </div>

        <div class="status">
            <span class="dot"></span>
            Deployment in progress
        </div>

        <h1>Colab <span>Studio</span></h1>

        <p class="description">
            We're preparing the live version of Colab Studio.
            The project is currently being deployed and will
            be available here shortly.
            <br><br>
            Thank you for your patience.
        </p>

        <div class="footer">
            © 2026 Colab Studio
        </div>

    </main>

</body>
</html>