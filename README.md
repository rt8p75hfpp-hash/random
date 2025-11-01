# random
<!DOCTYPE html>
<html lang="uk">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Про мене</title>
    <style>
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            margin: 0;
            padding: 20px;
        }
        .card {
            background: white;
            border-radius: 20px;
            padding: 40px;
            max-width: 500px;
            box-shadow: 0 20px 60px rgba(0,0,0,0.3);
            animation: fadeIn 0.6s ease-out;
        }
        @keyframes fadeIn {
            from {
                opacity: 0;
                transform: translateY(20px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }
        h1 {
            color: #667eea;
            margin-top: 0;
            font-size: 2em;
            text-align: center;
        }
        .info-section {
            margin: 20px 0;
        }
        .info-label {
            font-weight: bold;
            color: #764ba2;
            margin-bottom: 5px;
        }
        .info-content {
            color: #555;
            line-height: 1.6;
            padding: 10px;
            background: #f8f9fa;
            border-radius: 8px;
        }
        .avatar {
            width: 100px;
            height: 100px;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            border-radius: 50%;
            margin: 0 auto 20px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 40px;
            color: white;
        }
    </style>
</head>
<body>
    <div class="card">
        <div class="avatar">👤</div>
        <h1>Про мене</h1>
        
        <div class="info-section">
            <div class="info-label">ranom</div>
            <div class="info-content">Користувач Claude</div>
        </div>
        
        <div class="info-section">
            <div class="info-label">Інтереси:</div>
            <div class="info-content">Технології, програмування, вивчення нового</div>
        </div>
        
        <div class="info-section">
            <div class="info-label">Про себе:</div>
            <div class="info-content">
                Людина, яка цікавиться сучасними технологіями та розвитком. 
                Завжди відкрита до нових знань і можливостей.
            </div>
        </div>
        
        <div class="info-section">
            <div class="info-label">Місто:</div>
            <div class="info-content">Україна</div>
        </div>
    </div>
</body>
