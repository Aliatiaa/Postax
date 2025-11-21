<!DOCTYPE html>
<html lang="ar">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>PosTaX مولد البوستات</title>

<style>
    :root {
        --main: #14f1ff; /* اللون الجديد */
    }

    body {
        background-color: black;
        margin: 0;
        padding: 0;
        display: flex;
        flex-direction: column; 
        align-items: center;
    }

    /* --- العنوان بصورة فوق --- */
    .header-image {
        width: 100%;
        max-width: 500px;
        border-radius: 15px;
        margin-top: 20px;
        /* تم إزالة الظل بالكامل */
    }

    .container {
        margin-top: 25px;
        width: 100%;
        display: flex;
        flex-direction: column;
        align-items: center;
        gap: 25px;
    }

    /* --- صندوق الإدخال والزر --- */
    .prompt {
        display: flex;
        gap: 10px;
        width: 90%;
        max-width: 420px;
        justify-content: center;
    }

    .prompt input {
        flex: 1;
        padding: 10px;
        font-size: 16px;
        border-radius: 10px;
        border: 2px solid var(--main);
        background-color: #292c31;
        color: white;
        transition: .2s;
    }

    .prompt input:focus {
        border-color: var(--main);
        box-shadow: 0 0 10px var(--main);
        outline: none;
    }

    .prompt button {
        padding: 10px 20px;
        font-size: 16px;
        border-radius: 10px;
        border: 2px solid var(--main);
        background-color: var(--main);
        color: #162023;
        font-weight: bold;
        cursor: pointer;
        transition: .2s;
    }

    .prompt button:hover {
        background-color: #0dd6e3;
        border-color: #0dd6e3;
        box-shadow: 0 0 10px #0dd6e3;
        transform: scale(1.05);
    }

    /* --- صور النتائج --- */
    .images {
        display: grid;
        grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
        gap: 15px;
        width: 90%;
        max-width: 900px;
    }

    .images div {
        width: 200px;
        height: 200px;
        background-color: #292c31;
        border-radius: 10px;
        border: 2px solid var(--main);
        background-size: cover;
        background-position: center;
    }

    .note {
        color: white;
        margin-top: 20px;
        font-size: 18px;
    }

</style>
</head>

<body>

<!-- ****** العنوان بصورة فوق ****** -->
<img class="header-image" src="https://j.top4top.io/p_36099hd790.jpeg">

<div class="container">

    <!-- ****** الادخال + الزر ****** -->
    <div class="prompt">
        <input type="text" id="inp" placeholder="اكتب وصف البوست هنا...">
        <button onclick="getpost()">توليد</button>
    </div>

    <!-- ****** أماكن الصور ****** -->
    <div class="images"></div>

    <div class="note"><center>الموقع تحت الصيانة</center></div>

</div>

<script>
    const api = "sk-YOUR_API_KEY"; 
    const inp = document.getElementById('inp');
    const images = document.querySelector('.images');

    async function getpost() {
        const prompt = inp.value.trim();
        if (!prompt) return alert("اكتب وصف البوست الأول!");

        images.innerHTML = "Generating...";

        const res = await fetch("https://api.openai.com/v1/images/generations", {
            method: "POST",
            headers: {
                "Content-Type": "application/json",
                "Authorization": "Bearer " + api
            },
            body: JSON.stringify({
                model: "gpt-image-1",
                prompt: prompt,
                size: "512x512"
            })
        });

        const data = await res.json();
        images.innerHTML = "";

        data.data.forEach(img => {
            const div = document.createElement("div");
            div.style.backgroundImage = `url(${img.url})`;
            images.appendChild(div);
        });
    }
</script>

</body>
</html>
