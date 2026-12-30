


<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>UKCR Staff Message Board</title>

<style>
* {
    box-sizing: border-box;
}

body {
    margin: 0;
    padding: 40px 20px;
    background: #101216;
    color: #f1f1f1;
    font-family: Arial, sans-serif;
}

.container {
    max-width: 900px;
    margin: auto;
}

header {
    margin-bottom: 30px;
}

header h1 {
    font-size: 32px;
    margin-bottom: 8px;
}

header p {
    color: #9299a5;
}

.message {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 15px;
    background: #1b2027;
    border: 1px solid #303741;
    border-radius: 10px;
    padding: 18px;
    margin-bottom: 12px;
}

.message-content {
    flex: 1;
    white-space: pre-wrap;
}

.message-title {
    color: #aab5c4;
    font-weight: bold;
    font-size: 12px;
    margin-bottom: 8px;
    letter-spacing: 1px;
}

button {
    background: #465365;
    color: white;
    border: none;
    padding: 10px 16px;
    border-radius: 7px;
    cursor: pointer;
    font-weight: bold;
}

button:hover {
    background: #5b6b80;
}

.delete {
    background: #343941;
}

.add-section {
    background: #1b2027;
    padding: 20px;
    border-radius: 10px;
    margin-bottom: 25px;
    border: 1px solid #303741;
}

textarea {
    width: 100%;
    min-height: 100px;
    background: #101419;
    color: white;
    border: 1px solid #39424e;
    border-radius: 7px;
    padding: 12px;
    resize: vertical;
    font-family: Arial;
}

.add-section input {
    width: 100%;
    margin-bottom: 10px;
    padding: 12px;
    background: #101419;
    color: white;
    border: 1px solid #39424e;
    border-radius: 7px;
}

#notification {
    position: fixed;
    bottom: 25px;
    left: 50%;
    transform: translateX(-50%);
    background: #e5e9ef;
    color: #111;
    padding: 12px 20px;
    border-radius: 7px;
    display: none;
    font-weight: bold;
}

@media(max-width: 600px) {
    .message {
        flex-direction: column;
        align-items: stretch;
    }
}
</style>
</head>

<body>

<div class="container">

<header>
    <h1>UKCR Staff Message Board</h1>
    <p>Junior Administration | Staff Communication Tools</p>
</header>

<div class="add-section">

    <h3>Add New Message</h3>

    <input
        type="text"
        id="newTitle"
        placeholder="Message title..."
    >

    <textarea
        id="newMessage"
        placeholder="Enter your message here..."
    ></textarea>

    <br><br>

    <button onclick="addMessage()">
        + Add Message
    </button>

</div>

<h2>Saved Messages</h2>

<div id="messageList"></div>

</div>

<div id="notification"></div>

<script>

let messages = [

{
title: "STAFF SCENE MESSAGE",
text: 'Hello, You are currently involved in a staff situation. Leaving the in-game server will result in being banned for "LTAP".'
},

{
title: "WELCOME MESSAGE",
text: "Hello! I'm Junior Administrator Daniel with the UKCR Staff Team. How can I help you? If I am late, say !Void."
},

{
title: "ANY EVIDENCE",
text: "Do you have any evidence of this? If so, please send it into the reports channel and ping me!"
},

{
title: "SORRY MESSAGE",
text: "Sorry, we do not moderate without valid evidence, such as a screenshot or video."
},

{
title: "ANYTHING ELSE",
text: 'Do you require any further assistance from myself? If not, please say "Nothing else".'
},

{
title: "CUFF RUSH",
text: 'We do not moderate the rule "Cuff Rush" due to the Roblox update regarding "AGE-GROUPS", as some users may see the messages while others may not.'
}

];

function renderMessages() {

    const list = document.getElementById("messageList");

    list.innerHTML = "";

    messages.forEach((message, index) => {

        const card = document.createElement("div");
        card.className = "message";

        const content = document.createElement("div");
        content.className = "message-content";

        const title = document.createElement("div");
        title.className = "message-title";
        title.textContent = message.title;

        const text = document.createElement("div");
        text.textContent = message.text;

        content.appendChild(title);
        content.appendChild(text);

        const actions = document.createElement("div");

        const copyButton = document.createElement("button");
        copyButton.textContent = "Copy Message";

        copyButton.onclick = () => {
            copyMessage(message.text);
        };

        const deleteButton = document.createElement("button");
        deleteButton.textContent = "Delete";
        deleteButton.className = "delete";

        deleteButton.onclick = () => {
            messages.splice(index, 1);
            renderMessages();
        };

        actions.appendChild(copyButton);
        actions.appendChild(document.createTextNode(" "));
        actions.appendChild(deleteButton);

        card.appendChild(content);
        card.appendChild(actions);

        list.appendChild(card);

    });

}

async function copyMessage(text) {

    try {
        await navigator.clipboard.writeText(text);
        notify("Message copied!");
    } catch (error) {
        const temporary = document.createElement("textarea");
        temporary.value = text;
        document.body.appendChild(temporary);
        temporary.select();
        document.execCommand("copy");
        temporary.remove();
        notify("Message copied!");
    }

}

function addMessage() {

    const title = document.getElementById("newTitle").value.trim();
    const text = document.getElementById("newMessage").value.trim();

    if (!title || !text) {
        notify("Please enter a title and message.");
        return;
    }

    messages.push({
        title: title.toUpperCase(),
        text: text
    });

    document.getElementById("newTitle").value = "";
    document.getElementById("newMessage").value = "";

    renderMessages();
    notify("Message added!");
}

function notify(message) {

    const notification = document.getElementById("notification");

    notification.textContent = message;
    notification.style.display = "block";

    setTimeout(() => {
        notification.style.display = "none";
    }, 2000);

}

renderMessages();

</script>

</body>
</html>
