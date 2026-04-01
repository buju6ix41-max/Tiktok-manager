# Tiktok-manager
Tiktok managing
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes">
    <title>JobSync | TikTok Engagement Suite</title>
    <!-- Tailwind + Font Awesome + Chart.js -->
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
    <script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.0/dist/chart.umd.min.js"></script>
    <style>
        /* custom scroll and transitions */
        .transition-smooth { transition: all 0.2s ease; }
        .card-hover:hover { transform: translateY(-2px); box-shadow: 0 10px 25px -5px rgba(0,0,0,0.08); }
        .tab-active { border-bottom: 2px solid #3b82f6; color: #1e40af; font-weight: 600; }
        .toast-notify { position: fixed; bottom: 24px; right: 24px; z-index: 999; }
    </style>
</head>
<body class="bg-gray-50 font-sans antialiased">

    <!-- Main Layout -->
    <div class="flex h-screen overflow-hidden">
        <!-- Sidebar -->
        <aside class="w-72 bg-white shadow-xl z-10 flex flex-col border-r border-gray-200">
            <div class="p-6 border-b border-gray-100">
                <h1 class="text-2xl font-bold bg-gradient-to-r from-blue-700 to-indigo-700 bg-clip-text text-transparent">
                    <i class="fab fa-tiktok text-blue-500 mr-2"></i>JobSync
                </h1>
                <p class="text-xs text-gray-500 mt-1">Engagement intelligence</p>
            </div>
            <nav class="flex-1 py-6 px-4 space-y-1.5">
                <button data-tab="dashboard" class="nav-tab w-full flex items-center gap-3 px-4 py-3 rounded-xl text-gray-700 hover:bg-blue-50 hover:text-blue-700 transition-smooth"><i class="fas fa-chart-line w-5"></i> Dashboard</button>
                <button data-tab="campaign" class="nav-tab w-full flex items-center gap-3 px-4 py-3 rounded-xl text-gray-700 hover:bg-blue-50"><i class="fas fa-bullhorn w-5"></i> Campaign Manager</button>
                <button data-tab="discovery" class="nav-tab w-full flex items-center gap-3 px-4 py-3 rounded-xl text-gray-700 hover:bg-blue-50"><i class="fas fa-magnifying-glass w-5"></i> Content Discovery</button>
                <button data-tab="engagement" class="nav-tab w-full flex items-center gap-3 px-4 py-3 rounded-xl text-gray-700 hover:bg-blue-50"><i class="fas fa-comment-dots w-5"></i> Comment Engine</button>
                <button data-tab="accounts" class="nav-tab w-full flex items-center gap-3 px-4 py-3 rounded-xl text-gray-700 hover:bg-blue-50"><i class="fas fa-users w-5"></i> Multi-Account</button>
                <button data-tab="analytics" class="nav-tab w-full flex items-center gap-3 px-4 py-3 rounded-xl text-gray-700 hover:bg-blue-50"><i class="fas fa-chart-simple w-5"></i> Analytics & AB</button>
                <button data-tab="settings" class="nav-tab w-full flex items-center gap-3 px-4 py-3 rounded-xl text-gray-700 hover:bg-blue-50"><i class="fas fa-sliders-h w-5"></i> Safety & Rules</button>
            </nav>
            <div class="p-4 border-t border-gray-100 text-xs text-gray-400">
                <i class="fas fa-shield-alt"></i> Simulation mode · TikTok API ready
            </div>
        </aside>

        <!-- Main Content -->
        <main class="flex-1 overflow-y-auto p-6 bg-gray-50">
            <div id="tabContent" class="max-w-7xl mx-auto">
                <!-- dynamic views rendered via js -->
                <div class="text-center text-gray-400 mt-20">Loading interface...</div>
            </div>
        </main>
    </div>

    <!-- Toast Container -->
    <div id="toastContainer" class="toast-notify flex flex-col gap-2"></div>

    <script>
        // ----------------------------- MOCK DATA & STATE ---------------------------------
        let currentTab = "dashboard";
        let selectedVideoId = null;    // for comment engine
        let engagementProgress = false;
        let replyQueueActive = false;

        // Core data models
        let videos = [];                // populated on init
        let commentsDB = {};            // key: videoId -> array of comments
        let repliesLog = [];            // track each reply {id, videoId, commentId, text, accountUsed, timestamp, conversionSim}
        let accounts = [
            { id: "acc1", username: "earn_hub_us", proxy: "us-proxy-01", health: "good", active: true, postsToday: 4 },
            { id: "acc2", username: "careerboost_uk", proxy: "uk-proxy-02", health: "good", active: true, postsToday: 2 },
            { id: "acc3", username: "remote_income_ca", proxy: "ca-proxy-01", health: "good", active: false, postsToday: 0 },
        ];
        let campaignSettings = {
            enabled: true,
            targetCountries: { US: true, UK: true, Canada: true, Australia: true, Ireland: true },
            primaryKeywords: ["job search","employment","career","hiring","unemployed","resume","CV","interview","job application","work from home","remote work","income opportunity","layoff","furloughed","job vacancy","recruitment"],
            negativeKeywords: ["scam","bot","spam","fake","gambling","crypto pump"],
            replyTemplates: [
                { id: "t1", text: "Dm me i have a way you can earn by only listening to me.", weight: 70, variationStyle: "default" },
                { id: "t2", text: "Hey! DM me if you're open to a simple listening-based earning method 💸", weight: 30, variationStyle: "friendly" }
            ],
            abTestActive: true,
            scheduleActive: false,
            minDelaySec: 8,
            maxDelaySec: 18,
            randomizationIntensity: "medium"
        };
        let regionKeywordsMap = { US:"resume", UK:"CV", Canada:"job hiring", Australia:"employment", Ireland:"career fair" };
        let activityFeed = []; // log events
        let engagementStats = { totalReplies:0, conversions:0, byCountry:{ US:0, UK:0, Canada:0, Australia:0, Ireland:0 }, byKeyword:{} };

        // helper: add feed log
        function addFeed(message, type="info") {
            const entry = { id: Date.now(), message, timestamp: new Date().toLocaleTimeString(), type };
            activityFeed.unshift(entry);
            if(activityFeed.length > 50) activityFeed.pop();
            renderCurrentTab(); // refresh if needed (optimize but ok)
        }

        // helper toast
        function showToast(message, type="success") {
            const container = document.getElementById("toastContainer");
            const toast = document.createElement("div");
            toast.className = `bg-white rounded-lg shadow-lg border-l-4 px-4 py-3 flex items-center gap-3 animate-fade-in ${type==='success'?'border-green-500':'border-red-500'} transition-all`;
            toast.innerHTML = `<i class="fas ${type==='success'?'fa-check-circle text-green-500':'fa-exclamation-triangle text-red-500'}"></i><span class="text-sm">${message}</span>`;
            container.appendChild(toast);
            setTimeout(() => toast.remove(), 3500);
        }

        // generate mock videos & comments
        function generateMockData() {
            const jobTitles = ["Tech Layoffs 2025", "How I got hired in 3 days", "Remote jobs worldwide 🌍", "CV tips that work", "Unemployed? Watch this", "Recruitment secrets", "Work from home legit", "Interview hacks", "Career switch success", "Earn while listening podcast"];
            videos = [];
            for(let i=1;i<=12;i++) {
                let country = ["US","UK","Canada","Australia","Ireland"][i%5];
                let relevance = 65 + (i*2) % 30;
                videos.push({
                    id: `vid_${i}`,
                    title: jobTitles[i%jobTitles.length] + (i>9 ? " 🔥" : ""),
                    author: `@creator_${i}`,
                    description: `Amazing insights about ${campaignSettings.primaryKeywords[i%campaignSettings.primaryKeywords.length]} and more.`,
                    country: country,
                    relevanceScore: relevance,
                    flagged: false,
                    commentsCount: 0,
                });
            }
            // create comments for each video
            const commentSamples = [
                "I'm desperately looking for a job, any leads?",
                "Just got laid off, feeling lost 😔",
                "Great video! Need remote work options",
                "CV tips are useful, thanks",
                "Is this legit? I need income from home",
                "I have an interview tomorrow wish me luck",
                "Hiring? I have 5 years experience",
                "Unemployed for 3 months, any advice?",
                "I want to earn online, dm me?",
                "This is scam don't trust",
                "Best career advice! thank you",
                "Work from home opportunities in UK?",
                "US remote job please",
                "Not interested",
                "Layoffs are hitting hard",
                "Recruitment agencies any good?"
            ];
            videos.forEach(vid => {
                let comms = [];
                let num = 5 + Math.floor(Math.random() * 12);
                for(let j=0;j<num;j++) {
                    let text = commentSamples[Math.floor(Math.random()*commentSamples.length)];
                    if(Math.random()>0.6) text = text + " " + campaignSettings.primaryKeywords[Math.floor(Math.random()*campaignSettings.primaryKeywords.length)];
                    let isRelevant = campaignSettings.primaryKeywords.some(kw => text.toLowerCase().includes(kw.toLowerCase()));
                    comms.push({
                        id: `c_${vid.id}_${j}`,
                        user: `user_${j}_${Math.floor(Math.random()*900)}`,
                        text: text,
                        timestamp: new Date().toISOString(),
                        keywordDensity: isRelevant ? 2 + Math.random()*3 : 0,
                        sentiment: text.includes("desperat") || text.includes("lost") ? 0.2 : (text.includes("thanks")?0.9:0.6),
                        replied: false,
                        replyText: null
                    });
                }
                commentsDB[vid.id] = comms;
                vid.commentsCount = comms.length;
            });
        }

        // reply generation engine with contextual variation
        function generateReplyForComment(commentText, commentObj) {
            let templates = campaignSettings.replyTemplates;
            let selectedTemplate = templates[0];
            if(campaignSettings.abTestActive && templates.length>1) {
                let rand = Math.random()*100;
                let cumulative=0;
                for(let t of templates) {
                    cumulative += t.weight;
                    if(rand <= cumulative) { selectedTemplate = t; break; }
                }
            }
            let baseReply = selectedTemplate.text;
            // contextual personalization
            let lowerComment = commentText.toLowerCase();
            if(lowerComment.includes("unemployed") || lowerComment.includes("laid off")) baseReply = "I understand the struggle! " + baseReply;
            if(lowerComment.includes("remote")) baseReply = "Perfect timing! " + baseReply + " 🌟";
            if(lowerComment.includes("uk") || lowerComment.includes("cv")) baseReply = baseReply.replace("Dm me", "DM me (UK friendly)");
            if(lowerComment.includes("us") || lowerComment.includes("resume")) baseReply = baseReply + " 🇺🇸";
            // randomization to avoid detection
            if(campaignSettings.randomizationIntensity !== "low") {
                let randAdd = ["✨", "💬", "👉", "🔥", "💼"][Math.floor(Math.random()*5)];
                if(Math.random()>0.7) baseReply = baseReply + " " + randAdd;
                if(Math.random()>0.8) baseReply = baseReply.toLowerCase();
            }
            return baseReply;
        }

        // scan comments for relevance (keyword detection, sentiment filtering)
        function getRelevantComments(videoId, limit=20) {
            let comments = commentsDB[videoId] || [];
            return comments.filter(c => {
                if(c.replied) return false;
                let text = c.text.toLowerCase();
                let hasKeyword = campaignSettings.primaryKeywords.some(kw => text.includes(kw.toLowerCase()));
                let hasNegative = campaignSettings.negativeKeywords.some(neg => text.includes(neg.toLowerCase()));
                let density = campaignSettings.primaryKeywords.reduce((acc,kw) => acc + (text.split(kw.toLowerCase()).length-1), 0);
                c.keywordDensity = density;
                return hasKeyword && !hasNegative && density>0;
            }).sort((a,b)=> b.keywordDensity - a.keywordDensity).slice(0,limit);
        }

        // simulate sequential reply posting with throttling, rotation & safety
        async function startSequentialEngagement(videoId) {
            if(engagementProgress) { showToast("Engagement already running", "error"); return false; }
            const relevant = getRelevantComments(videoId);
            if(relevant.length === 0) { showToast("No relevant comments found for this video.", "error"); return false; }
            engagementProgress = true;
            replyQueueActive = true;
            addFeed(`🚀 Starting sequential replies for ${videoId} (${relevant.length} targets)`, "info");
            for(let i=0; i<relevant.length; i++) {
                if(!replyQueueActive) break;
                const comment = relevant[i];
                // account rotation: pick active account with round robin
                let activeAccounts = accounts.filter(acc => acc.active && acc.health === "good");
                if(activeAccounts.length === 0) { addFeed("⚠️ No active accounts, pause engagement", "error"); break; }
                let account = activeAccounts[i % activeAccounts.length];
                // simulate reply generation
                let replyText = generateReplyForComment(comment.text, comment);
                // duplicate prevention (check if same comment already replied in memory)
                if(comment.replied) continue;
                // simulate posting with delay (safety)
                let delayMs = (campaignSettings.minDelaySec + Math.random() * (campaignSettings.maxDelaySec - campaignSettings.minDelaySec)) * 1000;
                addFeed(`⏳ Waiting ${Math.round(delayMs/1000)}s before replying to @${comment.user}`, "info");
                await new Promise(resolve => setTimeout(resolve, delayMs));
                // mark replied
                comment.replied = true;
                comment.replyText = replyText;
                // log reply
                const replyRecord = {
                    id: `rep_${Date.now()}_${i}`,
                    videoId: videoId,
                    commentId: comment.id,
                    text: replyText,
                    accountUsed: account.username,
                    timestamp: new Date().toISOString(),
                    conversionSim: Math.random()<0.12 // 12% conversion chance simulation
                };
                repliesLog.push(replyRecord);
                engagementStats.totalReplies++;
                if(replyRecord.conversionSim) engagementStats.conversions++;
                // update country stats
                let videoCountry = videos.find(v=>v.id===videoId)?.country;
                if(videoCountry && engagementStats.byCountry[videoCountry] !== undefined) engagementStats.byCountry[videoCountry]++;
                // update keyword stats (basic)
                let keywordMatch = campaignSettings.primaryKeywords.find(kw=>comment.text.toLowerCase().includes(kw.toLowerCase()));
                if(keywordMatch) engagementStats.byKeyword[keywordMatch] = (engagementStats.byKeyword[keywordMatch]||0)+1;
                addFeed(`✅ Replied to @${comment.user} using ${account.username}: "${replyText.substring(0,50)}..."`, "success");
                // re-render comment engine if same tab and video selected
                if(currentTab === "engagement" && selectedVideoId === videoId) renderCommentEngineView();
                renderCurrentTab(); // update dashboard & analytics in background
                // health monitor: check account load
                account.postsToday = (account.postsToday||0)+1;
                if(account.postsToday > 15) { account.health = "warning"; addFeed(`⚠️ Account ${account.username} near rate limit - rotating recommended`, "error"); }
            }
            engagementProgress = false;
            replyQueueActive = false;
            addFeed(`✨ Engagement finished for video ${videoId}. Total replies: ${relevant.length}`, "success");
            renderCurrentTab();
            return true;
        }

        function stopEngagement() { replyQueueActive = false; engagementProgress = false; addFeed("Engagement stopped by user", "info"); }

        // region update / keyword targeting helpers
        function updateCampaignFromUI() { /* called from forms */ renderCurrentTab(); }

        // ========================= RENDER ENGINE ==========================
        function renderDashboard() {
            const totalVideos = videos.length;
            const totalReplies = engagementStats.totalReplies;
            const convRate = totalReplies ? ((engagementStats.conversions/totalReplies)*100).toFixed(1) : 0;
            const activeAccounts = accounts.filter(a=>a.active).length;
            const recentFeed = activityFeed.slice(0,6);
            return `
            <div class="space-y-6">
                <h2 class="text-2xl font-bold text-gray-800"><i class="fas fa-chart-line text-blue-500 mr-2"></i>Performance Dashboard</h2>
                <div class="grid grid-cols-1 md:grid-cols-4 gap-5">
                    <div class="bg-white rounded-2xl shadow-sm p-5 border"><i class="fas fa-video text-blue-400 text-xl"></i><p class="text-2xl font-bold mt-2">${totalVideos}</p><p class="text-gray-500">Videos detected</p></div>
                    <div class="bg-white rounded-2xl shadow-sm p-5 border"><i class="fas fa-reply-all text-green-500 text-xl"></i><p class="text-2xl font-bold mt-2">${totalReplies}</p><p class="text-gray-500">Total replies sent</p></div>
                    <div class="bg-white rounded-2xl shadow-sm p-5 border"><i class="fas fa-chart-line text-purple-500 text-xl"></i><p class="text-2xl font-bold mt-2">${convRate}%</p><p class="text-gray-500">Conversion rate</p></div>
                    <div class="bg-white rounded-2xl shadow-sm p-5 border"><i class="fas fa-user-check text-indigo-500 text-xl"></i><p class="text-2xl font-bold mt-2">${activeAccounts}</p><p class="text-gray-500">Active accounts</p></div>
                </div>
                <div class="grid md:grid-cols-2 gap-6">
                    <div class="bg-white rounded-xl shadow p-5"><h3 class="font-semibold">📊 Engagement by country</h3><canvas id="countryChart" height="200"></canvas></div>
                    <div class="bg-white rounded-xl shadow p-5"><h3 class="font-semibold">⚡ Recent Activity</h3><div class="space-y-2 max-h-64 overflow-y-auto">${recentFeed.map(f=>`<div class="text-sm border-b pb-2 flex gap-2"><i class="fas ${f.type==='success'?'fa-check-circle text-green-500':'fa-info-circle text-blue-400'}"></i><span>${f.message} - ${f.timestamp}</span></div>`).join('')||'<p class="text-gray-400">No activity yet.</p>'}</div></div>
                </div>
            </div>
            `;
        }

        function renderCampaignView() {
            const kwList = campaignSettings.primaryKeywords.join(', ');
            const negList = campaignSettings.negativeKeywords.join(', ');
            const templatesHtml = campaignSettings.replyTemplates.map((t,i)=>`<div class="flex justify-between items-center bg-gray-50 p-2 rounded"><span>${t.text.substring(0,50)}...</span><span class="text-xs bg-gray-200 px-2 rounded">weight ${t.weight}%</span></div>`).join('');
            return `
            <div class="space-y-6"><h2 class="text-2xl font-bold">🎯 Campaign Manager</h2>
                <div class="bg-white p-5 rounded-2xl shadow"><label class="flex items-center gap-2"><input type="checkbox" id="campaignEnabled" ${campaignSettings.enabled ? 'checked' : ''}> <span>Global campaign active</span></label></div>
                <div class="bg-white p-5 rounded-2xl shadow"><h3 class="font-semibold">🌍 Target Countries</h3><div class="grid grid-cols-3 gap-2 mt-2">${Object.keys(campaignSettings.targetCountries).map(c=>`<label><input type="checkbox" class="country-check" data-country="${c}" ${campaignSettings.targetCountries[c]?'checked':''}> ${c}</label>`).join('')}</div></div>
                <div class="bg-white p-5 rounded-2xl shadow"><h3 class="font-semibold">🔑 Primary Keywords</h3><textarea id="primaryKeywords" rows="2" class="w-full border rounded p-2">${kwList}</textarea><p class="text-xs mt-1">Comma separated</p><h3 class="font-semibold mt-3">🚫 Negative Keywords</h3><textarea id="negativeKeywords" rows="2" class="w-full border rounded p-2">${negList}</textarea></div>
                <div class="bg-white p-5 rounded-2xl shadow"><h3 class="font-semibold">✍️ Reply Templates (A/B ready)</h3>${templatesHtml}<button id="addTemplateBtn" class="mt-2 text-blue-600 text-sm"><i class="fas fa-plus"></i> Add variation</button></div>
                <div class="bg-white p-5 rounded-2xl shadow"><h3 class="font-semibold">⏱️ Throttling & Safety</h3><label>Min delay (s): <input id="minDelay" type="number" value="${campaignSettings.minDelaySec}" class="border w-20"></label> <label class="ml-4">Max delay (s): <input id="maxDelay" type="number" value="${campaignSettings.maxDelaySec}" class="border w-20"></label><label class="ml-4"><input type="checkbox" id="abToggle" ${campaignSettings.abTestActive?'checked':''}> A/B test active</label></div>
                <button id="saveCampaignBtn" class="bg-blue-600 text-white px-5 py-2 rounded-xl shadow">Save Campaign Settings</button>
            </div>`;
        }

        function renderDiscoveryView() {
            let filtered = videos.filter(v => campaignSettings.targetCountries[v.country] && v.relevanceScore > 50);
            if(!campaignSettings.enabled) filtered = [];
            return `
            <div><h2 class="text-2xl font-bold">🔍 Content Discovery Engine</h2><p class="text-gray-500 mb-4">Real-time job-related videos (simulated)</p>
            <button id="refreshDiscoveryBtn" class="mb-4 bg-gray-800 text-white px-4 py-2 rounded-lg"><i class="fas fa-sync-alt"></i> Rescan Videos</button>
            <div class="grid grid-cols-1 md:grid-cols-2 gap-4">${filtered.map(v=>`<div class="bg-white rounded-xl shadow p-4 border-l-4 ${v.relevanceScore>75?'border-green-500':'border-blue-300'}"><div class="flex justify-between"><span class="font-bold">${v.title}</span><span class="text-xs bg-gray-100 px-2 py-1 rounded">🎯 ${v.relevanceScore}%</span></div><div class="text-sm text-gray-500">@${v.author} · ${v.country}</div><p class="text-xs mt-1">${v.description.substring(0,80)}</p><div class="mt-3 flex gap-2"><button class="viewCommentsBtn text-blue-600 text-sm" data-vid="${v.id}"><i class="fas fa-comment"></i> View comments</button> <button class="engageVideoBtn text-green-600 text-sm" data-vid="${v.id}"><i class="fas fa-bolt"></i> Engage</button></div></div>`).join('')}</div></div>`;
        }

        function renderCommentEngineView() {
            if(!selectedVideoId) return `<div class="bg-white p-8 rounded-xl text-center"><i class="fas fa-comments text-4xl text-gray-300"></i><p class="mt-2">Select a video from Discovery or click 'View comments' to start engagement.</p><button id="goToDiscoveryBtn" class="mt-4 bg-blue-500 text-white px-4 py-2 rounded">Go to Discovery</button></div>`;
            const video = videos.find(v=>v.id===selectedVideoId);
            if(!video) return "<p>Video not found</p>";
            const relevantComments = getRelevantComments(selectedVideoId);
            const allComments = commentsDB[selectedVideoId] || [];
            return `
            <div><h2 class="text-2xl font-bold">💬 Comment Engagement · ${video.title}</h2>
            <div class="flex gap-3 my-4"><button id="startSeqReplyBtn" class="bg-indigo-600 text-white px-5 py-2 rounded-xl shadow"><i class="fas fa-play"></i> Start Sequential Replies (${relevantComments.length} targets)</button><button id="stopSeqReplyBtn" class="bg-red-500 text-white px-5 py-2 rounded-xl">Stop</button></div>
            <div class="bg-white rounded-xl shadow overflow-hidden"><table class="min-w-full"><thead class="bg-gray-100"><tr><th class="p-3 text-left">User</th><th class="p-3 text-left">Comment</th><th class="p-3">Relevance</th><th class="p-3">Status</th><th class="p-3">Reply Preview</th></tr></thead><tbody>${allComments.map(c=>{
                        const isRelevant = relevantComments.some(rc=>rc.id===c.id);
                        const preview = c.replied ? c.replyText : (isRelevant ? generateReplyForComment(c.text,c) : "—");
                        return `<tr class="border-b"><td class="p-3">@${c.user}</td><td class="p-3 text-sm">${c.text}</td><td class="p-3 text-center">${c.keywordDensity>0?'🔥'+c.keywordDensity:'—'}</td><td class="p-3">${c.replied?'✅ Replied':'⏳ Pending'}</td><td class="p-3 text-xs text-gray-600">${preview}</td></tr>`;
                    }).join('')}</tbody></table></div></div>`;
        }

        function renderAccountsView() {
            return `<div><h2 class="text-2xl font-bold">👥 Multi-Account Manager & Rotation</h2><button id="addAccountBtn" class="my-3 bg-green-600 text-white px-3 py-1 rounded text-sm">+ Add Account</button><div class="bg-white rounded-xl shadow">${accounts.map(acc=>`<div class="flex justify-between p-4 border-b"><div><i class="fab fa-tiktok"></i> <strong>${acc.username}</strong><span class="ml-2 text-xs ${acc.health==='good'?'text-green-600':'text-orange-500'}">${acc.health}</span><div class="text-xs text-gray-500">Proxy: ${acc.proxy} · posts today: ${acc.postsToday}</div></div><div><label><input type="checkbox" class="toggle-account" data-id="${acc.id}" ${acc.active?'checked':''}> Active</label> <button class="deleteAccBtn text-red-500 ml-3" data-id="${acc.id}"><i class="fas fa-trash"></i></button></div></div>`).join('')}</div><div class="mt-4 p-3 bg-blue-50 rounded"><i class="fas fa-shield-alt"></i> Health monitoring: account rotation & throttling active (random delays). Simulated proxy support ready.</div></div>`;
        }

        function renderAnalyticsView() {
            const conversionRate = engagementStats.totalReplies ? ((engagementStats.conversions/engagementStats.totalReplies)*100).toFixed(1) : 0;
            return `<div><h2 class="text-2xl font-bold">📈 Analytics & A/B testing insights</h2><div class="grid md:grid-cols-2 gap-4 mt-4"><div class="bg-white p-4 rounded-xl shadow"><h3>Conversion rate: ${conversionRate}%</h3><p>Total DM clicks / replies: ${engagementStats.conversions}</p><canvas id="convChart" height="150"></canvas></div><div class="bg-white p-4 rounded-xl shadow"><h3>Top performing keywords</h3>${Object.entries(engagementStats.byKeyword).slice(0,5).map(([k,v])=>`<div class="flex justify-between"><span>${k}</span><span>${v} replies</span></div>`).join('')||'—'}<h3 class="mt-4">A/B Test: Templates performance (sim)</h3><div class="text-sm">Template 1 (primary): 68% used / Template 2: 32% used</div></div></div></div>`;
        }

        function renderSafetyView() {
            return `<div class="bg-white p-6 rounded-2xl shadow"><h2 class="text-xl font-bold">🛡️ Safety & Compliance Engine</h2><ul class="list-disc pl-5 mt-3 space-y-2"><li>✅ Pattern randomization active: reply variations & emoji mixing</li><li>✅ Intelligent timing: random delays ${campaignSettings.minDelaySec}-${campaignSettings.maxDelaySec} seconds</li><li>✅ Duplicate prevention: no double replies to same comment</li><li>✅ Proxy integration ready (per-account geo-location)</li><li>✅ Account health monitoring & suspension alerts</li><li>✅ Negative keyword filter excludes irrelevant/spam comments</li><li>✅ Activity throttling simulates human behavior</li></ul><button id="resetSafetyBtn" class="mt-5 bg-gray-700 text-white px-4 py-2 rounded">Reset duplicate cache</button></div>`;
        }

        // universal render dispatcher + chart drawing after dom
        function renderCurrentTab() {
            let content = "";
            if(currentTab === "dashboard") content = renderDashboard();
            else if(currentTab === "campaign") content = renderCampaignView();
            else if(currentTab === "discovery") content = renderDiscoveryView();
            else if(currentTab === "engagement") content = renderCommentEngineView();
            else if(currentTab === "accounts") content = renderAccountsView();
            else if(currentTab === "analytics") content = renderAnalyticsView();
            else if(currentTab === "settings") content = renderSafetyView();
            document.getElementById("tabContent").innerHTML = content;
            attachTabEventHandlers();
            if(currentTab === "dashboard") { setTimeout(()=>{ drawCountryChart(); }, 100); }
            if(currentTab === "analytics") { setTimeout(()=>{ drawConversionMini(); }, 100); }
        }

        function drawCountryChart() {
            const ctx = document.getElementById('countryChart')?.getContext('2d');
            if(ctx) new Chart(ctx, { type:'bar', data:{ labels:Object.keys(engagementStats.byCountry), datasets:[{ label:'Replies per country', data:Object.values(engagementStats.byCountry), backgroundColor:'#3b82f6'}] } });
        }
        function drawConversionMini() {
            const ctx2 = document.getElementById('convChart')?.getContext('2d');
            if(ctx2) new Chart(ctx2, { type:'doughnut', data:{ labels:['Conversions','Non-conversions'], datasets:[{ data:[engagementStats.conversions, engagementStats.totalReplies-engagementStats.conversions], backgroundColor:['#10b981','#e5e7eb'] }] } });
        }

        function attachTabEventHandlers() {
            document.querySelectorAll('.nav-tab').forEach(btn=>{ btn.onclick = (e)=>{ currentTab = btn.getAttribute('data-tab'); renderCurrentTab(); }; });
            // Campaign save
            const saveBtn = document.getElementById('saveCampaignBtn');
            if(saveBtn) saveBtn.onclick = () => {
                const kw = document.getElementById('primaryKeywords')?.value.split(',').map(s=>s.trim());
                if(kw) campaignSettings.primaryKeywords = kw;
                const neg = document.getElementById('negativeKeywords')?.value.split(',').map(s=>s.trim());
                if(neg) campaignSettings.negativeKeywords = neg;
                campaignSettings.minDelaySec = parseInt(document.getElementById('minDelay')?.value)||5;
                campaignSettings.maxDelaySec = parseInt(document.getElementById('maxDelay')?.value)||20;
                campaignSettings.abTestActive = document.getElementById('abToggle')?.checked;
                const enabled = document.getElementById('campaignEnabled')?.checked;
                if(enabled!==undefined) campaignSettings.enabled = enabled;
                document.querySelectorAll('.country-check').forEach(cb=>{ campaignSettings.targetCountries[cb.dataset.country]=cb.checked; });
                showToast("Campaign settings saved", "success");
                renderCurrentTab();
            };
            const refreshBtn = document.getElementById('refreshDiscoveryBtn');
            if(refreshBtn) refreshBtn.onclick = ()=>{ generateMockData(); renderCurrentTab(); showToast("Rescanned videos","success"); };
            document.querySelectorAll('.viewCommentsBtn').forEach(btn=>{ btn.onclick = (e)=>{ selectedVideoId = btn.dataset.vid; currentTab="engagement"; renderCurrentTab(); }; });
            document.querySelectorAll('.engageVideoBtn').forEach(btn=>{ btn.onclick = (e)=>{ selectedVideoId = btn.dataset.vid; startSequentialEngagement(selectedVideoId); }; });
            const startSeq = document.getElementById('startSeqReplyBtn');
            if(startSeq) startSeq.onclick = ()=>{ if(selectedVideoId) startSequentialEngagement(selectedVideoId); };
            const stopSeq = document.getElementById('stopSeqReplyBtn');
            if(stopSeq) stopSeq.onclick = ()=>{ stopEngagement(); };
            const goDiscovery = document.getElementById('goToDiscoveryBtn');
            if(goDiscovery) goDiscovery.onclick = ()=>{ currentTab="discovery"; renderCurrentTab(); };
            // accounts handlers
            const addAcc = document.getElementById('addAccountBtn');
            if(addAcc) addAcc.onclick = ()=>{ accounts.push({ id:`acc${Date.now()}`, username:`new_${accounts.length}`, proxy:"auto", health:"good", active:true, postsToday:0 }); renderCurrentTab(); showToast("Account added simulation","success"); };
            document.querySelectorAll('.toggle-account').forEach(toggle=>{ toggle.onchange = (e)=>{ let acc = accounts.find(a=>a.id===toggle.dataset.id); if(acc) acc.active = toggle.checked; renderCurrentTab(); }; });
            document.querySelectorAll('.deleteAccBtn').forEach(btn=>{ btn.onclick = ()=>{ accounts = accounts.filter(a=>a.id !== btn.dataset.id); renderCurrentTab(); }; });
        }

        function init() {
            generateMockData();
            renderCurrentTab();
            setInterval(()=>{ if(currentTab==="dashboard") renderCurrentTab(); }, 7000);
            addFeed("JobSync initialized | Campaign ready for job content engagement", "info");
        }
        init();
    </script>
</body>
</html>
