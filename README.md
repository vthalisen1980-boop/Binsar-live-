# Binsar-live-
News
<!DOCTYPE html>
<html lang="hi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Binsar Live - थलीसैंण की आवाज</title>
    <meta name="description" content="Binsar Live - थलीसैंण, पौड़ी गढ़वाल की सबसे तेज खबर। Live News, Breaking News, पहाड़ की आवाज।">
    <style>
        :root { --red: #E50914; --dark: #0f0f0f; --card: #1a1a1a; }
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body { font-family: system-ui, sans-serif; background: var(--dark); color: white; line-height: 1.6; }
        
        .topbar { background: #000; padding: 8px 15px; font-size: 14px; text-align: center; }
        .header { background: linear-gradient(90deg, var(--red), #b20710); padding: 15px; display: flex; align-items: center; justify-content: space-between; position: sticky; top: 0; z-index: 100; }
        .logo { font-size: 28px; font-weight: 900; letter-spacing: 1px; }
        .live { background: white; color: var(--red); padding: 4px 10px; border-radius: 4px; font-size: 13px; font-weight: 700; animation: blink 1.5s infinite; }
        @keyframes blink { 50% { opacity: 0.7; } }
        
        .breaking { background: #000; padding: 12px 0; border-top: 2px solid var(--red); border-bottom: 2px solid var(--red); overflow: hidden; }
        .breaking span { display: inline-block; white-space: nowrap; animation: scroll 30s linear infinite; padding-left: 100%; font-weight: 600; }
        .breaking b { color: var(--red); margin-right: 15px; }
        .breaking i { color: #FFD700; margin: 0 40px; font-style: normal; }
        @keyframes scroll { 0% { transform: translateX(0); } 100% { transform: translateX(-100%); } }
        
        .container { max-width: 1100px; margin: 0 auto; padding: 20px 15px; }
        .hero iframe { width: 100%; height: 500px; border: 3px solid var(--red); border-radius: 10px; }
        @media (max-width: 768px) { .hero iframe { height: 250px; } }
        
        .title { font-size: 24px; margin: 30px 0 15px; border-left: 5px solid var(--red); padding-left: 12px; }
        .grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(300px, 1fr)); gap: 20px; }
        .card { background: var(--card); border-radius: 10px; overflow: hidden; border: 1px solid #333; transition: .3s; }
        .card:hover { transform: translateY(-5px); border-color: var(--red); }
        .card img { width: 100%; height: 200px; object-fit: cover; }
        .card-body { padding: 15px; }
        .card h3 { font-size: 18px; margin-bottom: 8px; }
        .card p { color: #aaa; font-size: 14px; margin-bottom: 10px; }
        .card .meta { color: var(--red); font-size: 12px; font-weight: 600; }
        
        .footer { background: #000; text-align: center; padding: 30px 15px; margin-top: 40px; border-top: 3px solid var(--red); }
        .footer .links { margin: 15px 0; }
        .footer a { color: var(--red); text-decoration: none; margin: 0 10px; font-weight: 600; }
        .whatsapp { background: #25D366; color: white !important; padding: 10px 20px; border-radius: 50px; display: inline-block; margin-top: 10px; }
    </style>
</head>
<body>

    <div class="topbar">📍 थलीसैंण, पौड़ी गढ़वाल से Live | आज: 25 सितंबर 2026</div>

    <div class="header">
        <div class="logo">BINSAR LIVE</div>
        <div class="live">● LIVE</div>
    </div>

    <div class="breaking">
        <span>
            <b>BREAKING</b> थलीसैंण में भारी बारिश से अलर्ट जारी <i>|</i>
            <b>UPDATE</b> बद्रीनाथ हाईवे पर यातायात शुरू <i>|</i>
            <b>BINSAR LIVE</b> पहाड़ की सबसे तेज खबर के लिए सब्सक्राइब करें <i>|</i>
        </span>
    </div>

    <div class="container">
        <div class="hero">
            <!-- यहाँ अपना Latest YouTube Video ID डालना है -->
            <iframe src="https://www.youtube.com/embed/dQw4w9WgXcQ" title="Binsar Live Latest News" allowfullscreen></iframe>
        </div>

        <h2 class="title">ताजा खबरें</h2>
        <div class="grid">
            <div class="card">
                <img src="https://images.unsplash.com/photo-1578662996442-48f60103fc96?w=500" alt="थलीसैंण बाजार">
                <div class="card-body">
                    <h3>थलीसैंण बाजार में जाम से लोग परेशान, प्रशासन मौन</h3>
                    <p>मुख्य चौराहे पर रोज लगता है 2 घंटे का जाम। स्थानीय लोगों ने चक्का जाम की चेतावनी दी...</p>
                    <div class="meta">25 Sep 2026 | थलीसैंण</div>
                </div>
            </div>

            <div class="card">
                <img src="https://images.unsplash.com/photo-1544735716-392fe2489ffa?w=500" alt="पहाड़ बारिश">
                <div class="card-body">
                    <h3>पहाड़ों में मौसम ने ली करवट, 3 दिन भारी बारिश का अलर्ट</h3>
                    <p>मौसम विभाग ने पौड़ी, चमोली, रुद्रप्रयाग में ऑरेंज अलर्ट जारी किया है...</p>
                    <div class="meta">24 Sep 2026 | मौसम</div>
                </div>
            </div>

            <div class="card">
                <img src="https://images.unsplash.com/photo-1586773860418-d37222d8fce3?w=500" alt="स्कूल">
                <div class="card-body">
                    <h3>GIC थलीसैंण के बच्चों ने जीता राज्य स्तरीय विज्ञान मेला</h3>
                    <p>छात्रों ने 'पहाड़ी चार्जर' नामक प्रोजेक्ट से पहला स्थान हासिल किया...</p>
                    <div class="meta">23 Sep 2026 | शिक्षा</div>
                </div>
            </div>
        </div>
    </div>

    <div class="footer">
        <h3>BINSAR LIVE</h3>
        <p>थलीसैंण की आवाज, पहाड़ की बात</p>
        <div class="links">
            <a href="https://youtube.com/@binsarlive" target="_blank">YouTube</a>
            <a href="https://facebook.com/binsarlive" target="_blank">Facebook</a>
            <a href="https://instagram.com/binsarlive" target="_blank">Instagram</a>
        </div>
        <a href="https://wa.me/919876543210?text=Binsar%20Live%20की%20खबर%20भेजनी%20है" class="whatsapp">WhatsApp पर खबर भेजें</a>
        <p style="margin-top:20px; font-size:12px; color:#666;">© 2026 Binsar Live | Designed with ❤️ in Thalisain</p>
    </div>

</body>
</html>
