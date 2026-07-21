<!DOCTYPE html>
<html lang="bn">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Tera Downloader - Play & Stream</title>
    <!-- Google Fonts -->
    <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700&display=swap" rel="stylesheet">
    <!-- FontAwesome Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    
    <style>
        :root {
            --bg-body: #f5f6fa;
            --bg-card: #ffffff;
            --text-main: #0f172a;
            --text-muted: #64748b;
            --primary-blue: #3b82f6;
            --light-blue: #eff6ff;
            --border-color: #f1f5f9;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Plus Jakarta Sans', sans-serif;
            -webkit-tap-highlight-color: transparent;
        }

        body {
            background-color: var(--bg-body);
            color: var(--text-main);
            display: flex;
            flex-direction: column;
            align-items: center;
            min-height: 100vh;
        }

        .app-container {
            width: 100%;
            max-width: 600px;
            background-color: var(--bg-body);
            min-height: 100vh;
            padding-bottom: 40px;
        }

        header {
            background-color: var(--bg-card);
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 15px 20px;
            border-bottom: 1px solid var(--border-color);
            position: sticky;
            top: 0;
            z-index: 100;
        }

        .logo-section {
            display: flex;
            align-items: center;
            gap: 10px;
            text-decoration: none;
        }

        .logo-icon {
            color: var(--primary-blue);
            font-size: 28px;
        }

        .logo-text {
            font-size: 18px;
            font-weight: 700;
            color: var(--text-main);
            line-height: 1.1;
        }

        .logo-sub {
            display: block;
            font-size: 11px;
            color: var(--text-muted);
            font-weight: 500;
        }

        .header-actions {
            display: flex;
            align-items: center;
            gap: 15px;
        }

        .lang-selector {
            display: flex;
            align-items: center;
            gap: 6px;
            background: #fff;
            border: 1px solid #e2e8f0;
            padding: 6px 12px;
            border-radius: 8px;
            font-size: 13px;
            font-weight: 500;
            color: #475569;
        }

        .menu-btn {
            font-size: 20px;
            color: #475569;
            background: none;
            border: none;
            cursor: pointer;
        }

        .main-content {
            padding: 16px;
            display: flex;
            flex-direction: column;
            gap: 16px;
        }

        .player-card {
            background-color: #000;
            border-radius: 16px;
            overflow: hidden;
            aspect-ratio: 16 / 9;
            box-shadow: 0 4px 20px rgba(0, 0, 0, 0.15);
            position: relative;
        }

        .player-card video {
            width: 100%;
            height: 100%;
            object-fit: contain;
        }

        .input-card {
            background-color: var(--bg-card);
            border-radius: 16px;
            padding: 16px;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.02);
            border: 1px solid var(--border-color);
        }

        .input-title {
            font-size: 14px;
            font-weight: 600;
            color: var(--text-muted);
            margin-bottom: 10px;
        }

        .input-group {
            display: flex;
            gap: 10px;
        }

        .input-group input {
            flex: 1;
            padding: 12px 16px;
            border: 1.5px solid #cbd5e1;
            border-radius: 12px;
            font-size: 14px;
            outline: none;
        }

        .input-group input:focus {
            border-color: var(--primary-blue);
            box-shadow: 0 0 0 3px rgba(59, 130, 246, 0.15);
        }

        .input-group button {
            background-color: var(--primary-blue);
            color: #fff;
            border: none;
            padding: 0 20px;
            border-radius: 12px;
            font-weight: 600;
            cursor: pointer;
            transition: 0.2s;
        }

        .input-group button:hover {
            background-color: #2563eb;
        }

        .info-card {
            background-color: var(--bg-card);
            border-radius: 16px;
            padding: 20px;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.02);
            border: 1px solid var(--border-color);
        }

        .video-title {
            font-size: 15px;
            font-weight: 700;
            line-height: 1.5;
            color: var(--text-main);
            word-break: break-all;
            margin-bottom: 20px;
        }

        .badges-wrapper {
            display: flex;
            justify-content: space-between;
            align-items: center;
            border-top: 1px solid var(--border-color);
            padding-top: 15px;
            flex-wrap: wrap;
            gap: 10px;
        }

        .badge-item {
            display: flex;
            align-items: center;
            gap: 8px;
            font-size: 13px;
            color: var(--text-muted);
            font-weight: 500;
        }

        .badge-item i {
            color: var(--primary-blue);
            font-size: 14px;
        }

        .promo-card {
            background-color: var(--bg-card);
            border-radius: 16px;
            padding: 24px;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.02);
            border: 1px solid var(--border-color);
            display: flex;
            flex-direction: column;
            gap: 14px;
        }

        .promo-icon-container {
            width: 48px;
            height: 48px;
            background-color: var(--light-blue);
            border-radius: 12px;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .promo-icon-container i {
            color: var(--primary-blue);
            font-size: 20px;
        }

        .promo-title {
            font-size: 16px;
            font-weight: 700;
            color: var(--text-main);
        }

        .promo-desc {
            font-size: 14px;
            line-height: 1.6;
            color: var(--text-muted);
        }
    </style>
</head>
<body>

    <div class="app-container">
        <!-- Header -->
        <header>
            <a href="#" class="logo-section">
                <i class="fa-solid fa-cloud-arrow-down logo-icon"></i>
                <div>
                    <span class="logo-text">Tera<br><span class="logo-sub">Downloader</span></span>
                </div>
            </a>
            <div class="header-actions">
                <div class="lang-selector">English <i class="fa-solid fa-chevron-down"></i></div>
                <button class="menu-btn"><i class="fa-solid fa-bars"></i></button>
            </div>
        </header>

        <!-- Main Content -->
        <main class="main-content">
            <!-- Video Player -->
            <div class="player-card">
                <video id="mainVideoPlayer" controls poster="https://images.unsplash.com/photo-1536440136628-849c177e76a1?q=80&w=1200">
                    <source id="videoSource" src="https://commondatastorage.googleapis.com/gtv-videos-bucket/sample/BigBuckBunny.mp4" type="video/mp4">
                    Your browser does not support the video tag.
                </video>
            </div>

            <!-- Input Card -->
            <div class="input-card">
                <div class="input-title">Paste Direct Video Link Below to Play instantly:</div>
                <div class="input-group">
                    <input type="text" id="videoUrlInput" placeholder="Paste .mp4 or TeraBox link here...">
                    <button id="streamBtn" onclick="handleStream()">Stream</button>
                </div>
            </div>

            <!-- Info Card -->
            <div class="info-card">
                <div class="video-title" id="displayedVideoTitle">
                    Sing.Geetam.2026.1080p.WEB-DL.Hindi.5.1-Telugu.5.1.ESub.x264-HDHub4u.Ms.mp4
                </div>
                <div class="badges-wrapper">
                    <div class="badge-item"><i class="fa-regular fa-eye"></i><span>Faster Stream</span></div>
                    <div class="badge-item"><i class="fa-solid fa-shield-halved"></i><span>Secure Playback</span></div>
                    <div class="badge-item"><i class="fa-solid fa-bolt"></i><span>Low Latency</span></div>
                </div>
            </div>

            <!-- Promo Cards -->
            <div class="promo-card">
                <div class="promo-icon-container"><i class="fa-solid fa-crown"></i></div>
                <div class="promo-title">Best Terabox Player</div>
                <div class="promo-desc">Experience the ultimate playback with our optimized player. We ensure smooth streaming, high-quality visuals, and zero buffering for all your Terabox videos.</div>
            </div>

            <div class="promo-card">
                <div class="promo-icon-container"><i class="fa-solid fa-universal-access"></i></div>
                <div class="promo-title">Easy Universal Controls</div>
                <div class="promo-desc">No extra downloads, no annoying advertisements. Just paste your link, tap stream, and enjoy clear audio and high-definition video directly in your browser.</div>
            </div>
        </main>
    </div>

    <!-- Script Logic -->
    <script>
        // আপনার ব্যাকএন্ড API URL থাকলে এখানে বসাবেন (যেমন: Cloudflare Worker URL)
        const BACKEND_API = ""; 

        async function handleStream() {
            const urlInput = document.getElementById('videoUrlInput').value.trim();
            const videoPlayer = document.getElementById('mainVideoPlayer');
            const videoSource = document.getElementById('videoSource');
            const displayTitle = document.getElementById('displayedVideoTitle');
            const streamBtn = document.getElementById('streamBtn');

            if (!urlInput) {
                alert("দয়া করে একটি লিংক পেস্ট করুন!");
                return;
            }

            // ১. ডাইরেক্ট MP4 ফাইল লিংক হলে
            if (urlInput.includes('.mp4')) {
                videoSource.src = urlInput;
                videoPlayer.load();
                videoPlayer.play();
                
                try {
                    const fileName = urlInput.substring(urlInput.lastIndexOf('/') + 1);
                    displayTitle.textContent = fileName ? decodeURIComponent(fileName) : "Direct Stream";
                } catch (e) {
                    displayTitle.textContent = "Direct Video Stream";
                }
                return;
            }

            // ২. ব্যাকএন্ড API কানেক্ট করা থাকলে
            if (BACKEND_API) {
                streamBtn.disabled = true;
                streamBtn.innerText = "Processing...";
                displayTitle.textContent = "Extracting video from TeraBox...";

                try {
                    const response = await fetch(BACKEND_API + encodeURIComponent(urlInput));
                    const data = await response.json();

                    if (data.status === "success" && data.streamUrl) {
                        videoSource.src = data.streamUrl;
                        videoPlayer.load();
                        videoPlayer.play();
                        displayTitle.textContent = data.title || "TeraBox Streamed Video";
                    } else {
                        alert("ভিডিও এক্সট্র্যাক্ট করা সম্ভব হয়নি। লিংকটি চেক করুন।");
                        displayTitle.textContent = "Extraction Error";
                    }
                } catch (err) {
                    console.error(err);
                    alert("API কানেকশনে সমস্যা হয়েছে!");
                    displayTitle.textContent = "Server Connection Error";
                } finally {
                    streamBtn.disabled = false;
                    streamBtn.innerText = "Stream";
                }
            } else {
                // API সেট করা না থাকলে লোকাল ডেমো প্লেব্যাক
                streamBtn.innerText = "Stream";
                videoSource.src = "https://commondatastorage.googleapis.com/gtv-videos-bucket/sample/ElephantsDream.mp4";
                videoPlayer.load();
                videoPlayer.play();
                displayTitle.textContent = "Demo_TeraBox_Stream_Sample.mp4";
            }
        }
    </script>
</body>
</html>
