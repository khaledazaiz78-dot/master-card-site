<!DOCTYPE html>
<html lang="ar">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>YOUR MASTER GOLD CARD</title>
    <style>
        body {
            margin: 0;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: white;
            background-image: url('https://i.imgur.com/gc4jtbY.png');
            background-size: cover;
            background-position: center;
            background-repeat: no-repeat;
            overflow-x: hidden;
            direction: rtl;
        }

        header {
            background-color: #7B1E1E;
            color: gold;
            padding: 1rem 2rem;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        header h1 {
            font-size: 1.5rem;
        }

        .lang-switch {
            background: gold;
            color: #7B1E1E;
            border: none;
            padding: 0.5rem 1rem;
            font-weight: bold;
            cursor: pointer;
        }

        main {
            padding: 2rem;
            text-align: center;
        }

        .card-container {
            margin: 2rem auto;
            max-width: 300px;
            animation: fadeIn 1.5s ease-in-out;
        }

        .card-container img {
            width: 100%;
            border-radius: 12px;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.2);
        }

        .button {
            background-color: #7B1E1E;
            color: gold;
            padding: 0.75rem 1.5rem;
            border: none;
            border-radius: 8px;
            font-size: 1rem;
            margin: 1rem 0;
            cursor: pointer;
            transition: 0.3s;
        }

        .button:hover {
            background-color: #5c1515;
        }

        .footer {
            background-color: #f8f8f8;
            color: #555;
            padding: 2rem;
            text-align: center;
            font-size: 0.9rem;
            border-top: 1px solid #ccc;
        }

        .floating-accessories {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            background-image: url('https://i.imgur.com/UzEwFPK.png');
            background-size: contain;
            background-repeat: repeat;
            opacity: 0.05;
            animation: float 30s linear infinite;
        }

        @keyframes float {
            0% { background-position: 0 0; }
            100% { background-position: 1000px 1000px; }
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }
    </style>
</head>

<body>
    <div class="floating-accessories"></div>
    <header>
        <h1>بطاقتك MASTER GOLD</h1>
        <button class="lang-switch" onclick="toggleLang()">Français</button>
    </header>
    <main>
        <div class="card-container">
            <img src="YOUR_CARD_IMAGE_URL" alt="Master Gold Card">
        </div>
        <button class="button" onclick="scanQR()">تحديث البطاقة</button>
        <br>
        <a class="button" href="https://master-store.flexdz.store/" target="_blank">زيارة المتجر</a>
    </main>
    <div class="footer">
        جميع الحقوق محفوظة &copy; Master Store 2025<br>
        خدمة العملاء: <a href="tel:0540918388">0540918388</a>
    </div>

    <script>
        function toggleLang() {
            const currentLang = document.documentElement.lang;
            document.documentElement.lang = currentLang === 'ar' ? 'fr' : 'ar';
            location.reload();
        }

        function scanQR() {
            alert("الرجاء مسح كود QR الجديد الذي تم إرساله لك لتحديث البطاقة.");
        }
    </script>
</body>

</html>
