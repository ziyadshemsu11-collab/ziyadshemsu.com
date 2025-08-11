<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>Ziyad Shemsu | Official Website</title>
<style>
    :root {
        --main: #1D3557;
        --accent: #A8DADC;
        --bg: #F1FAEE;
        --text: #343A40;
    }
    body {
        margin: 0;
        font-family: 'Segoe UI', sans-serif;
        background-color: var(--bg);
        color: var(--text);
        overflow-x: hidden;
    }
    header {
        background: linear-gradient(135deg, var(--main), #0B2545);
        color: white;
        text-align: center;
        padding: 50px 20px;
    }
    header h1 {
        font-size: 2.5rem;
        margin: 0;
    }
    header p {
        font-size: 1.2rem;
        margin-top: 10px;
    }
    nav {
        margin-top: 20px;
    }
    nav a {
        display: inline-block;
        margin: 0 10px;
        text-decoration: none;
        color: white;
        background-color: var(--accent);
        padding: 10px 15px;
        border-radius: 30px;
        font-weight: bold;
        transition: transform 0.3s, background 0.3s;
    }
    nav a:hover {
        background-color: white;
        color: var(--main);
        transform: scale(1.05);
    }
    /* Hero Section */
    .hero {
        text-align: center;
        padding: 40px 20px;
    }
    .hero button {
        background-color: var(--main);
        color: white;
        border: none;
        padding: 12px 20px;
        font-size: 1rem;
        border-radius: 5px;
        cursor: pointer;
        margin-top: 15px;
        transition: 0.3s;
    }
    .hero button:hover {
        background-color: var(--accent);
        color: var(--main);
    }
    /* Video Section */
    .video-section {
        max-width: 1100px;
        margin: auto;
        padding: 20px;
    }
    .video-grid {
        display: grid;
        grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
        gap: 20px;
    }
    .video-card {
        background-color: white;
        border-radius: 10px;
        overflow: hidden;
        box-shadow: 0 4px 10px rgba(0,0,0,0.1);
        transition: transform 0.3s;
    }
    .video-card:hover {
        transform: scale(1.03);
    }
    .video-card iframe {
        width: 100%;
        height: 200px;
    }
    .video-card h3 {
        margin: 10px;
        font-size: 1.1rem;
    }
    /* Footer */
    footer {
        background-color: var(--main);
        color: white;
        text-align: center;
        padding: 15px;
        font-size: 0.9rem;
        margin-top: 20px;
    }
</style>
</head>
<body>

<header>
    <h1>Ziyad Shemsu</h1>
    <p>Official Creator Portfolio – YouTube & Social Media</p>
    <nav>
        <a href="https://www.youtube.com/@ziyadshemsu_18" target="_blank">YouTube</a>
        <a href="https://www.tiktok.com/@ziyadnews" target="_blank">TikTok</a>
        <a href="https://www.instagram.com/@ziyadshemsu_19" target="_blank">Instagram</a>
        <a href="https://www.x.com/@ziyadshemsu11" target="_blank">Twitter</a>
    </nav>
</header>

<section class="hero">
    <h2>Welcome to My Official Page</h2>
    <p>Watch my latest videos and follow me on all platforms!</p>
    <button onclick="window.open('https://www.youtube.com/@ziyadshemsu_18', '_blank')">Subscribe Now</button>
</section>

<section class="video-section">
    <h2 style="text-align:center; margin-bottom:20px;">Latest Videos</h2>
    <div id="videoGrid" class="video-grid"></div>
</section>

<footer>
    &copy; 2025 Ziyad Shemsu – All Rights Reserved
</footer>

<script>
    const apiKey = "YOUR_API_KEY"; // 🔹 AIzaSyB5arGkVh4i0X_LXHxRiccAxmJ6-eyjOf4
    const channelId = "YOUR_CHANNEL_ID"; // 🔹 https://www.youtube.com/channel/UCuhfDleEZ1rVJV2HLkxINKw

    async function fetchVideos() {
        try {
            const url = `https://www.googleapis.com/youtube/v3/search?key=${apiKey}&channelId=${channelId}&part=snippet,id&order=date&maxResults=6`;
            const res = await fetch(url);
            const data = await res.json();

            let html = "";
            data.items.forEach(item => {
                if (item.id.kind === "youtube#video") {
                    html += `
                        <div class="video-card">
                            <iframe src="https://www.youtube.com/embed/${item.id.videoId}" allowfullscreen></iframe>
                            <h3>${item.snippet.title}</h3>
                        </div>
                    `;
                }
            });

            document.getElementById("videoGrid").innerHTML = html;
        } catch (error) {
            document.getElementById("videoGrid").innerHTML = "<p style='text-align:center;'>Error loading videos. Please try again later.</p>";
        }
    }

    fetchVideos();
</script>

</body>
</html>
