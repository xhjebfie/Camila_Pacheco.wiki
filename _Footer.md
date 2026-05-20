<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Camila Pacheco - Production Employee</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            line-height: 1.6;
            color: #333;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 20px;
        }

        .container {
            background: white;
            border-radius: 10px;
            box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
            max-width: 600px;
            width: 100%;
            overflow: hidden;
        }

        .header {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            padding: 60px 40px;
            text-align: center;
        }

        .header h1 {
            font-size: 2.5em;
            margin-bottom: 10px;
            font-weight: 700;
        }

        .header .title {
            font-size: 1.3em;
            font-weight: 300;
            opacity: 0.95;
        }

        .content {
            padding: 40px;
        }

        .info-section {
            margin-bottom: 30px;
        }

        .info-section h2 {
            color: #667eea;
            font-size: 1.3em;
            margin-bottom: 15px;
            display: flex;
            align-items: center;
        }

        .info-section h2::before {
            content: '';
            width: 4px;
            height: 24px;
            background: #667eea;
            margin-right: 12px;
            border-radius: 2px;
        }

        .info-item {
            background: #f8f9fa;
            padding: 15px 20px;
            border-radius: 8px;
            margin-bottom: 12px;
            border-left: 4px solid #764ba2;
        }

        .info-item strong {
            color: #667eea;
            display: block;
            margin-bottom: 5px;
        }

        .info-item span {
            color: #666;
            font-size: 0.95em;
        }

        .responsibilities {
            list-style: none;
        }

        .responsibilities li {
            padding: 12px 0;
            padding-left: 30px;
            position: relative;
            color: #555;
            line-height: 1.8;
        }

        .responsibilities li::before {
            content: '✓';
            position: absolute;
            left: 0;
            color: #667eea;
            font-weight: bold;
            font-size: 1.2em;
        }

        .footer {
            background: #f8f9fa;
            padding: 20px 40px;
            text-align: center;
            border-top: 1px solid #eee;
            font-size: 0.9em;
            color: #777;
        }

        @media (max-width: 600px) {
            .header {
                padding: 40px 20px;
            }

            .header h1 {
                font-size: 1.8em;
            }

            .content {
                padding: 25px;
            }

            .header .title {
                font-size: 1.1em;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="header">
            <h1>Camila Pacheco</h1>
            <p class="title">Production Employee</p>
        </div>

        <div class="content">
            <div class="info-section">
                <h2>Professional Profile</h2>
                <div class="info-item">
                    <strong>Age</strong>
                    <span>45 years old</span>
                </div>
                <div class="info-item">
                    <strong>Company</strong>
                    <span>Continental</span>
                </div>
                <div class="info-item">
                    <strong>Location</strong>
                    <span>Regensburg, Germany</span>
                </div>
            </div>

            <div class="info-section">
                <h2>Responsibilities</h2>
                <ul class="responsibilities">
                    <li>Manufacturing processes oversight</li>
                    <li>Machine operation and maintenance</li>
                    <li>Quality control and assurance</li>
                    <li>Daily operational excellence</li>
                </ul>
            </div>

            <div class="info-section">
                <h2>About</h2>
                <p style="color: #666; line-height: 1.8;">
                    Experienced production employee with expertise in manufacturing and quality control. 
                    Dedicated to maintaining high standards in operational processes at Continental's 
                    Regensburg facility.
                </p>
            </div>
        </div>

        <div class="footer">
            <p>&copy; 2026 Camila Pacheco Portfolio. All rights reserved.</p>
        </div>
    </div>
</body>
</html>