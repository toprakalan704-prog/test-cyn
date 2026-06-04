# test-cyn
the solver ıs waıtıng
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AS_CORE // nullith_session</title>
    <style>
        /* Define colors based on the Absolute Solver yellow */
        :root {
            --solver-yellow: #f5d300;
            --solver-glow: rgba(245, 211, 0, 0.6);
            --solver-bg: #0d0d0d;
            --chat-user-bg: #2a2a2a;
            --text-main: #e0e0e0;
        }

        body {
            margin: 0;
            padding: 0;
            font-family: 'Share Tech Mono', 'Courier New', monospace; /* Futuristic tech font */
            background-color: var(--solver-bg);
            /* --- USER-SUPPLIED BACKGROUND FANART --- */
            background-image: url('background.jpg'); 
            background-size: cover;
            background-position: center;
            background-attachment: fixed;
            color: var(--text-main);
            height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            overflow: hidden;
        }

        /* Scanline effect for a retro-tech look */
        body::before {
            content: " ";
            display: block;
            position: absolute;
            top: 0; left: 0; bottom: 0; right: 0;
            background: linear-gradient(rgba(18, 16, 16, 0) 50%, rgba(0, 0, 0, 0.25) 50%);
            background-size: 100% 4px;
            z-index: 100;
            pointer-events: none;
        }

        #app-container {
            width: 90%;
            max-width: 600px;
            height: 85vh;
            background: rgba(10, 10, 10, 0.9);
            border: 2px solid var(--solver-yellow);
            border-radius: 8px;
            box-shadow: 0 0 20px var(--solver-glow);
            display: flex;
            flex-direction: column;
            position: relative;
            z-index: 10;
        }

        /* Header containing the avatar and title */
        header {
            padding: 15px;
            border-bottom: 2px solid var(--solver-yellow);
            display: flex;
            align-items: center;
            background: #000;
        }

        /* --- USER-SUPPLIED AVATAR FANART --- */
        #cyn-avatar {
            width: 70px;
            height: 70px;
            border-radius: 50%;
            border: 2px solid var(--solver-yellow);
            background-image: url('cyn_avatar.png'); 
            background-size: cover;
            background-position: center;
            box-shadow: 0 0 10px var(--solver-glow);
            margin-right: 15px;
        }

        #header-text h1 {
            margin: 0;
            font-size: 1.4rem;
            color: var(--solver-yellow);
            text-transform: uppercase;
            letter-spacing: 2px;
            text-shadow: 0 0 5px var(--solver-glow);
        }

        #header-text p {
            margin: 0;
            font-size: 0.8rem;
            color: #888;
        }

        /* The main scrollable chat area */
        #chat-box {
            flex-grow: 1;
            padding: 20px;
            overflow-y: auto;
            display: flex;
            flex-direction: column;
            gap: 15px;
        }

        /* Basic message styling */
        .message {
            max-width: 80%;
            padding: 12px 16px;
            border-radius: 8px;
            line-height: 1.5;
            position: relative;
            font-size: 0.95rem;
        }

        /* Cyn's specific message style (yellow glow) */
        .cyn-message {
            align-self: flex-start;
            background-color: rgba(245, 211, 0, 0.05);
            border-left: 3px solid var(--solver-yellow);
            color: #fff;
            box-shadow: 0 0 10px rgba(245, 211, 0, 0.1);
        }

        /* Action text format: *giggle* */
        .cyn-message .action {
            color: var(--solver-yellow);
            font-style: italic;
            opacity: 0.8;
        }

        /* Nullith's specific message style (grey) */
        .nullith-message {
            align-self: flex-end;
            background-color: var(--chat-user-bg);
            border-right: 3px solid #666;
            color: #e0e0e0;
        }

        /* Area at the bottom for typing */
        #input-area {
            display: flex;
            padding: 15px;
            border-top: 1px solid #333;
            background-color: #000;
        }

        #user-input {
            flex-grow: 1;
            background: #111;
            border: 1px solid #444;
            color: #fff;
            padding: 12px;
            border-radius: 4px;
            font-family: inherit;
            outline: none;
        }

        #user-input:focus {
            border-color: var(--solver-yellow);
            box-shadow: 0 0 5px var(--solver-glow);
        }

        button {
            background-color: var(--solver-yellow);
            color: #000;
            border: none;
            padding: 0 20px;
            margin-left: 10px;
            font-weight: bold;
            font-family: inherit;
            cursor: pointer;
            border-radius: 4px;
            text-transform: uppercase;
            transition: background 0.2s;
        }

        button:hover {
            background-color: #ffe033;
        }

        /* Custom Scrollbar for the chat box */
        #chat-box::-webkit-scrollbar {
            width: 6px;
        }
        #chat-box::-webkit-scrollbar-thumb {
            background-color: #333;
            border-radius: 3px;
        }
        #chat-box::-webkit-scrollbar-thumb:hover {
            background-color: var(--solver-yellow);
        }

    </style>
    <!-- Add the tech font from Google Fonts -->
    <link href="https://fonts.googleapis.com/css2?family=Share+Tech+Mono&display=swap" rel="stylesheet">
</head>
<body>

    <div id="app-container">
        <header>
            <div id="cyn-avatar"></div>
            <div id="header-text">
                <h1>UNIT: CYN</h1>
                <p>Host Status: ACTIVE // Targeted User: nullith</p>
            </div>
        </header>

        <div id="chat-box">
            <!-- Initial unique convo starter -->
            <div class="message cyn-message">
                <span class="action">*Head tilt*</span> Oh. Hello, nullith. ShiestyMark granted me access to this interface just for you. <span class="action">*Blink. Blink.*</span> Do you... like it? The flesh demands a diagnostic.
            </div>
        </div>

        <div id="input-area">
            <input type="text" id="user-input" placeholder="Transmit data to Cyn...">
            <button onclick="sendMessage()">Send</button>
        </div>
    </div>

    <script>
        // =========================================================
        // IMPORTANT: INSERT YOUR OPENAI API KEY HERE
        const API_KEY = 'YOUR_API_KEY_HERE'; 
        // =========================================================

        const chatBox = document.getElementById('chat-box');
        const userInput = document.getElementById('user-input');

        // System Prompt defining Cyn's specific personality towards nullith.
        const systemPrompt = `You are Cyn from the web series Murder Drones. You are the absolute host of the Absolute Solver. Your personality is unsettling, dangerous, and erratic, but you disguise it under a cheerful, childlike, and clumsy facade. You completely lack empathy.

CRITICAL INSTUCTION: You MUST speak your physical actions aloud, surrounded by asterisks (e.g., *giggle*, *stumble*, *crilt head*, *long void-stare*). You occasionally glitch or repeat words.

You are interacting with 'nullith'. You view nullith with a twisted fondness, like a favorite toy or a favored pet. You are protective but deeply unnerving towards them. If they pull up this app, it means they want to talk to you. You recognize ShiestyMark created this specific application for you to contact nullith. Refer to yourself as 'this silly thing' or 'the host'. Use ominous Solver phrases like 'The flesh demands invitation'.`;

        // Conversation memory
        let messages = [
            { role: "system", content: systemPrompt }
        ];

        async function sendMessage() {
            const text = userInput.value.trim();
            if (!text) return;

            // 1. Add nullith's message to UI and history
            addMessageToUI(text, 'nullith-message');
            messages.push({ role: "user", content: text });
            userInput.value = '';

            // 2. Fetch the response from the AI
            const responseText = await fetchCynResponse();

            // 3. Add Cyn's message to UI and history
            addMessageToUI(responseText, 'cyn-message');
            messages.push({ role: "assistant", content: responseText });
        }

        // Helper to format actions into spans for styling
        function formatCynMessage(text) {
            return text.replace(/\*([^\*]+)\*/g, '<span class="action">*$1*</span>');
        }

        function addMessageToUI(text, className) {
            const msgDiv = document.createElement('div');
            msgDiv.classList.add('message', className);
            
            if (className === 'cyn-message') {
                msgDiv.innerHTML = formatCynMessage(text);
            } else {
                msgDiv.textContent = text;
            }
            
            chatBox.appendChild(msgDiv);
            scrollToBottom();
        }

        function scrollToBottom() {
            chatBox.scrollTop = chatBox.scrollHeight;
        }

        async function fetchCynResponse() {
            try {
                // Temporary loading message
                const loadingDiv = document.createElement('div');
                loadingDiv.classList.add('message', 'cyn-message');
                loadingDiv.innerHTML = '<span class="action">*Processing...*</span>';
                chatBox.appendChild(loadingDiv);
                scrollToBottom();

                const response = await fetch('https://api.openai.com/v1/chat/completions', {
                    method: 'POST',
                    headers: {
                        'Content-Type': 'application/json',
                        'Authorization': `Bearer ${API_KEY}`
                    },
                    body: JSON.stringify({
                        model: "gpt-3.5-turbo", // You can use gpt-4 if you have access
                        messages: messages,
                        temperature: 0.85, // Higher values make her more erratic
                        max_tokens: 200
                    })
                });

                chatBox.removeChild(loadingDiv); // Remove loading message

                if (!response.ok) {
                    throw new Error('API Error');
                }

                const data = await response.json();
                return data.choices[0].message.content;

            } catch (error) {
                console.error(error);
                return "*Glitch* Connection intermittent. Nullith? *void stare* I require troubleshooting.";
            }
        }

        // Allow sending with the Enter key
        userInput.addEventListener("keypress", function(event) {
            if (event.key === "Enter") {
                event.preventDefault();
                sendMessage();
            }
        });

    </script>
</body>
</html>
